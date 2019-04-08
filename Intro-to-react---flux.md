So far in the course, especially in E2, we learned about DOM manipulation through JS, with `document.querySelector()` and `document.getElementById()`.
We also had a data structure underneath, but it was loosely organized and the components had to all manually update each other. This kind of data flow becomes harder and harder to maintain the bigger and more complicated your application becomes. That's because old web programming is *imparative*, while modern uses *declarative* programing.

## React is a front-end library for Javascript which is ubiquitous in modern web development.
* #### Virtual DOM
  * only updates components in the DOM when their state changes
  * all components have this.state, which is a regular JS object containing values related to that components internal state.
    * when ever the state of this object changes, components depending on it will automatically redraw
    * declarative programming
* #### Components
  * **Components** in React look like HTML elements
  * they are all classes which extend React.Component, usually kept in their own files
  * All components have a render() method whose return value is an JSX (just an JS/HTML hybrid) element. This component then is used in a hierarchal data structure.
    * Example: our code so far:
    * **App.js** holds the root of our app. We can see the JSX element the class returns when its render method is called. At the bottom we see `export default App`
      * `export [default] className`
      * when other files `import className [as alias] from './local/files/className'`, this is the object that will be imported
      * more info can be found about the class structure of React: ___________
    * Notice in lines 37-38 we can see some other components being passed in. you can use `{javascript text}` in jsx to pass in js expressions. In this case, `LandingPage` is a another component being imported on line 5, and declared as a function which returns the `Landing` component.
      * the weird syntax is worth explaining. this code is equivalent to:
      ~~~
      const LandingPage = function() {
          return <Landing />
      }
      ~~~
      * this way makes the code more readable
      * find out more: ___________js arrow functions_______
      * use them all the time so learn them
    * Let's look at LandingPage.js, the LandingPage component
      * Holds everything that you see on the landing page
      * look at the render method first to see what the component looks like
      * it's just a bunch of divs with some other components.
        * signInButtonContainer: top right of the screen.
        * header (where to?)
        * searchbar: it's the component where you search!
        * signindialog: *notice that not all elements need to be visible*
        * otherwise, it looks like a normal class you might expect in an object oriented class.
          * classes have constructors, with props that are passed in from above
            * `props` is a built in object that all React components have. accessible from within the component with `this.props`
            * it contains all the arguments which the class was instantiated with, (like `argc` and `argv` in c).
            * we can see on line 26-27 that the `SignInButton` component is being given the `onClick` prop of the `onButtonClick()` method of *this*. In this case, *this* means the "private class methods" (not really private) e.g. `onButtonButtonClick()` in line 14
          * they also have methods which can be used by any member of the class
          * prototype methods
            * `componentDidMount`: executes after the component has loaded to to the virtual dom
            * `componentWillUnmount`: executes as the component is removed from the virtual dom
            * many, many others
    * We also use some prebuilt components from google's free material-ui (mui) library, these require an API to use, but once you get it, it's pretty much drag and drop into your code to get them working

## Flux is a front-end architecture to ensure simple and painless data flow through your apps.
  In E2 you might have noticed a problem as you were adding features to your webapp. Because all the components of the app were communicating ad-hoc with each other to organize when to redraw, what to display, etc, it becomes very messy very quickly. What if you could simplify that?
  * Flux = One-way data flow.

Let's say a user clicks a button on a page. The button is a React component, and every React component has an onClick method, so what happens in onClick?
  * `Actions.actionName(value)`
  * this dispatches an action which is automatically queued and executed by a **dispatcher**. this is imported from Flux

Next, let's look at some **stores**.
  * stores contain the *data model of the app* at any given time.
  * they contain listeners which tell the store how to change its data based on ANY given action
  * these listener methods can then update their React components, which will automatically refresh as needed!
  * **actions** can come from the web, from other React components, or from other computer events (file uploaded, mouse moved, etc)

# **Guided Tour**
#### Walks you through the code showing how flux and react work together in our code.

Start with `Landing.js` We import LandingActions, which is a list of actions related to the landing page. We set the two subcomponents onClick and onClose props to be an anonymous functions that calls these actions.
* eg when you click or close these functions will be CALLED.
Let's look at `LandingActions.js`
* It's just an object called LandingActions
* the object has a bunch of functions in it (notice that this is equivalent to saying `signInDialogOpen: function signInDialogOpen () {})`

each action dispatches something to the dispatcher, notice you can send some parameters through (just another js object containing all parameters)
* so when you click on a React component, it calls its onClick method. which we defined as a method which calls one of these actions, which dispatches some values through the central dispatcher.
* ok let's look at that central dispatcher.
Dispatcher.js
  * two lines of code: the flux library handles the Dispatcher

Where do actions go? **STORES**! Stores are classes which extend eventemitter. that's because they emit events which the views listen to.
* they have constructors  which set the intial state of the store (and its related React component)
* other methods exposing internal store data
* `handleActions (action)`
  * this is the important method, it's a switch based on the action type.
    * **ALL ACTION TYPES FOR THE WHOLE APP ARE LISTED ALPHABETICALLY IN ActionTypes.js**
      * If you want to add any actions, you need to add it here
  * on each action, these cases dictate how to change the internal store. These ones are simple:
    * open: when the 'SIGNIN_DIALOG_OPEN' action comes through, set our state to open and then emit a change.
    * etc
    * email_change: when the 'SIGNIN_DIALOG_EMAIL_CHANGE' action comes through, set the password to the value that comes with the action, and emit a change
* at the bottom we make each store a singleton and register the dispatcher to this store (connect the dispatcher to the store)

To see where these stores go, look at `SigninDialog.js`
* it's another React component
* line 34 notice when we instantiate this class, we set its state to the state of the store
* line 38/42 add/remove listeners for what to do when the store changes
* set the state of the object to the state of the store
* line 68 you can see that the 'open' prop of this Dialog component is set to the `this.state.open`. built in prop for the component which controls whether it's open or not.

So now that you've seen how data flows through our app, and the basics of what React components and flux actions/stores look like, hopefully you can start messing around and building your own. Most of what I learned is just from seeing (semi) functional code and copying it. You can do the same with mine, and it's all good! I recommend checking the kanban board if you need ideas about what to work on.
