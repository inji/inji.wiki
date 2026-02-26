## 🧑‍💻 1. Checklist for Contributor

| Task | Status | Date | Reference / Comments |
|------|--------|------|----------------------|
| Ensure that all open pull requests (PRs) in the current release branch are reviewed and merged. |  |  |  |
| Code freeze in effect for the release branch, created from the `develop` branch. No further code changes until release completion. |  |  |  |
| Ensure that during release branch creation, updating the Helm chart version for all service images is mentioned in the DSD or inform the DevOps team. |  |  |  |
| Update Artifactory with required artifact versions for scheduled releases. |  |  |  |
| Remove `SNAPSHOT` references: Review POM files (main version and dependencies), remove SNAPSHOT references for non-release dependencies. Cross-check all POM files for remaining SNAPSHOT dependencies and ensure related repositories are in the release repo list. Review README for any SNAPSHOT references. |  |  |  |
| Ensure DB scripts and upgrade scripts are ready. File names must include correct SQL `From` and `To` versions. |  |  |  |
| If table structure or schema is changed, update the same for data archival. |  |  |  |
| Inform DevSecOps team for any change in the deployment script and ensure the script is updated before sprint handover. |  |  |  |
| Confirm default values in configuration files on the release branch. |  |  |  |
| Confirm debug log is disabled. |  |  |  |
| Update Repositories & Sonar Reports. |  |  |  |
| Update POM versions. |  |  |  |
| Create branch from `inji-config` master branch and include config changes for the release + config changes for latest released dependent modules (refer release notes of dependent modules). |  |  |  |
| Check all internal dependency library versions in the POM file, compare with latest release Confluence page, and update to latest release version. |  |  |  |
| Check builds of all repositories and ensure necessary artifacts are published to Nexus / NPM and all builds are successful. |  |  |  |
| Compare the Artifactory release branch with master and ensure only changes relevant to this release are available as delta changes. |  |  |  |
| Check and update JDK/JRE images in Dockerfile for repo and sub-repos. Images should be referred from `injistack` or official Docker images. |  |  | |


***


## 🧠 2. Checklist for Mentor

| Task | Status | Date | Reference / Comments |
|------|--------|------|----------------------|
| Define high-level design guide for the development. |  |  |  |
| Conduct a thorough review of the default values for all configuration changes, including properties files, JSON files in the config server, templates, policies, default DML, and other relevant settings to ensure accuracy and consistency. |  |  |  |
| Review Artifactory (e.g., i18, all dependent JAR versions, plugins, ICU4J, HSM client, etc.). |  |  |  |
| Confirm DB upgrade script is added, verified, and properly named with correct `From` and `To` versions. |  |  |  |
| Review critical code and confirm compliance with Inji standards. |  |  |  |
| Review API documentation in Stoplight for detailed field-level descriptions and ensure it is exported and moved into the document folder of the repositories. |  |  |  |
| Verify repository list for the release. |  |  |  |