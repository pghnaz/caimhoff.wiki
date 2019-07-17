In order to use the C. A. Imhoff theme, you’ll need to have completed the following steps:

1. [Install Git](#accessing-the-command-line-and-using-git)
1. [Install Node.js](#install-nodejs)
1. [Install Eleventy](#install-eleventy)
1. [Install C. A. Imhoff as a Git submodule](https://github.com/pghnaz/caimhoff/wiki/_new#add-c-a-imhoff-theme-as-a-submodule)
1. [Configure site files](https://github.com/pghnaz/caimhoff/wiki/_new#configure-site-files)

## Accessing the command line and using Git

If you are a total beginner or could stand to brush up your skills, then [watch this four-video tutorial series by Brad Schiff](https://www.youtube.com/playlist?list=PLpcSpRrAaOarEpNz71TSfNVd0eQmsZSgN) explaining the basics of command line, Git, and GitHub.

You can read more in [Git’s official documentation](https://git-scm.com/).

## Install Node.js

The static site generator Eleventy runs inside a program called Node.js. If you do not already have Node installed on your computer, then [download and follow Node’s instructions for your operating system](https://nodejs.org/en/download/) for the latest long-term support (LTS) version.

## Install Eleventy

If you do not already have Eleventy installed, then follow [Eleventy’s “Getting Started” instructions](https://www.11ty.io/docs/getting-started/).

## Add C. A. Imhoff theme as a submodule

You can load the C. A. Imhoff theme inside any 11ty installation as a Git submodule with the following command. 

```cli
~$ git submodule add https://github.com/pghnaz/caimhoff.git ELEVENTY_INPUT_DIRECTORY
```

**NB, `ELEVENTY_INPUT_DIRECTORY` will be whatever your `input` is set to in `.eleventy.js` (by default, 11ty sets this as [`_includes/`](https://www.11ty.io/docs/config/#directory-for-includes), but with C. A. Imhoff it should be `src/includes/`)**

## Configure site files

Create a file named `src/data/site.json`. You can see an example of what this file should contain at [`pghnaz/pghnaz.org/src/data/site.json`](https://github.com/pghnaz/pghnaz.org/blob/master/src/data/site.json)