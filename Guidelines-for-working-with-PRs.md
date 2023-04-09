## Creating and authoring a PR

The PR description contains a template consisting of several sections. Please fill them out following the prompts. Try to describe the changes exhaustively. Don't forget to mention relevant issues. 

Read the documentation on [how to fill out the *Changelog entries* section](#formatting-the-changelog-entries-section-of-a-pr).

> You don't need to worry about labels and other things if you are an outside collaborator. Code owners or other developers will pay attention to your PR and assign required labels, milestones, etc. 

Add labels to PR: 
- Add relevant `area/*` labels.
- Add the `status/backport` label if your changes have to be backported to active releases and choose a milestone (if you know). Read more about [backporting a PR](#backporting-a-pr).
- Add `skip/*` labels only if necessary. E.g., add the `skip/e2e` label if the PR changes were checked manually in a cluster and there is no need to run e2e tests. Read more about [testing PR](#testing a PR).

Assign the PR to yourself and assign relevant reviewers.

After getting feedback from reviewers:
- Make changes according to the suggestions and comments.
- **Do not** resolve suggestions and comments, as it is the responsibility of the author of the comment/suggestion.
- Rebase the branch of the PR only if it is essential. Otherwise, reviewers' comments and suggestions will lose links to the commits. 

## Formatting the Changelog entries section of a PR 

The `changes` block of a PR contains a list of YAML documents. It describes a changelog entry that is
automatically collected in a release changelog PR. It helps to track changes, write release
messages, and ship the changes list to clusters!

An example of the _changes_ block:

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

### The `section` field

**Required.**

<details>
<summary>How to find affected sections in project (except additionally specified)...</summary>

Run the following command:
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

The section field values are validated. Allowed values are limited to those, which are specified in the
[changelog action](https://github.com/deckhouse/deckhouse/blob/main/.github/actions/milestone-changelog/action.yml#L39-L42).
Explicitly we allow the section field to be a module name, or the name of another project part, or some
additional values.

For a module, the section field must be a module name in kebab-case without the number from the directory
name. Valid module names are picked from the `modules` directory, as well as the `ee/modules` and
the `ee/fe/modules`, whereas the root directory `ee` or `ee/fe` doesn't matter. When multiple modules
affected, there should be multiple changes blocks. Examples: `cloud-provider-aws`, `node-manager`.

Changes affecting other components should use values equal to corresponding directory names from the
project root, e.g., `dhctl`, `candi`, `deckhouse-controller`.

Additionally, valid sections include the changes of meta things, e.g. `ci`.

Allowed sections can have forced impact level. For this, the section can be included twice in the
list. Only the most detailed section definition will be accounted. E.g. for `tools` and `docs` we
overwrite definitions and force low `impact_level`. Forced `impact_level` cannot be overwritten by the
changes block in a PR. It also means, that `impact_level` in the block can be omitted for such
sections.

### The `type` field

**Required.**

`fix` or `feature` or `chore`

`fix` means user-facing problem is fixed.

`chore` means housekeeping, regardless accidental fixes or features, as it is defined by the initial
goal. The change won't (or assumably won't) affect users, like documentation change, version bump, typo fix,
refactoring, etc.

### The `summary` field

**Required.**

The changelog entry content. It should be descriptive and concise. It should explain the
change to a reader who has zero context about the change. 

Please don't forget a period in the end.

Examples:

- "Fixed exaggerated values of resource recommendations."
- "Added support for Digital Ocean cloud provider."

### The `impact` field

Required if `impact_level` is `high`, optional otherwise.

Contains any notable detail about the influence, e.g. expected restarts, downtime, config changes,
migrations, etc. It's fine to contain multiple lines of text here. Also, it can contain just a
uselful note, depending on the `impact_level`.

Examples assuming `impact_level` is `high`:

- "Ingress controller will restart." (assuming `impact_level` is `high`)
- "Expect slow downtime due to `kube-apiserver` restarts," (assuming `impact_level` is `high`)

Example of a friendly hint for a reader:

- "Update windows are limited to the range of a single day."

### The `impact_level` field

Optional.

Can be set to `low` or `high`.

- `high` — the impact field content will be copied to a _Know before update_ section of a release; hence the impact field is
  required.
- `low` — no fields will be copied to the `CHANGELOG/CHANGELOG-vX.Y.Z.yml` file and the `CHANGELOG/CHANGELOG-vX.Y.md` file; hence omitted in the
  cluster release CR; it is usually not interesting change for user.
- An unset value just does not imply adding the impact to the _Know before update_ section or omitting the change in YAML.

## Backporting a PR
Most of the time PRs are based on the `main` branch. Some PRs fix important things and should be backported (or cherry-picked in git terms). We've agreed to keep previous releases in `release-1.X` branches and use _Squash and merge_ to have one commit per PR.

There are 3 ways to backport a PR without running git in command line:
1. **Opened** PR. Set milestone `v1.X.Y` and the label `status/backport`. This PR will be backported to the `release-1.X` branch automatically after merging.
2. **Merged** PR without milestone. First set milestone `v1.X.Y` and then set the label `status/backport`. (Note: label before milestone will not work). This PR will be backported to the `release-1.X` branch.
3. Any **merged** PR. Write one or several comments `/backport 1.X` or `/backport v1.X`. This PR will be backported to each mentioned `release-1.X` branches.

Example:
```
/backport v1.38
/backport 1.39
```

This comment will backport a squashed commit of the merged PR to `release-1.38` and `release-1.39` branches.

Backport action logic:
![The logic of backport action](https://user-images.githubusercontent.com/4477098/187146926-eb78ea2a-90e9-4eae-bdb1-1d1b3a4da836.jpg)

## Reviewing a PR

Use suggestions in the GitHub UI.

Resolve your suggestion(s) if you are satisfied with the solution.

Approve the PR if you have no more comments. 

## Merging a PR

Check or set the PR labels: 
- Relevant `area/*` label or labels.
- Add the `status/backport` label if your changes have to be backported to active releases and choose a milestone. Read more about [backporting a PR](#backporting-a-pr).
- Set the `status/doc-review` label if there are unreviewed documentation changes. Documentation changes in the PRs having the label `status/doc-review` will be reviewed later.

Check the formatting of the PR and especially the changes section.

Check that all the PR checks are passed:
- Check if the relevant e2e tests are passed. Or, if the changes were manually tested, check if the 'Changes were tested in the Kubernetes cluster manually' checkmark is set and the `skip/e2e` label is set.
- Check if the DCO test is passed. 
- Set the `status/doc-review` label if there are unreviewed documentation changes, which don't block the PR. Documentation changes in the PRs having the label `status/doc-review` will be reviewed later.

