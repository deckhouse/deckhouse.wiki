# How to add to changelog

The "changes" block contains a list of YAML documents. It describes a changelog entry that is automatically collected
in a release changelog PR. It helps tracking changes, writing release messages, and shipping the changes to clusters!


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

Affected module in kebab case, e.g. "node-manager", or "global" is multiple modules
involved. It is better to avoid "global" and use multiple YAMLs for the set of modules.

Examples:

  - <kebab-case of a modules/*>, like "cloud-provider-aws", "node-manager"
  - "dhctl"
  - "candi"
  - "deckhouse-controller"
  - *_lib
  - "docs", includes website changes, should always have low impact
  - "tests", should always have low impact
  - "tools", should always have low impact
  - "ci", should always have low impact
  - "global" affects all possible modules at once, discouraged if only a few of modules affected

### `type`

Required.

"fix" or "feature"

### `summary`

Required.

The changelog entry. Single sentence that outlines the change. Better not to use line breaks here.

Examples:

-  "Fixed exaggerated values of resource recommendations"
-  "Added support for Digital Ocean cloud provider"

### `impact`

Required if `impact_level` is "high", optional otherwise.

Contains any notable detail about the influence, e.g. expected restarts, downtime, config changes, migrations, etc. It's fine to contain multiple lines of text here. Also, it can contain just a uselful note, depending on the impact level.

Examples assuming impact level is high:

- "Ingress controller will restart" (assuming impact level is high)
- "Expect slow downtime due to kube-apiserver restarts" (assuming impact level is high)

Example of a friendly hint for a reader:

- "Update windows are limited to the range of a single day"

### `impact_level`

Optional. 

Can be set to "low" or "high".

- `high` means the impact will be copied "Release digest" section; hence the impact field is required
- `low` will be omitted in CHANGELOG/CHANGELOG-vX.Y.Z in the changelog PR; hence omitted in the
  cluster release CR); it is usually not interesting change for user
-  unset value just does not imply adding the impact to Release digest section or omitting the change in YAML

