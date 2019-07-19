# Summary

The `arrayFromObject()` filter converts an object containing objects into an array of objects.

Code resides in `filters/array-from-object.js` where there is more technical inline documentation.

# Use 

To use `arrayFromObject()` as a universal filter in 11ty, include the following in your `.eleventy.js` configuration file.

1. Require the `arrayFromObject` module
2. Pass 11ty’s `config` argument 

```js
// .eleventy.js

// Require the arrayFromObject module
var fileToString = require('ELEVENTY_INPUT_DIR/filters/array-from-object') // e.g. './src/includes/filters/array-from-object'

module.exports = function (eleventyConfig) {
  
  // Pass 11ty’s config argument
  arrayFromObject(eleventyConfig)

}
```

Then pass `${this.arrayFromObject(Array)` wherever you can access an object.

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
          ${this.arrayFromObject(data.DIRECTORY)} 
         </script>
      </body>
    </html>`
}
```