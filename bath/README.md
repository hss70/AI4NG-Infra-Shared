# Bath dev delivery

Run the current Deploy-BathDev.ps1 under PowerShell 7.2+ with the bath SSO
profile in eu-west-2. Run without -Apply for read-only checks. The Upload
check compares the current Lambda hash with its versioned S3 deployment ZIP.
-Apply provisions or upgrades the pipelines and starts billable runs.

## Shared resources

The bootstrap provisions the four runtime stacks first. shared-dev.yaml
defines four instances of the same pipeline template. Each watches uni-dev
changes to its own template.yaml and parameters/dev.json. The deployment
role uses the existing stack and dev resource identifiers. An unchanged
template counts as a successful no-op. Keep network changes outside these
pipelines because NetworkStack is shared with production.

| Pipeline | Source directory | Stack |
| --- | --- | --- |
| AI4NG-Artifacts-dev | artifact-store | AI4NG-artifact-store-dev |
| AI4NG-ECR-dev | ecr | AI4NG-ecr-dev |
| AI4NG-Identity-dev | identity | AI4NG-identity-dev |
| AI4NG-SharedAPI-dev | shared-api | AI4NG-shared-api-dev |

The bootstrap manages pipeline definitions and permissions. Rerun it when
bath/ changes. Shared pipelines do not grant themselves new permissions.
New resource types and changes to bucket policies may need additional
permissions. Resource replacement can also conflict with existing imports.

## Applications

Existing BD pipelines retain their names and history. Fresh pipelines use
AI4NG-<service>-dev. On first install the build-only execution creates the
ZIPs. PowerShell creates the runtime stack from those ZIPs and runs the
complete pipeline once with Deploy enabled. Subsequent pushes package the
code, update DevBuild on the existing template and compare the Lambda hashes
to the build. Experiments checks both functions. Use a separate reviewed
stack update for changes to the six application templates or IAM roles.
T1 manages its own runtime template and image deployment.

Experiments and GameScores can deploy independently of T1. GameScores
requires the experiments table. Classifier, Status and MVEP use T1 stack
health and exports independently of the latest image build. A verified
pipeline does not establish end-to-end EEG processing or API behaviour.
The bootstrap reports a nonzero exit after summarising failed or blocked
units. Resolve the reported cause and rerun. Use synthetic sessions only.
