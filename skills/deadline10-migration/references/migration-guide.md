
# Deadline 10 to OpenJD Migration Guide

## Overview

Best practices for migrating Deadline 10 plugins to OpenJD templates for AWS Deadline Cloud, covering general patterns, API compatibility verification, and common pitfalls when re-architecting render farm integrations.

## Quick Start: Which Route Should I Follow?

Before starting migration, determine which Deadline 10 component you're migrating:

### Decision Tree

```
How does the user submit jobs in Deadline 10?
│
├─ FROM WITHIN the DCC application (Maya, VRED, Nuke, etc.)
│  └─ Follow Route A (In-Application Plugin)
│     Location: <DEADLINE_REPO>/plugins/YourApp/
│     Submission: User clicks "Submit to Deadline" inside the application
│     Output: OpenJD template with embedded scripts
│
├─ FROM OUTSIDE the application (terminal or Deadline Monitor)
│  └─ Follow Route B (Standalone Submitter)
│     Location: <DEADLINE_REPO>/scripts/Submission/
│     Submission: User runs script or uses Deadline Monitor GUI
│     Output: Python CLI tool + job bundle for `deadline bundle gui-submit`
│
└─ BOTH methods supported
   └─ Migrate both components:
      1. Route A for in-application submission
      2. Route B for standalone submission
```

### Route Identification Guide

**IMPORTANT:** Both routes run on the user's workstation during job submission. The difference is WHERE the submission is triggered from.

**You need Route A if:**
- Users submit FROM WITHIN the DCC application
- The code calls application APIs to query scene parameters
- The file is in `plugins/` directory
- The code contains `writer.WriteLine()` statements
- The code has `RenderExecutable()` or `RenderArgument()` methods
- Users expect "Submit to Deadline" menu in the application

**You need Route B if:**
- Users submit FROM OUTSIDE the application (terminal/Monitor)
- The code creates a GUI for manual parameter entry
- The file is in `scripts/Submission/` directory
- The code calls `ClientUtils.ExecuteCommandAndGetOutput()`
- The code writes job info and plugin info files
- Users want to submit without opening the application

**You need BOTH if:**
- You're creating a complete DCC integration
- Users need both in-app and standalone submission
- You want feature parity with Deadline 10

### Common Patterns

| Application | Route A (Worker) | Route B (Submission) | Typical Choice |
|-------------|------------------|----------------------|----------------|
| VRED | `plugins/VRED/VRED.py` | `scripts/Submission/VREDSubmission.py` | Both |
| Maya | `plugins/MayaBatch/MayaBatch.py` | `scripts/Submission/MayaSubmission.py` | Both |
| Nuke | `plugins/Nuke/Nuke.py` | `scripts/Submission/NukeSubmission.py` | Both |
| Custom Tool | N/A | `scripts/Submission/CustomSubmission.py` | Route B |
| Render Engine | `plugins/Arnold/Arnold.py` | N/A | Route A |

## Core Philosophy Differences

### Deadline 10 Architecture
- **Plugin-based**: Python plugins run on Deadline Repository/Workers
- **Centralized**: Repository manages job state and scheduling
- **Imperative**: Plugins directly control worker behavior
- **Stateful**: Workers maintain state between tasks

### OpenJD/Deadline Cloud Architecture
- **Template-based**: Declarative YAML/JSON job definitions
- **Distributed**: Cloud-native scheduling and execution
- **Declarative**: Templates describe what to do, not how
- **Stateless**: Each task is independent and ephemeral

## Migration Workflow

### Phase 1: Discovery and Analysis

#### 1.1 Choose Your Submission Route

Deadline 10 has **two distinct submission methods**, each requiring a different migration approach:

##### Route A: In-Application Submission Plugin
**Location:** `<DEADLINE_REPO>/plugins/YourApp/YourApp.py`

**Execution Context:** Runs on **user's workstation** from WITHIN the DCC application (Maya, VRED, Nuke, etc.)

**Purpose:** Integrates with the application's UI to submit jobs. Uses the application's Python API to query scene parameters automatically.

**Key Characteristics:**
- Triggered from application menu: "File → Submit to Deadline"
- Queries scene parameters via application API (no manual input needed)
- Generates render scripts based on queried parameters
- Submits job with all context from the open scene
- Example: `plugins/VRED/VRED.py`

**User Experience:**
1. User opens scene in VRED
2. User clicks "Submit to Deadline" in VRED menu
3. Plugin reads scene settings automatically
4. Job submitted with scene context

