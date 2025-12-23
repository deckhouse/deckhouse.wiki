
* The site has two parts: the versioned one is tied to a specific version (documentation), while the unversioned one includes the main pages of the site and shared assets.
* The **versioned** documentation is located in the `/docs/documentation/` directory (the doc pages themselves are in /docs/documentation/pages/) and the module's docs directory (*/(ee|ee/fe)?/modules/<module name>/docs/*).
* The **unversioned** documentation is located in the `/docs/site/` directory (the pages themselves are in the `/docs/site/pages/` directory).
* The documentation inside the module is stored in the `docs` directory as markdown files. An example: `/modules/050-some-module/docs/README.md`. The names of files in the `docs` directory of a module can only be the following:
  * README.md — A description of the module.
  * CONFIGURATION.md — page with the module setting. The page content is generated automatically from the OpenAPI schema in the `openapi/config-values.yaml` file of the module. Typical content:
    
    ```text
    ---
    title: "Module name: configuration"
    ---
    
    <!-- SCHEMA -->
    ```
    
    Use one of the following placeholders:
    * `<!-- SCHEMA -->` — standard placeholder. Add a block with the information about bundles the modules includes in, information about *How to explicitly enable the module…*, and the module parameters.
    * `{% include module-bundle.liquid %}` — Adds a block with the information about bundles the modules includes in, and an information about *How to explicitly enable the module…*.
    * `{% include module-settings.liquid %}` — Adds a block with the parameters
  * CR.md
  * EXAMPLES.md
  * FAQ.md
  * USAGE.md
  * ADVANCED_USAGE.md
* Insert the YAML [front-matter](#front-matter-parameters) block. Otherwise, the file will not appear on the site.
* Put the `<!-- SCHEMA -->` placeholder in the appropriate place on the page in the CR.md (and CR_RU.md) file so that CRDs in the module's `crds` directory can be generated on the site.
* Put the `<!-- SCHEMA -->` placeholder in the appropriate place on the page in the docs/CONFIGURATION.md and docs/CONFIGURATION_RU.md files to post the OpenAPI specification data on the module configuration page.
* Note that all cross-references in the versioned documentation are **relative**.
  * Wrong: `[link](/module/020-two/configuration.html)`
  * Correct:
    * `[link](../../module/010-some-module/configuration.html)`
    * `[link](../010-some-module/configuration.html)`
    * `[link]({{ "/module/020-some-module/configuration.html" | true_relative_url }})` (the filter will make a relative link from an absolute one when rendering the site) - a universal, but cumbersome method.

### Front-matter block
The YAML [front-matter](https://jekyllrb.com/docs/front-matter/) block in the header of the MD or HTML file can contain the following data:
* `title` - The title of the document.
* `lang` - language of the document. Default — `en`. Set it, if the document is not written in English.
* `searchable` — whether to add a document to the search results on the site. Can be `false` or `true`. Default — `true`.
* `sitemap_include` — whether to add a document to the sitemap. Can be `false` or `true`. Default — `true`.

#### Related links in the Front-matter block

In the Front-matter block, you can specify related links that will be displayed on the page in the "Additional resources" block.

Example of specifying related links for pages from the DKP documentation (documents from the current repository):

```yaml
relatedLinks:
  - title: "Configuring the metrics collection and storage system"
    url: ./prometheus.html
  - title: "Integration settings"
    url: ./alerts-integrations.html
  - url: /modules/monitoring-kubernetes/
```

Example of specifying related links in the documentation of modules from source (the array of links `relatedLinks` is specified in `params`):

```yaml
params:
  relatedLinks:
    - title: "Configuring the metrics collection and storage system"
      url: ./prometheus.html
    - title: "Integration settings"
      url: ./alerts-integrations.html
    - url: /modules/monitoring-kubernetes/
```

The display of related links on the page works according to the following principle:

- If `url` is not specified, the link is not rendered in the list.
- If `title` is not specified, but `url` contains a link to the module documentation (the link starts with `/modules/`), the link text is formed from the word "Module" followed by the name of the module referenced by `url`. For example, for `url: /modules/monitoring-kubernetes/`, the link text will be "Module monitoring-kubernetes".
- If `title` is not specified, but `url` contains a link that does not refer to the module documentation, the link is not rendered in the list.

### OpenAPI specification

The `x-doc-` prefix in the parameter names is reserved in the OpenAPI specifications for rendering the documentation. Parameters with this prefix are only used for rendering the documentation and are not mandatory.
A list of `x-doc-` parameters:
- `x-doc-deprecated:` (boolean). It is used to indicate that the parameter is deprecated.
- `x-doc-required:` (boolean). It is used to indicate explicitly on the site if a particular parameter is mandatory or optional.
- `x-doc-default:` (arbitrary type). The default value to show on the site. It is helpful if you cannot specify the `default` parameter for some reason. The x-doc specification value must be of the same type as the target parameter, and it **cannot contain** markdown elements or arbitrary text (well, it can, but the rendering will be ugly). **Only** the value from the English version of the resource is used.
- `x-doc-d8Editions` (array of strings). Array of Deckhouse Kubernetes Platform editions the target parameter can be used with. E.g. `["se", "ee"]`. Legacy, and will be deprecated.
- `x-doc-example` (arbitrary type). Provides an example of the target parameter's value. If specified, it takes precedence over the `example` and `x-examples` parameters. The x-doc-example specification value can contain markdown elements or arbitrary text. **Only** the value from the English version of the resource is used. Use `x-doc-examples` for specifying an array of YAMLs.
- `x-doc-examples` (arbitrary type). Provides an ARRAY of examples of the target parameter's value. If specified, it takes precedence over the `example` and `x-examples` parameters.
- `x-doc-search` (string). Comma-separated search keywords. Are used in the search index on the site to search parameters better.
- `x-doc-skip` (boolean). If true, skip parameter for rendering.
- `x-doc-map-key-name` (string). Used to specify the name of an additional parameter (object key) when describing `additionalProperties`.
- `x-doc-pattern-name` (string). Used to specify the name of a pattern inside `pattrernProperties` object.

### Images

Images used in the module documentation are stored in the `/docs/documentation/images/<module-name>/` directory.

A link to an image file in the documentation is relative. An example: `![Image title](../../images/<module-name>/picture_name.png)`.

## Checking documentation

There are the following ways to check the documentation:
- [Use test or stage](#check-documentation-using-ci)
- [Run it locally](#running-a-site-with-the-documentation-locally)

### Check documentation using CI

- Set the label `deploy/web/test` or `deploy/web/stage` in you PR. 
- Once workflow finished, the documentation will be available here:
  - [test environment](https://deckhouse.test.flant.com/products/kubernetes-platform/documentation/v1/)
  - [stage environment](https://deckhouse.stage.flant.com/products/kubernetes-platform/documentation/v1/)

### Running a site with the documentation locally

Read [the instruction](https://github.com/deckhouse/deckhouse/blob/main/docs/site/README.md)...
