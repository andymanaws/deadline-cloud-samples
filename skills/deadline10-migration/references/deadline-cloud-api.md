
# AWS Deadline Cloud API Requirements

Requirements for the AWS Deadline Cloud API structure that a correct job submission must meet.

## Parameter Formatting

When submitting jobs to AWS Deadline Cloud via `deadline_client.create_job()`, parameters MUST be formatted as dictionaries with type-specific keys.

### Parameter Type Mapping

Each parameter value must be wrapped in a dictionary with the appropriate type key:

```python
# STRING parameters
{'string': 'value'}

# INT parameters
{'int': '123'}  # Note: Must be string representation

# FLOAT parameters
{'float': '3.14'}  # Note: Must be string representation

# BOOL parameters (EXPR extension)
{'bool': 'true'}  # Note: Must be a string. true/false, yes/no, on/off, 1/0, case-insensitive

# PATH parameters (special handling required)
{'path': '/path/to/file'}
```

The `JobParameter` union has more members, such as list types. See the
[JobParameter API reference](https://docs.aws.amazon.com/deadline-cloud/latest/APIReference/API_JobParameter.html).

### Example Parameter Formatting

```python
# WRONG - Raw values
parameters = {
    'scene_file': '/path/to/scene.vpb',
    'render_width': 1920,
    'render_quality': 'Realistic High'
}

# CORRECT - Wrapped in type dictionaries
parameters = {
    'scene_file': {'path': '/path/to/scene.vpb'},
    'render_width': {'int': '1920'},
    'render_quality': {'string': 'Realistic High'}
}
```

### PATH Parameter Detection

PATH type parameters require special handling. Check the OpenJD template's `parameterDefinitions` to identify PATH parameters:

```python
param_def = next(
    (p for p in template['parameterDefinitions'] 
     if p.get('name') == param_name),
    None
)
if param_def and param_def.get('type') == 'PATH':
    formatted_parameters[param_name] = {'path': param_value}
elif param_def and param_def.get('type') == 'BOOL':
    formatted_parameters[param_name] = {'bool': str(param_value).lower()}
else:
    formatted_parameters[param_name] = {'string': param_value}
```

## Job Attachments Structure

Job attachments can use two file system modes: COPIED or VIRTUAL.

### Option 1: VIRTUAL File System (Recommended for Shared Storage)

Use when workers have access to files via shared storage (NFS, FSx, etc.):

```python
attachments = {
    'manifests': [],
    'fileSystem': 'VIRTUAL'  # Files accessed via shared storage
}
```

**Advantages:**
- Nothing to upload
- Faster job submission
- No S3 storage costs
- Works with large files

**Requirements:**
- Workers must have access to same file paths
- Use path mapping to translate workstation paths to worker paths
- Shared storage must be mounted on workers

### Option 2: COPIED File System (Requires deadline Package)

Use when files need to be uploaded to S3:

```python
# Requires: pip install deadline

from deadline.job_attachments import upload_assets

# Upload files to S3
manifest = upload_assets(
    s3_bucket='my-bucket',
    files=[scene_file, *dependencies],
    root_path=root_path
)

attachments = {
    'manifests': [manifest],
    'fileSystem': 'COPIED'  # Files copied from S3 to worker
}
```

**Advantages:**
- Works without shared storage
- Files automatically downloaded to workers
- Handles file versioning

**Requirements:**
- `deadline` Python package installed
- S3 bucket configured
- Longer job submission time (file upload)
- S3 storage costs

### Manifest Structure (for COPIED mode)

If using COPIED mode with manual manifest creation:

```python
manifest = {
    'rootPath': '/absolute/path/to/root',  # REQUIRED
    'rootPathFormat': 'posix',  # REQUIRED: 'posix' or 'windows'
    'inputManifestPath': 's3://bucket/path/manifest.json',  # REQUIRED: S3 path
    'inputManifestHash': 'hash-value',  # REQUIRED
    'outputRelativeDirectories': []  # REQUIRED (can be empty list)
}
```

**CRITICAL:** `inputManifestPath` must be an S3 URI. A local file path fails. The manifest must be uploaded to S3 before job submission.

## Path Mapping Rules

Path mapping rules are NOT included in the `attachments` parameter. They are handled by the OpenJD session runtime.

### WRONG Approach

```python
# DO NOT DO THIS
attachments = {
    'manifests': [manifest],
    'pathMappingRules': path_mapping_rules  # NOT SUPPORTED
}
```

### CORRECT Approach

Path mapping rules are referenced in the OpenJD template via session variables:

```yaml
# In OpenJD template
script:
  actions:
    onRun:
      command: bash
      args:
        - "-c"
        - |
          if [[ "{{Session.HasPathMappingRules}}" == "true" ]]; then
            echo "Path mapping rules: {{Session.PathMappingRulesFile}}"
          fi
```

The Deadline Cloud service automatically provides path mapping rules to the session if configured at the queue level.

## Common API Errors

### Error: Invalid type for parameter

**Cause:** Parameters not wrapped in type dictionaries

**Solution:** Wrap all parameter values in appropriate type dictionaries (`string`, `int`, `float`, `path`)

### Error: Unknown parameter in attachments

**Cause:** Including unsupported fields in attachments structure

**Solution:** Include `manifests` and `fileSystem` in attachments. Remove any custom fields like `pathMappingRules`.

### Error: Missing required parameter in attachments.manifests[0]

**Cause:** Missing required fields in manifest structure

**Solution:** Ensure manifest includes all required fields:
- `rootPath`
- `rootPathFormat`
- `inputManifestPath`
- `inputManifestHash`
- `outputRelativeDirectories`

### Error: Invalid length for parameter attachments.manifests[0].inputManifestHash

**Cause:** Empty or missing hash value

**Solution:** Provide a placeholder hash value (Deadline Cloud will calculate the actual hash):

```python
'inputManifestHash': 'manifest-hash-placeholder'
```

## Testing API Calls

Before submitting to production, validate the API call structure:

```python
# Add debug output to verify structure
print("Parameters:", json.dumps(formatted_parameters, indent=2))
print("Attachments:", json.dumps(attachments, indent=2))
```

## Reference Implementation

See `vred_submitter.py` `submit_job()` function for a complete reference implementation of proper parameter formatting and attachments structure.

## AWS SDK Documentation

For the most up-to-date API requirements, refer to:
- AWS Deadline Cloud API Reference: https://docs.aws.amazon.com/deadline-cloud/latest/APIReference/
- Boto3 Deadline Client: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/deadline.html

## Template Script Formatting

OpenJD templates submitted via the API have strict requirements for script content in the `args` array.

### The Problem

Multi-line bash scripts in YAML templates contain newline characters that violate the OpenJD pattern requirement:

```
Pattern: (?-m:^[^\u0000-\u001F\u007F-\u009F]*\Z)
```

This pattern **does not allow control characters** including newlines (`\n`), tabs (`\t`), etc.

### The Solution

When converting the template to JSON for submission, multi-line script strings must be converted to single-line strings with escaped newlines:

```python
import json

# After loading YAML template, process script args
def escape_script_args(obj):
    """Recursively escape newlines in script args"""
    if isinstance(obj, dict):
        for key, value in obj.items():
            if key == 'args' and isinstance(value, list):
                # Escape newlines in script arguments
                obj[key] = [arg.replace('\n', '\\n') if isinstance(arg, str) else arg for arg in value]
            else:
                escape_script_args(value)
    elif isinstance(obj, list):
        for item in obj:
            escape_script_args(item)
    return obj

# Apply to template before JSON serialization
template = escape_script_args(template)
```

### Alternative: Use Embedded Files

Instead of inline scripts, use OpenJD embedded files:

```yaml
steps:
  - name: VREDRender
    script:
      embeddedFiles:
        - name: render_script
          type: TEXT
          data: |
            #!/bin/bash
            # Your multi-line script here
      actions:
        onRun:
          command: "{{Env.File.render_script}}"
```

## Step Environments

**CRITICAL:** According to the OpenJD specification (validated with `openjd-model`), step environments MUST be inline definitions. String references are invalid.

### Correct Format (Inline Definition)

```yaml
jobEnvironments:
  - name: VREDJobEnv
    script:
      actions:
        onEnter:
          command: bash
          args: ["-c", "echo job setup"]

steps:
  - name: MyStep
    stepEnvironments:
      - name: VREDStepEnv  # MUST be different from jobEnvironment names
        variables:
          MY_VAR: "value"
        # Must have either 'script' or 'variables'
```

### WRONG Format (String Reference)

```yaml
steps:
  - name: MyStep
    stepEnvironments:
      - VREDEnv  # ✗ WRONG - will fail openjd-model validation
```

**Important Rules:**
1. Step environment names MUST differ from job environment names
2. Step environments MUST have either `script` or `variables` field
3. Empty environment definitions will cause validation errors

### Validation with openjd-model

Always validate templates with the official OpenJD library:

```bash
pip install openjd-model
python3 scripts/validate_with_openjd.py debug_bundle/template.json
```

## OpenJD Template Validation

**CRITICAL:** Always validate templates using the official `openjd-model` library before submission.

### Installation

```bash
pip install --upgrade openjd-cli openjd-model
```

Add `openjd-cli` and `openjd-model`, unpinned, to `requirements.txt`.

### Validation Script

Create a validation script using `openjd-model`:

```python
from openjd.model import decode_job_template
import json

# Load template
with open('template.json', 'r') as f:
    template = json.load(f)

# Validate
try:
    result = decode_job_template(template=template)
    print("✓ Template is valid!")
except Exception as e:
    print(f"✗ Template is invalid: {e}")
```

### Using the Validation Script

```bash
# Validate template from debug bundle
python3 scripts/validate_with_openjd.py debug_bundle/template.json

# Generate debug bundle and validate
python3 ./vred_submitter.py \
  --scene scene.vpb \
  --output output.png \
  --farm farm-xxx \
  --queue queue-xxx \
  --validate-only \
  --debug-bundle ./debug_bundle

python3 scripts/validate_with_openjd.py debug_bundle/template.json
```

### Common Validation Errors

#### 1. Conflicting step environment names

**Error:**
```
Name VREDEnv must differ from the names of Environments defined at the root of the template.
```

**Solution:** Step environment names must be unique from job environment names:

```yaml
jobEnvironments:
  - name: VREDJobEnv  # Job-level environment

steps:
  - name: MyStep
    stepEnvironments:
      - name: VREDStepEnv  # MUST be different name
        variables:
          MY_VAR: "value"
```

#### 2. String Reference in stepEnvironments

**Error:**
```
'str' object has no attribute 'get'
```

**Solution:** Use inline definitions, not string references:

```yaml
# WRONG
stepEnvironments:
  - VREDEnv  # String reference - NOT VALID

# CORRECT
stepEnvironments:
  - name: VREDStepEnv
    variables:
      MY_VAR: "value"
```

#### 3. Missing script or variables

**Error:**
```
Environment must have either a script or variables
```

**Solution:** Every environment must have at least one:

```yaml
stepEnvironments:
  - name: MyEnv
    variables:  # OR script
      MY_VAR: "value"
```

### Integration into Development Workflow

#### 1. Add to Pre-commit Hooks

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Generate debug bundle
python3 ./vred_submitter.py \
  --scene test.vpb \
  --output test.png \
  --farm farm-test \
  --queue queue-test \
  --validate-only \
  --debug-bundle ./debug_bundle

# Validate with openjd-model
python3 scripts/validate_with_openjd.py debug_bundle/template.json || exit 1
```

#### 2. Add to CI/CD Pipeline

```yaml
# .github/workflows/validate.yml
- name: Validate OpenJD Template
  run: |
    pip install openjd-model
    python3 ./vred_submitter.py --validate-only --debug-bundle ./debug_bundle
    python3 scripts/validate_with_openjd.py debug_bundle/template.json
```

#### 3. Add to Test Suite

The `run_tests.sh` script automatically includes OpenJD validation:

```bash
./run_tests.sh
```

### Debug Bundle for Troubleshooting

Always generate a debug bundle when encountering submission errors:

```bash
python3 ./vred_submitter.py \
  --scene scene.vpb \
  --output output.png \
  --farm farm-xxx \
  --queue queue-xxx \
  --debug-bundle ./debug_bundle
```

The debug bundle contains:
- `template.json` - The exact template sent to AWS
- `parameters.json` - Formatted parameters
- `attachments.json` - Attachment configuration
- `submission_payload.json` - Complete API payload

### Validation Checklist

Before submitting jobs to AWS Deadline Cloud:

- [ ] Run custom validator: `python3 scripts/validate_template.py`
- [ ] Generate debug bundle: `--debug-bundle ./debug_bundle`
- [ ] Run OpenJD validator: `python3 scripts/validate_with_openjd.py debug_bundle/template.json`
- [ ] Check step environment names are unique
- [ ] Verify all environments have `script` or `variables`
- [ ] Confirm script args have escaped newlines
- [ ] Test with `--validate-only` flag first

## Summary

1. **Always validate with openjd-model** before submission to catch specification violations
2. **Always wrap parameter values** in type-specific dictionaries
3. **PATH parameters** require `{'path': value}` format
4. **Numeric and boolean parameters** must be string representations: `{'int': '123'}`, `{'bool': 'true'}`
5. **Manifest structure** requires all five fields: rootPath, rootPathFormat, inputManifestPath, inputManifestHash, outputRelativeDirectories
6. **Path mapping rules** are NOT part of attachments - they're handled by OpenJD session
7. **Multi-line scripts** must have newlines escaped before JSON serialization
8. **Step environment names** must differ from job environment names
9. **Step environments** must be inline definitions with `script` or `variables`
10. **Use the `--debug-bundle` flag** to generate debug artifacts for troubleshooting
11. **Test with the `--validate-only` flag** before actual submission
12. **Read boto3 errors in full** - they contain detailed validation messages
