# Summary

The `minifyCSS()` filter uses `fileToString()` and Jakub Pawlowicz’s clean-css module to optimize and load a CSS file inline.

Code resides in `filters/minify-css.js` where there is more technical inline documentation.

# Use 

Call `this.minifyCSS()` wherever you can load an inline stylesheet.

```js
// layout.11ty.js
module.exports = function (data) {
  return `
    <!DOCTYPE html>
    <html>
      <head>
        <style>
          ${this.minifyCSS(this.fileToString('/includes/assets/css/inline.css'))}
        </style>
      </head>
      <body>
      …
      </body>
  </html>
  `
}
```