## NFS Readiness Report

**Generated:** 2026-09-29 15:50 UTC

### Summary

| Status | Count | Description |
|--------|-------|-------------|
| :green_circle: nfs-ready | 47 | All entry points are NFS feature types |
| :yellow_circle: mixed | 0 | Some NFS entry points, some legacy/unrecognized |
| :orange_circle: legacy-only | 0 | Entry points present but none are NFS types |
| :red_circle: no-features | 0 | `backstage.features` field absent or empty in OCI artifact |
| :white_circle: unknown | 0 | Could not determine status (no `--oci` flag or pull failed) |
| — backend-only | 76 | Backend plugin (not applicable) |

**Frontend plugins:** 47 total — **47** NFS-ready (100%)

### By Support Tier

#### Red Hat Supported (GA + Tech Preview) (27/27 frontend plugins NFS-ready — 100%)

| Plugin | Workspace | Status | Features |
|--------|-----------|--------|----------|
| @red-hat-developer-hub/backstage-plugin-adoption-insights | adoption-insights | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./adoption-insights-translations-module` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-analytics-module-adoption-insights | adoption-insights | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin |
| @backstage-community/plugin-analytics-module-ga4 | analytics | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendModule |
| @backstage-community/plugin-analytics-module-matomo | analytics | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-analytics-module-newrelic-browser | analytics | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendModule |
| @backstage-community/plugin-analytics-provider-segment | analytics | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-app-auth | app-defaults | :green_circle: nfs-ready | `.` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-app-defaults | app-defaults | :green_circle: nfs-ready | `./app-defaults-module` → @backstage/FrontendModule, `./app-drawer-module` → @backstage/FrontendModule, `./app-defaults-translations-module` → @backstage/FrontendModule, `./catalog-plugin-override` → @backstage/FrontendPlugin, `./catalog-graph-plugin-override` → @backstage/FrontendPlugin, `./scaffolder-plugin-override` → @backstage/FrontendPlugin, `./api-docs-plugin-override` → @backstage/FrontendPlugin, `./docs-plugin-override` → @backstage/FrontendPlugin, `./learning-paths-module` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-app-integrations | app-defaults | :green_circle: nfs-ready | `.` → @backstage/FrontendModule |
| @backstage/plugin-kubernetes | backstage | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage/plugin-notifications | backstage | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage/plugin-org | backstage | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage/plugin-signals | backstage | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage/plugin-techdocs | backstage | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage/plugin-techdocs-module-addons-contrib | backstage | :green_circle: nfs-ready | `./expandable-navigation` → @backstage/FrontendModule, `./report-issue` → @backstage/FrontendModule, `./text-size` → @backstage/FrontendModule, `./light-box` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-bulk-import | bulk-import | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./bulk-import-translations-module` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-extensions | extensions | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin, `./extensions-translations-module` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-global-header | global-header | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./global-header-module` → @backstage/FrontendModule, `./global-header-translations-module` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-homepage | homepage | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendModule, `./homepage-translations-module` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-intelligent-assistant | intelligent-assistant | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./intelligent-assistant-fab-module` → @backstage/FrontendModule, `./intelligent-assistant-translations-module` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-orchestrator | orchestrator | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./orchestrator-translations-module` → @backstage/FrontendModule, `./orchestrator-template-card-module` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-orchestrator-form-widgets | orchestrator | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin |
| @red-hat-developer-hub/backstage-plugin-quickstart | quickstart | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./quickstart-init-module` → @backstage/FrontendModule, `./quickstart-translations-module` → @backstage/FrontendModule |
| @backstage-community/plugin-rbac | rbac | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./translations` → @backstage/FrontendModule |
| @red-hat-developer-hub/backstage-plugin-scorecard | scorecard | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./scorecard-translations-module` → @backstage/FrontendModule |
| @backstage-community/plugin-tech-radar | tech-radar | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-topology | topology | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./translations` → @backstage/FrontendModule |

#### Community (20/20 frontend plugins NFS-ready — 100%)

| Plugin | Workspace | Status | Features |
|--------|-----------|--------|----------|
| @backstage-community/plugin-acr | acr | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin, `./translations` → @backstage/FrontendModule |
| @backstage-community/plugin-argocd | argocd | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./translations` → @backstage/FrontendModule |
| @backstage-community/plugin-azure-devops | azure-devops | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-dynatrace | dynatrace | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-github-actions | github | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-github-deployments | github | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-github-discussions | github | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-github-issues | github | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-github-pull-requests-board | github | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-jenkins | jenkins | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-jfrog-artifactory | jfrog-artifactory | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./translations` → @backstage/FrontendModule |
| @backstage-community/plugin-lighthouse | lighthouse | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-nexus-repository-manager | nexus-repository-manager | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin, `./translations` → @backstage/FrontendModule |
| @pagerduty/backstage-plugin | pagerduty | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-quay | quay | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin |
| @roadiehq/backstage-plugin-datadog | roadie-backstage-plugins | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @roadiehq/backstage-plugin-github-insights | roadie-backstage-plugins | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @roadiehq/backstage-plugin-github-pull-requests | roadie-backstage-plugins | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-sonarqube | sonarqube | :green_circle: nfs-ready | `./alpha` → @backstage/FrontendPlugin |
| @backstage-community/plugin-tekton | tekton | :green_circle: nfs-ready | `.` → @backstage/FrontendPlugin, `./translations` → @backstage/FrontendModule |

### Backend-Only Plugins (not applicable)

<details>
<summary>76 backend plugins (no NFS classification needed)</summary>

| Plugin | Workspace | Tier |
|--------|-----------|------|
| @backstage-community/plugin-3scale-backend | 3scale | community |
| @red-hat-developer-hub/backstage-plugin-adoption-insights-backend | adoption-insights | supported |
| @backstage-community/plugin-argocd-backend | argocd | community |
| @backstage-community/plugin-azure-devops-backend | azure-devops | community |
| @backstage-community/plugin-catalog-backend-module-azure-devops-annotator-processor | azure-devops | community |
| @backstage-community/plugin-scaffolder-backend-module-azure-devops | azure-devops | community |
| @backstage-community/plugin-scaffolder-backend-module-dotnet | azure-devops | community |
| @backstage-community/plugin-search-backend-module-azure-devops | azure-devops | community |
| @backstage/plugin-auth-backend-module-github-provider | backstage | supported |
| @backstage/plugin-auth-backend-module-gitlab-provider | backstage | supported |
| @backstage/plugin-auth-backend-module-guest-provider | backstage | supported |
| @backstage/plugin-auth-backend-module-microsoft-provider | backstage | supported |
| @backstage/plugin-auth-backend-module-oidc-provider | backstage | supported |
| @backstage/plugin-catalog-backend-module-bitbucket-cloud | backstage | community |
| @backstage/plugin-catalog-backend-module-bitbucket-server | backstage | community |
| @backstage/plugin-catalog-backend-module-github-org | backstage | supported |
| @backstage/plugin-catalog-backend-module-github | backstage | supported |
| @backstage/plugin-catalog-backend-module-gitlab-org | backstage | supported |
| @backstage/plugin-catalog-backend-module-gitlab | backstage | supported |
| @backstage/plugin-catalog-backend-module-ldap | backstage | supported |
| @backstage/plugin-catalog-backend-module-msgraph | backstage | supported |
| @backstage/plugin-events-backend-module-github | backstage | supported |
| @backstage/plugin-events-backend-module-gitlab | backstage | supported |
| @backstage/plugin-kubernetes-backend | backstage | supported |
| @backstage/plugin-notifications-backend-module-email | backstage | supported |
| @backstage/plugin-notifications-backend | backstage | supported |
| @backstage/plugin-scaffolder-backend-module-azure | backstage | community |
| @backstage/plugin-scaffolder-backend-module-bitbucket-cloud | backstage | community |
| @backstage/plugin-scaffolder-backend-module-bitbucket-server | backstage | community |
| @backstage/plugin-scaffolder-backend-module-gerrit | backstage | community |
| @backstage/plugin-scaffolder-backend-module-github | backstage | supported |
| @backstage/plugin-scaffolder-backend-module-gitlab | backstage | supported |
| @backstage/plugin-signals-backend | backstage | supported |
| @backstage/plugin-techdocs-backend | backstage | supported |
| @red-hat-developer-hub/backstage-plugin-bulk-import-backend | bulk-import | supported |
| @red-hat-developer-hub/backstage-plugin-catalog-backend-module-extensions | extensions | supported |
| @red-hat-developer-hub/backstage-plugin-extensions-backend | extensions | supported |
| @backstage-community/plugin-search-backend-module-github-discussions | github | community |
| @red-hat-developer-hub/backstage-plugin-homepage-backend | homepage | supported |
| @red-hat-developer-hub/backstage-plugin-intelligent-assistant-backend | intelligent-assistant | supported |
| @backstage-community/plugin-jenkins-backend | jenkins | community |
| @backstage-community/plugin-scaffolder-backend-module-jenkins | jenkins | community |
| @backstage-community/plugin-auth-backend-module-keycloak-provider | keycloak | supported |
| @backstage-community/plugin-catalog-backend-module-keycloak | keycloak | supported |
| @backstage-community/plugin-lighthouse-backend | lighthouse | community |
| @red-hat-developer-hub/backstage-plugin-orchestrator-backend-module-loki | orchestrator | supported |
| @red-hat-developer-hub/backstage-plugin-orchestrator-backend | orchestrator | supported |
| @red-hat-developer-hub/backstage-plugin-scaffolder-backend-module-orchestrator | orchestrator | supported |
| @pagerduty/backstage-plugin-backend | pagerduty | community |
| @pagerduty/backstage-plugin-entity-processor | pagerduty | community |
| @pagerduty/backstage-plugin-scaffolder-actions | pagerduty | community |
| @backstage-community/plugin-auth-backend-module-pingfederate-provider | pingidentity | supported |
| @backstage-community/plugin-catalog-backend-module-pingidentity | pingidentity | supported |
| @backstage-community/plugin-quay-backend | quay | community |
| @backstage-community/plugin-scaffolder-backend-module-quay | quay | community |
| @roadiehq/backstage-plugin-argo-cd-backend | roadie-backstage-plugins | community |
| @roadiehq/scaffolder-backend-argocd | roadie-backstage-plugins | community |
| @roadiehq/scaffolder-backend-module-http-request | roadie-backstage-plugins | supported |
| @roadiehq/scaffolder-backend-module-utils | roadie-backstage-plugins | community |
| @backstage-community/plugin-scaffolder-backend-module-kubernetes | scaffolder-backend-module-kubernetes | supported |
| @backstage-community/plugin-scaffolder-backend-module-regex | scaffolder-backend-module-regex | supported |
| @backstage-community/plugin-scaffolder-backend-module-servicenow | scaffolder-backend-module-servicenow | community |
| @backstage-community/plugin-scaffolder-backend-module-sonarqube | scaffolder-backend-module-sonarqube | community |
| @backstage-community/plugin-catalog-backend-module-scaffolder-relation-processor | scaffolder-relation-processor | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-catalog | scorecard | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-code-coverage | scorecard | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-dependabot | scorecard | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-dora | scorecard | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-filecheck | scorecard | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-github | scorecard | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-jira | scorecard | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-openssf | scorecard | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend-module-sonarqube | scorecard | supported |
| @red-hat-developer-hub/backstage-plugin-scorecard-backend | scorecard | supported |
| @backstage-community/plugin-sonarqube-backend | sonarqube | community |
| @backstage-community/plugin-tech-radar-backend | tech-radar | supported |

</details>

---

### Classification Reference

The NFS readiness status is derived from the `backstage.features` field in each plugin's
`dist-dynamic/package.json`, which is populated by `rhdh-cli >= 1.11.3` during
`export-dynamic-plugin`.

The classification aligns with the [`nfsModuleFilter`](https://github.com/redhat-developer/rhdh/blob/main/packages/backend/src/modules/nfsModuleFilter.ts)
logic in RHDH, which recognizes these NFS feature types:

- `@backstage/FrontendPlugin`
- `@backstage/FrontendModule`

Plugins classified as **no-features** were exported with `rhdh-cli >= 1.11.3` but don't
have standard Module Federation exports that the CLI can detect.

#### Reading the counts

Only **nfs-ready** and **no-features** are informative here. **mixed** and
**legacy-only** require `backstage.features` to be non-empty while containing no NFS
type — but the CLI populates that field *from* the Module Federation entry points it
detects, so a plugin with no NFS entry point ends up with an empty field and lands in
**no-features** instead. A `mixed: 0 / legacy-only: 0` line therefore is not evidence
of anything; it is the expected output shape. Read **no-features** as "not migrated".

**no-features** also merges two states worth telling apart, which this report cannot
distinguish on its own: a package that ships no Module Federation bundle at all, and a
package that ships a servable remote whose exposed modules simply are not NFS feature
types (`@roadiehq/backstage-plugin-{argo-cd,datadog,github-insights}` expose an
`alpha` module in their MF manifest but declare no features). The second group is much
closer to ready than the first. `smoke-tests-native` reports that distinction per
package as `frontend.bundles[].mf` in its `results.json`.

