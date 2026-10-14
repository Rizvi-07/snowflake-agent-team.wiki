<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Architecture</span></h1><h2><span>Technology</span></h2><ul><li><p><span>Python 3.12</span></p></li><li><p><span>dbt Core 1.12.5</span></p></li><li><p><span>dbt Snowflake adapter 1.12.2</span></p></li><li><p><span>Snowflake for data storage and SQL execution</span></p></li><li><p><span>GitHub Issues for requirements</span></p></li><li><p><span>GitHub Wiki for documentation and agent instructions</span></p></li><li><p><span>GitHub Actions for automated execution</span></p></li></ul><h2>

## Environments

| Setting | Development | Production |
| --- | --- | --- |
| Database | AGENTWAREHOUSEDEV | AGENTWAREHOUSEPROD |
| Compute warehouse | DEV_COMPUTE_WH | PROD_COMPUTE_WH |
| Automation user | AGENT_DEV_CI | AGENT_PROD_CI |
| Role | AGENT_DEV_ROLE | AGENT_PROD_ROLE |
| GitHub environment | development | production |


<h2><span>Intended data layers</span></h2><ul><li><p><span>BRONZE: ingested source data.</span></p></li><li><p><span>SILVER: cleaned and validated records.</span></p></li><li><p><span>GOLD: business summaries and reporting models.</span></p></li></ul><p><span>Currently, SILVER.CONNECTION_CHECK is verified. Business ingestion and transformation pipelines will be added through subsequent tasks.</span></p><h2><span>Branch flow</span></h2><ol start="1"><li><p><span>Create a feature branch from dev.</span></p></li><li><p><span>Open a feature-to-dev pull request.</span></p></li><li><p><span>Review and test the proposed changes.</span></p></li><li><p><span>Merge accepted changes into dev.</span></p></li><li><p><span>Open a dev-to-main release pull request.</span></p></li><li><p><span>Merge approved releases into main.</span></p></li></ol><h2><span>Current workflow</span></h2><p><span>.github/workflows/dev-check.yml runs after a push to dev. It verifies the Dev connection and builds and tests connection_check.</span></p><h2><span>Authentication</span></h2><p><span>Snowflake automation uses separate encrypted key pairs for Dev and Prod. Private keys and passphrases are stored in GitHub environment secrets.</span></p><p><span>Local connection profiles remain excluded from Git.</span></p></body></html><!--EndFragment-->
</body>
</html>