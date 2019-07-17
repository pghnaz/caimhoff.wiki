# Summary

Include the `titleTag()` shortcode to load the document title meta data in a layout.

Code resides in `shortcodes/title-tag.js` where there is more technical inline documentation.

# Use 

To use `titleTag()` as a universal shortcode in 11ty, include the following in your `.eleventy.js` configuration file.

1. Require the `titleTag` module
1. Pass 11ty’s `config` argument to `titleTag()`

```js
// .eleventy.js

// Require the titleTag module
var titleTag = require('ELEVENTY_INPUT_DIR/shortcodes/title-tag') // e.g. './src/includes/shortcodes/title-tag'

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  titleTag(eleventyConfig)

}
```

Then in a template, you can call `this.titleTag()` wherever you can a string.

_Make sure to pass the `data` object as a parameter._

```js
// layout.11ty.js
module.exports = function (data) {
  return `
    <!DOCTYPE html>
    <html>
      <head>
        ${this.titleTag(data)}
      </head>
      <body>
      …
      </body>
  </html>
  `
}
```