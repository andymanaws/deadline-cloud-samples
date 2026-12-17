
# OpenJD Template Validation Workflow

This document describes the standard validation workflow for OpenJD templates used with AWS Deadline Cloud. Use this workflow for any DCC application adapter.

## Quick Reference

```bash
# 1. Install validator
pip install openjd-model

# 2. Generate debug bundle
python3 ./submitter.py --validate-only --debug-bundle ./debug

# 3. Validate with openjd-model
python3 scripts/validate_with_openjd.py debug/template.json

# 4. Submit if valid
python3 ./submitter.py [args]
```

## Validation Script Template

Create `scripts/validate_with_openjd.py`:

```python
#!/usr/bin/env python3
"""Validate OpenJD template using official openjd-model library"""

import sys
import json
from pathlib import Path
from openjd.model import decode_job_template


def validate_template(template_path: str) -> bool:
    """Validate OpenJD template"""
    print("=" * 70)
    print("OpenJD Template Validation (using openjd-model)")
    print("=" * 70)
    print()
    
    template_file = Path(template_path)
    if not template_file.exists():
        print(f"✗ Error: Template file not found: {template_path}")
        return False
    
    print(f"Template: {template_path}")
    
    try:
        with open(template_file, 'r') as f:
            template = json.load(f)
        
        print(f"Name: {template.get('name', 'N/A')}")
        print(f"Specification: {template.get('specificationVersion', 'N/A')}")
        print()
        print("Validating against OpenJD specification...")
        
        decode_job_template(template=template)
        
        print()
        print("=" * 70)
        print("✓ Template is VALID")
        print("=" * 70)
        return True
        
    except Exception as e:
        print()
        print("=" * 70)
        print("✗ Template is INVALID")
        print("=" * 70)
        print()
        print(f"Error: {str(e)}")
        return False


def main():
    import argparse
    parser = argparse.ArgumentParser(
        description='Validate OpenJD template using official openjd-model'
    )
    parser.add_argument('template', help='Path to template JSON file')
    args = parser.parse_args()
    
    success = validate_template(args.template)
    return 0 if success else 1


if __name__ == '__main__':
    sys.exit(main())
```

## Debug Bundle Generation

Add debug bundle support to your submitter:

```python
def submit_job(params, template, attachments, client, debug_dir=None):
    """Submit job with optional debug bundle generation"""
    
    # Format parameters
    formatted_params = format_parameters(params, template)
    
    # Escape script args
    template_copy = escape_script_args(template)
    
    # Save debug bundle if requested
    if debug_dir:
        save_debug_bundle(
            template_copy,
            formatted_params,
            attachments,
            debug_dir
        )
    
    # Submit to AWS
    response = client.create_job(
        farmId=params.farm_id,
        queueId=params.queue_id,
        template=json.dumps(template_copy),
        parameters=formatted_params,
        attachments=attachments
    )
    
    return response


def save_debug_bundle(template, parameters, attachments, output_dir):
    """Save debug bundle for troubleshooting"""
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
        'template': template,
        'parameters': parameters,
        'attachments': attachments
    }
    with open(debug_dir / 'submission_payload.json', 'w') as f:
        json.dump(payload, f, indent=2)
    
    print(f"✓ Debug bundle saved to: {debug_dir}")
```

## Common Validation Errors

### Error 1: Step Environment Name Conflict

**Error:**
```
Name MyEnv must differ from the names of Environments defined at the root
```

**Fix:**
```yaml
# Change step environment name to be unique
stepEnvironments:
  - name: MyStepEnv  # Different from jobEnvironments
    variables: {...}
```

### Error 2: String Reference in stepEnvironments

**Error:**
```
'str' object has no attribute 'get'
```

**Fix:**
```yaml
# Use inline definition, not string reference
stepEnvironments:
  - name: MyEnv  # Not just "MyEnv"
    variables: {...}
```

### Error 3: Missing script or variables

**Error:**
```
Environment must have either a script or variables
```

**Fix:**
```yaml
stepEnvironments:
  - name: MyEnv
    variables:  # Add this
      MY_VAR: "value"
```

### Error 4: Control Characters in Args

**Error:**
```
String does not match the required pattern
```

**Fix:**
```python
# Escape newlines in script args
def escape_script_args(obj):
    if isinstance(obj, dict):
        for key, value in obj.items():
            if key == 'args' and isinstance(value, list):
                obj[key] = [
                    arg.replace('\n', '\\n') if isinstance(arg, str) else arg
                    for arg in value
                ]
            else:
                escape_script_args(value)
    elif isinstance(obj, list):
        for item in obj:
            escape_script_args(item)
    return obj
```

### Error 5: Unsupported extension

**Error:**
```
Unsupported extension names: <NAME>
```
**Fix:** Upgrade the tools with `pip install --upgrade openjd-cli openjd-model`. If the extension is still
rejected, remove only that extension from `extensions` and tell the user which one and why.

## Integration Examples

### Pre-commit Hook

`.git/hooks/pre-commit`:

