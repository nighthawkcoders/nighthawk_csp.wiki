# Student BOF review.  
## Layout and Design Manager is responsible.

## Review Jinja2 and Layouts
* [Bootstrap Starter Template](https://getbootstrap.com/docs/5.0/getting-started/introduction/#starter-template)
* [Society layout.html](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/templates/layout.html)
* [head, style, script, body](https://padlet.com/jmortensen7/weblayout)
* [Society templates](https://github.com/nighthawkcoders/nighthawk_csp/tree/master/templates)
* [Society statics](https://github.com/nighthawkcoders/nighthawk_csp/tree/master/static)

## Benefits to Blueprint, [Society algorithms](https://github.com/nighthawkcoders/nighthawk_csp/tree/master/algorithm)
* The focus is to organizing your files in Python.  
* A benefit is on grouping py, statics, templates into a local structure and establish clear directory of ownership
* Helps to avoid merge conflicts
* Logical means of accessing Functions and Statics with url_for, avoids path confusions

## Review understanding of Bootstrap
* Establishing consistent style across HTML, review [starter templates](https://github.com/nighthawkcoders/nighthawk_csp/tree/master/starter/templates/starter)
* Bootstrap has it all:  [Containers, Grids , Cards,  Navbars etc](https://getbootstrap.com/docs/5.0/layout/containers/)

## Dark Mode Example
* Objective is to preserve session properties
* Requires Light and Dark design considerations for each page, [review "Starters" runtime menu](https://csp.nighthawkcodingsociety.com/)
* Introduction to Sassy CSS (SCCS), used to support Dark Mode color actions, [custom.sccs](https://github.com/nighthawkcoders/nighthawk_csp/tree/master/static/scss)
* HTML usage of Bootstrap Colors [joke.html](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/starter/templates/starter/joke.html)
* [Local storage and Java Script](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/javascript/navbar.js)

## Sassy CSS Installation Requirements
### Install [node.js](https://nodejs.org/en/)
### From Terminal in IntelliJ
* npm install -g sass
* npm install --global less
* npm install bootstrap

### In .gitignore add lines
* node_modules
* /node_modules/.package-lock.json
* /package.json
* /package-lock.json

### In IntelliJ Plugins add "File Watcher"
### In IntelliJ Settings Tools-File-Watcher. configure SCSS
