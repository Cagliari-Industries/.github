# .github

Organization-wide files for every Cagliari Industries repository that has none of its own:

- `.github/ISSUE_TEMPLATE/`: issue forms (Bug, Feature, Task, Decision). Each sets the issue type and adds the issue
  to the organization Project; Decision also adds the `decision` label. The labels themselves are managed in
  `infrastructure-deployment` (`github/repositories/common.hcl`).
- `profile/README.md`: the organization's public profile.
- `.github/workflows/automerge.yml`: reusable workflow that merges a pull request labelled `automerge` once its other
  checks pass. `automerge-caller.yml` runs it in this repository.
- `workflow-templates/`: the template that other repositories use to call that workflow.

This repository must stay public: GitHub reads these files only from a public `.github` repository. Created by
Terraform (`infrastructure-deployment/github/repositories/dot-github`).
