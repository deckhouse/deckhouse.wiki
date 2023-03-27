Each module is associated with ModuleConfig resource by its name. ModuleConfig resources provide
a versioning mechanism to change module settings schema between releases.

There is a field `spec.version` that determines a schema version for `spec.settings` object.

Validation webhook and deckhouse-controller use `spec.version` as a first (or source) version 
to run a conversion chain to transform `spec.settings` object to its latest version.
This mechanism keeps compatibility with ModuleConfig resources with outdated spec.settings schemas.

## What is a conversion?

Conversion is a Golang method that transforms settings from one version to another. It has a simple signature:

```
func convertV1ToV2(settings *conversion.Settings) error {
  // Transform input settings ...
	return err
}
```

Method name is not significant. `convertV1ToV2` contains versions only as an example.

`settings` argument is of type `conversion.Settings`. It is a wrapper around sjson anf gjson
to make transformations more comfortable.

There are useful methods to transform settings:

- `settings.Get(path string)` - use dot-separated notation to get the deep object, e.g. `level1.level2.level3.param`
- `settings.Set(path string, value interface{})` - use dot-separated notation to set value of the deep object
- `settings.DeleteAndClean(path string)` - use dot-separated notation to delete value of the deep object and then clean empty parents
- See [values.go](https://github.com/deckhouse/deckhouse/blob/788d0b7c04de3caa9405ee656169a41ba8f2db12/go_lib/deckhouse-config/conversion/values.go) for more methods.

Conversion method may return error. This error will prevent creating or editing ModuleConfig resource.

## How to create a conversion chain?

A set of conversion methods is called a conversion chain. The deckhouse-controller will calculate which methods to run
to transform `spec.settings` from outdated version into latest version.

To define a conversion chain you need to register methods using conversion.RegisterFunc method.
Registration requires a module name, a source version, a target version and a conversion method.

For example, you have two conversion methods to transform spec.settings from version 1 to version 3:

```
func convertV1ToV2(settings *conversion.Settings) error {
  // Do transformations...
  return err
}

func convertV2ToV3(settings *conversion.Settings) error {
  // Do transformations...
  return err
}
```

You should register them as follows:

```
var _ = conversion.RegisterFunc("module-name", 1, 2, convertV1ToV2)
var _ = conversion.RegisterFunc("module-name", 2, 3, convertV2ToV3)
```

Conversions should be placed in files in settings-conversion directory in module directories or in `global-hooks/settings-conversion` directory. 

After adding conversions to the module, you should run `make generate` to update imports in cmd/deckhouse-controller and in the webhook.

## Notes

- Version 0 is not used, it is an empty value for the `version` field.
- Version 1 is considered as a latest version for modules without conversions.
- For a param renaming see [conversions](https://github.com/deckhouse/deckhouse/blob/12704870e42489a90bfb00a3c1f8b6ed439783d4/modules/003-deckhouse-config/images/deckhouse-config-webhook/testdata/global-hooks/conversion/conversion.go) in tests for the webhook.
