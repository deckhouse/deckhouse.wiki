Most of the time PRs are based on the `main` branch. Some PRs fix important things and should be backported (or cherry-picked in git terms). We've agreed to keep previous releases in `release-1.X` branches and use "Squash and merge" to have one commit per PR.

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
![backport](https://user-images.githubusercontent.com/4477098/187146926-eb78ea2a-90e9-4eae-bdb1-1d1b3a4da836.jpg)

