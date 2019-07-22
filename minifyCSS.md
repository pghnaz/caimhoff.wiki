# Summary

The `minifyCSS()` filter optimizes and loads a CSS file inline.

Code resides in `filters/minify-css.js` where there is more technical inline documentation.

# Use 

To use `minifyCSS()`, make sure you install Jakub Pawlowicz’s [`clean-css`](https://github.com/jakubpawlowicz/clean-css) module.

```cli
~$ npm install --save-dev clean-css
```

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