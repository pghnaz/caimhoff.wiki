# Summary

Include the `socialMeta()` shortcode to load [social media metadata](https://css-tricks.com/essential-meta-tags-social-media/) into the document `<head>`.

Code resides in `shortcodes/social-meta.js` where there is more technical inline documentation.

# Use 

To use `socialMeta()` as a universal shortcode in 11ty, include the following in your `.eleventy.js` configuration file.

1. Require the `socialMeta` module
1. Pass 11ty’s `config` argument to `socialMeta()`

```js
// .eleventy.js

// Require the socialMeta module
var socialMeta = require('ELEVENTY_INPUT_DIR/shortcodes/social-meta') // e.g. './src/includes/shortcodes/social-meta'

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  socialMeta(eleventyConfig)

}
```

Then in a template, you can call `this.socialMeta()` wherever you can a string.

_Make sure to pass the `data` object as a parameter._

```js
// layout.11ty.js
module.exports = function (data) {
  return `
    <!DOCTYPE html>
    <html>
      <head>
        ${this.socialMeta(data)}
      </head>
      <body>
      …
      </body>
  </html>
  `
}
```