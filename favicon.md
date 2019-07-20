# Summary

Include the `favicon()` shortcode to load the proper favicon for a user’s device from `favicons/` in the project root directory.

`favicon()` uses code and images prepared with https://realfavicongenerator.net/.

Code resides in `shortcodes/favicon.js` where there is more technical inline documentation.

# Use 

To use `favicon()` as a universal shortcode in 11ty, include the following in your `.eleventy.js` configuration file.

1. Require the `favicon` module
1. Pass 11ty’s `config` argument to `favicon()`

```js
// .eleventy.js

// Require the favicon module
var siteTagline = require('ELEVENTY_INPUT_DIR/shortcodes/site-tagline') // e.g. './src/includes/shortcodes/favicon'

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  favicon(eleventyConfig)

}
```

Then in a template, you can call `this.favicon()` wherever you can a string.

_Make sure to pass the `data` object as a parameter._

```js
// layout.11ty.js
module.exports = function (data) {
  return `
    <!DOCTYPE html>
    <html>
      <head>
        ${this.favicon()}
      </head>
      <body>
      …
      </body>
  </html>
  `
}
```