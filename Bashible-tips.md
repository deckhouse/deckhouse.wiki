## Install software from our registry

Installing packages from third-party repositories (for example, epel) in bashible steps forbidden.
If we need to install additional software, we **must** install it from original distro repository or from our registry.

Bashible supports installing software from registry images, but we need to prepare special images.

### Example

We need to install jq binary to nodes.
[How to build jq.](https://github.com/deckhouse/deckhouse/tree/main/modules/007-registrypackages/images/jq)

To install this image in bashible script we must use special helper function:

```shell
bb-rp-install "jq:{{ .images.registrypackages.jq16 }}"
```

* `{{ .images.registrypackages.jq16 }}` is autofilled from deckhouse global values.

To uninstall:

```shell
bb-rp-remove "jq"
```

Helper function ```bb-rp-install``` downloads image and unpacks it into temporary dir, then run install script, then save install/uninstall scripts with image tag to the special
hold directory ```/var/cache/registrypackages```.

Helper function ```bb-rb-remove``` executes uninstall script from ```/var/cache/registrypackages/{IMAGE}``` and
removes dir ```/var/cache/registrypackages/{IMAGE}```.
