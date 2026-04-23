#### Backstage-incompatible workspaces

Some workspaces have a backstage version (in sources or in their overlay folder) which is *__incompatible__* with the target Backstage version (`1.49.4`).
21 incompatible workspaces, 5 of which are mandatory:
| Folder | Backstage version | Mandatory | Info |
|--------|-------------------|-----------|-------|
| [workspaces/scaffolder-relation-processor](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/scaffolder-relation-processor) | 1.45.3 | :red_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__scaffolder-relation-processor) |
| [workspaces/pagerduty](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/pagerduty) | 1.40.0 | :red_circle: | [BS Version History](https://github.com/PagerDuty/backstage-plugins/commits/main/backstage.json) |
| [workspaces/global-header](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/global-header) | 1.45.2 | :red_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__global-header) |
| [workspaces/gitlab](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/gitlab) | 1.42.5 | :red_circle: | [BS Version History](https://github.com/immobiliare/backstage-plugin-gitlab/commits/main/backstage.json) |
| [workspaces/bulk-import](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/bulk-import) | 1.45.2 | :red_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__bulk-import) |
| [workspaces/icon-viewer](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/icon-viewer) | 1.45.0 | :white_circle: | [BS Version History](https://github.com/proberaum/backstage-plugins/commits/main/workspaces/icon-viewer/backstage.json) |
| [workspaces/mta](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/mta) | 1.42.5 | :white_circle: | [BS Version History](https://github.com/backstage/community-plugins/commits/main/workspaces/mta/backstage.json) |
| [workspaces/announcements](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/announcements) | 1.45.1 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__announcements) |
| [workspaces/apiconnect](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/apiconnect) | 1.40.0 | :white_circle: |  |
| [workspaces/aws-ecs](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/aws-ecs) | 1.43.1 | :white_circle: | [BS Version History](https://github.com/awslabs/backstage-plugins-for-aws/commits/main/backstage.json) |
| [workspaces/config-viewer](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/config-viewer) | 1.45.0 | :white_circle: | [BS Version History](https://github.com/proberaum/backstage-plugins/commits/main/workspaces/config-viewer/backstage.json) |
| [workspaces/dynatrace-dql](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/dynatrace-dql) | 1.42.5 | :white_circle: | [BS Version History](https://github.com/Dynatrace/backstage-plugin/commits/main/backstage.json) |
| [workspaces/translations](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/translations) | 1.45.3 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__translations) |
| [workspaces/cost-management](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/cost-management) | 1.39.0 | :white_circle: | [BS Version History](https://github.com/redhat-developer/rhdh-plugins/commits/main/workspaces/cost-management/backstage.json) |
| [workspaces/kiali](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/kiali) | 1.45.3 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__kiali) |
| [workspaces/aws-codebuild](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/aws-codebuild) | 1.43.1 | :white_circle: | [BS Version History](https://github.com/awslabs/backstage-plugins-for-aws/commits/main/backstage.json) |
| [workspaces/acs](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/acs) | 1.40.2 | :white_circle: | [BS Version History](https://github.com/backstage/community-plugins/commits/main/workspaces/acs/backstage.json) |
| [workspaces/ai-integrations](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/ai-integrations) | 1.45.3 | :white_circle: | [BS Version History](https://github.com/redhat-developer/rhdh-plugins/commits/main/workspaces/ai-integrations/backstage.json) |
| [workspaces/tech-insights](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/tech-insights) | 1.39.0 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__tech-insights) |
| [workspaces/env-viewer](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/env-viewer) | 1.45.0 | :white_circle: | [BS Version History](https://github.com/proberaum/backstage-plugins/commits/main/workspaces/env-viewer/backstage.json) |
| [workspaces/github-notifications](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/github-notifications) | 1.45.0 | :white_circle: | [BS Version History](https://github.com/proberaum/backstage-plugins/commits/main/workspaces/github-notifications/backstage.json) |

<details>
<summary><strong>How to fix</strong></summary>

You have 3 main options:
- *__Use the already-opened PR :__* For automatically-discovered workspaces, there might already be an automatically-opened PR that updates the commit to the target backstage version (`Automatic PR` link in column 4 above): just publish the plugins and test them from the PR by following the PR instructions.
- *__Manually update the workspace commit :__*
  - Find a newer commit, with a backstage version compatible with the target backstage version :__*
    - *__Backstage version history available__*: A `BS Version History` link might be available in column 4: in the workspace source repository, it points to the list of commits touching the `backstage.json` file. This would help you finding out whether this workspace has a commit that has been published for the target backstage version.
    - *__No info available__*: If no information is is provided in column 4, the `backstage.json` probably does not exist in workspace sources. You would have to look deeper into the newer commits of workspace sources, possibly in the low-level dependencies in the `package.json` files, to find out a commit with an underlying backstage version compatible with the target backstage version.
  - Then, in the overlay repository, update the `repo-ref` field of the `source.json` file to the new source commit, and remember to also change the `repo-backstage-version` field to the corresponding compatible backstage version.
- *__No compatible commit :__* If the workspace sources contain __*no compatible newer commit*__ ( == a commit that provides a `backstage.json` version compatible with the target backstage), but the current workspace commit is known to work with the target backstage version, then you can override the declared backstage version compatibility for this workspace commit in the overlay repository: add a `backstage.json` file at the root of the overlay workspace folder with the desired target backstage version. This would require full testing of the workspace plugins on the target backstage though.

</details>
