## Problem

On updating to deckhouse 1.41 migration to ModuleConfig resources may fail. To run this process again, you need to reset Deckhouse to use cm/deckhouse.

## Script

```
# 1. Scale Deployment/deckhouse replicas to 0.
kubectl -n d8-system scale deploy/deckhouse --replicas=0

# 2. Edit Deployment/deckhouse, set env ADDON_OPERATOR_CONFIG_MAP to "deckhouse".
kubectl -n d8-system set env deploy/deckhouse ADDON_OPERATOR_CONFIGMAP_NAME=deckhouse

# 3. Disable validating webhook to allow removing created resources.
kubectl delete validatingwebhookconfiguration/deckhouse-config-webhook

# 4. Remove generated ConfigMap.
kubectl -n d8-system delete cm deckhouse-generated-config-do-not-edit

# 5. Remove all ModuleConfig resources.
kubectl delete moduleconfigs

# 6. (Optional) Change image name to run another release or PR.
kubectl -n d8-system set image deploy/deckhouse deckhouse=dev-registry.deckhouse.io/sys/deckhouse-oss:prXXXX

# 7. Scale Deployment/deckhouse replicas to 1 to run migration again.
kubectl -n d8-system scale deploy/deckhouse --replicas=1
```
