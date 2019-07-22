# Summary

The `arrayFromObject()` filter converts an object containing objects into an array of objects.

Code resides in `filters/array-from-object.js` where there is more technical inline documentation.

# Use 

In a template, call `${this.arrayFromObject(Array)}` wherever you can access an object.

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