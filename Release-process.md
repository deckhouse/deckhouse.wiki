## Releases and versions

> Use the [flow.deckhouse.io](https://flow.deckhouse.io) to get the status of the release channels.

- `Release`, `version` (noun) — a logically complete and announced program that is somewhat different from its previous (or later) forms. A [GitHub Release](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases). As a noun, both of these terms can be used interchangeably.
- The code within some branch that is not a part of a release is considered a dev version.
- Release (verb) — the process of creating, announcing, and releasing a new form (version) of the program.
*Do not confuse* it with changing the version within the release channel.
- Release channel — the following release channels are available (from less to more stable): `alpha`, `beta`, `early-access`, `stable`, and `rock-solid` (see more below). For example, the phrase "early-access or above" means `early-access`, `stable`, and `rock-solid`. [More](https://deckhouse.io/documentation/v1/deckhouse-release-channels.html) about release channels on the site.
- We use the versioning scheme similar to the [semver](https://semver.org/) one.
- Patch release changing — the process of changing version on a release channel when increments only patch version number.
- Release changing — the process of changing version on a release channel when increments minor version number.


## The process of releasing new versions and changing versions in the release channels

### Changing release in the release channels

> As a rule, release changing brings a version with **new** functionality/modifications

Periodicity and timing of updates in the release channels when a minor version changes:
1. The Deckhouse team can switch version in the `Alpha` release channel at any time at its own discretion with any periodicity and without prior warning.
1. The Deckhouse team can switch versions in the `Beta` release channel at any time at its own discretion with any periodicity and without prior warning but not earlier than the next day after changing the version on the `Alpha` release channel.
1. The Deckhouse team can **only** switch versions in the `Early Access`, `Stable`, and `Rock Solid` release channels in the **8:30-10:00 UTC interval** only on certain days of the week:
   1. `Rock Solid` — on Mondays, but not earlier than on the 13th day after switching to this version in the `Stable` channel.
   1. `Stable` — on Tuesdays, but not earlier than on the 6th day after switching to this version in the `Early Access` channel.
   1. `Early Access` — on Wednesdays, but not earlier than the day after switching to this version in the `Beta` channel.

### Releasing a patch-release version (containing hotfixes) and switching versions in the release channels

There can be several possibilities if a bug is detected in the release progressed to the `Beta` channel (or above):
1. The bug is in the new functionality:
    1. The release in question contains only the new functionality (that no one uses yet) – in this case, switching versions is canceled (this release will not be advanced to more stable release channels), and the appropriate notification is posted. The bug will be fixed in the subsequent releases.
    1. The release in question contains other urgently needed changes, or the new functionality is in high demand – in this case, the bug is fixed via hotfix releases.
1. The bug is in the existing functionality: the bug is fixed via hotfix releases.

Patch-releases are not stand-alone releases but a set of fixes that are backported to all active releases ASAP (if necessary). Since these changes are backported to all active releases, they should be kept to the minimum necessary!

**If the bug is not urgent, you better be patient and wait until the fix is implemented as part of the standard release process. This is especially true for the `Stable` and `Rock Solid` release channels.**

Periodicity and timing of patch-release updates in the release channels:
1. The Deckhouse team can change patch-release versions in the `Alpha` channel at any time at its own discretion with any periodicity and without prior warning.
1. For the `Beta` and `Early Access` channels, the Deckhouse team can switch to a patch-release version at any time at its own discretion but not earlier than two hours after switching to this version in the `Alpha` and `Beta` release channels, accordingly.
1. For the `Stable` and `Rock Solid` channels, the switching to the patch-release version can be performed on any day:
   1. `Stable`, `Rock Solid` — not earlier than the next day after the switching to this version in the `Early Access` and `Stable` release channels, accordingly.
1. These rules may be breached if there is a **real need** to make urgent changes due to a critical bug/vulnerability (do these actions **at your own risk**).

### Canceling a scheduled version change

1. If degradation of the previously existing functionality is discovered in the release (patch-release), the planned upgrade to this version is suspended.
1. If a new version (patch-release) is released to fix the degradation, the version switching is performed according to the previous section. If the patch-release turns out to be successful, it is propagated further to the release channels according to the channel stability level.
1. The current release is considered canceled if the necessary fixes are included in the next standard release (instead of the hotfix one). The switching to a canceled release is no longer performed in the release channels (there is no point in changing the version to the one known to result in degradation).
