# Summary

Include the `headTag()` shortcode to load the `<head>` tag into an HTML document.

Code resides in `shortcodes/head-tag.js` where there is more technical inline documentation.

# Use 

Can call `this.headTag()` inside any template after the opening `<html>` but before the opening `<body>`.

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