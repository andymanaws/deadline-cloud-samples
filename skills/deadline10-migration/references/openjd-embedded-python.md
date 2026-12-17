
# OpenJD Embedded Python Script Guidelines

## Critical Rules for Python Scripts in YAML Templates

When working with Python scripts embedded in OpenJD YAML templates, follow these strict guidelines to prevent syntax errors and indentation issues.

## 1. Indentation Rules

### Base Indentation in YAML
Python scripts embedded in OpenJD templates use the `data: |` block format. The base indentation level is determined by the YAML structure:

```yaml
embeddedFiles:
  - name: my_script
    type: TEXT
    data: |
      #!/usr/bin/env python3
      # This line has NO indentation relative to the pipe
      
      def my_function():
          # Function body has 4 spaces
          pass
```

### Python Indentation Standards
- **Module level code**: NO indentation (aligned with the first character after `|`)
- **Function/class definitions**: NO indentation at module level
- **Function body**: 4 spaces from function definition
- **Nested blocks**: Additional 4 spaces per level
- **Comments**: Same indentation as the code they describe

### Example of Correct Indentation
```yaml
data: |
  #!/usr/bin/env python3
  import sys
  
  def main():
      try:
          # This comment is indented with the code
          result = process_data()
          
          if result:
              print('Success')
          else:
              print('Failed')
              
      except Exception as e:
          print(f'Error: {e}')
          sys.exit(1)
  
  # Execute at module level
  main()
```

## 2. Common Indentation Errors to Avoid

### ❌ WRONG: Extra indentation at module level
```yaml
data: |
    #!/usr/bin/env python3
    import sys  # TOO MUCH INDENTATION
    
    def main():
        pass
```

### ✅ CORRECT: No indentation at module level
```yaml
data: |
  #!/usr/bin/env python3
  import sys
  
  def main():
      pass
```

### ❌ WRONG: Inconsistent indentation in function
```yaml
data: |
  def main():
    try:  # 2 spaces
        result = True  # 4 spaces - INCONSISTENT
      except:  # 2 spaces - WRONG
        pass
```

### ✅ CORRECT: Consistent 4-space indentation
```yaml
data: |
  def main():
      try:
          result = True
      except:
          pass
```

## 3. Comment Syntax Rules

### Always Use `#` for Comments
Every comment line MUST start with `#`. Missing comment markers cause syntax errors.

### ❌ WRONG: Missing comment marker
```python
def process():
    Map quality parameter to constants  # SYNTAX ERROR
    quality_map = {}
```

### ✅ CORRECT: Proper comment marker
```python
def process():
    # Map quality parameter to constants
    quality_map = {}
```

## 4. VRED Security Restrictions

### Prohibited Imports
VRED has security restrictions that prevent some Python modules from being imported in render scripts. These imports will cause "Permission denied" errors:

**Prohibited Modules:**
- `traceback` - Use `type(e).__name__` and `str(e)` instead
- Other system modules may also be restricted

### ❌ WRONG: Using traceback module
```python
import traceback

try:
    risky_operation()
except Exception as e:
    print(traceback.format_exc())  # Permission denied error
```

### ✅ CORRECT: Manual error formatting
```python
try:
    risky_operation()
except Exception as e:
    error_type = type(e).__name__
    error_msg = str(e)
    print(f'Error: {error_type}: {error_msg}')
```

### Safe Error Handling Pattern
```python
def safe_render():
    try:
        # Render operations
        result = perform_render()
        print('openjd_status: Render completed')
        return True
        
    except Exception as e:
        # Get error details without traceback module
        error_type = type(e).__name__
        error_msg = str(e)
        print(f'openjd_fail: Render failed: {error_type}: {error_msg}')
        
        # Exit with error code
        crashVred(1)
        return False
```

## 5. Variable and Function Name Rules

### Complete Names Required
Never truncate variable or function names. File corruption can remove leading characters.

### ❌ WRONG: Truncated names (from corruption)
```python
ality = 'high'  # Should be 'quality'
dth = 1920      # Should be 'width'
int(message)    # Should be 'print(message)'
```

### ✅ CORRECT: Complete names
```python
quality = 'high'
width = 1920
print(message)
```

## 6. Control Flow Statement Rules

### Always Include Keywords
Never omit `if`, `else`, `elif`, `for`, `while` keywords.

### ❌ WRONG: Missing keywords
```python
 quality in quality_map:  # Missing 'if'
    setQuality(quality)
se:                       # Should be 'else:'
    print('Invalid')
```

### ✅ CORRECT: Complete keywords
```python
if quality in quality_map:
    setQuality(quality)
else:
    print('Invalid')
```

## 7. Dictionary and Data Structure Rules

### Close All Brackets
Always close dictionaries, lists, and tuples properly.

### ❌ WRONG: Unclosed dictionary
```python
quality_map = {
    'Low': VR_QUALITY_LOW,
    'High': VR_QUALITY_HIGH
# Missing closing brace
```

### ✅ CORRECT: Properly closed
```python
quality_map = {
    'Low': VR_QUALITY_LOW,
    'High': VR_QUALITY_HIGH
}
```

## 8. String Interpolation with OpenJD Parameters

### Use Double Braces for OpenJD Variables
OpenJD format strings use `{{Param.name}}` syntax. The substitution happens before the script executes.

```python
# OpenJD parameter substitution
scene_file = '{{Param.scene_file}}'
width = {{Param.render_width}}
quality = '{{Param.render_quality}}'

# Python f-strings for runtime formatting
print(f'Rendering at {width}x{height}')
```

