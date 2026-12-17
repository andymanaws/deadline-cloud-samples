
# OpenJD and AWS Deadline Cloud Best Practices

Generic guidance for creating AWS Deadline Cloud adapters using the Open Job Description (OpenJD) specification. Use it as a reference when building adapters for any DCC application (Maya, Nuke, Houdini, Blender, etc.).

## Overview

OpenJD is a specification for describing render jobs in a portable, application-agnostic way. AWS Deadline Cloud uses OpenJD templates to define job structure, parameters, and execution steps.

## Core Concepts

### Job Template Structure

Every OpenJD job template has these key sections:

```yaml
specificationVersion: 'jobtemplate-2023-09'
# Enable every extension the validator and Deadline Cloud accept (see SKILL.md, Extensions)
extensions: [EXPR, TASK_CHUNKING, REDACTED_ENV_VARS, FEATURE_BUNDLE_1, WRAP_ACTIONS]
name: MyApplicationJob
description: Job description

parameterDefinitions:
  # User-facing parameters (scene file, output path, frame range, etc.)

jobEnvironments:
  # Job-level setup/teardown (install software, configure licenses, etc.)

steps:
  # Execution steps (render tasks, processing, etc.)
  # Each step can have:
  # - parameterSpace: Defines tasks (e.g., frame range)
  # - stepEnvironments: Step-level environment setup
  # - script: Commands to execute
  # - hostRequirements: CPU, memory, OS requirements
```

## Critical Rules

### 1. Parameter Formatting for AWS API

When submitting via `deadline_client.create_job()`, parameters MUST be wrapped in type-specific dictionaries:

```python
# WRONG - Raw values
parameters = {
    'input_file': '/path/to/file',
    'frame_count': 100,
    'quality': 'high'
}

# CORRECT - Type-wrapped values
parameters = {
    'input_file': {'path': '/path/to/file'},
    'frame_count': {'int': '100'},  # String representation
    'quality': {'string': 'high'}
}
```

**Type mapping:**
- `STRING` → `{'string': 'value'}`
- `INT` → `{'int': '123'}`  (string representation)
- `FLOAT` → `{'float': '3.14'}`  (string representation)
- `BOOL` → `{'bool': 'true'}`  (string representation, `EXPR` extension)
- `PATH` → `{'path': '/path/to/file'}`

### 2. Step Environments

**CRITICAL:** Step environments MUST be inline definitions, NOT string references.

```yaml
# WRONG - String reference
steps:
  - name: RenderStep
    stepEnvironments:
      - MyEnv  # ✗ NOT VALID

# CORRECT - Inline definition
steps:
  - name: RenderStep
    stepEnvironments:
      - name: MyStepEnv  # Must differ from jobEnvironment names
        variables:
          MY_VAR: "{{Param.my_param}}"
```

**Rules:**
- Step environment names MUST differ from job environment names
- Each environment MUST have either `script` or `variables`
- Use job environments for application setup/teardown
- Use step environments for task-specific variables

### 3. Script Arguments

Multi-line bash scripts in YAML must be escaped when converted to JSON:

```python
def escape_script_args(obj):
    """Escape control characters in script args"""
    if isinstance(obj, dict):
        for key, value in obj.items():
            if key == 'args' and isinstance(value, list):
                obj[key] = [
                    arg.replace('\n', '\\n').replace('\r', '\\r').replace('\t', '\\t') 
                    if isinstance(arg, str) else arg 
                    for arg in value
                ]
            else:
                escape_script_args(value)
    elif isinstance(obj, list):
        for item in obj:
            escape_script_args(item)
    return obj
```

The pattern `(?-m:^[^\u0000-\u001F\u007F-\u009F]*\Z)` does NOT allow control characters.

### 4. Job Attachments

Required manifest structure:

```python
manifest = {
    'rootPath': '/absolute/path/to/root',  # REQUIRED
    'rootPathFormat': 'posix',  # REQUIRED: 'posix' or 'windows'
    'inputManifestPath': '/path/to/manifest.json',  # REQUIRED
    'inputManifestHash': 'hash-placeholder',  # REQUIRED
    'outputRelativeDirectories': []  # REQUIRED (can be empty)
}

attachments = {
    'manifests': [manifest],  # REQUIRED
    'fileSystem': 'COPIED'  # REQUIRED: 'COPIED' or 'VIRTUAL'
}
```

Path mapping rules are NOT part of attachments. The OpenJD session handles them.

## Validation Workflow

### 1. Install OpenJD Validator

