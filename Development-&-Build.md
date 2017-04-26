# Overview
The AutoComposer is built mainly using Browserify. RJ's webpage for it uses React and Stylus (for CSS).
The code is tested using Mocha, and documentation is generated through ESDoc. Currently, the test/build process is kinda manual, using NodeJS scripts in `package.json`.

# Building/Developing
Just clone this repo, and run:
* `npm run build-public` when you need to build.
* `npm test` will run the test cases.

For in-browser testing, just use a web server of your choice to view the files in the `public/` director. `http-server` is a pretty easy to use.