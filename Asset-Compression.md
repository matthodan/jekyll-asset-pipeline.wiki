Asset compression allows us to decrease the size of our assets and increase the speed of our site.  One of [Jekyll Asset Pipeline](https://github.com/matthodan/jekyll-asset-pipeline)'s key strengths is that it works with __any__ compression library that has a ruby wrapper.  Adding asset compression is straightforward, but requires a small amount of additional code.

In the following example, we will add a compressor that uses Yahoo's YUI Compressor to compress our CSS and JavaScript assets.

### Yahoo's YUI Compressor

1. In the "jekyll\_asset\_pipeline.rb" file that we created in the "Getting Started" section, add the following code to the end of the file (i.e. after the "require" statement).

    ``` ruby
    module JekyllAssetPipeline
      class CssCompressor < JekyllAssetPipeline::Compressor
        require 'yui/compressor'

        def self.filetype
          '.css'
        end

        def compress
          return YUI::CssCompressor.new.compress(@content)
        end
      end

      class JavaScriptCompressor < JekyllAssetPipeline::Compressor
        require 'yui/compressor'

        def self.filetype
          '.js'
        end

        def compress
          return YUI::JavaScriptCompressor.new(munge: true).compress(@content)
        end
      end
    end
    ```

  > The above code adds a CSS and a JavaScript compressor.  You can name a compressor anything as long as it inherits from "JekyllAssetPipeline::Compressor".  The "self.filetype" method defines the type of asset a compressor will process (either '.js' or '.css').  The "compress" method is where the magic happens.  A "@content" instance variable that contains the raw content of our bundle is made available within the compressor.  The compressor should process this content and return the processed content (as a string) via a "compress" method.

2. If you haven't already, you should now install any dependencies that are required by your compressor.  In our case, we need to install the "yui-compressor" gem.

  ``` ruby
  gem install yui-compressor
  ```

  > *If you are using [Bundler](http://gembundler.com/) to manage your project's gems, you can just add "yui-compressor" to your Gemfile and run `bundle install`.*

3. Run the `jekyll` command to compile your site.

That is it!  Your asset pipeline has compressed your CSS and JavaScript assets.  You can verify that this is the case by looking at the contents of the bundles generated in the "\_site/assets" folder of your project.

### Google's Closure Compiler

You probably get the gist of how compressors work, but I thought I'd add an example of a Google Closure Compiler compressor for quick reference.

``` ruby
class JavaScriptCompressor < JekyllAssetPipeline::Compressor
  require 'closure-compiler'

  def self.filetype
    '.js'
  end

  def compress
    return Closure::Compiler.new.compile(@content)
  end
end
```
> *Don't forget to install the "closure-compiler" gem before you run the `jekyll` command since the above compressor requires the "closure-compiler" library as a dependency.*