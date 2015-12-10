# Let's build a React app with User Authentication.
----------------------------------------------------------------------------

So you've probably heard of this thing called [React][]. If you haven't, then let me summarize it for you:

**It's awesome and you should learn it.**

Not convinced? Take a moment and [read this](http://jlongster.com/Removing-User-Interface-Complexity,-or-Why-React-is-Awesome).

For all of you others that have already been made believers, let me start off and describe what we'll build and then how we'll build it. And why you should use our all new [Stormpath React SDK].

What will we be building with?

* [React][] - Allows us to compose incredibly simple yet powerful UIs.
* [ReactRouter][] - Allows us to easily navigate in our UI.
* [ES6] - Lets us finally have real JavaScript classes.
* [JSX] - It's HTML in JavaScript without having to concatenate strings.
* [Stormpath][] - Apparently there's no need to write boring user management APIs anymore \o/.
* [Bootstrap][] - Because your boss thinks you're an awesome designer.

Sure sounds delicious!

## Setting up our Project

So let's start by creating a new project directory and a `package.json`-file for it.

```
$ mkdir my-react-app
$ cd my-react-app
$ npm init --yes
```

Now let's install express and configure it to work with a Stormpath account.

```
$ npm install --save express express-stormpath
```

Now we need a server to host our application. So create a new file named `server.js` and put the content below in it:

```javascript
var express = require('express');
var stormpath = require('express-stormpath');

var app = express();

stormpath.init(app, {
  website: true
});

app.on('stormpath.ready', function () {
  app.listen(3000, 'localhost', function (err) {
    if (err) {
      return console.error(err);
    }
    console.log('Listening at http://localhost:3000');
  });
});
```

Awesome. Now let's hook that up to a Stormpath account by creating a new file named `stormpath.yml` with the following content in it. And yeah, you do need to replace those values in it with your own.

```yaml
client:
  apiKey:
    id: YOUR_API_KEY_ID
    secret: YOUR_API_KEY_SECRET
application:
  href: https://api.stormpath.com/v1/applications/XXXX <-- YOUR APP HREF
```

So far so good. So let's try this out by running `$ node server.js`. If everything is setup correctly then you should see:

```
Listening at http://localhost:3000
```

If you saw that message then that means that you've now successfully configured your server to talk with Stormpath and expose a REST API for us to use.

### Configuring Webpack

But before you get too excited. Close that server down and let's install webpack so that we can package all of our client-side scripts (we'll need this soon).

```
$ npm install --save webpack 
$ npm install --save-dev webpack-dev-middleware
```

Let's configure webpack a bit by creating a new file named `webpack.config.js` with the below content in it:

```javascript
var path = require('path');
var webpack = require('webpack');

module.exports = {
  entry: [
    './src/app'
  ],
  devtool: 'eval-source-map',
  output: {
    path: __dirname,
    filename: 'app.js',
    publicPath: '/js/'
  },
  module: {
    loaders: []
  }
};
```

In order to actually use webpack, we need to open up `server.js` and add the following lines to the top of it:

```
var webpack = require('webpack');
var config = require('./webpack.config');
```

Then immediately after the line `var app = express();` add the following:

```javascript
var compiler = webpack(config);

app.use(require('webpack-dev-middleware')(compiler, {
  noInfo: true,
  publicPath: config.output.publicPath
}));
```

### Configuring Babel

And wouldn't it be nice if we also while packing our scripts converted them from ES6 to ES5. Of course it would. So let's use Babel for that.

```
$ npm install --save babel-core babel-loader babel-plugin-react-transform babel-preset-es2015 \
  babel-preset-react babel-preset-stage-0 babel-runtime
```

Now we need to instruct Babel on how to compile our files, so create the file named `.babelrc` and add the following to it:

```json
{
  "presets": ["stage-0", "es2015", "react"]
}
```

Finally, in order to get Babel to work with webpack, we need to open up `webpack.config.js` again, and add an entry to the `module.loaders` array, as shown below:

```json
module: {
  loaders: [{
    test: /\.js$/,
    loaders: ['babel'],
    include: path.join(__dirname, 'src')
  }]
}
```

### Index.html and Bootstrap

Now, before getting our hands dirty with React, let's prepare a few things for our app. Create a new directory named `build`, then withing that, put a file named `index.html`.

```term
$ mkdir build
$ cd build
$ touch index.html
```

Then within `index.html`, put the following content:

```html
<!doctype html>
<!--[if lt IE 7]><html class="no-js lt-ie9 lt-ie8 lt-ie7"><![endif]-->
<!--[if IE 7]><html class="no-js lt-ie9 lt-ie8"><![endif]-->
<!--[if IE 8]><html class="no-js lt-ie9"><![endif]-->
<!--[if gt IE 8]><!-->
<html class="no-js"><!--<![endif]-->
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <base href="/">
    <title></title>
    <meta name="description" content="">
    <meta name="viewport" content="width=device-width">
    <link rel="stylesheet" href="/css/bootstrap.min.css" />
  </head>
  <body>
    <div id="app-container"></div>
    <script src="/js/app.js"></script>
  </body>
</html>
```

Also, under the `build` directory, let's create a new directory named `css` and [download Bootstrap](http://getbootstrap.com/getting-started/#download) to it. Name the file `bootstrap.min.css`.

```term
$ mkdir css
$ cd css
$ curl -O https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css
$ cd ... # return to /my-react-app
```

