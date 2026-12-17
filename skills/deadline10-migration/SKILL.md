---
name: deadline10-migration
description: >
  Migrate a Deadline 10 plugin or submission script to AWS Deadline Cloud and Open Job
  Description (OpenJD). Use when asked to "migrate a Deadline 10 plugin", "port a Deadline 10
  integration to Deadline Cloud", "convert a Deadline 10 plugin to an OpenJD template", or when
  the user has a custom Deadline 10 plugin (plugins/<App>/<App>.py) or submission script
  (scripts/Submission/) to bring over. Not for applications that already have a Deadline Cloud
  integration, such as Maya, Nuke or Houdini. Covers choosing the migration route, API verification,
  parameter mapping, embedded Python, the adaptor pattern, and template validation.
tags: [skill, deadline-10, migration, deadline-cloud, openjd, adaptor, submitter]
---
# Deadline 10 to Deadline Cloud Migration

Guide a migration of one Deadline 10 integration (a worker plugin, a submission script, or both) to AWS
Deadline Cloud, producing an OpenJD job template, a job bundle, and optionally a submitter and adaptor.

## Overview

Deadline 10 plugins are imperative Python that run on workers and are driven by a central repository.
Deadline Cloud jobs are declarative OpenJD templates run by stateless, cloud-native workers. A migration
re-expresses what the plugin does as a template, and moves submission-side logic into a submitter.

## Scope

This skill is for **custom** Deadline 10 plugins and submission scripts: in-house tools, studio-specific
wrappers, and applications that have no Deadline Cloud integration. It does not recreate the stock
Deadline 10 plugins one for one.

Check first whether a Deadline Cloud integration already exists. AWS publishes submitters and adaptors for
Maya, Nuke, Houdini, Blender and other DCCs, under
[github.com/aws-deadline](https://github.com/aws-deadline), and this repository has job bundles and conda
recipes for more. If one covers the application, tell the user to use it. Port the studio-specific
parts the integration lacks, such as custom parameters, pre- and post-render steps, or pipeline hooks.

This skill is a migration framework. Keep each application's migration in the user's own project. If a migration is generic enough, propose it as a sample under `job_bundles/`.

## Extensions

Enable every OpenJD extension that both the validator and Deadline Cloud accept in each template you
produce. Do not try to minimize them. Extensions unlock features this skill relies on, such as `EXPR` for
`BOOL` and list parameters and for expressions, and `TASK_CHUNKING` for chunked frame ranges.

Read the current extension list in the Template Schemas ("Job Template" section) and in RFC 0002; paths are
in [references/external-references.md](references/external-references.md). If `openjd check` rejects an
extension as unsupported, upgrade `openjd-cli` and `openjd-model`. If it is still rejected, or if the
validator accepts an extension that Deadline Cloud might not, leave out only that extension, check the
Deadline Cloud documentation or ask the user, and say which extension you left out and why.

## Before you start

1. **Confirm no Deadline Cloud integration covers the application** (see Scope).
2. **Ask for the Deadline 10 Repository path** (`<DEADLINE_REPO>`). Read the plugin from there. Do not
   copy it into this repository, because it is third-party code.
3. **Fetch references when needed**, into a scratch directory outside this repository (`<REFS>`).
   Commands and paths are in [references/external-references.md](references/external-references.md).
4. Install the validation tools in a virtual environment: `pip install --upgrade openjd-cli openjd-model`.
   Keep them current, because extension support follows the tool versions.

## Choose the route

| The user submits from | Deadline 10 source | Migrate to |
|---|---|---|
| Inside the DCC application (menu, "Submit to Deadline") | `plugins/<App>/<App>.py` | **Route A**: OpenJD template with embedded Python, or a submitter plus adaptor |
| Outside the application (terminal, Deadline Monitor) | `scripts/Submission/<App>Submission.py` | **Route B**: CLI tool or a job bundle for `deadline bundle gui-submit` |
| Both | both | Do Route A and Route B |

Prefer the submitter plus adaptor architecture for DCCs with slow scene loads. Prefer embedded scripts
for lightweight command-line tools. See [references/adaptor-pattern.md](references/adaptor-pattern.md).

## Process

1. **Discover.** Read the plugin. Extract the render script it generates (`writer.WriteLine(...)`) and
   its parameters (`GetPluginInfoKeys`, `.param`, `.options`).
2. **Verify every application API call.** Deadline 10 plugins can contain code that does not work: commented-out lines, try/except blocks that hide
   failures, and version gates. Build a compatibility matrix and skip dead code.
3. **Check restrictions.** Note blocked Python modules (`traceback`, `sys.exit`, `subprocess`) and
   functions that crash the host application.
4. **Map parameters** to OpenJD parameter types (booleans become `BOOL`, file paths become `PATH`).
5. **Write the template.** Declare `extensions` (see [Extensions](#extensions)). Convert generated scripts
   into `embeddedFiles`. Report progress with `openjd_status:` and failures with `openjd_fail:`.
6. **Validate** with `openjd check`, then `openjd run --tasks <one task>` for a representative task.
   Follow [references/openjd-validation.md](references/openjd-validation.md).
7. **Test on a farm** with a small job, and verify the output files.
8. **Document** the API limitations, the parameter mapping, and how it was tested.

## References

| Read this | When |
|---|---|
| [references/migration-guide.md](references/migration-guide.md) | The full phased workflow, with patterns, pitfalls and checklists for both routes |
| [references/deadline-cloud-concepts.md](references/deadline-cloud-concepts.md) | Farm, queue, fleet and job concepts |
| [references/deadline-cloud-api.md](references/deadline-cloud-api.md) | Calling `create_job` and formatting parameters through boto3 |
| [references/adaptor-pattern.md](references/adaptor-pattern.md) | Building a submitter plus adaptor |
| [references/openjd-best-practices.md](references/openjd-best-practices.md) | General template authoring guidance |
| [references/openjd-embedded-python.md](references/openjd-embedded-python.md) | Embedding Python in YAML templates |
| [references/openjd-validation.md](references/openjd-validation.md) | Validation and debug bundles |
| [references/external-references.md](references/external-references.md) | Where to find the Deadline 10 repository, OpenJD specifications and the Maya adaptor |

## Rules

- Do not commit a customer's or vendor's plugin code, or a migration of a specific application, to this
  repository.
- Do not invent application API functions. Verify each one against the plugin and the application's
  documentation.
- Run `python3 scripts/validate_repository.py` from the repository root before opening a pull request.
