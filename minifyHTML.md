# Summary

`minifyHTML()` is a particular kind of filter in 11ty called a transform. That is, it modifies a templates output rather than being called in a template file.

For simplicity, code resides in `filters/minify-html.js` where there is more technical inline documentation.

# Use 

To use `minifyHTML()` in 11ty, make sure you install Juriy Zaytsev’s [`html-minifier`](https://github.com/kangax/html-minifier) module:

```cli
~$ npm install --save-dev html-minifier
```