# Summary

Include the `headTag()` shortcode to load the `<head>` tag into an HTML document.

Code resides in `shortcodes/head-tag.js` where there is more technical inline documentation.

# Use 

To use `headTag()` as a universal shortcode in 11ty, include the following in your `.eleventy.js` configuration file.

1. Require the `headTag` module
1. Pass 11ty’s `config` argument to `headTag()`

```js
// .eleventy.js

// Require the titleTag module
var headTag = require('ELEVENTY_INPUT_DIR/shortcodes/head-tag') // e.g. './src/includes/shortcodes/head-tag'

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  headTag(eleventyConfig)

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
      ${this.headTag(data)}
      <body>
      …
      </body>
  </html>
  `
}
```