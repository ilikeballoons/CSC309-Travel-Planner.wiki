# CSS in JS (JSS)
**(There's a Tl;dr at the bottom)**

You might have noticed if you tried to apply any styles using normal CSS stylesheets to material ui elements using the 'className' prop, and then making a selector for that class in your stylesheet, that nothing happens. That's annoying...

## withStyles
If you want to style your component (it can be any component, even if it doesn't have material ui in it), you need to include this line: `import { withStyles } from '@material-ui/core/styles'`.

`withStyles` is a function of a type we haven't really seen before, it's a #wrapper# function. That means it wraps your components. Basically it is a function which provides props to your components at render time. We don't really need to know how it works exactly to use it though.

## How to use
If your export line is:
`export default MyComponent`

change it to:
`export default withStyles(styles)(MyComponent)`
That syntax is kinda weird I know (what do the brackets around MyComponent do?). Don't worry about it!

What is `styles` you may ask?
That is where you define your styles (similar to CSS).

## Styles
Outside of your component class, add this:
~~~
const styles = {
  classSelector: {
    property: 'non-number-value',
    property: 400
  }
}
~~~
Explanation:
* `styles` is basically a stylesheet in JS
  * kind of a hybrid of JSON/CSS
* selectors do not need . for classes like in normal CSS
  * selector names can be arbitrary, they should just be consistent through the project
  * not sure how to do id selectors (but who uses that anyway?)
* properties follow camelCase (no spaces)
* values follow css naming convention (a.k.a a hot mess but mostly hyphen-case)
* property: value pairs don't have semicolons, instead have commas like JSON
* selectors need commas in between

Where do you apply the styles?

## `const { classes } = this.props`
* In your render method, add the above line near the beginning of the method. This is syntactic sugar for `const classes = this.props.classes`
  * [ES6 Object Destructuring](https://wesbos.com/destructuring-objects/)
* This contains all the classes you defined in `styles`
* Now you can set your classNames properly and they will actually work using
`<div className={classes.root}> bla bla bla </div>`
* this will take the 'root' classname which you defined in `styles` and apply it to this div. 
  * all the styles you added for that selector will be applied to this element

## A note about `theme`
If you look closely, you might notice that a lot of our components look 'google-y' without any styling going on... what's up with that?
The answer is that there is a default theme provided by the material ui library. ##I highly recommend using it in order to keep styling consistent across the app!##. H
#### How to use theme
It works very similar to styles from above, with one difference:
Instead of:
~~~
const styles = {
  classSelector: {
    color: 'blue',
    borderRadius: 4
  }
}
~~~
We put:
~~~
const styles = theme => ({
  classSelector: {
    color: theme.palette.primary.main,
    borderRadius: theme.shape.borderRadius
  }
})
~~~

Basically theme is an object passed in by the withStyles method. We can then access its properties which are just css properties. In the above example, theme.shape.borderRadius = 4. 

You can see the whole theme object and explore its properties [here](https://material-ui.com/customization/default-theme/).


# Tl;dr
* add `import { withStyles } from '@material-ui/core/styles` at the top
* define a `const styles = { JSS goes here }` outside of your component class
  * if you want to use the built in theme (you should), use `const styles = theme => ({ JSS GOES HERE )}`
* add `const { classes } = this.props` at the beginning of your render method
* set element's className prop to `className={classes.className}` (with `className` being arbitrary, it's up to you, just needs to match what you defined in `styles`
* change your export to `export default withStyles(styles)(MyComponentName)`
   