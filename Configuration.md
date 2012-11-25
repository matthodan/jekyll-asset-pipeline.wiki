[Jekyll Asset Pipeline](http://github.com/matthodan/jekyll-asset-pipeline) provides the following two configuration options that can be controlled by adding the following to the end of your project's "\_config.yml" file.

``` yaml
asset_pipeline:
  compress: true          # Default = true
  output_path: assets     # Default = assets
```

> *If you don't have a "\_config.yml" file, consider reading the [configuration section](https://github.com/mojombo/jekyll/wiki/Configuration) of the Jekyll documentation.*

> The "compress" setting tells Jekyll Asset Pipeline whether or not to compress the bundled assets.  It is useful to set this setting to "false" while you are debugging your site's JavaScript.  The "output\_path" setting defines where generated bundles should be saved within the "\_site" folder of your project.