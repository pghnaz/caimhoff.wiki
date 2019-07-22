# Summary

The `minifyJS()` filter optimizes and loads a JavaScript file inline.

Code resides in `filters/minify-js.js` where there is more technical inline documentation.

# Use 

To use `minifyJS()` as a universal filter in 11ty, make sure you install Mihai Bazon’s [uglify-es](https://github.com/mishoo/UglifyJS2/tree/harmony) module.

```cli
~$ npm install --save uglify-es
``` 

Call `this.minifyJS()` wherever you can load an inline script.

```js
// layout.11ty.js

module.exports = function (data) {
  return `
<!DOCTYPE>
    <html>
      <head>
      …
      </head>
      <body>
         …
         <script>
          ${this.minifyJS(this.fileToString('/includes/assets/js/script.js'))} 
         </script>
      </body>
    </html>`
}
```