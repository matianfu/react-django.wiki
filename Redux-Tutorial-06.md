# Store Methods, getState, dispatch, and subscribe

I added redux to our application as a script tag from cdnjs and this is the umg build so it acts as a single global variable called redux with the capital R.

And in real applications, i suggest you to use the mbm and a module bundler like webpack or browserify but the umg build but the umg build is suffice to our example.

I am going to use just a single function from Redux, called createStore. 

I am using ES6 instruction syntax here. It's equivalent to original

var createStore equals (=) Redux dot (.) createStore

or if you use mbm and something like babel to transpile your ES6 you can write 

import createStore

notice the prefixes from redux

The stores binds together three principles of Redux.

It hold the current application's state object. It lets you dispatch actions.

And when you created it, you need to specify the reducer that tells how state is updated with actions.

In this example we are calling the createStore with counter as the reducer that manages the state updates.

The store has three important methods.

The first method of the store is called getState(). and it retrieves the current state of redux store. 

If we run this, we are going to see zero, because this is the initial state of our application.

The second and most commonly used store method is called dispatch. And it lets you dispatch actions to change the state of application.

If we log the state after the action dispatch, we are going to see it has changed.

Of course always logging in the console get boring, so we are acturally going to render this content to the body now, with the help of the third redux method, called subscribe().

It lets you register a callback, that the redux store will call anytime a redux actions is dispatched. So that you can update the UI of your application to reflect the current application state.

And imbeaverynaisnowthatisnotreactanything the counter into the document body, and anytime the body is clicked, i am going to dispatch an action to increment this counter.

Now if you pay close attention you will notice that the initial state zero was not rendered. And this is because i am rendering inside the subscribed callback but it acturally doesn't fire the very first time. So I extract this body into render method. I subscribed the render method to the store. I also call it once to render the initial state.

Now it renders the zero and the click increment the counter.

And this is our first redux application.