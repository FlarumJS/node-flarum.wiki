# Installation

![FlarumJS Version](https://img.shields.io/github/tag/FlarumJS/node-flarum.svg)
![FlarumJS Build](https://img.shields.io/travis/FlarumJS/node-flarum/master.svg)
![FlarumJS Docs](http://inch-ci.org/github/FlarumJS/node-flarum.svg?branch=master)
![FlarumJS Issues](https://img.shields.io/github/issues-raw/flarumjs/node-flarum.svg)
<!-- ![FlarumJS Downloads](https://img.shields.io/npm/dm/node-flarum.svg) -->

---

### What you need
To install and use FlarumJS, you need [NodeJS](http://nodejs.org) and [NPM](http://npmjs.org) installed.
* NodeJS: http://nodejs.org
* NPM: http://npm.org
* MongoDB Database: You will need a MongoDB database. I recommend [mLab](https://mlab.com) because it is free and they give you 500MB
* Happiness, confidence, and, above all, typing skills :stuck_out_tongue_winking_eye: 

### Preparation
Navigate into a directory via the command line / terminal.
If you don't know how to get the terminal:
- **Mac OS X**: Search Terminal in Applications, it is located in _Applications > Utilities_
- **Windows**: Either search for _cmd_ in app list, or use a 3rd party terminal for windows
- **Linux**: Open the terminal... yeah

Create an `index.js` file, but leave it empty for now.
All these commands must be executed in the folder where you want to have FlarumJS installed.

### Install FlarumJS

```shell
npm install git+https://github.com/FlarumJS/node-flarum.git --save
```

We will also install other dependencies, but that depends if you are either using `HTTP` or `ExpressJS`. If you are not sure, I recommend [express](http://expressjs.com).

### Usage

##### HTTP

Install first the dependencies by executing
```shell
npm install connect connect-hopeful-body-parser --save
```

Example `index.js`:

```node
var http = require('http');
var connect = require('connect');
var bodyParser = require('connect-hopeful-body-parser');

var flarum = require('node-flarum');

var app = connect();

app.use(bodyParser());
app.use(flarum); // you can only use flarum with HTTP in root

http.createServer(app).listen(8080, function () {
   console.log('FlarumJS running on port 8080!');
});
```

##### Express

Install dependencies first by executing
```shell
npm install express --save
```

Example `index.js`:

```node
var flarum = require('node-flarum');

var express = require('express');
var app = express();

// Other stuff

// CHOOSE #1 or #2!!! If you don't know, use the 2nd one!
app.use('/forum', flarum) // This will execute flarum on the "/forum" path
app.use(flarum)           // This will execute flarum on the root path

app.listen(8080, function () {
  console.log('Express server listening on port 8080!');
});
```

### Start FlarumJS

To start FlarumJS follow the following steps:

1. Run `DEBUG=flarum:* node index.js` in the terminal.
     (We are using `DEBUG=flarum:*` so if any errors come up during installation of the forum, you will know when it happened)

> If you receive an error that includes something like `Error: listen EADDRINUSE :::8080`, make sure no other processes are being run in the 8080 port, otherwise change the port in your index.js


> If you receive an error saying something like `unable to write directory flarum` or so, try to do `chmod -R 0775 flarum` and press Ctrl-C on your keyboard to stop the node process. Then do 1 again. If it fails again

>     1. Create a folder called `flarum` if it doesn't already exist

>     2. Create a file called `config.json` if it doesn't already exist

>     3. Replace `config.json`'s content with `{}`

>     4. Finish the process by doing `Ctrl+C`.

>     5. Try #1 once more


If everything works, go to http://localhost:8080 (or whatever other port if you had to change it) and you will see an **Install Flarum** page.

---

### Configuring FlarumJS

Now that you have the **Install Flarum** page in front of you, go ahead and type in:

| Field | What |
| ----- | ----- |
| Forum Title | Your forum's title |
| **MongoDB Host** | Your MongoDB database's host. IMPORTANT: remember to include the port |
| **MongoDB Database** | Your MongoDB database's name |
| **MongoDB Username** | Your MongoDB database's username. If it doesn't have authentication, leave this blank |
| **MongoDB Password** | Your MongoDb database's password. If it doesn't have authentication, leave this blank |
| **Admin Username** | Admin's username. Admin as in forum's administrator |
| **Admin Email** | Admin's email |
| **Admin Password** | Admin's password |

Now click **Install Flarum**.
> If it takes more than 10s, or it gives you `undefined` error, or a weird error, please look at the terminal window, and see how many **`flarum:install`** you see, and the last one you see will be the last thing it did right before it failed.

If everything worked...

---

:tada::tada::tada::tada::tada::tada::tada::tada::tada:

:balloon::balloon: CONGRATS!! :balloon::balloon:

:tada::tada::tada::tada::tada::tada::tada::tada::tada:


You have installed FlarumJS successfully!!! (hopefully!)