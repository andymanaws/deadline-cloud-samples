
# AWS Deadline Cloud Adaptor Pattern

## Overview

AWS Deadline Cloud uses an **adaptor architecture** that separates job submission (workstation) from job execution (worker). The shift away from Deadline 10's monolithic plugin approach is fundamental.

## What is an Adaptor?

An **adaptor** is a command-line application that:
- Runs on worker hosts (not workstation)
- Wraps a DCC application (Maya, Nuke, VRED, etc.)
- Implements the OpenJD Adaptor Runtime interface
- Provides "sticky rendering" - keeps the application loaded between tasks
- Handles path mapping, progress reporting, and error handling

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Workstation (User's Machine)                                │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Submitter (runs inside DCC application)              │  │
│  │                                                       │  │
│  │  • Queries scene via application API                 │  │
│  │  • Generates OpenJD template                         │  │
│  │  • Formats parameters                                │  │
│  │  • Calls AWS SDK to submit job                       │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           │ Submit Job
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ Worker Host (AWS Deadline Cloud)                            │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ OpenJD Runtime                                        │  │
│  │  ┌────────────────────────────────────────────────┐  │  │
│  │  │ Adaptor (wraps DCC application)                │  │  │
│  │  │                                                 │  │  │
│  │  │  • Launches DCC application                    │  │  │
│  │  │  • Keeps app loaded (sticky rendering)         │  │  │
│  │  │  • Executes render commands                    │  │  │
│  │  │  • Reports progress to OpenJD runtime          │  │  │
│  │  │  • Handles errors and cleanup                  │  │  │
│  │  │                                                 │  │  │
│  │  │  ┌──────────────────────────────────────────┐  │  │  │
│  │  │  │ DCC Application (Maya, VRED, etc.)      │  │  │  │
│  │  │  │                                          │  │  │  │
│  │  │  │  • Scene loaded once                     │  │  │  │
│  │  │  │  • Renders multiple tasks                │  │  │  │
│  │  │  │  • Stays open between tasks              │  │  │  │
│  │  │  └──────────────────────────────────────────┘  │  │  │
│  │  └────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Key Benefits

### 1. Sticky Rendering
- Application stays loaded between tasks
- Scene loaded once, renders multiple frames
- Massive time savings for slow-loading scenes (10+ minutes)

### 2. Separation of Concerns
- Submitter: Collects parameters, generates template
- Adaptor: Executes renders, manages application
- Clean separation makes both easier to maintain

### 3. Reusability
- Same adaptor works for all jobs of that application type
- No need to embed render logic in every job template
- Update adaptor once, benefits all jobs

### 4. Standardization
- All adaptors follow OpenJD Adaptor Runtime protocol
- Consistent interface across different DCC applications
- AWS provides reference implementations

## Reference Implementation: Maya

Location: `<REFS>/deadline-cloud-for-maya/`

### Directory Structure

```
deadline-cloud-for-maya/
├── src/deadline/maya_submitter/          # Workstation component
│   ├── maya_render_submitter.py          # Main submission logic
│   ├── default_maya_job_template.yaml    # OpenJD template
│   ├── ui/                               # Submission UI
│   ├── cameras.py                        # Query Maya cameras
│   ├── render_layers.py                  # Query render layers
│   └── scene.py                          # Query scene info
│
└── src/deadline/maya_adaptor/            # Worker component
    ├── MayaAdaptor/
    │   ├── adaptor.py                    # Main adaptor logic
    │   └── __main__.py                   # Entry point
    └── MayaClient/
        ├── maya_client.py                # Maya process wrapper
        └── render_handlers/              # Renderer-specific logic
            ├── arnold_handler.py
            ├── vray_handler.py
            └── redshift_handler.py
```

### Key Components

#### Submitter (`maya_render_submitter.py`)
- Runs inside Maya on workstation
- Uses Maya Python API (`maya.cmds`) to query scene
- Generates OpenJD template with parameters
- Submits to AWS Deadline Cloud via boto3

#### Adaptor (`adaptor.py`)
- Implements `BaseAdaptor` from `openjd.adaptor_runtime`
- Manages Maya process lifecycle
- Handles render execution via `MayaClient`
- Reports progress back to OpenJD runtime

#### Maya Client (`maya_client.py`)
- Wraps Maya process
- Sends commands to Maya via socket
- Receives progress updates
- Handles renderer-specific logic

### OpenJD Template Structure

```yaml
specificationVersion: jobtemplate-2023-09
extensions: [EXPR, TASK_CHUNKING, REDACTED_ENV_VARS, FEATURE_BUNDLE_1, WRAP_ACTIONS]
name: Maya Render Job

parameterDefinitions:
  - name: MayaSceneFile
    type: PATH
  - name: Frames
    type: STRING
  - name: RenderLayer
    type: STRING

steps:
  - name: Render
    parameterSpace:
      taskParameterDefinitions:
        - name: Frame
          type: INT
          range: "{{Param.Frames}}"
    
    stepEnvironments:
      - name: MayaAdaptor
        script:
          actions:
            onEnter:
              command: maya-openjd
              args:
                - daemon
                - start
                - --path-mapping-rules
                - file://{{Session.PathMappingRulesFile}}
            onExit:
              command: maya-openjd
              args:
                - daemon
                - stop
    
    script:
      actions:
        onRun:
          command: maya-openjd
          args:
            - daemon
            - run
            - --render-layer
            - "{{Param.RenderLayer}}"
            - --frame
            - "{{Task.Param.Frame}}"
```

## When to Use Adaptors

### Use Adaptor Pattern When:
- Application has long startup time (>30 seconds)
- Scenes take time to load (>1 minute)
- Rendering multiple frames/tasks from same scene
- Want to follow AWS best practices
- Building production-ready integration

### Use Embedded Scripts When:
- Lightweight command-line tools
- Quick-running processes (<1 minute total)
- No scene loading overhead
- Proof-of-concept or one-off workflows
- Simple batch processing

## Creating Your Own Adaptor

### Step 1: Study the Maya Example
```bash
# Clone the reference
git clone https://github.com/aws-deadline/deadline-cloud-for-maya.git

# Study key files
cat src/deadline/maya_adaptor/MayaAdaptor/adaptor.py
cat src/deadline/maya_submitter/maya_render_submitter.py
cat src/deadline/maya_submitter/default_maya_job_template.yaml
```

### Step 2: Install OpenJD Adaptor Runtime
```bash
pip install openjd-adaptor-runtime
```

### Step 3: Implement Adaptor Interface
```python
from openjd.adaptor_runtime import BaseAdaptor

class MyAppAdaptor(BaseAdaptor):
    def on_start(self):
        """Launch the application"""
        pass
    
    def on_run(self, run_data):
        """Execute a render task"""
        pass
    
    def on_stop(self):
        """Shutdown the application"""
        pass
```

### Step 4: Create Submitter
```python
# Query application scene
scene_info = query_app_scene()

# Generate OpenJD template
template = create_template(scene_info)

# Submit to AWS Deadline Cloud
client = boto3.client('deadline')
response = client.create_job(
    farmId=farm_id,
    queueId=queue_id,
    template=json.dumps(template),
    parameters=format_parameters(scene_info)
)
```

### Step 5: Test Locally
```bash
# Test adaptor locally
myapp-openjd daemon start
myapp-openjd daemon run --scene scene.file --frame 1
myapp-openjd daemon stop
```

## Adaptor vs. Embedded Scripts Comparison

| Aspect | Adaptor Pattern | Embedded Scripts |
|--------|----------------|------------------|
| Complexity | Higher (separate components) | Lower (single template) |
| Performance | Best (sticky rendering) | Good (restart per task) |
| Startup overhead | Once per session | Every task |
| Scene loading | Once per session | Every task |
| Maintenance | Easier (separate concerns) | Harder (monolithic) |
| Reusability | High (same adaptor for all jobs) | Low (embedded in template) |
| AWS recommendation | ✓ Recommended | Simple cases |
| Best for | Production workloads | Prototypes, simple tools |

## Resources

### Local References (Offline Access)

- **OpenJD Specifications**: `<REFS>/openjd-specifications/`
  - Sample Job Templates: `<REFS>/openjd-specifications/samples/v2023-09/job_templates/`
  - Wiki Tutorials: `<REFS>/openjd-specifications/wiki/`
- **Maya Adaptor Reference**: `<REFS>/deadline-cloud-for-maya/`
  - Complete implementation example with submitter and adaptor

### Online Resources

- OpenJD Adaptor Runtime: https://github.com/OpenJobDescription/openjd-adaptor-runtime-for-python
- Maya Adaptor (GitHub): https://github.com/aws-deadline/deadline-cloud-for-maya
- Nuke Adaptor: https://github.com/aws-deadline/deadline-cloud-for-nuke
- Houdini Adaptor: https://github.com/aws-deadline/deadline-cloud-for-houdini
- AWS Deadline Cloud Docs: https://docs.aws.amazon.com/deadline-cloud/

## Summary

1. **Adaptors are the recommended pattern** for DCC integrations in AWS Deadline Cloud
2. **Sticky rendering** provides massive performance improvements for slow-loading scenes
3. **Separation of concerns** makes code more maintainable
4. **Study the Maya example** in `<REFS>/deadline-cloud-for-maya/` for best practices
5. **Use embedded scripts** for simple, quick-running processes
6. **Follow AWS patterns** for production-ready integrations