**When to Use This Route:**
- Users submit from within the DCC application
- Application has Python API to query scene parameters
- You want automatic parameter detection from open scenes
- Users expect "Submit to Deadline" menu integration

**Migration Target:** 
- **Option 1 (Simple)**: OpenJD template with embedded Python scripts
- **Option 2 (Recommended)**: Submitter + Adaptor architecture (see Maya example in `<REFS>/deadline-cloud-for-maya/`)

##### Route B: Standalone Submission Script
**Location:** `<DEADLINE_REPO>/scripts/Submission/YourAppSubmission.py`

**Execution Context:** Runs on **user's workstation** from OUTSIDE the application (terminal or Deadline Monitor)

**Purpose:** Provides standalone job submission without opening the DCC application. User must manually provide all parameters.

**Key Characteristics:**
- Runs from terminal or Deadline Monitor GUI
- No access to application API (app not running)
- User manually specifies scene file, output path, settings
- Creates GUI dialog for parameter collection
- Example: `scripts/Submission/VREDSubmission.py`

**User Experience:**
1. User runs `python vred_submitter.py` or uses Deadline Monitor
2. GUI appears asking for scene file, output, settings
3. User fills in all parameters manually
4. Job submitted without opening VRED

**When to Use This Route:**
- Users submit from terminal or Deadline Monitor
- No need to open the DCC application
- Batch submission of multiple jobs
- Integration with pipeline tools

**Migration Target:** 
- Python CLI tool that calls AWS SDK
- Job bundle compatible with `deadline bundle gui-submit`
- Standalone submitter with parameter collection

#### 1.2 Locate Reference Implementation

```bash
# Route A: Find worker-side plugin
find <DEADLINE_REPO>/plugins -name "*YourApp*"
# Example: <DEADLINE_REPO>/plugins/VRED/VRED.py

# Route B: Find submission script
find <DEADLINE_REPO>/scripts/Submission -name "*YourApp*"
# Example: <DEADLINE_REPO>/scripts/Submission/VREDSubmission.py

# Both routes (if both exist)
find <DEADLINE_REPO> -name "*YourApp*"
```

**Decision Matrix:**

| Aspect | Route A (In-App Plugin) | Route B (Standalone Script) |
|--------|-------------------------|----------------------------|
| Runs on | User workstation | User workstation |
| Triggered from | Inside DCC application | Terminal or Deadline Monitor |
| Application state | Application running | Application NOT running |
| Parameter source | Queried from open scene via API | Manually entered by user |
| Contains | Render logic + submission | Parameter collection + submission |
| Accesses | Application Python API | File system and user input |
| User provides | Nothing (auto-detected) | All parameters manually |
| Migration focus | OpenJD template + in-app integration | CLI tool + job bundle |
| Example output | Embedded Python in template | `deadline bundle gui-submit` compatible |
| AWS Deadline Cloud | In-app submitter calls AWS SDK | CLI tool or `deadline bundle gui-submit` |

#### 1.3 Extract Core Logic (Route-Specific)

##### For Route A (Worker Plugin):
Look for the section where the plugin generates the render script:

```python
# Deadline 10 plugin pattern (VRED.py example)
writer = StreamWriter(renderScript)
writer.WriteLine("from vrRenderSettings import *")
writer.WriteLine("setRenderQuality(VR_QUALITY_REALISTIC_HIGH)")
writer.WriteLine("setRenderPixelResolution(1920, 1080, 72)")
writer.WriteLine("startRenderToFile(True)")
writer.Close()
```

This generated script becomes your OpenJD embedded file.

##### For Route B (Submission Script):
Look for the job submission section:

```python
# Deadline 10 submission pattern (VREDSubmission.py example)
jobInfoFilename = Path.Combine(GetDeadlineTempPath(), "vred_job_info.job")
pluginInfoFilename = Path.Combine(GetDeadlineTempPath(), "vred_plugin_info.job")

# Write job info
writer = StreamWriter(jobInfoFilename)
writer.WriteLine("Plugin=VRED")
writer.WriteLine("Name=%s" % jobName)
writer.WriteLine("Frames=%s" % frames)
writer.Close()

# Write plugin info
writer = StreamWriter(pluginInfoFilename)
writer.WriteLine("SceneFile=%s" % sceneFile)
writer.WriteLine("OutputFile=%s" % outputFile)
writer.WriteLine("RenderQuality=%s" % quality)
writer.Close()

# Submit to Deadline
ClientUtils.ExecuteCommandAndGetOutput(["deadlinecommand", jobInfoFilename, pluginInfoFilename])
```

