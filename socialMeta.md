# Summary

Include the `socialMeta()` shortcode to load [social media metadata](https://css-tricks.com/essential-meta-tags-social-media/) into the document `<head>`.

Code resides in `shortcodes/social-meta.js` where there is more technical inline documentation.

# Use 

Call `this.socialMeta()` inside the `<head>` of any template.

_Make sure to pass the `data` object as a parameter._

```js
// layout.11ty.js
module.exports = function (data) {
  return `
    <!DOCTYPE html>
    <html>
      <head>
        ${this.socialMeta(data)}
      </head>
      <body>
      …
      </body>
  </html>
  `
}
```