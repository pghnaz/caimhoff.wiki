# Summary

Include the `favicon()` shortcode to load the proper favicon for a user’s device from `favicons/` in the project root directory.

`favicon()` uses code and images prepared with https://realfavicongenerator.net/.

Code resides in `shortcodes/favicon.js` where there is more technical inline documentation.

# Use 

Call `this.favicon()` wherever you can a string.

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