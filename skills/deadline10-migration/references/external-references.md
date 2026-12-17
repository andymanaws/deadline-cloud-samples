# External references

This skill does not bundle any third-party source. Fetch what you need into a scratch directory outside
this repository when you need it. Never commit it. In these guides, `<REFS>` is that scratch directory (such as
`/tmp/dc-migration-refs`) and `<DEADLINE_REPO>` is the user's own Deadline 10 Repository.

## Deadline 10 Repository (`<DEADLINE_REPO>`)

Ask the user for the path to their Deadline 10 Repository, which is the directory the Deadline Client points
at. Typical locations are a network share, or `/opt/Thinkbox/DeadlineRepository10` on Linux. Do not copy it
into this repository.

| Looking for | Path under `<DEADLINE_REPO>` |
|---|---|
| In-application / worker plugin for an app (Route A) | `plugins/<App>/<App>.py`, with `<App>.param` and `<App>.options` beside it |
| Standalone submission script (Route B) | `scripts/Submission/<App>Submission.py` |
| Other submission-side scripts | `scripts/` |

## Open Job Description specifications

```bash
git clone --depth 1 https://github.com/OpenJobDescription/openjd-specifications.git <REFS>/openjd-specifications
```

| Looking for | Path under `<REFS>/openjd-specifications` |
|---|---|
| Template samples | `samples/v2023-09/job_templates/` |
| Tutorials | `wiki/` |
| Extensions and proposals | `rfcs/` |
| Which extensions exist and what each unlocks | `wiki/2023-09-Template-Schemas.md` ("Job Template" section) and `rfcs/0002-model-extensions.md` |
| Expression language (`EXPR`) | `wiki/2026-02-Expression-Language.md` |

## Deadline Cloud for Maya (reference adaptor and submitter)

```bash
git clone --depth 1 https://github.com/aws-deadline/deadline-cloud-for-maya.git <REFS>/deadline-cloud-for-maya
```

Other integrations follow the same layout, such as
[Nuke](https://github.com/aws-deadline/deadline-cloud-for-nuke) and
[Houdini](https://github.com/aws-deadline/deadline-cloud-for-houdini).
The adaptor runtime is
[openjd-adaptor-runtime-for-python](https://github.com/OpenJobDescription/openjd-adaptor-runtime-for-python).

## Online documentation

- [AWS Deadline Cloud documentation](https://docs.aws.amazon.com/deadline-cloud/)
- [Deadline Cloud API reference](https://docs.aws.amazon.com/deadline-cloud/latest/APIReference/)
- [boto3 `deadline` client](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/deadline.html)
- [`openjd-model` on PyPI](https://pypi.org/project/openjd-model/)