This becomes your AWS SDK submission code with OpenJD template generation.

#### 1.4 Identify All API Calls (Route A)

This step applies to Route A (worker plugins). Route B (submission scripts) don't call application APIs.

Create a list of all application API functions used:

```bash
# Extract function calls from worker plugin
grep -oE '\b[a-z][a-zA-Z0-9]*\(' <DEADLINE_REPO>/plugins/YourApp/YourApp.py | sort -u
```

For Route B, focus on identifying:
- Parameter collection methods
- File path handling
- Job submission patterns

### Phase 2: API Compatibility Verification

#### 2.1 Verify Each API Function
**CRITICAL**: Not all functions in Deadline 10 plugins actually work!

Look for these warning signs:
- Commented out code with notes like "Unable to update" or "Not working"
- Try/except blocks that hide failures
- Conditional checks for specific versions
- Functions that are called but have no visible effect

**Example from VRED plugin:**
```python
# This is commented out in Deadline 10 - it doesn't work!
#writer.WriteLine("setRenderBackgroundColor(%s, %s, %s)" % (r, g, b))
self.LogInfo("Unable to Update Background Color")
```

#### 2.2 Create API Compatibility Matrix

| Function | Deadline 10 | Status | OpenJD Action |
|----------|-------------|--------|---------------|
| `setRenderQuality()` | ✓ Used | Working | Include |
| `setBackgroundColor()` | ✗ Commented | Not available | Skip/Document |
| `setMetadata()` | ⚠ Try/except | Unreliable | Skip/Document |

#### 2.3 Test API Functions Locally
Before embedding in OpenJD template, test each function:

```python
# Create a test script
from appModule import *

try:
    setRenderQuality(HIGH)
    print("✓ setRenderQuality works")
except NameError as e:
    print(f"✗ setRenderQuality not available: {e}")
```

### Phase 3: Security and Restrictions

#### 3.1 Identify Blocked Modules
Applications often restrict Python imports for security:

**Common Blocked Modules:**
- `traceback` - Use `type(e).__name__` and `str(e)` instead
- `sys.exit()` - Use `return` or application-specific exit functions
- `subprocess` - Often blocked
- `os.system()` - Often blocked
- File I/O modules - May be restricted

**Pattern to Check:**
```python
# Test each import
try:
    import traceback
except RuntimeError as e:
    if "Permission denied" in str(e):
        # Module is blocked
```

#### 3.2 Identify Crash-Causing Functions
Some functions cause segfaults when called from Python:

**Warning Signs:**
- Functions with "crash" in the name
- Functions that trigger application exit handlers
- Functions that manipulate process state

**Example:**
```python
# crashVred() causes SIGSEGV when called from exception handler
# Use terminateVred() + return instead
```

### Phase 4: Parameter Mapping

#### 4.1 Map Deadline 10 Parameters to OpenJD
Deadline 10 plugins define parameters in `GetPluginInfoKeys()`:

```python
# Deadline 10
def GetPluginInfoKeys(self):
    return ["RenderWidth", "RenderHeight", "RenderQuality"]
```

Convert to OpenJD parameter definitions:

```yaml
# OpenJD
parameterDefinitions:
  - name: render_width
    type: INT
    description: Width of rendered image
    default: 1920
  
  - name: render_height
    type: INT
    description: Height of rendered image
    default: 1080
  
  - name: render_quality
    type: STRING
    description: Render quality preset
    default: 'High'
    allowedValues: ['Low', 'Medium', 'High']
```

#### 4.2 Handle Type Conversions
OpenJD has strict type requirements:

| Deadline 10 | OpenJD Type | Notes |
|-------------|-------------|-------|
| String | STRING | Direct mapping |
| Integer | INT | Must be numeric |
| Float | FLOAT | Must be numeric |
| Boolean | BOOL | Requires the `EXPR` extension. No `allowedValues`. |
| File path | PATH | Enables path mapping |
| Enum/Choice | STRING | Use allowedValues |

#### 4.3 Handle Boolean Parameters
Use the `BOOL` parameter type. It requires the `EXPR` extension, and it does not take `allowedValues`:
```yaml
extensions: [EXPR]  # plus the rest; see SKILL.md, Extensions
parameterDefinitions:
  - name: gpu_rendering
    type: BOOL
    default: false
    userInterface:
      control: CHECK_BOX
```
Interpolated into an embedded script, a `BOOL` renders as `true` or `false`, so this still works:
```python
gpu_enabled = '{{Param.gpu_rendering}}' == 'true'
```
When submitting through the API, pass a `BOOL` as `{'bool': 'true'}` (see `deadline-cloud-api.md`).
### Phase 5: Script Generation Patterns

