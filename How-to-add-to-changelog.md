# How to add to changelog

The "changes" block contains a list of YAML documents. It describes a changelog entry that is
automatically collected in a release changelog PR. It helps tracking changes, writing release
messages, and shipping the changes list to clusters!


## Block example

````
```changes
section: cloud-provider-aws
type: feature
summary: "Node restarts can be avoided by pinning a checksum to a node group in config values."
impact: Recommended to use as a last resort.
---
section: node-manager
type: fix
summary: "Nodes with outdated manifests are no longer provisioned on *InstanceClass update."
impact_level: high
impact: |
  Expect nodes of "Cloud" type to restart.

  Node checksum calculation is fixes as well as a race condition during
  the machines (MCM) rendering which caused outdated nodes to spawn.
---
section: ci
type: fix
summary: "Improved comments tracking workflow progress"
impact_level: low
```
````


## Fields

### `section`

Required.

<details>
<summary>Find affected sections in project (except additionally specified)</summary>

```shell
gh pr diff $PULL_REQUEST_NUMBER |
  egrep "([+]{3}|[-]{3}) [ab]/" |
  cut -d/ -f2- |
  sed 's#^ee/##' |
  sed 's#^fe/##' |
  sed 's#^modules/##' |
  sed 's#[0-9][0-9][0-9]-##' |
  cut -d/ -f1 |
  sort |
  uniq
```

</details>

Section values are validated. Allowed valus are limited to those which are specified in the
[changelog
action](https://github.com/deckhouse/deckhouse/blob/main/.github/actions/milestone-changelog/action.yml#L39-L42).
Explicitly we allow section to be a module name, or the name of another project part, or some
additional values.

For a module, section must be a module name in kebab-case withoud the number from the directory
name. Valid module names are picked from `modules` directory, as well as `ee/modules` and
`ee/fe/modules`, whereas the root directory "ee" or "ee/fe" doesn't matter.  When multiple modules
affected, there should be multiple changes blocks. Examples: "cloud-provider-aws", "node-manager".

Changes affecting other components should use values equal to corresponding directory names from
project root, e.g. "dhctl", "candi", "deckhouse-controller".

Additionally, valid sections include the changes of meta things, e.g. "ci".

Allowed sections can have forced impact level. For this, the sectin can be included twice in the
list. Only the most detailed section definition will be accounted. E.g. for "tools" and "docs" we
overwrite definitions and force low impact level. Forced impact level cannot be overwritten by the
changes block in a PR. It also means, that impact level in the block can be omitted for such
sections.

### `type`

Required.

`fix` or `feature` or `chore`

`fix` means user-facing problem is fixed.

`chore` means housekeeping, regardless accidental fixes or features, as it is defined by the initial
goal. The change won't (or assumably won't) affect users, like doc change, version bump, typo fix,
refactoring, tech dept payment, etc.


### `summary`

Required.

The changelog entry. Single sentence that outlines the change. Better not to use line breaks here.

Examples:

-  "Fixed exaggerated values of resource recommendations"
-  "Added support for Digital Ocean cloud provider"

### `impact`

Required if `impact_level` is "high", optional otherwise.

Contains any notable detail about the influence, e.g. expected restarts, downtime, config changes,
migrations, etc. It's fine to contain multiple lines of text here. Also, it can contain just a
uselful note, depending on the impact level.

Examples assuming impact level is high:

- "Ingress controller will restart" (assuming impact level is high)
- "Expect slow downtime due to kube-apiserver restarts" (assuming impact level is high)

Example of a friendly hint for a reader:

- "Update windows are limited to the range of a single day"

### `impact_level`

Optional. 

Can be set to "low" or "high".

- `high` means the impact will be copied "Release digest" section; hence the impact field is
  required
- `low` will be omitted in CHANGELOG/CHANGELOG-vX.Y.Z in the changelog PR; hence omitted in the
  cluster release CR); it is usually not interesting change for user
-  unset value just does not imply adding the impact to Release digest section or omitting the
   change in YAML

