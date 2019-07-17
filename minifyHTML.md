# Summary

`minifyHTML()` is a particular kind of filter in 11ty called a transform. That is, it modifies a templates output rather than being called in a template file.

For simplicity, code resides in `filters/minify-html.js` where there is more technical inline documentation.

# Use 

To use `minifyHTML()` in 11ty, include the following in your `.eleventy.js` configuration file. It will automatically minify your HTML output files.

1. Install the `html-minifier` module used by `minifyHTML()`

    ```cli
    ~$ npm install --save-dev html-minifier
    ```

1. Require the `minifyHTML` module
1. Pass 11ty’s `config` argument to `minifyHTML()`

```js
// .eleventy.js

// Require the fileToString module
var minifyHTML = require('ELEVENTY_INPUT_DIR/filters/minify-html') // e.g. './src/includes/filters/minify-html'

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  minifyHTML(eleventyConfig)

}
```