#### 5.1 Identify Script Structure
Deadline 10 plugins typically generate scripts in this pattern:

```python
# 1. Imports
writer.WriteLine("from appModule import *")

# 2. Configuration
writer.WriteLine("setWidth(%s)" % width)

# 3. Execution
writer.WriteLine("startRender()")
```

#### 5.2 Convert to OpenJD Embedded Files
```yaml
embeddedFiles:
  - name: render_script
    type: TEXT
    data: |
      from appModule import *
      
      # Configuration
      width = {{Param.render_width}}
      setWidth(width)
      
      # Execution
      startRender()
```

#### 5.3 Handle Dynamic Script Generation
If Deadline 10 uses conditional logic:

```python
# Deadline 10
if isAnimation:
    writer.WriteLine("setAnimation(True)")
else:
    writer.WriteLine("setAnimation(False)")
```

Convert to embedded conditionals:

```python
# OpenJD embedded script
is_animation = '{{Param.render_animation}}' == 'true'
if is_animation:
    setAnimation(True)
else:
    setAnimation(False)
```

### Phase 6: Error Handling Patterns

#### 6.1 Deadline 10 Error Handling
```python
# Deadline 10 plugin
try:
    result = doRender()
except Exception as e:
    self.FailRender(str(e))
```

#### 6.2 OpenJD Error Handling
```python
# OpenJD embedded script
try:
    result = doRender()
    print('openjd_status: Render complete')
except Exception as e:
    error_type = type(e).__name__
    error_msg = str(e)
    print(f'openjd_fail: Render failed: {error_type}: {error_msg}')
    # Clean exit
    cleanupApp()
    return
finally:
    # Always cleanup
    cleanupApp()
```

**Key Differences:**
- Use `openjd_status:` for progress messages
- Use `openjd_fail:` for error messages
- No `traceback` module (often blocked)
- No `sys.exit()` (often blocked)
- Use `return` to exit a function
- Always cleanup in `finally` block

### Phase 7: Common Pitfalls and Solutions

#### 7.1 Pitfall: Assuming All Plugin Functions Work
**Problem:** Deadline 10 plugins may contain non-functional code

**Solution:** 
- Check for commented-out code
- Look for "Unable to" or "Not working" messages
- Test each function independently
- Create compatibility verification script

#### 7.2 Pitfall: Using Undefined Constants
**Problem:** Constants may not be imported or defined

```python
# May fail
setRenderMode(VR_RAYTRACING_MODE_CPU)  # Constant not defined
```

**Solution:** Use literal values from reference
```python
# Deadline 10 reference shows:
writer.WriteLine("setRaytracingMode(%s)" % gpu_activation)
# Where gpu_activation is 0 or 1

# OpenJD: Use integers directly
setRaytracingMode(0)  # CPU mode
setRaytracingMode(1)  # GPU mode
```

#### 7.3 Pitfall: Incorrect Indentation in YAML
**Problem:** Python code in YAML requires precise indentation

**Solution:**
- Module-level code: NO indentation (aligned with `|`)
- Function body: 4 spaces
- Nested blocks: Additional 4 spaces per level
- Use validation tools after every edit

#### 7.4 Pitfall: Missing Path Mapping
**Problem:** File paths differ between workstation and workers

**Solution:**
- Use `PATH` type for file parameters
- Configure path mapping rules
- Test with different OS combinations

#### 7.5 Pitfall: Assuming Synchronous Execution
**Problem:** Some operations may be asynchronous

**Solution:**
- Add completion checks
- Use application-specific wait functions
- Verify output files exist before completing

### Phase 8: Validation Strategy

#### 8.1 Create Validation Checklist

```markdown
- [ ] All API functions verified against reference
- [ ] No blocked modules imported
- [ ] No crash-causing functions used
- [ ] All parameters have correct types
- [ ] Boolean parameters use `BOOL`, and `extensions` are declared
- [ ] PATH parameters for all file paths
- [ ] Error handling uses openjd_fail messages
- [ ] No sys.exit() or similar blocked calls
- [ ] Python script compiles without errors
- [ ] OpenJD template validates with openjd-model
- [ ] Test script runs locally in application
```

