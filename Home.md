# C. A. Imhoff

The Rev. C. A. Imhoff served as the second district superintendent for the [Pittsburgh District Church of the Nazarene](https://pghnaz.org/) from 1909 to 1912.

This theme is for use with the static site generator [Eleventy](https://www.11ty.io/).

The repository is specifically designed to be loaded as a [Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) inside a site’s [includes directory](https://www.11ty.io/docs/config/#directory-for-includes) (e.g., `/src/includes/` in [pghnaz](https://github.com/pghnaz) projects).

## Template Language

This theme is written entirely in semantic HTML, native CSS, and vanilla JavaScript.

All template files are written either as [Eleventy JavaScript templates](https://www.11ty.io/docs/languages/javascript/) or [JavaScript functions](https://www.11ty.io/docs/languages/javascript/#javascript-template-functions). (See the [coding standards in the pghnaz.org wiki](https://github.com/pghnaz/pghnaz.org/wiki/Coding-Standards%E2%80%94JavaScript)). This repository does not utilize any of Eleventy’s other supported template languages.

## Included in this repository

This repository contains the following items that are common to the root site and subdomains for the [Pittsburgh District Church of the Nazarene](https://github.com/pghnaz).

* [Layouts](https://www.11ty.io/docs/templates/)
* [Universal Filters](https://www.11ty.io/docs/filters/#universal-filters)
* [Universal Shortcodes](https://www.11ty.io/docs/shortcodes/#universal-shortcodes)
* Other [JavaScript functions](https://www.11ty.io/docs/languages/javascript/#javascript-template-functions)
* CSS
* Client-side JavaScript
* Other static assets

Filters, shortcodes, and other JavaScript functions defined in this repository must be imported into the [Eleventy configuration file](https://www.11ty.io/docs/config/) (`.eleventy.js`) for a given site. These functions must also pass the Eleventy `config` argument as a parameter. For example:

```js
// .eleventy.js
var socialMeta = require('./src/includes/shortcodes/social-meta')

/**
 * Eleventy’s configuration module.
 * @module .eleventy
 * @param {Object} eleventyConfig - 11ty’s config argument.
 * @return {object} {} - 11ty’s optional Config object.
 * @see {@link https://www.11ty.io/docs/config/ 11ty docs}
 */
module.exports = function (eleventyConfig) {

    /*
     * Function calls to included shortcodes
     */
    socialMeta(eleventyConfig)

}
```

## NOT included in this repository

Any layouts, filters, shortcodes, or other template functions that reference site-specific [Eleventy collections](https://www.11ty.io/docs/collections/) or [data](https://www.11ty.io/docs/data/) sets should be defined in the Eleventy configuration file for that site.