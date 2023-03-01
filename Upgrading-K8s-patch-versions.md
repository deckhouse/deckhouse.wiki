
> [The list](https://deckhouse.io/documentation/v1/supported_versions.html#kubernetes) of _Maj.Min_ Kubernetes versions that Deckhouse supports.

When new patch versions of [Kubernetes](https://github.com/kubernetes/kubernetes/tree/master/CHANGELOG) are released, we need to update versions contained in the [version_map.yml](https://github.com/deckhouse/deckhouse/blob/main/candi/version_map.yml) file and make additional steps to build package images and push then into Deckhouse container registry.

Do the following steps to upgrade the patch version of Kubernetes supported by Deckhouse:
- Create a new git branch.
- Run the following command:
  ```shell
  make update-k8s-patch-versions
  make generate
  ```
- Commit changes if there are any, and create PR.
- Test PR with the relevant Kubernetes version.
