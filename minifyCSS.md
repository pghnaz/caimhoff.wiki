# Summary

The `minifyCSS()` filter uses `fileToString()` and Jakub Pawlowicz’s clean-css module to optimize and load a CSS file inline.

Code resides in `filters/minify-css.js` where there is more technical inline documentation.

# Use 

To use `minifyCSS()` as a universal filter in 11ty, include the following in your `.eleventy.js` configuration file.

1. Install the `clean-css` module used by `minifyCSS()`

    ```cli
    ~$ npm install --save-dev clean-css
    ``` 

1. Require the `minifyCSS` module (and `fileToString` if you don’t have another way to stringify the contents of a CSS file)
1. Pass 11ty’s `config` argument to `minifyCSS()`

```js
// .eleventy.js

// Require the fileToString module
var fileToString = require('ELEVENTY_INPUT_DIR/filters/file-to-string') // e.g. './src/includes/filters/file-to-string'
var minifyCSS = require('ELEVENTY_INPUT_DIR/filters/minify-css')

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  fileToString(eleventyConfig)
  minifyCSS(eleventyConfig)

}
```

Then in a template, you can call `this.minifyCSS()` wherever you can load an inline stylesheet.

```js
// layout.11ty.js
module.exports = function (data) {
  return `
    <!DOCTYPE html>
    <html>
      <head>
        <style>
          ${this.minifyCSS(this.fileToString('/includes/assets/css/inline.css'))}
        </style>
      </head>
      <body>
      …
      </body>
  </html>
  `
}
```