```bash
#!/bin/bash
set -e

echo "Validating OpenJD template..."

# Generate debug bundle
python3 ./submitter.py \
  --validate-only \
  --debug-bundle /tmp/debug \
  --scene test.scene \
  --output /tmp/test.out \
  --farm farm-test \
  --queue queue-test > /dev/null 2>&1

# Validate with openjd-model
if [ -f "/tmp/debug/template.json" ]; then
    python3 scripts/validate_with_openjd.py /tmp/debug/template.json || exit 1
    rm -rf /tmp/debug
fi

echo "✓ Validation passed"
```

### CI/CD Pipeline

```yaml
# .github/workflows/validate.yml
name: Validate Template

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Install dependencies
        run: pip install openjd-model pyyaml boto3
      
      - name: Generate debug bundle
        run: |
          python3 ./submitter.py \
            --validate-only \
            --debug-bundle ./debug \
            --scene test.scene \
            --output /tmp/test.out \
            --farm farm-test \
            --queue queue-test
      
      - name: Validate with openjd-model
        run: python3 scripts/validate_with_openjd.py debug/template.json
      
      - name: Upload debug bundle on failure
        if: failure()
        uses: actions/upload-artifact@v2
        with:
          name: debug-bundle
          path: debug/
```

### Test Suite

```bash
#!/bin/bash
# run_tests.sh

set -e

echo "Running validation tests..."

# Generate debug bundle
python3 ./submitter.py \
  --validate-only \
  --debug-bundle ./test_debug \
  --scene test.scene \
  --output /tmp/test.out \
  --farm farm-test \
  --queue queue-test

# Validate with openjd-model
python3 scripts/validate_with_openjd.py test_debug/template.json

# Cleanup
rm -rf ./test_debug

echo "✓ All validation tests passed"
```

## Validation Checklist

Before submitting to AWS Deadline Cloud:

### Template Structure
- [ ] `specificationVersion` is set
- [ ] `extensions` lists every extension the validator and Deadline Cloud accept
- [ ] `name` and `description` are present
- [ ] All `parameterDefinitions` have correct types
- [ ] `jobEnvironments` have unique names
- [ ] `steps` are properly defined

### Step Environments
- [ ] Step environment names differ from job environment names
- [ ] Each environment has `script` or `variables`
- [ ] No string references in `stepEnvironments`

### Scripts
- [ ] Multi-line scripts are properly formatted
- [ ] Script args will be escaped before submission
- [ ] Error detection is implemented
- [ ] Special stdout messages are used (`openjd_status`, `openjd_fail`)

### Parameters
- [ ] All parameters will be wrapped in type dicts
- [ ] PATH parameters identified
- [ ] Numeric parameters converted to strings

### Attachments
- [ ] Manifest has all required fields
- [ ] `rootPath` and `rootPathFormat` are set
- [ ] `inputManifestHash` has placeholder value

### Testing
- [ ] Debug bundle can be generated
- [ ] Template validates with openjd-model
- [ ] Submission works with `--validate-only`
- [ ] Integration tests pass

## Troubleshooting Workflow

When validation fails:

1. **Generate debug bundle**
   ```bash
   python3 ./submitter.py --validate-only --debug-bundle ./debug [args]
   ```

2. **Inspect template.json**
   ```bash
   cat debug/template.json | jq '.steps[0].stepEnvironments'
   ```

3. **Validate with openjd-model**
   ```bash
   python3 scripts/validate_with_openjd.py debug/template.json
   ```

4. **Check specific sections**
   ```bash
   # Check step environments
   cat debug/template.json | jq '.steps[].stepEnvironments'
   
   # Check job environments
   cat debug/template.json | jq '.jobEnvironments'
   
   # Check parameters
   cat debug/parameters.json | jq '.'
   ```

5. **Fix issues and re-validate**

## Best Practices

1. **Validate after every change** - Run validation after every template change
2. **Use debug bundles** - Always generate for troubleshooting
3. **Automate validation** - Add to pre-commit hooks and CI/CD
4. **Keep openjd-model updated** - `pip install --upgrade openjd-model`
5. **Test with real data** - Use actual scene files and parameters
6. **Document changes** - Note what changed and why
7. **Keep debug bundles in version control** - Keep examples for reference
8. **Share validation scripts** - Reuse across projects

## Resources

### Local References (Offline Access)

- **OpenJD Specifications**: `<REFS>/openjd-specifications/`
  - Sample Job Templates: `<REFS>/openjd-specifications/samples/v2023-09/job_templates/`
    - `ffmpeg.yaml` - Simple video processing example
    - `blender-ffmpeg.yaml` - Multi-step rendering pipeline
    - `path-mapping.yaml` - Cross-platform path handling
    - `host-requirements.yaml` - Resource requirements example
    - `stdout-messages.yaml` - Progress reporting patterns
  - Wiki Documentation: `<REFS>/openjd-specifications/wiki/`
    - Job creation tutorials
    - Template schema documentation
    - Design tenets and best practices

### Online Resources

- [OpenJD Specification (GitHub)](https://github.com/OpenJobDescription/openjd-specifications)
- [openjd-model Documentation](https://pypi.org/project/openjd-model/)
- [AWS Deadline Cloud Docs](https://docs.aws.amazon.com/deadline-cloud/)
