<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Deployment Rules</span></h1><h2><span>Current state</span></h2><p><span>The dev-check workflow runs after changes reach dev. It connects to AGENTWAREHOUSEDEV and builds and tests connection_check.</span></p><p><span>Pre-merge database testing, PR cleanup and production deployment remain to be implemented.</span></p><h2>
## Intended behavior

| Event | Destination | Required behavior |
| --- | --- | --- |
| Feature PR into dev | Temporary schemas in AGENTWAREHOUSEDEV | Validate proposed changes |
| Merge into dev | Shared Dev schemas | Run the development data flow |
| Merge into main | AGENTWAREHOUSEPROD | Run the production data flow |
| PR closes | Its temporary Dev schemas | Cancel relevant runs and clean up |


<h2><span>PR isolation</span></h2><ul><li><p><span>Give each PR a unique schema prefix, such as PR_42.</span></p></li><li><p><span>Isolate its bronze, silver and gold objects where applicable.</span></p></li><li><p><span>Configure source references as well as output schemas for that PR.</span></p></li><li><p><span>Keep cleanup limited to the PR's temporary objects.</span></p></li><li><p><span>Preserve shared Dev and Prod objects during cleanup.</span></p></li></ul><h2><span>Production</span></h2><ul><li><p><span>The deployment job must use the production GitHub environment.</span></p></li><li><p><span>Allow deployment only from main.</span></p></li><li><p><span>Give Prod credentials only to the production job.</span></p></li><li><p><span>Require reviewed pull requests and successful validation before merging.</span></p></li><li><p><span>A PR closed without merging must not trigger production deployment.</span></p></li></ul><h2><span>Cancellation and failure</span></h2><p><span>Closing a PR does not undo SQL already executed.</span></p><p><span>Canceling a workflow does not reverse completed database changes.</span></p><p><span>If a dev-to-main PR is rejected, its changes remain in dev and the existing Dev database state remains. Main and Prod receive no changes from that rejected PR.</span></p><p><span>Record failures clearly. Recovery must account for partial database changes rather than assuming an automatic rollback.</span></p></body></html><!--EndFragment-->
</body>
</html>