[Jekyll Asset Pipeline](http://github.com/matthodan/jekyll-asset-pipeline) is extremely easy to add to your [Jekyll](http://github.com/mojombo/jekyll) project and has no incremental dependancies beyond those required by Jekyll.  Once you have a basic Jekyll site up and running, follow the steps below to install and configure Jekyll Asset Pipeline.

1. Install the "jekyll-asset-pipeline" gem via [Rubygems](http://rubygems.org/).

  ``` bash
  gem install jekyll-asset-pipeline
  ```

  > *If you are using [Bundler](http://gembundler.com/) to manage your project's gems, you can just add "jekyll-asset-pipeline" to your Gemfile and run `bundle install`.*

2. Add a "\_plugins" folder to your project if you do not already have one.  Within the "\_plugins" folder, add a file named "jekyll\_asset\_pipeline.rb" with the following require statement as its contents.

  ``` ruby
  require 'jekyll_asset_pipeline'
  ```

3. Move your assets into a Jekyll ignored folder (i.e. a folder that begins with an underscore "\_") so that Jekyll won't include these raw assets in the site output.  I recommend using an "\_assets" folder to hold your site's assets.

4. Add the following [Liquid](http://liquidmarkup.org/) blocks to your site's HTML "head" section.  These blocks will be converted into HTML "link" and "script" tags that point to bundled assets.  Within each block is a manifest of assets to include in the bundle.  Assets are included in the same order that they are listed in the manifest.  Replace the "foo" and "bar" assets with your site's assets.  Name the bundle by including a string after the opening tag.  We've named our bundles "global" in the below example.

  ``` html
  {% css_asset_tag global %}
  - /_assets/foo.css
  - /_assets/bar.css
  {% endcss_asset_tag %}

  {% javascript_asset_tag global %}
  - /_assets/foo.js
  - /_assets/bar.js
  {% endjavascript_asset_tag %}
  ```
  > *Asset manifests must be formatted as YAML arrays and include full paths to each asset from the root of the project.*

5. Run the `jekyll` command to compile your site.  You should see an output that includes the following Jekyll Asset Pipeline status messages.

  ``` bash
  Asset Pipeline: Compiling bundle... compiled 'global-md5hash.css'.
  Asset Pipeline: Compiling bundle... compiled 'global-md5hash.js'.
  ```

  > *If you do not see these messages, check that you have __not__ set Jekyll's "safe" option to "true" in your site's "_config.yml".  If the "safe" option is set to "true", Jekyll will not run plugins.*

That is it!  You should now have bundled assets.  Look in the "_site" folder of your project for an "assets" folder that contains the bundled assets.  HTML tags that point to these assets have been placed in the HTML output where you included the Liquid blocks.

You may notice that your assets have not been converted or compressed.  Read more about adding [converters](http://github.com/matthodan/jekyll-asset-pipeline/wiki/Asset-Preprocessing) and [compressors](http://github.com/matthodan/jekyll-asset-pipeline/wiki/Asset-Compression).