# Summary

The `fileToString()` filter converts an entire file’s contents to a single line of text.

Code resides in `filters/file-to-string.js` where there is more technical inline documentation.

# Use 

To use `fileToString()` as a universal filter in 11ty, include the following in your `.eleventy.js` configuration file.

1. Require the `fileToString` module
2. Pass 11ty’s `config` argument 

```js
// .eleventy.js

// Require the fileToString module
var fileToString = require('ELEVENTY_INPUT_DIR/filters/file-to-string') // e.g. './src/includes/filters/file-to-string'

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  fileToString(eleventyConfig)

}