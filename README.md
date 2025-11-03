# FE project setup basics

## NPM (Node Package Manager just like pip in python)

- initialize `package.json` using `npm init` or `npm init -y` to avoid questionare
  - It's just like `requirements.txt` in python packages
- `npm install [package_name]`install JS packages:
  - for example: `npm install moment`
  - `node_modules` folder will contain installed dependencies/modules
  - add the required package in html page using the following:
    `<script src="node_modules/moment/min/moment.min.js"></script>`

## node.js

- node.js is a JavaScript runtime designed to run on the server
- It enables you to run JS outside of browser
- Provides a mechanism to import JS modules just like packages are imported in other languages like python
  - In python, we do `from time import time`
- It's a server side language with access to computer's file system
- Using node.js, instead of using HTML tag `<script>` to load the module, we use a cleaner way which is
  `var moment = require('moment');`
- Allows you to run `.js` files in terminal using `node [file_name].js`
  - for example: `node index.js`

## module bundler

- Bundles all your JS (and assets like CSS/images) into one optimized file for the browser.
- `require` statement will throw an error because the browser has no access to the file system
- We need module bundler to scan through all `require` statements and replace them with actual contents of each required file

### Webpack

- It can be installed as npm package
- we also need the webpack cli
- Install both of these as development dependancy `npm install --save-dev webpack webpack-cli`
- Use `Webpack` from cli to find all `require` statements and collect the required file contents to `dist/main.js`
  - `./node_modules/.bin/webpack index.js --mode=development`

### Vite

- _Vite_ is most popular module bundler these days