```bash
pip install --upgrade openjd-cli openjd-model
```

Add `openjd-cli` and `openjd-model`, unpinned, to `requirements.txt`.

### 2. Create Validation Script

```python
#!/usr/bin/env python3
from openjd.model import decode_job_template
import json
import sys

def validate_template(template_path):
    with open(template_path, 'r') as f:
        template = json.load(f)
    
    try:
        decode_job_template(template=template)
        print("✓ Template is valid")
        return True
    except Exception as e:
        print(f"✗ Template is invalid: {e}")
        return False

if __name__ == '__main__':
    sys.exit(0 if validate_template(sys.argv[1]) else 1)
```

### 3. Generate Debug Bundle

Always create a debug bundle for troubleshooting:

```python
def save_debug_bundle(template, parameters, attachments, output_dir):
    """Save complete submission payload for debugging"""
    from pathlib import Path
    import json
    
    debug_dir = Path(output_dir)
    debug_dir.mkdir(parents=True, exist_ok=True)
    
    # Save template
    with open(debug_dir / 'template.json', 'w') as f:
        json.dump(template, f, indent=2)
    
    # Save parameters
    with open(debug_dir / 'parameters.json', 'w') as f:
        json.dump(parameters, f, indent=2)
    
    # Save attachments
    with open(debug_dir / 'attachments.json', 'w') as f:
        json.dump(attachments, f, indent=2)
    
    # Save complete payload
    payload = {
        'farmId': 'farm-xxx',
        'queueId': 'queue-xxx',
        'priority': 50,
        'template': template,
        'templateType': 'JSON',
        'parameters': parameters,
        'attachments': attachments
    }
    with open(debug_dir / 'submission_payload.json', 'w') as f:
        json.dump(payload, f, indent=2)
```

### 4. Validation Checklist

Before submitting jobs:

- [ ] Validate YAML template structure
- [ ] Generate debug bundle (creates JSON template)
- [ ] Validate with `openjd-model`
- [ ] Check step environment names are unique
- [ ] Verify all environments have `script` or `variables`
- [ ] Confirm script args have escaped newlines
- [ ] Test parameter formatting
- [ ] Verify attachment manifest structure
- [ ] Test with `--validate-only` flag

## Common Patterns

### Application Environment Setup

```yaml
jobEnvironments:
  - name: AppEnv
    description: Application setup and teardown
    variables:
      APP_VERSION: "{{Param.app_version}}"
      LICENSE_SERVER: "{{Param.license_server}}"
    script:
      actions:
        onEnter:
          command: bash
          args:
            - "-c"
            - |
              # Determine OS and set paths
              if [[ "$OSTYPE" == "linux-gnu"* ]]; then
                  APP_PATH="/opt/MyApp"
              elif [[ "$OSTYPE" == "msys" ]] || [[ "$OSTYPE" == "win32" ]]; then
                  APP_PATH="C:/Program Files/MyApp"
              fi
              
              # Verify installation
              if [[ ! -f "${APP_PATH}/bin/myapp" ]]; then
                  echo "openjd_fail: Application not found"
                  exit 1
              fi
              
              # Export executable path
              echo "openjd_env: APP_EXECUTABLE=${APP_PATH}/bin/myapp"
              
              # Configure licensing
              if [[ -n "${LICENSE_SERVER}" ]]; then
                  echo "openjd_env: LICENSE_FILE=${LICENSE_SERVER}"
              fi
        
        onExit:
          command: bash
          args:
            - "-c"
            - |
              # Cleanup temporary files
              echo "openjd_status: Cleaning up"
```

### Frame-based Rendering

```yaml
steps:
  - name: RenderFrames
    parameterSpace:
      taskParameterDefinitions:
        - name: Frame
          type: INT
          range: "{{Param.start_frame}}-{{Param.end_frame}}"
    
    stepEnvironments:
      - name: RenderEnv
        variables:
          CURRENT_FRAME: "{{Task.Param.Frame}}"
    
    script:
      actions:
        onRun:
          command: bash
          args:
            - "-c"
            - |
              # Execute render for current frame
              "${APP_EXECUTABLE}" \
                --scene "{{Param.scene_file}}" \
                --output "{{Param.output_file}}" \
                --frame "${CURRENT_FRAME}"
```

### Error Detection

