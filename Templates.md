When [Jekyll Asset Pipeline](http://github.com/matthodan/jekyll-asset-pipeline) creates a bundle, it returns an HTML tag that points to the bundle.  This tag is either a "link" tag for CSS or a "script" tag for JavaScript.  Under most circumstances the default tags will suffice, but you may want to customize this output for special cases (e.g. if you want to add a CSS media attribute).

In the following example, we will override the default CSS link tag by adding a custom template that produces a link tag with a "media" attribute.

1. In the "jekyll\_asset\_pipeline.rb" file that we created in the "Getting Started" section, add the following code.

  ``` ruby
  module JekyllAssetPipeline
    class CssTagTemplate < JekyllAssetPipeline::Template
      def self.filetype
        '.css'
      end

      def html
        "<link href='/#{@path}/#{@filename}' rel='stylesheet' type='text/css' media='screen' />\n"
      end
    end
  end
  ```

  > *If you already added a compressor and/or a converter, you can include your template class alongside your compressor and/or converter within the same JekyllAssetPipeline module.*

  > The “self.filetype” method defines the type of bundle a template will target (either ".js" or ".css").  The “html” method is where the magic happens.  “@path” and "@filename" instance variables are available within the class and contain the path and filename of the generated bundle, respectively.  The template should return a string that contains an HTML tag pointing to the generated bundle via an "html" method.

2. Run the `jekyll` command to compile your site.

That is it!  Your asset pipeline used your template to generate an HTML "link" tag that includes a media attribute with the value "screen".  You can verify that this is the case by viewing the generated source within your project's "\_site" folder.