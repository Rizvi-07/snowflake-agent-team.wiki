# Snowflake Agent Team

A data engineering project using Python, dbt, Snowflake and GitHub Actions, with planned Claude developer and Codex reviewer agents.

## Verified setup

- Local Snowflake Dev connection using key-pair authentication.
- A connection_check view with passing not_null and unique tests.
- GitHub Actions successfully connects to Dev and runs the same model and tests.
- Separate GitHub development and production environments.
- Production environment restricted to the main branch.

## Planned automation

- GitHub Issues provide development tasks.
- Claude implements tasks on feature branches.
- Codex reviews pull requests.
- Pull requests are tested in isolated Dev schemas before merging.
- Changes merged into dev update the shared development environment.
- Changes merged into main trigger production deployment.

Agent integration, isolated PR testing and production deployment are not yet enabled.

## Documentation

- [[Architecture](https://github.com/Rizvi-07/snowflake-agent-team/wiki/Architecture)](https://github.com/Rizvi-07/snowflake-agent-team/wiki/Architecture)
- [[Developer Instructions](https://github.com/Rizvi-07/snowflake-agent-team/wiki/Developer-Instructions)](https://github.com/Rizvi-07/snowflake-agent-team/wiki/Developer-Instructions)
- [[Reviewer Instructions](https://github.com/Rizvi-07/snowflake-agent-team/wiki/Reviewer-Instructions)](https://github.com/Rizvi-07/snowflake-agent-team/wiki/Reviewer-Instructions)
- [[Deployment Rules](https://github.com/Rizvi-07/snowflake-agent-team/wiki/Deployment-Rules)](https://github.com/Rizvi-07/snowflake-agent-team/wiki/Deployment-Rules)