#### 8.2 Create Compatibility Checker Script

```python
#!/usr/bin/env python3
"""Check API compatibility against reference implementation."""

import re

# Extract from Deadline 10 plugin
VERIFIED_FUNCTIONS = {
    'setRenderQuality',
    'setRenderResolution',
    # ... add all verified functions
}

KNOWN_UNAVAILABLE = {
    'setBackgroundColor',  # Commented out in plugin
    'crashApp',  # Causes segfault
    # ... add all known broken functions
}

def check_template(template_path):
    with open(template_path) as f:
        content = f.read()
    
    # Extract function calls
    functions = set(re.findall(r'\b([a-z][a-zA-Z0-9]*)\(', content))
    
    # Check for problems
    unavailable = functions & KNOWN_UNAVAILABLE
    unverified = functions - VERIFIED_FUNCTIONS - KNOWN_UNAVAILABLE
    
    if unavailable:
        print("✗ Using unavailable functions:", unavailable)
        return False
    
    if unverified:
        print("⚠ Unverified functions:", unverified)
    
    return True
```

#### 8.3 Create Local Test Script

```python
#!/usr/bin/env python3
"""Test render script locally before deploying to cloud."""

# Import application modules
from appModule import *

def test_render():
    """Test the render configuration without actually rendering."""
    try:
        # Test each configuration step
        print("Testing setRenderQuality...")
        setRenderQuality(HIGH)
        
        print("Testing setRenderResolution...")
        setRenderResolution(1920, 1080)
        
        print("✓ All API calls successful")
        return True
        
    except Exception as e:
        print(f"✗ Error: {type(e).__name__}: {e}")
        return False

if __name__ == '__main__':
    success = test_render()
    exit(0 if success else 1)
```

### Phase 9: Documentation Requirements

#### 9.1 Document API Limitations
Create a compatibility document:

```markdown
# Application API Compatibility

## Verified Working Functions
- `setRenderQuality()` - Sets render quality preset
- `setRenderResolution()` - Sets output resolution

## Known Unavailable Functions
- `setBackgroundColor()` - Not available in API
  - **Workaround**: Configure in scene file
  
## Blocked Python Modules
- `traceback` - Use `type(e).__name__` instead
- `sys.exit()` - Use `return` instead
```

#### 9.2 Document Parameter Mappings

```markdown
# Parameter Migration Guide

| Deadline 10 | OpenJD | Notes |
|-------------|--------|-------|
| RenderWidth | render_width | INT type |
| RenderHeight | render_height | INT type |
| GPURendering | gpu_rendering | BOOL |
```

#### 9.3 Document Testing Procedures

```markdown
# Testing Checklist

## Local Testing
1. Run test script in application
2. Verify all API calls work
3. Check output file is created

## Template Validation
1. Validate with openjd-model
2. Generate debug bundle
3. Verify Python script compiles

## Cloud Testing
1. Submit test job with --validate-only
2. Submit actual job to test queue
3. Monitor logs for errors
4. Verify output files
```

### Phase 10: Maintenance and Updates

#### 10.1 Version Compatibility
Track which application versions are supported:

```yaml
# In template
parameterDefinitions:
  - name: app_version
    type: STRING
    description: Application version
    default: '2024'
    allowedValues: ['2023', '2024', '2025']
```

#### 10.2 API Change Tracking
Monitor for API changes between versions:

```python
# Version-specific handling
app_version = '{{Param.app_version}}'
if app_version >= '2024':
    # Use new API
    setRenderQualityV2(quality)
else:
    # Use legacy API
    setRenderQuality(quality)
```

#### 10.3 Regression Testing
Maintain test cases for each supported version:

```bash
# Test matrix
for version in 2023 2024 2025; do
    test_render_job --version $version
done
```

## Route-Specific Migration Paths

### Route A: Worker Plugin → OpenJD Template

**Focus:** Convert render script generation to OpenJD embedded files

**Key Steps:**
1. Extract `writer.WriteLine()` statements from plugin
2. Convert to Python script in OpenJD `embeddedFiles`
3. Verify API function compatibility
4. Implement error handling with `openjd_fail` messages
5. Test with `openjd-model` validation

**Output:** OpenJD template with embedded Python scripts

### Route B: Submission Script → AWS SDK Submitter

**Focus:** Convert Deadline submission to AWS Deadline Cloud API calls