## Let's dig into React

Now when we have the skeleton for our app done, let's focus on React and actually buidling our app. So let's start by installing some dependencies:

```
$ npm install --save react react-dom react-router react-stormpath react-document-title history
```

We need a place to put our React files, so create a new directory named `src`, and then use that as your working directory.

```term
$ mkdir src
$ cd src
```

Now, let's start with the entry point of our app. This will be the place where we will setup our React application and its routing. So create a new file named `app.js` and put the following content in it:

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Router, IndexRoute, Route } from 'react-router';
import createBrowserHistory from 'history/lib/createBrowserHistory';

ReactDOM.render(
  <Router history={createBrowserHistory()}>
  </Router>,
  document.getElementById('app-container')
);
```

Okay, so now we have a foundation for our application. Let's go ahead and import the Stormpath SDK and some things we'll need in it.

```javascript
import ReactStormpath, { Router, LoginRoute, LogoutRoute, AuthenticatedRoute } from 'react-stormpath';
```

As you can see there's now two conflicting `Router` imports. Since `ReactStormpath.Router` extends from `ReactRouter.Router` we won't be needing that anymore. So go ahead and remove the `Router` import from `react-router`. Important: Leave the other ReactRouter imports, we'll be needing those later.

Now, let's initialize the Stormpath SDK. Add the following line right above `ReactDOM.render()`.

```javascript
ReactStormpath.init();
```

### The Master Page

That was easy. So let's setup the routes for our router. The router is what determines how we'll be able to navigate around in our application. So let's start by creating root Route. This will act as our "master page". I.e. all routes under this route will all share the same master component (header).

```html
<Router history={createBrowserHistory()}>
  <Route path='/' component={MasterPage}>
  </Route>
</Router>
```

As you can see, we have referenced `MasterPage`. Something that doesn't exist yet. So let's go ahead and create that in a new directory that we'll name `pages`. Also, while we're at this. Let's add it to a `index.js` file so that we can easily include it into our `app.js` file.

```term
$ mkdir pages
$ cd pages
$ touch MasterPage.js
$ echo "export MasterPage from './MasterPage'" > index.js
```

Now open up `app.js` and add the following import statement to it:

```javascript
import { MasterPage } from './pages';
```

After we've imported it, let's actually add some content to our master page. So open up `MasterPage.js` and add the following to it:

```html
import React from 'react';
import { Link } from 'react-router';
import { LoginLink } from 'react-stormpath';
import DocumentTitle from 'react-document-title';

import Header from './Header';

export default class MasterPage extends React.Component {
  render() {
    return (
      <DocumentTitle title='My React App'>
        <div className='MasterPage'>
          <Header />
          { this.props.children }
        </div>
      </DocumentTitle>
    );
  }
}
```

As you can see, we don't have a `Header` yet, so let's go and create a new file named `Header.js` with the following content:

```html
import React from 'react';
import { Link } from 'react-router';
import { LoginLink, NotAuthenticated } from 'react-stormpath';

export default class Header extends React.Component {
  render() {
    return (
      <nav className="navbar navbar-default navbar-static-top">
        <div className="container">
          <div id="navbar-collapse" className="collapse navbar-collapse">
            <ul className="nav navbar-nav">
              <li><Link to="/">Home</Link></li>
            </ul>
            <ul className="nav navbar-nav navbar-right">
              <NotAuthenticated>
                <li>
                  <LoginLink />
                </li>
              </NotAuthenticated>
            </ul>
          </div>
        </div>
      </nav>
    );
  }
}
```

### The Login Page

We now have an application that shows a header with a home and a login link. But we don't have any place to login yet. So let's create a new file named `LoginPage.js` and add it to our `index.js` file.

```term
$ touch LoginPage.js
$ echo "export LoginPage from './LoginPage'" >> index.js
```

Once we've done this, let's open up `LoginPage.js` and add some content to it:

```javascript
import React from 'react';
import DocumentTitle from 'react-document-title';
import { LoginForm } from 'react-stormpath';

export default class LoginPage extends React.Component {
  render() {
    return (
      <DocumentTitle title={`Login`}>
        <div className="container">
          <div className="row">
            <div className="col-xs-12">
              <h3>Login</h3>
              <hr />
            </div>
          </div>
          <LoginForm continueTo={this.props.continueTo} />
        </div>
      </DocumentTitle>
    );
  }
}
```

As you can see, what we've done is created a page in which we've rendered a `ReactStormpath.LoginForm` component. This is all we need in order for us to have a page with a form in which our users can login. Cool right?

But before we can use it, we need to open up `app.js` again and add a route for the page in our router. So inside of master page route, add a `ReactStormpath.LoginRoute` that references our new `LoginPage` component.

```html
<Route path='/' component={MasterPage}>
  <LoginRoute path='/login' component={LoginPage} />
</Route>
```

And in our import from `./pages`, add a reference to `LoginPage`, so that it looks like:

```javascript
import { MasterPage, LoginPage } from './pages';
```

[Stormpath]: http://
[React]: https://facebook.github.io/react/
[Bootstrap]: http://getbootstrap.com/
[ReactRouter]: https://github.com/rackt/react-router
[Stormpath React SDK]: https://github.com/stormpath/stormpath-sdk-react
[ES6]: https://babeljs.io/docs/learn-es2015/
[JSX]: https://babeljs.io/docs/plugins/transform-react-jsx/