# Libraries
## App
* [React.js](https://facebook.github.io/react/)
  * React is a library for making dynamic front-end components painless to create.
    * Lets you declare how components will be drawn at anytime based on their state
    * Components refresh automatically and efficiently as data changes
    * Comprised of 'components' -- classes that extend the React Component Class
  * The app was created with [`create-react-app`](https://github.com/facebook/create-react-app)
* [Flux](https://facebook.github.io/flux/docs/in-depth-overview.html#content)
  * Flux is a library for painless, easy to understand, and efficient data flow through the app.
    * It enforces unidirectional data flow and keeps app state in reusable stores.
    * ![Flux1](pics/flux1.png)
    * Dispatcher dispatches **actions** -> **stores** respond to the actions -> **views** dynamically refresh -> views can trigger the dispatcher to dispatch actions
    * ![Flux2](pics/flux2.png)
  ![React and Flux](pics/reactflux.png)
* [Material-ui](https://material-ui.com/)
  * Front-end components library from google, we can use most of our UI components and color themes from there
* [react-router-dom](https://reacttraining.com/react-router/web/guides/basic-components)
  * Handles dynamic routing through our app

## API
* [Express.js](https://expressjs.com/)
  * Web framework for Node.js and forms the API
* [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
  * I think we will learn AJAX in lecture but come on it's 2019

### Other useful things
* [React DnD](http://react-dnd.github.io/react-dnd/)
  * [More guides](http://react-dnd.github.io/react-dnd/about)
  * Utility library for simplifying drag-n-drop operations in React
* [Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

# Development
## Installation / First time setup
* Clone the repo
* You need to install [node package manager (npm)](https://www.npmjs.com/get-npm) in order to build the app
  * `cd` to the app directory, run `npm install`. This downloads and installs all the packages listed in `packages.json` (which we need for the project). This might take a few minutes.
  * Once all the packages are installed, run `npm start` to build the app. It should open in your browser!
## Code style
* Use the standard.js style https://standardjs.com
  * no semicolons anywhere
  * indents are 2 spaces
* If you [synced my settings](https://github.com/csc309-winter-2019/team38/wiki/Sync-atom-settings) from the note I made, you should automatically have a standardjs linter set up which will automatically format your code
* We use ES6 syntax where appropriate (let/const, classes, arrow functions etc)
  * [ES6 Features](https://github.com/lukehoban/es6features)
  * [ES6 Cheatsheet (Highly recommended)](https://github.com/mbeaudru/modern-js-cheatsheet)
## Git-flow
* We use the git-flow model for our development. New features are developed in feature branches and are merged back into `dev` branch using pull requests. Pull requests are subject to peer review before merging.
* https://datasift.github.io/gitflow/IntroducingGitFlow.html
## Editors
* Generally use [Atom](https://atom.io/)
* If you're using Atom to develop, some plugins we use to make linting easier
  * `linter-js-standard` - (requires `linter`) hightlights linter errors
  * `standard-formatter` - formats code to standard.js
  * `standardjs-snippets` - shortcuts for common JS code snippets
  * `react` - JSX code hightlighting
  * `hyperclick` & `js-hyperclick` - ctrl+click for function and variable definitions
  * `last-pointer-position` - alt+- to jump to last cursor position
