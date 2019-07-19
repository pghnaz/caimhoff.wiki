# Summary

The `minifyJS()` filter uses `fileToString()` and Mihai Bazon’s [uglify-es](https://github.com/mishoo/UglifyJS2/tree/harmony) module to optimize and load a JS file inline.

Code resides in `filters/minify-js.js` where there is more technical inline documentation.

# Use 

To use `minifyJS()` as a universal filter in 11ty, include the following in your `.eleventy.js` configuration file.

1. Install the `uglify-es` module used by `minifyJS()`

    ```cli
    ~$ npm install --save uglify-es
    ``` 

1. Require the `minifyJS` module (and `fileToString` if you don’t have another way to stringify the contents of a CSS file)
1. Pass 11ty’s `config` argument to `minifyJS()`

```js
// .eleventy.js

// Require the fileToString module
var fileToString = require('ELEVENTY_INPUT_DIR/filters/file-to-string') // e.g. './src/includes/filters/file-to-string'
var minifyJS = require('ELEVENTY_INPUT_DIR/filters/minify-js')

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  fileToString(eleventyConfig)
  minifyJS(eleventyConfig)

}
```

Then in a template, you can call `this.minifyJS()` wherever you can load an inline stylesheet.

```js
// layout.11ty.js

module.exports = function (data) {
  return `
<!DOCTYPE>
    <html>
      <head>
      …
      </head>
      <body>
         …
         <script>
          ${this.minifyJS(this.fileToString('/includes/assets/js/script.js'))} 
         </script>
      </body>
    </html>`
}
```