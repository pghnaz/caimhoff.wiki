# Summary

Include the `siteTagline()` shortcode to display the value for `tagline` in `src/data/site.json` (i.e., the mission statement or motto).

Code resides in `shortcodes/site-tagline.js` where there is more technical inline documentation.

# Use 

To use `siteTagline()` as a universal shortcode in 11ty, include the following in your `.eleventy.js` configuration file.

1. Require the `siteTagline` module
1. Pass 11ty’s `config` argument to `siteTagline()`

```js
// .eleventy.js

// Require the siteTagline module
var siteTagline = require('ELEVENTY_INPUT_DIR/shortcodes/site-tagline') // e.g. './src/includes/shortcodes/site-tagline'

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  siteTagline(eleventyConfig)

}
```

Then in a template, you can call `this.siteTagline()` wherever you can a string.

_Make sure to pass the `data` object as a parameter._

```js
// layout.11ty.js
module.exports = function (data) {
  return `
    <!DOCTYPE html>
    <html>
      <head>
      …
      </head>
      <body>
      …
        <footer>
          <p>${this.siteTagline(data)}</p>
        </footer>
      </body>
  </html>
  `
}
```