# Bath dev services

The service-dev template is instantiated once for each of Upload, Experiments,
GameScores, MVEP, Classifier and Status. It uses the London Bath account, a
dedicated dev artifact store and a separate source connection permission per
pipeline. NetworkStack remains shared. The dev API, user pools, data and
runtime roles are separate. Use synthetic test data only.

With AutoDeploy=false, a build publishes versioned ZIPs under bath-dev and
exports DEV_BUILD. The corresponding repository's infra/bath-dev.yaml takes
that DevBuild value. Create the runtime stack before setting AutoDeploy=true.
The deploy project then changes the DevBuild parameter on that same dev stack
using its previously reviewed template. It has no IAM policy-write permissions.
The Experiments stack updates both Lambdas in a single stack update.
Keep the latest successful Git revision and DevBuild value for rollback.

Use the Bath setup PowerShell script for the initial installation. Rerun it
to retry an interrupted bootstrap. Review changes to foundation resources,
IAM, templates or API routes separately. Source-only changes on uni-dev
automatically rebuild the affected app after provisioning. T1 has its own
pipeline and setup tool. The shared infrastructure has no automatic deploy
trigger. No production approval, merge or stack update is performed here.
