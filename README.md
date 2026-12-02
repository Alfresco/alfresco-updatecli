# alfresco-updatecli

Shared source of truth for which Alfresco component versions are supported per ACS release line. Downstream repos read [`deployments/values/supported-matrix.yaml`](deployments/values/supported-matrix.yaml) to automatically open PRs that bump versions in their own files, either through the shared [updatecli](https://www.updatecli.io/) manifest [`deployments/uber-manifest.tpl`](deployments/uber-manifest.tpl) or through their own manifests.

The matrix is a public data contract: renaming or removing a release line, component key or field can break any consumer below. See [`AGENTS.md`](AGENTS.md) for how the matrix and the manifest fit together and how to edit them.

## Consumers

Public repos in the `Alfresco` org known to consume the matrix.

Through `uber-manifest.tpl`, with their own target values:

- [acs-deployment](https://github.com/Alfresco/acs-deployment)
- [alfresco-helm-charts](https://github.com/Alfresco/alfresco-helm-charts)
- [alfresco-process-services-deployment](https://github.com/Alfresco/alfresco-process-services-deployment)
- [flux-alfresco-pipeline](https://github.com/Alfresco/flux-alfresco-pipeline)

Through their own manifests, reading the matrix directly:

- [alfresco-ansible-deployment](https://github.com/Alfresco/alfresco-ansible-deployment) (`.github/updatecli/updatecli_maven.tpl`)
- [alfresco-dockerfiles-bakery](https://github.com/Alfresco/alfresco-dockerfiles-bakery) (`.github/updatecli.tpl`)
- [alfresco-community-repo](https://github.com/Alfresco/alfresco-community-repo) (`.updatecli/`, reads `community-next`)