```yaml
script:
  actions:
    onRun:
      command: bash
      args:
        - "-c"
        - |
          "${APP_EXECUTABLE}" "${SCENE_FILE}" 2>&1 | while IFS= read -r line; do
              echo "$line"
              
              # Detect license errors
              if echo "$line" | grep -qiE "license.*error|license.*failed"; then
                  echo "openjd_fail: License error detected"
              fi
              
              # Detect file errors
              if echo "$line" | grep -qiE "file not found|no such file"; then
                  echo "openjd_fail: File not found error"
              fi
              
              # Detect render failures
              if echo "$line" | grep -qiE "render.*failed|rendering.*failed"; then
                  echo "openjd_fail: Render operation failed"
              fi
          done
```

## Testing Strategy

### 1. Unit Tests

Test parameter validation, template creation, and formatting:

```python
def test_parameter_formatting():
    params = {'scene_file': '/path/to/scene', 'frame': 1}
    formatted = format_parameters(params, template)
    
    assert formatted['scene_file'] == {'path': '/path/to/scene'}
    assert formatted['frame'] == {'int': '1'}
```

### 2. Integration Tests

Test complete job submission workflow:

```python
def test_job_submission():
    # Create parameters
    params = create_job_parameters(...)
    
    # Validate inputs
    validate_inputs(params)
    
    # Create template
    template = create_job_template(params)
    
    # Validate with openjd-model
    decode_job_template(template=template['template'])
    
    # Success if no exceptions
```

### 3. Validation Tests

Test template against OpenJD specification:

```python
def test_openjd_validation():
    template = load_template('template.json')
    
    try:
        decode_job_template(template=template)
    except Exception as e:
        pytest.fail(f"Template validation failed: {e}")
```

## CI/CD Integration

### Pre-commit Hook

```bash
#!/bin/bash
set -e

# Validate template
python3 scripts/validate_template.py || exit 1

# Generate debug bundle
python3 ./submitter.py --validate-only --debug-bundle /tmp/debug || exit 1

# Validate with openjd-model
python3 scripts/validate_with_openjd.py /tmp/debug/template.json || exit 1

rm -rf /tmp/debug
```

### GitHub Actions

```yaml
name: Validate OpenJD Template

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.9'
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Validate template
        run: |
          python3 ./submitter.py --validate-only --debug-bundle ./debug
          python3 scripts/validate_with_openjd.py debug/template.json
```

## Troubleshooting

### Template Validation Fails

1. Generate debug bundle
2. Inspect `template.json` structure
3. Validate with `openjd-model`
4. Check error message for specific issues
5. Review OpenJD specification

### Submission Fails with "Unknown Error"

1. Generate debug bundle with `--debug-bundle`
2. Validate template with `openjd-model`
3. Check AWS CloudWatch logs
4. Verify farm/queue IDs and permissions
5. Contact AWS Support with debug bundle

### Jobs Fail on Workers

1. Check worker logs in Deadline Cloud Monitor
2. Verify application installation on workers
3. Check license server connectivity
4. Verify file paths and attachments
5. Test script locally with same parameters

## Resources

- [OpenJD Specification](https://github.com/OpenJobDescription/openjd-specifications)
- [openjd-model PyPI](https://pypi.org/project/openjd-model/)
- [AWS Deadline Cloud Documentation](https://docs.aws.amazon.com/deadline-cloud/)
- [AWS Deadline Cloud API Reference](https://docs.aws.amazon.com/deadline-cloud/latest/APIReference/)

## Summary

1. **Always validate with openjd-model** - The official validator reports schema errors
2. **Step environments are inline definitions** - Not string references
3. **Step environment names must be unique** - Different from job environments
4. **Escape script newlines** - Control characters not allowed in args
5. **Wrap parameters in type dicts** - Required by AWS API
6. **Generate debug bundles** - Essential for troubleshooting
7. **Test locally first** - Use `--validate-only` flag
8. **Integrate validation into CI/CD** - Find issues before merge
9. **Document your template** - Explain parameters and steps
10. **Follow OpenJD specification** - Don't assume, validate

## Template Checklist

When creating a new adapter:

- [ ] Define all required parameters with correct types
- [ ] Set up job environment for application installation
- [ ] Create step environments with unique names
- [ ] Define parameter space for tasks (frames, tiles, etc.)
- [ ] Implement error detection in scripts
- [ ] Add host requirements (CPU, memory, OS)
- [ ] Escape script arguments properly
- [ ] Create validation script using openjd-model
- [ ] Generate debug bundle functionality
- [ ] Write unit and integration tests
- [ ] Add CI/CD validation
- [ ] Document parameters and usage
- [ ] Test with real scenes/files
- [ ] Verify on actual Deadline Cloud workers
