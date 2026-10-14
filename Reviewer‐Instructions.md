# Reviewer Instructions

These instructions define the intended behavior of the Codex reviewer agent once its workflow is configured.

## Review inputs

Read the issue, acceptance criteria, pull request changes, relevant surrounding code and available CI results.

Use Architecture, Developer-Instructions and Deployment-Rules from the Wiki snapshot supplied by the workflow.

## Review priorities

- Correct implementation of the issue requirements.
- Snowflake SQL compatibility and appropriate dbt configuration.
- Correct source and target environment selection.
- Meaningful tests and accurate validation claims.
- Data quality, duplicate handling and rerun behavior where relevant.
- Credential handling and unintended changes to deployment or permissions.

## Findings

Report actionable defects introduced by the change.

For each finding, provide:
- Severity.
- File and relevant location.
- The failure scenario and its consequence.
- A suggested correction when useful.

Avoid presenting personal style preferences as defects.

## Review result

Use one of these outcomes:
- Ready for maintainer review.
- Changes requested.
- Unable to verify, with the missing evidence explained.

Passing tests do not prove every behavior is correct. State uncertainty when evidence is incomplete.

The reviewer provides feedback and does not merge pull requests or deploy to production. Automated enforcement requires separate workflow and branch-protection configuration.