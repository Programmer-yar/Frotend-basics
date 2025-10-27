# React & npm
## NPM (Node Package Manager just like pip in python)
- initialize `package.json` using `npm init`
    - It's just like `requirements.txt` in python packages
- `npm install [package_name] --save`install JS packages:
    - for example: `npm install moment --save`
    - `node_modules` folder will contain installed dependencies/modules
    - add the required package in html page using the following:
        `<script src="node_modules/moment/min/moment.min.js"></script>`
- *node.js*:
    - node.js is a JavaScript runtime designed to run on the server
    - Provides a mechanism to import JS modules just like packages are imported in other languages like python
        - In python, we do `from time import time`
    - It's a server side language with access to computer's file system
    - Using node.js, instead of using HTML tag `<script>` to load the module, we use a cleaner way which is `var moment = require('moment');`