# Deployment Rules

## Current state

The dev-check workflow runs after changes reach `dev`. It connects to
`AGENTWAREHOUSEDEV` and builds and tests `connection_check`.

Pre-merge database testing, PR cleanup, and production deployment remain
to be implemented.

## Intended behavior

| Event | Destination | Required behavior |
| --- | --- | --- |
| Feature PR into dev | Temporary schemas in AGENTWAREHOUSEDEV | Validate proposed changes |
| Merge into dev | Shared Dev schemas | Run the development data flow |
| Merge into main | AGENTWAREHOUSEPROD | Run the production data flow |
| PR closes | Its temporary Dev schemas, if any | Cancel relevant validation runs and clean up |

## PR isolation

- Give each PR a unique schema prefix, such as `PR_42`.
- Isolate its bronze, silver, and gold objects where applicable.
- Configure source references as well as output schemas for that PR.
- Keep cleanup limited to that PR's temporary objects.
- Preserve shared Dev and Prod objects during cleanup.

## Production

- The deployment job must use the `production` GitHub environment.
- Allow production deployment only from `main`.
- Give Prod credentials only to the production job.
- Require reviewed pull requests and successful validation before merging.
- A PR closed without merging must not trigger production deployment.

## Cancellation and failure

Closing a PR does not undo SQL already executed.

Canceling a workflow does not reverse completed database changes.

If a dev-to-main PR is rejected, its changes remain in `dev`, and the
existing Dev database state remains. Main and Prod receive no changes
from that rejected PR.

Record failures clearly. Recovery must account for partial database
changes rather than assuming an automatic rollback.