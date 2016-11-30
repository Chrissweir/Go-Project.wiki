# Bootstrap User Guide 
##### Bootstrap is a sleek, intuitive, and powerful front-end framework for faster and easier web development.
  - Bootstrap is a free front-end framework for faster and easier web development
  - Bootstrap includes HTML and CSS based design templates for typography, forms, buttons, tables, navigation, modals, image carousels and many other, as well as optional JavaScript plugins
  - Bootstrap also gives you the ability to easily create responsive designs
  

## Downloading Bootstrap

Bootstrap can be downloaded at http://getbootstrap.com/ however, we decided to import Bootstrap into our project like so:

For the stylesheet:
```js
<link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" rel="stylesheet">
```
    
For JS:
```js
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js" type="text/javascript"></script>
```

#### Once you’ve downloaded and unpacked the compiled version of Bootstrap, you should see something like this in the following structure in the downloaded folder.

    bootstrap/
    ├── css/
    │   ├── bootstrap.css
    │   ├── bootstrap.min.css
    │   ├── bootstrap-theme.css
    │   └── bootstrap-theme.min.css
    ├── js/
         ├── bootstrap.js
         └── bootstrap.min.js



## Installation with npm
### You can also install Bootstrap using npm:
>$ npm install bootstrap@3

require('bootstrap') will load all of Bootstrap's jQuery plugins onto the jQuery object. The bootstrap module itself does not export anything. You can manually load Bootstrap's jQuery plugins individually by loading the /js/*.js files under the package's top-level directory.

Bootstrap's package.json contains some additional metadata under the following keys:
 - less - path to Bootstrap's main Less source file
 - style - path to Bootstrap's non-minified CSS that's been precompiled using the default settings (no customization)

A bootstrap file prepares your application to run, by configuring and loading some things (include path, autoloaders, etc).


## Documentation
Bootstrap's documentation, included in this repo in the root directory, is built with Jekyll and publicly hosted on GitHub Pages at https://getbootstrap.com. The docs may also be run locally.

### Running documentation locally
    1.Run through the tooling setup to install Jekyll (the site builder) and other Ruby dependencies with bundle install.
    2.Run grunt (or a specific set of Grunt tasks) to rebuild distributed CSS and JavaScript files, as well as our docs assets.
    3.From the root /bootstrap directory, run bundle exec jekyll serve in the command line.
    4.Open http://localhost:9001 in your browser
    
Learn more about using Jekyll by reading its documentation at [jekyll](https://jekyllrb.com/).