**Key Steps:**
1. Extract parameter collection logic from submission script
2. Create CLI argument parser for parameters
3. Generate OpenJD template programmatically
4. Format parameters with type wrappers (`{'string': value}`, `{'bool': 'true'}`)
5. Configure job attachments (VIRTUAL or COPIED)
6. Call `deadline_client.create_job()` with formatted data

**Output:** Python CLI tool that submits to AWS Deadline Cloud OR job bundle for `deadline bundle gui-submit`

### AWS Deadline Cloud Submission Options for Route B

Route B has two submission approaches:

#### Option 1: Direct AWS SDK Submission (Programmatic)
Create a Python CLI tool that directly calls `boto3` to submit jobs:

```bash
python vred_submitter.py --scene scene.vpb --output output.png --farm farm-xxx --queue queue-xxx
```

**Pros:**
- Full control over submission logic
- Can add custom validation and preprocessing
- Can integrate with existing pipeline tools

**Cons:**
- More code to maintain
- Must handle all AWS SDK details

#### Option 2: Job Bundle + GUI Submit (User-Friendly)
Create a job bundle that works with AWS Deadline Cloud's built-in GUI:

```bash
deadline bundle gui-submit job_bundle/
```

**What is `deadline bundle gui-submit`?**
- Built-in AWS Deadline Cloud command
- Automatically generates GUI from job bundle's parameter definitions
- Handles AWS SDK submission automatically
- Provides consistent UX across all job types

**Job Bundle Structure:**
```
job_bundle/
├── template.yaml          # OpenJD template with parameterDefinitions
├── parameter_values.yaml  # Default parameter values (optional)
└── asset_references.yaml  # File attachments configuration (optional)
```

**How it works:**
1. User runs `deadline bundle gui-submit job_bundle/`
2. GUI appears with fields for each parameter in `parameterDefinitions`
3. User fills in parameters (scene file, output, settings)
4. GUI submits job to AWS Deadline Cloud automatically

**Pros:**
- No custom submission code needed
- Consistent GUI across all applications
- AWS handles the SDK calls
- Easy to maintain

**Cons:**
- Less control over submission flow
- GUI is generic (not application-specific)

**Recommendation:** Use Option 2 (job bundle + gui-submit) for Route B unless you need custom submission logic.

**Example Structure (Option 1 - Direct SDK):**
```python
#!/usr/bin/env python3
"""VRED AWS Deadline Cloud Submitter"""

import argparse
import boto3
import json

def create_openjd_template(params):
    """Generate OpenJD template from parameters"""
    template = {
        'specificationVersion': 'jobtemplate-2023-09',
        'extensions': ['EXPR', 'TASK_CHUNKING', 'REDACTED_ENV_VARS', 'FEATURE_BUNDLE_1', 'WRAP_ACTIONS'],
        'name': 'VRED Render Job',
        'parameterDefinitions': [
            {'name': 'scene_file', 'type': 'PATH'},
            {'name': 'output_file', 'type': 'PATH'},
            {'name': 'render_quality', 'type': 'STRING'}
        ],
        'steps': [
            {
                'name': 'VREDRender',
                'script': {
                    'embeddedFiles': [
                        {
                            'name': 'render_script',
                            'type': 'TEXT',
                            'data': generate_render_script(params)
                        }
                    ],
                    'actions': {
                        'onRun': {
                            'command': 'python3',
                            'args': ['{{Env.File.render_script}}']
                        }
                    }
                }
            }
        ]
    }
    return template

def format_parameters(params, template):
    """Format parameters with type wrappers"""
    formatted = {}
    for param_def in template['parameterDefinitions']:
        name = param_def['name']
        value = getattr(params, name)
        param_type = param_def['type']
        
        if param_type == 'PATH':
            formatted[name] = {'path': value}
        elif param_type == 'INT':
            formatted[name] = {'int': str(value)}
        elif param_type == 'BOOL':
            formatted[name] = {'bool': str(value).lower()}
        else:
            formatted[name] = {'string': value}
    
    return formatted

def submit_job(params):
    """Submit job to AWS Deadline Cloud"""
    client = boto3.client('deadline')
    
    template = create_openjd_template(params)
    formatted_params = format_parameters(params, template)
    
    attachments = {
        'manifests': [],
        'fileSystem': 'VIRTUAL'  # Assumes shared storage
    }
    
    response = client.create_job(
        farmId=params.farm_id,
        queueId=params.queue_id,
        template=json.dumps(template),
        parameters=formatted_params,
        attachments=attachments
    )
    
    return response

def main():
    parser = argparse.ArgumentParser(description='Submit VRED job to AWS Deadline Cloud')
    parser.add_argument('--scene', required=True, help='VRED scene file')
    parser.add_argument('--output', required=True, help='Output image file')
    parser.add_argument('--quality', default='Realistic High', help='Render quality')
    parser.add_argument('--farm', required=True, help='Farm ID')
    parser.add_argument('--queue', required=True, help='Queue ID')
    
    args = parser.parse_args()
    
    response = submit_job(args)
    print(f"Job submitted: {response['jobId']}")

if __name__ == '__main__':
    main()
```

