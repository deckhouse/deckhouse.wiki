## Naming convention

* We use the [Shell Style Guide](https://google.github.io/styleguide/shell.xml) for shell scripts/utilities.
* We use [this standard](https://github.com/kubernetes/community/blob/master/contributors/design-proposals/architecture/identifiers.md) for Kubernetes identifiers.
* We use camelCase (the same as in Kubernetes) for Helm Values, as per the [official recommendation](https://helm.sh/docs/chart_best_practices/values/). The only exception is forwarding some values unchanged to Kubernetes (e.g., as with nodeSelector).
* We use lowercase letters and hyphens (kebab-case) for Helm Charts (as per the [official recommendation](https://helm.sh/docs/chart_best_practices/conventions/)).
* The module name must match the name of the Helm Chart in all cases.
* We use lowercase letters and hyphens for module image names (those in `modules/*/images/*`). This way, their names have the same style as a link to the image (that also contains the module name).
* We use a camelCase naming convention for variables in Helm Charts' Go templates (the common practice in Go).
* If the same name is used in different places, for example, in ConfigMap (the Kubernetes identifier), Helm Values, Shell, and Go, — we use the appropriate naming convention in each case: `use-proxy-protocol`, `useProxyProtocol`, `use_proxy_protocol`. This rule results in the module name and module image name (that contain a hyphen) becoming camelCase when used in Helm Values.
* Underscores (`_`) and periods (`.`) are considered preferred delimiters when naming files rather than hyphens (`-`).
* The namespace's name is the same as that of the module except for the `d8-` prefix (it symbolizes a "system component" and NOT a user application). For example, the namespace of the `prometheus` module is called `d8-prometheus`.

## Helm Values

* The real boolean value (and not a string) is used for bool values in all cases. It can be either true or false.
* We use CamelCase for naming constants (the same as in Kubernetes) — that is, starting with an uppercase letter. Examples: `LoadBalancer`, `ClusterIP`.

## Mandatory Deckhouse labels

All resources **created and managed by Deckhouse** must have two labels:
* `heritage: deckhouse`
* `module: <module name>`

> **Caution!** This does not mean that these labels should be attached to objects created by other controllers.
You should only attach them to the primary resources managed by Deckhouse.

## Recommendations for using labels

We recommend using the `app` and `component` labels.