### Don't Mix Syntaxes
```python
# ❌ WRONG: Mixing OpenJD and f-string syntax
message = f'{{Param.scene_file}}'  # Confusing

# ✅ CORRECT: Separate concerns
scene = '{{Param.scene_file}}'
message = f'Processing {scene}'
```

## 9. Exception Handling Rules

### Write complete try/except/cleanup blocks
Always include all parts of exception handling with proper indentation.

```python
def main():
    try:
        # Main logic here
        result = process()
        
    except Exception as e:
        # Error handling
        error_msg = str(e)
        print(f'Error: {error_msg}')
        sys.exit(1)
        
    finally:
        # Cleanup always runs
        cleanup()
```

## 10. Module-Level Execution

### Function Call Indentation
Module-level function calls must have NO indentation.

### ❌ WRONG: Indented module-level call
```yaml
data: |
  def main():
      pass
  
      # Execute function
      main()  # TOO MUCH INDENTATION
```

### ✅ CORRECT: No indentation for module-level
```yaml
data: |
  def main():
      pass
  
  # Execute function
  main()
```

## 11. Validation Workflow

### Always Validate After Editing
After modifying embedded Python scripts:

1. **Generate debug bundle**:
   ```bash
   python3 vred_submitter.py --validate-only --debug-bundle ./debug
   ```

2. **Extract and test Python script**:
   ```python
   import json
   with open('debug/template.json') as f:
       template = json.load(f)
   # Find embedded script and compile it
   compile(script, '<string>', 'exec')
   ```

3. **Run OpenJD validator**:
   ```bash
   python3 scripts/validate_with_openjd.py debug/template.json
   ```

## 12. File Corruption Prevention

### Use Git Hooks for Frequent Commits
The template file is prone to corruption during edits. Use automatic commits:

```bash
# .git/hooks/pre-commit
git add vred-openjd-template.yaml
git commit -m "chore: auto-save template changes"
```

### Verify After Each Edit
After any change to the template:
1. Save the file
2. Run validation
3. Commit if valid
4. Revert if invalid

## 13. Testing Embedded Scripts

### Extract Script for Testing
Create a test script to extract and validate:

```python
#!/usr/bin/env python3
import yaml
import sys

with open('vred-openjd-template.yaml') as f:
    template = yaml.safe_load(f)

for step in template['steps']:
    for file in step['script']['embeddedFiles']:
        if file['name'] == 'vred_python_script':
            script = file['data']
            try:
                compile(script, '<string>', 'exec')
                print('✓ Script is valid')
            except SyntaxError as e:
                print(f'✗ Syntax error at line {e.lineno}')
                print(f'  {e.msg}')
                sys.exit(1)
```

## 14. Common Patterns to Follow

### Pattern: Configuration Section
```python
def configure_render():
    # Load configuration
    width = {{Param.render_width}}
    height = {{Param.render_height}}
    quality = '{{Param.render_quality}}'
    
    # Validate configuration
    if width < 1 or height < 1:
        raise ValueError('Invalid dimensions')
    
    # Apply configuration
    setResolution(width, height)
    setQuality(quality)
    
    print(f'Configured: {width}x{height} at {quality}')
```

### Pattern: Conditional Feature
```python
def configure_feature():
    # Check if feature is enabled
    # A BOOL parameter (EXPR extension) renders as 'true' or 'false'
    feature_enabled = '{{Param.feature_enabled}}' == 'true'
    
    if feature_enabled:
        # Configure feature
        feature_value = '{{Param.feature_value}}'
        setFeature(feature_value)
        print(f'Feature enabled: {feature_value}')
    else:
        # Disable feature
        disableFeature()
        print('Feature disabled')
```

### Pattern: Error Handling
```python
def safe_operation():
    try:
        # Attempt operation
        result = risky_operation()
        print(f'Success: {result}')
        
    except SpecificError as e:
        # Handle specific error
        print(f'Specific error: {e}')
        return False
        
    except Exception as e:
        # Handle general error
        print(f'Unexpected error: {e}')
        print(traceback.format_exc())
        return False
        
    finally:
        # Always cleanup
        cleanup()
    
    return True
```

## 15. Checklist Before Committing

Before committing changes to OpenJD templates with embedded Python:

- [ ] All comments have `#` markers
- [ ] Module-level code has no indentation
- [ ] Function bodies use consistent 4-space indentation
- [ ] All `if`/`else`/`elif` keywords are present
- [ ] Dictionaries and lists have matching brackets
- [ ] Variable names are complete (not truncated)
- [ ] Function names are complete (not truncated)
- [ ] No prohibited imports (traceback, etc.)
- [ ] Error handling uses `type(e).__name__` instead of traceback
- [ ] OpenJD parameters use `{{Param.name}}` syntax
- [ ] Python f-strings use `f'{variable}'` syntax
- [ ] Script compiles without syntax errors
- [ ] Template validates with OpenJD validator
- [ ] Debug bundle generated

## 16. Recovery from Corruption

If the template becomes corrupted:

1. **Check git history**:
   ```bash
   git log --oneline vred-openjd-template.yaml
   git diff HEAD~1 vred-openjd-template.yaml
   ```

2. **Restore from last good commit**:
   ```bash
   git checkout HEAD~1 vred-openjd-template.yaml
   ```

3. **Reapply changes one at a time**:
   - Make small, incremental changes
   - Validate after each change
   - Commit frequently

## Summary

The key to preventing Python syntax errors in OpenJD templates:

1. **Consistent indentation**: Module level = 0 spaces, function body = 4 spaces
2. **Complete syntax**: Keep every keyword, comment marker and closing bracket
3. **Frequent validation**: Test after every change
4. **Git protection**: Commit frequently to enable easy recovery
5. **Automated testing**: Use scripts to validate Python syntax automatically
