# Summary

Include the `titleTag()` shortcode to load the document title meta data in a layout.

Code resides in `shortcodes/title-tag.js` where there is more technical inline documentation.

# Use 

Call `this.titleTag()` wherever you can a string.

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