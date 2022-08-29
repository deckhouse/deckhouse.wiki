When you write a code to the `main` branch, sometimes you want to backport it to the previous release, `release-1.X` branch.

There are 3 ways to automatically backport a PR to the previous release:
1. Set milestone `v1.X.Y` and the label `status/backport` to an **opened** PR. After merge it will be backported to the `release-1.X` branch
2. Set milestone `v1.X.Y` and the label `status/backport` to a **merged** PR. Milestone must be set first. After merge it will be backported to the `release-1.X` branch
3. To a **merged** PR write a comment `/backport 1.X` or `/backport v1.X`. You can write a few comments for backporting to a few releases.


Backport action logic:
![backport](https://user-images.githubusercontent.com/4477098/187146926-eb78ea2a-90e9-4eae-bdb1-1d1b3a4da836.jpg)