## Summary Checklist

### Route A: Worker Plugin → OpenJD Template

1. **Discovery**
   - [ ] Located Deadline 10 worker plugin reference
   - [ ] Extracted the logic that generates the render script
   - [ ] Identified all API function calls

2. **Verification**
   - [ ] Verified each API function works
   - [ ] Identified commented/broken functions
   - [ ] Created compatibility matrix
   - [ ] Tested functions locally

3. **Security**
   - [ ] Identified blocked Python modules
   - [ ] Identified crash-causing functions
   - [ ] Implemented safe error handling
   - [ ] Removed sys.exit() calls

4. **Implementation**
   - [ ] Mapped parameters to OpenJD types
   - [ ] Converted script generation to embedded files
   - [ ] Implemented proper error handling
   - [ ] Added openjd_status/openjd_fail messages

5. **Validation**
   - [ ] Created compatibility checker script
   - [ ] Created local test script
   - [ ] Validated with openjd-model
   - [ ] Tested Python script compilation

6. **Documentation**
   - [ ] Documented API limitations
   - [ ] Documented parameter mappings
   - [ ] Documented testing procedures
   - [ ] Created user guide

7. **Testing**
   - [ ] Local application testing
   - [ ] Template validation
   - [ ] Submitted a test job to the cloud
   - [ ] Output verification

### Route B: Submission Script → AWS SDK Submitter

1. **Discovery**
   - [ ] Located Deadline 10 submission script reference
   - [ ] Extracted parameter collection logic
   - [ ] Identified job submission patterns
   - [ ] Documented UI parameter mappings

2. **Implementation**
   - [ ] Created CLI argument parser
   - [ ] Implemented OpenJD template generation
   - [ ] Added parameter type formatting
   - [ ] Configured job attachments (VIRTUAL/COPIED)
   - [ ] Implemented AWS SDK submission

3. **Parameter Handling**
   - [ ] Mapped all submission parameters to OpenJD
   - [ ] Implemented type wrappers (string, int, path)
   - [ ] Added PATH parameter detection
   - [ ] Configured path mapping rules

4. **Validation**
   - [ ] Added the `--validate-only` flag
   - [ ] Added the `--debug-bundle` flag
   - [ ] Validated with openjd-model
   - [ ] Tested parameter formatting

5. **Documentation**
   - [ ] Documented CLI usage
   - [ ] Documented parameter mappings
   - [ ] Created examples
   - [ ] Added troubleshooting guide

6. **Testing**
   - [ ] Local template generation
   - [ ] Template validation
   - [ ] Test submission with `--validate-only`
   - [ ] Full job submission test
   - [ ] Output verification

## Summary

1. **Don't trust everything in Deadline 10 plugins** - Some code is commented out or doesn't work
2. **Verify every API function** - Test locally before embedding in templates
3. **Respect security restrictions** - Python modules and functions are often blocked
4. **Use proper error handling** - Avoid `traceback` and `sys.exit()`. Use `openjd_fail` messages
5. **Test incrementally** - Fix one API issue at a time
6. **Document everything** - Future you will thank present you
7. **Create validation tools** - Automate compatibility checking
8. **Test locally first** - Catch issues before cloud deployment

## Modern AWS Deadline Cloud Pattern: Adaptor Architecture

AWS Deadline Cloud uses a different architecture than Deadline 10, separating submission from execution:

### The Adaptor Pattern

**Adaptor** = Application wrapper that runs on worker hosts

Instead of embedding render logic in the job template, AWS Deadline Cloud uses **adaptors** - standalone applications that:
1. Run on worker hosts (not workstation)
2. Wrap the DCC application (Maya, Nuke, etc.)
3. Provide "sticky rendering" - keep app loaded between tasks
4. Handle path mapping, progress reporting, and error handling
5. Communicate with OpenJD runtime via standard protocols

### Architecture Comparison

