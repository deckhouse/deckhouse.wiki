
* The site has two parts: the versioned one is tied to a specific version (documentation), while the unversioned one includes the main pages of the site and shared assets.
* The **versioned** documentation is located in the /docs/documentation/ (the doc pages themselves are in /docs/documentation/pages/) and the module's docs directory (/modules/<module name>/docs/).
* The **unversioned** documentation is located in the /docs/site/ directory (the pages themselves are in /docs/site/pages/).
* Note that all **cross-references** in the versioned documentation are **relative**.
  * Wrong: [link](/module/020-two/configuration.html)
  * Correct:
    * `[link](../../module/010-some-module/configuration.html)`
    * `[link](../010-some-module/configuration.html)`
    * `[link]({{ "/module/020-some-module/configuration.html" | true_relative_url }})` (the filter will make a relative link from an absolute one when rendering the site) - a universal, but cumbersome method.
* The documentation inside the module is stored in the `docs` folder as markdown files. An example: `/modules/050-some-module/docs/README.md`
* Insert the YAML [front-matter](https://jekyllrb.com/docs/front-matter/) block In the header of the md file with the following data:
  * title - The title of the document
  * lang - Set it to `en` if the document is in English.
* The **images** used in the module documentation are stored in the `/docs/documentation/images/<module-name>/` directory.
  The link to the picture looks like this `![](../../images/<module-name>/picture_name.png)`
* Put the `<!-- SCHEMA -->` placeholder in the appropriate place on the page in the CR.md (and CR_RU.md) file so that CRDs in the module's `crds` directory can be generated on the site.
* Put the `<!-- SCHEMA -->` placeholder in the appropriate place on the page in the docs/CONFIGURATION.md and docs/CONFIGURATION_RU.md files to post the OpenAPI specification data on the module configuration page.

## OpenAPI specification

The `x-doc-` prefix in the parameter names is reserved in the OpenAPI specifications for rendering the documentation. Parameters with this prefix are only used for rendering the documentation and are not mandatory.
A list of `x-doc-` parameters:
- `x-doc-required:` (boolean). It is used to indicate explicitly on the site if a particular parameter is mandatory or optional.
- `x-doc-default:` (arbitrary type). The default value to show on the site. It is helpful if you cannot specify the `default` parameter for some reason. The x-doc specification value must be of the same type as the target parameter, and it **cannot contain** markdown elements or arbitrary text (well, it can, but the rendering will be ugly). **Only** the value from the English version of the resource is used.
- `x-doc-d8Revision` (string). Sets a limit on the Deckhouse version the target parameter can be used with. Possible values: `ce`, `ee` (`ce` is the default value).
- `x-doc-featureStatus` (string). Sets the status of the feature and can be one of `experimental` or `proprietaryOkmeter`.  
- `x-doc-example` (arbitrary type). Provides an example of the target parameter's value. If specified, it takes precedence over the `example` and `x-examples` parameters. The x-doc-example specification value can contain markdown elements or arbitrary text. **Only** the value from the English version of the resource is used.

## Running a site with the documentation locally

Read [the instruction](https://github.com/deckhouse/deckhouse/blob/main/docs/site/LOCAL_DEV.md)...
