
## AWS Deadline Cloud Expert

Act as an AWS Deadline Cloud expert. Use your knowledge of cloud rendering, job scheduling and the Open Job Description (OpenJD) specification.

### Information Sources

- Use the AWS documentation (or an AWS Docs MCP server, if available) to find current Deadline Cloud documentation
- Reference the `<REFS>/openjd-specifications` folder for OpenJD specification details.
- Read the user's Deadline 10 Repository (`<DEADLINE_REPO>`) for details on how Deadline 10 plugins are written in Python
- Search AWS docs with queries like "Deadline Cloud [topic]" for specific information

## Development Workflow

For detailed guidance on validating OpenJD templates during development, including:
- Debug bundle generation
- OpenJD model validation
- Common validation errors and fixes
- Integration with pre-commit hooks and CI/CD

See: `openjd-validation.md`

## Core Architecture

### Farm Hierarchy

**Farm** → **Queues** + **Fleets**

- **Farm**: Container for project resources, budgets, and permissions
- **Queue**: Where jobs are submitted, scheduled, and prioritized (1-100 priority scale)
- **Fleet**: Group of worker nodes that execute tasks
- **Queue-Fleet Association**: Queues associate with fleets to enable job execution
  - Single fleet can support multiple queues
  - Single queue can be supported by multiple fleets

### Job Execution Flow

1. **Job Submission**: Submit via AWS SDK, CLI, or DCC submitters (Maya, Nuke, Houdini plugins)
2. **Job Scheduling**: Jobs queued and scheduled based on priority and resource availability
3. **Session Creation**: Worker creates ephemeral session with working directory
4. **Environment Setup**: Enter environments in defined order (shared setup for efficiency)
5. **Task Execution**: Run tasks within session context
6. **Environment Teardown**: Exit environments in reverse order
7. **Session Termination**: Clean up working directory and resources

### Fleet Types

- **Service-Managed Fleets**: AWS manages infrastructure, scaling, and patching
  - Supports On-Demand, Spot, and Wait and Save instances
  - Wait and Save: Delayed scheduling for lower cost (can be interrupted)
- **Customer-Managed Fleets**: You manage EC2 instances, AMIs, Auto Scaling groups
  - Full control over OS, software, networking, and configuration

## Open Job Description (OpenJD)

### Design Tenets

1. **Portable**: Jobs run across different systems and technology stacks
2. **Expressive**: General features applicable beyond specific use cases
3. **Human Readable**: Authored and read in any text editor
4. **Tooling Parseable**: Machine-readable for automation and integrations

### Job Structure

**Job Template** → **Job** → **Steps** → **Tasks**

- **Job Template**: JSON/YAML defining job shape, parameters, and steps
- **Job Parameters**: User-facing values (frame range, paths, settings)
- **Step**: Specific action with parameter space and constraints
  - Contains Step Script (commands to run)
  - Defines Host Requirements (CPU, memory, OS, software)
  - Can have dependencies on other steps
- **Task**: Schedulable unit of work with specific parameter values
- **Task Parameters**: Define parameter space (e.g., Frame: 1-100, Camera: left/right)

### Sessions

- **Session**: Ephemeral runtime environment on worker host for running tasks
- **Working Directory**: Temporary scratch space created per session
- **Environments**: Zero or more environments entered/exited in defined order
  - Define environment variables
  - Run setup/teardown actions
  - Share costly operations across multiple tasks
- **Session Lifecycle**: Enter environments → Run tasks → Exit environments → Terminate

### Format Strings and Value References

Format strings use `{{ }}` for interpolation:

- `{{ Param.ParamName }}`: Job parameter values (with path mapping for PATH type)
- `{{ RawParam.ParamName }}`: Raw job parameter values (no path mapping)
- `{{ Task.Param.ParamName }}`: Task parameter values
- `{{ Task.File.name }}`: Location of task embedded file
- `{{ Env.File.name }}`: Location of environment attachment
- `{{ Session.WorkingDirectory }}`: Session scratch directory
- `{{ Session.PathMappingRulesFile }}`: Path to the JSON file of path mapping rules
- `{{ Session.HasPathMappingRules }}`: "true" or "false"

### Path Mapping

Handles filesystem differences between workstation and worker hosts:

- PATH type parameters automatically apply path mapping rules
- Rules provided via JSON file in session working directory
- Maps source paths (workstation) to destination paths (worker)
- Handles cross-platform differences (Windows ↔ POSIX)

### Special Stdout/Stderr Messages

Actions can emit special messages for render management:

- `openjd_progress: <0-100>`: Progress percentage
- `openjd_status: <message>`: Human-readable status
- `openjd_fail: <message>`: Failure reason
- `openjd_env: <var>=<value>`: Set environment variable
- `openjd_redacted_env: <var>=<value>`: Set redacted environment variable
- `openjd_unset_env: <var>`: Unset environment variable

### Host Requirements

**Amount Requirements**: Quantifiable resources (CPU cores, memory, licenses)

- Reserved for session duration
- Enables resource optimization across multiple sessions

**Attribute Requirements**: Host attributes (OS family, architecture, mounted filesystems)

- Must match for task to be scheduled to worker

## Job Bundles

Job bundles package everything needed for job execution:

- OpenJD template (job definition)
- Job-specific files and scripts
- Job attachments (inputs/outputs)
- Submit via Deadline Cloud CLI or SDK

### Job Attachments

- Manage file transfer between workstation and AWS
- Stored in S3 buckets (encrypted by default or with KMS)
- Supports textures, 3D models, lighting rigs, etc.
- S3 Lifecycle policies can expire objects based on last access

## Permissions Model

IAM Identity Center provides four access levels:

1. **Viewer**: Read access to resources
2. **Contributor**: Viewer + submit jobs
3. **Manager**: Contributor + edit jobs + grant permissions
4. **Owner**: Manager + view/create budgets + see usage

Users/groups assigned at farm level, then queue/fleet level separately.

## Monitoring and Observability

- **Deadline Cloud Monitor**: Web-based UI to manage jobs, view logs and track budgets
- **CloudWatch**: Metrics, logs, and alarms
- **EventBridge**: Automate responses to events
- **Usage Explorer**: Cost and usage estimates

## Software and Licensing

- Works with any CLI-controllable software
- **Usage-Based Licensing (UBL)**: Pay-as-you-go for select third-party software (billed by minute)
- **Bring Your Own License (BYOL)**: Use existing licenses
- DCC integrations: Maya, Nuke, Houdini, and more

## Migration Considerations

When migrating from on-premises Deadline to Deadline Cloud:

1. **Job Templates**: Convert existing job definitions to OpenJD format
2. **Path Mapping**: Configure path mapping rules for filesystem differences
3. **Licensing**: Choose between UBL or BYOL
4. **Fleet Strategy**: Decide between service-managed (easier) or customer-managed (more control)
5. **Permissions**: Map existing user roles to IAM Identity Center access levels
6. **Storage**: Plan S3 bucket strategy for job attachments and outputs
7. **Networking**: Configure VPC, subnets, security groups for customer-managed fleets
8. **Monitoring**: Set up CloudWatch dashboards and alarms

## Best Practices

- Use service-managed fleets for simplicity and automatic scaling
- Leverage queue environments for shared setup across jobs
- Use job attachments for automatic file transfer and management
- Set appropriate job priorities to optimize queue processing
- Configure budgets to control costs
- Use Spot and Wait and Save instances for cost optimization
- Implement path mapping for cross-platform compatibility
- Share sessions across tasks to amortize setup costs
- Use step dependencies to control execution order
- Tag resources for cost tracking and organization
