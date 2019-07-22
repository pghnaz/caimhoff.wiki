# Summary

Include the `editThisPage()` shortcode to display a link to edit that page in the source code repository (e.g., GitHub).

This link goes to the link value of `repository` in `src/data/site.json`.

Code resides in `shortcodes/edit-this-page.js` where there is more technical inline documentation.

# Use 

Call `this.editThisPage()` wherever you can a string.

_Make sure to pass the `data` object as a parameter._ You may also pass an optional string to replace the default “Edit this page” link text.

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
                ${this.editThisPage(data, 'Help us improve this page')}
      </body>
  </html>
  `
}
```