# Overview
The AutoComposer is built mainly using Browserify. RJ's webpage for it uses React and Stylus (for CSS).
The code is tested using Mocha, and documentation is generated through ESDoc. Currently, the test/build process is kinda manual, using NodeJS scripts in `package.json`.

# Building/Developing
Just clone this repo, and run two commands from the root directory when you need to build:
* `npm test`
* `npm run build-prod` (or `npm run build-dev` for debugging)

For testing, just use the web server of your choice to view the files in the `/doc` and `/dist` directories. RJ prefers `http-server` from NPM.