**Deadline 10 (Monolithic):**
```
Workstation                    Worker
┌─────────────┐               ┌──────────────────┐
│ Plugin      │──Submit Job──>│ Same Plugin      │
│ - Submission│               │ - Render Logic   │
│ - Render    │               │ - Error Handling │
└─────────────┘               └──────────────────┘
```

**AWS Deadline Cloud (Separated):**
```
Workstation                    Worker
┌─────────────┐               ┌──────────────────┐
│ Submitter   │──Submit Job──>│ Adaptor          │
│ - Collect   │               │ - Wrap App       │
│ - Generate  │               │ - Execute Render │
│ - Submit    │               │ - Report Progress│
└─────────────┘               └──────────────────┘
```

### Benefits of Adaptor Pattern

1. **Sticky Rendering**: Keep application loaded between tasks (saves time for slow-loading scenes)
2. **Separation of Concerns**: Submission logic separate from execution logic
3. **Reusability**: Same adaptor works for all Maya jobs
4. **Maintainability**: Update adaptor without changing job templates
5. **Standardization**: All DCC adaptors follow same OpenJD protocol

### Reference Implementation: Maya

The `<REFS>/deadline-cloud-for-maya/` directory contains AWS's official Maya integration showing best practices:

**Structure:**
```
deadline-cloud-for-maya/
├── src/deadline/maya_submitter/     # Runs on workstation inside Maya
│   ├── maya_render_submitter.py     # Main submission logic
│   ├── default_maya_job_template.yaml  # OpenJD template
│   └── ui/                          # Submission UI
│
└── src/deadline/maya_adaptor/       # Runs on worker hosts
    ├── MayaAdaptor/
    │   └── adaptor.py               # Main adaptor logic
    └── MayaClient/
        ├── maya_client.py           # Maya application wrapper
        └── render_handlers/         # Renderer-specific logic
```

**Key Files to Study:**

1. **Submitter** (`maya_submitter/maya_render_submitter.py`):
   - Queries Maya scene via API
   - Generates OpenJD template
   - Submits to AWS Deadline Cloud

2. **Adaptor** (`maya_adaptor/MayaAdaptor/adaptor.py`):
   - Implements OpenJD adaptor interface
   - Manages Maya process lifecycle
   - Handles render execution

3. **Template** (`maya_submitter/default_maya_job_template.yaml`):
   - Shows how to structure OpenJD templates for adaptors
   - Uses adaptor runtime environment
   - Defines parameter space

### When to Use Adaptors vs. Embedded Scripts

**Use Adaptor (Recommended):**
- DCC applications with complex startup/shutdown
- Scenes that take a long time to load
- Need sticky rendering for efficiency
- Want to follow AWS best practices
- Multiple render types from same application

**Use Embedded Scripts (Simple Cases):**
- Lightweight command-line tools
- Quick-running processes
- No scene loading overhead
- Custom one-off workflows

### Migration Path with Adaptors

For Route A migrations, consider using the adaptor pattern:

1. **Study the Maya example** in `<REFS>/deadline-cloud-for-maya/`
2. **Create submitter** that runs inside your DCC application
3. **Create adaptor** that wraps your DCC application on workers
4. **Generate OpenJD template** that uses the adaptor
5. **Test sticky rendering** to verify efficiency gains

The adaptor takes more work upfront and gives better performance and maintainability.

## Resources

### Reference locations (see [external-references.md](external-references.md))

- **OpenJD Specifications**: `<REFS>/openjd-specifications/`
  - Wiki Documentation: `<REFS>/openjd-specifications/wiki/`
  - Sample Job Templates: `<REFS>/openjd-specifications/samples/v2023-09/job_templates/`
  - RFCs (Advanced Features): `<REFS>/openjd-specifications/rfcs/`
  - Includes examples: ffmpeg, blender, path-mapping, host-requirements
- **Maya Adaptor Reference**: `<REFS>/deadline-cloud-for-maya/`
  - Complete adaptor implementation example
  - Submitter and worker components
- **Deadline 10 plugin source**: `<DEADLINE_REPO>/` (the user's own Deadline 10 Repository; ask for its path)
  - Original plugin implementations for comparison

### Online Resources

- OpenJD Specification (GitHub): https://github.com/OpenJobDescription/openjd-specifications
- AWS Deadline Cloud Documentation: https://docs.aws.amazon.com/deadline-cloud/
- Maya Adaptor (GitHub): https://github.com/aws-deadline/deadline-cloud-for-maya

### Tools

- Validation Tools: `scripts/check_*_compatibility.py`
