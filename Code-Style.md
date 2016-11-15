The project code style is based on [standardjs][url_standardjs] code style.

I chose this code style base because I agree with a lot of its rules. However, I changed eslint config file to make it fit my preferences.

`no-multi-spaces`: This rules is OK but I want to be able to align the `=` in variable declaration to improve readability.

    const express   = require('express')
    const router    = require('./libs/routers/router.js')
    const configure = require('./libs/config.js')
    const app       = express()

`space-before-function-paren`: This is the only rule I disagree with. I can't stand the vision of a space before function parentethis.

    function indexAction(req, res) {} // ok
    function indexAction (req, res) {} // puke

[url_standardjs]: http://standardjs.com
