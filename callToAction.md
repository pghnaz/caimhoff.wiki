# Summary

Include the `callToAction()` shortcode to display a call-to-action link in a layout.

By default, this link and it’s text are defined in `src/data/site.json`. If you want to use a different call to action on a specific page, then you can include it in the [front matter](https://www.11ty.io/docs/data-frontmatter/) or a [template/directory data file](https://www.11ty.io/docs/data-template-dir/).

Code resides in `shortcodes/call-to-action.js` where there is more technical inline documentation.

# Use 

To use `callToAction()` as a universal shortcode in 11ty, include the following in your `.eleventy.js` configuration file.

1. Require the `callToAction` module
1. Pass 11ty’s `config` argument to `callToAction()`

```js
// .eleventy.js

// Require the callToAction module
var callToAction = require('ELEVENTY_INPUT_DIR/shortcodes/call-to-action') // e.g. './src/includes/shortcodes/call-to-action'

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  callToAction(eleventyConfig)

}
```

Then in a template, you can call `this.callToAction()` wherever you can a string.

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
        ${this.callToAction(data)}
      </body>
  </html>
  `
}
```

If you want to use a different call to action link or text than those defined in `src/data/site.json`, then you also need to include a `callToAction` object in your page front matter or in a template/directory data file.

### Front matter example (using YAML syntax)

```yaml
# index.md
---
callToAction:
  link: /landing-page/
  text: Do something incredibly inviting
---
```

### Directory data file example (using JSON syntax)

```json
{
  "callToAction": {
    "link": "/landing-page/",
    "text": "Do something incredibly inviting"
  }
}
```