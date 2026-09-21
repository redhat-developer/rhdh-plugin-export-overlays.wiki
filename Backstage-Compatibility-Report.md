#### Backstage-incompatible workspaces

Some workspaces have a backstage version (in sources or in their overlay folder) which is *__incompatible__* with the target Backstage version (`1.54.6`).
18 incompatible workspaces, 5 of which are mandatory:
| Folder | Backstage version | Mandatory | Info |
|--------|-------------------|-----------|-------|
| [workspaces/apiconnect](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/apiconnect) | 1.49.4 | :red_circle: |  |
| [workspaces/argocd](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/argocd) | 1.49.2 | :red_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__argocd) |
| [workspaces/dynatrace-dql](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/dynatrace-dql) | 1.47.3 | :red_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__dynatrace-dql) |
| [workspaces/adoption-insights](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/adoption-insights) | 1.52.0 | :red_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__adoption-insights) |
| [workspaces/gitlab](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/gitlab) | 1.48.3 | :red_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__gitlab) |
| [workspaces/icon-viewer](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/icon-viewer) | 1.48.3 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__icon-viewer) |
| [workspaces/mta](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/mta) | 1.49.4 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__mta) |
| [workspaces/config-viewer](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/config-viewer) | 1.48.3 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__config-viewer) |
| [workspaces/kiali](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/kiali) | 1.49.4 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__kiali) |
| [workspaces/backstage-plugins-for-aws](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/backstage-plugins-for-aws) | 1.43.1 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__backstage-plugins-for-aws) |
| [workspaces/konflux](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/konflux) | 1.49.4 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__konflux) |
| [workspaces/npm](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/npm) | 1.49.2 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__npm) |
| [workspaces/bookmarks](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/bookmarks) | 1.49.2 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__bookmarks) |
| [workspaces/tech-insights](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/tech-insights) | 1.47.2 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__tech-insights) |
| [workspaces/x2a](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/x2a) | 1.49.4 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__x2a) |
| [workspaces/env-viewer](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/env-viewer) | 1.48.3 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__env-viewer) |
| [workspaces/github-notifications](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/github-notifications) | 1.48.5 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__github-notifications) |
| [workspaces/mcp-chat](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/mcp-chat) | 1.49.2 | :white_circle: | [Automatic PR](https://github.com/redhat-developer/rhdh-plugin-export-overlays/pulls?q=is:pr+is:open+head:workspaces/main__mcp-chat) |

<details>
<summary><strong>How to fix</strong></summary>

You have 3 main options:
- *__Use the already-opened PR :__* For automatically-discovered workspaces, there might already be an automatically-opened PR that updates the commit to the target backstage version (`Automatic PR` link in column 4 above): just publish the plugins and test them from the PR by following the PR instructions.
- *__Manually update the workspace commit :__*
  - Find a newer commit, with a backstage version compatible with the target backstage version :__*
    - *__Backstage version history available__*: A `BS Version History` link might be available in column 4: in the workspace source repository, it points to the list of commits touching the `backstage.json` file. This would help you finding out whether this workspace has a commit that has been published for the target backstage version.
    - *__No info available__*: If no information is is provided in column 4, the `backstage.json` probably does not exist in workspace sources. You would have to look deeper into the newer commits of workspace sources, possibly in the low-level dependencies in the `package.json` files, to find out a commit with an underlying backstage version compatible with the target backstage version.
  - Then, in the overlay repository, update the `repo-ref` field of the `source.json` file to the new source commit, and remember to also change the `repo-backstage-version` field to the corresponding compatible backstage version.
- *__No compatible commit :__* If the workspace sources contain __*no compatible newer commit*__ ( == a commit that provides a `backstage.json` version compatible with the target backstage), but the current workspace commit is known to work with the target backstage version, then you can override the declared backstage version compatibility for this workspace commit in the overlay repository using the `/override-backstage` command which will add a `backstage.json` file at the root of the overlay workspace folder with the desired target backstage version. This would require full testing of the workspace plugins on the target backstage though.

</details>
