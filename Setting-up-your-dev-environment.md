You will need to install the following build dependencies on your system below:

## Build Dependencies

- [Yarn](https://yarnpkg.com/en/)
- [Hugo](https://gohugo.io/)

Yarn is used to install the node packages such as webpack and lint. Hugo is used to build the site and view a demo of what the site will look like. These tools help streamline the javascript and css.

## Quick Setup

Once you install the above dependencies, do the following in a command-line terminal:

```
$ git clone https://github.com/UXSoc/jta-francesto/
$ cd jta-francesto
$ cd themes/hugo-jta-theme
$ yarn install
$ cd ../..
$ hugo server
```

Then open another terminal to run webpack. Go into the `hugo-jta-theme` folder:
```
$ cd jta-francesto/themes/hugo-jta-theme
$ yarn run watch
```

Keep both terminals running, then you're done. You can view the site on `localhost:1313`. You can open the project folder `jta-francesto` in your favorite IDE like WebStorm or a text editor like Sublime or Atom.

If you haven't dealt with using node packages to compile your front-end code, below is an adaptation of documentation written by [Jonathan Burns](https://github.com/jhburns) from UXSoc ChapmanU that explains it quite well:

## Compiling the javascript and scss files

`package.json` in `themes/hugo-jta-theme` has been configured with some helpers to simplify the build process for building the javascript and the scss files. The commands below will only work under a directory with a `package.json` file.

- `yarn run build`
  - will build from `src` to `public`
- `yarn run watch`
  - will build and watch for changes in `src`, but the webpack build has to be running in a separate command-line window for these changes to update

Building the scss and javascript will take in the contents inside `src` and output it to `public`. Look in the `package.json` file under scripts to see where the run commands wire to. For instance, `yarn run lint` will run `eslint` on the codebase.

```
  "scripts": {
    "lint": "eslint .",
    "install_hugo": "brew update && brew install hugo",
    "build": "webpack",
    "watch": "webpack --watch"
  },
```

With this setup, we can be able to write clean SCSS that complies to [rscss](http://rscss.io) standards and javascript that is automatically formatted with eslint rules.
  
To actually preview the site run `hugo server` from the root or the project folder (`/jta-francesto`). This folder should contain a `themes` folder. If everything runs correctly, something like this should appear in the terminal:

```
Built site for language en:
0 draft content
0 future content
0 expired content
7 regular pages created
30 other pages created
0 non-page files copied
12 paginator pages created
7 tags created
4 categories created
total in 35 ms
Watching for changes in /home/michaelpollind/project/nsu-website/{data,content,static,themes}
Serving pages from memory
Running in Fast Render Mode. For full rebuilds on change: hugo server --disableFastRender
Web Server is available at http://localhost:1313/ (bind address 127.0.0.1)
```


### Note

You will need to run both the `yarn` and `hugo` commands. To do this, open another tab in your current terminal or a new terminal. `yarn` will update the css and `hugo` should automatically update the website and react to the changes from webpack.

After running `hugo` and `yarn`, you will be able to view the website by going to `localhost:1313` on a web browser. Most of the files in the site can be ignored, the important files and directories to use are laid out here.

- `/themes/hugo-jta-theme/` is the main folder of interest
  - `/themes/hugo-jta-theme/layouts/partials/` is where your section of html to edit will be found
  - `/themes/hugo-jta-theme/src/sass/section/` is where your sass (css) file will be found
  - `/themes/hugo-jta-theme/static/` is where icons should be added
- `/static/img/` is where images should be added
- `config.toml` is where the actual info for the site is located.

Edit your section under `[params."your section name]` and reference this content with `.Site.Params."sub section name"."content name"` in the html partial file. Edit these files to change the website locally and they will be merged with the main branch when done. tomt changes the actual content (text, images etc.), html changes the elements, and sass (css) changes the layout and appearance of those elements.