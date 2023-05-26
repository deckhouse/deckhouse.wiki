# Distroless image

## Using the existing distroless image

Use this if your executable has no external dependencies.

```yaml
image: your-own-distroless-image
fromImage: common/distroless # the important bit
import:
- artifact: {{ $.ModuleName }}/build-artifact
  add: /your-static-binary
  to: /your-static-binary
  before: setup
docker:
  ENTRYPOINT: ["/your-static-binary"]
```

## Preparing your own distroless artifact

1. Prepare a list of required apk packages for your image.
2. Visualize a file tree by running a test Alpine container, fetching and unpacking required packages:

    ```shell
    apk add tree
    apk fetch -R -o . iptables # example package
    mkdir /apk && for apk in *.apk; do tar -xzvf "$apk" -C /apk; done
    tree apk
    ```

3. Construct an rsync filter file that includes files that you'd like to whitelist:

    ```text
    + /lib/***
    + /sbin/***
    ```

    Take note that to traverse recursively, you have to use triple asterisks.

4. Include the rsync whitelist filter file in the distroless build container.

### Example

```yaml
artifact: {{ .ModuleName }}/distroless-kube-proxy-artifact
from: {{ .Images.BASE_ALPINE }}
git:
- add: /modules/021-kube-proxy/images/kube-proxy
  to: /workdir/
  includePaths:
  - '**/file-whitelist' # copy an rsync filter into the build container
shell:
  install:
    - cd /workdir
    - apk update
    - apk add rsync
    - apk fetch -R -o . iptables ip6tables conntrack-tools # fetch "tar.gz"s
    - mkdir /apk && for apk in *.apk; do tar -xzvf "$apk" -C /apk; done
    - mkdir /filtered-apk && rsync -av --include-from=file-whitelist --include='*/' --exclude '*' /apk/ /filtered-apk/ # pass them through a filter
---
image: your-own-distroless-image
fromImage: common/distroless
import:
- artifact: {{ $.ModuleName }}/distroless-kube-proxy-artifact
  add: /filtered-apk
  to: /
  before: setup
```
