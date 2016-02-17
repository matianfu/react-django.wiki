In the previous video we looked to how to implement a simple Counter example using the createStore function provided by redux. And the store object it returns that provides the getState() method to get the current application state, the dispatch method to change the current application's state by dispatching an action, and the subscribe method just subscribe to the change and re-render out application with current state of the app.

If you like me to prefer to understand the [...] that you reason. So in this tutorial, we are going to re-implement the createStore function provided by redux from the scratch.

the first and the only formal, we know so far, argument to createStore function is the reducer function provided by the application. and we know that the store hold the current state, so we keep it in a variable and getState() function is going to return the current value of that variable.

This function combined with the dispatch function and subscribe function on a single object is what we call the redux store. 

Because the subscribe function can be called many times we need to track all the change listeners. and anytime called to push the new listener into an array. Dispatching an action is the only way to change the internal state. And in order to calculate the new state we call the reducer with current state and the action being dispatched. 

and after the state was updated. we need to notify every change listener. by calling it.

the reason important missing here we haven't provided a way to unsubscribe listener. But instead of adding a dedicated unsubscribe method, we are jsut return a function from subscribe method that removes this listener from the listeners array.

finally by the time the store is returned. we want it to have initial state populated. so we are going to dispatch a dummy action just to get the reducer to return the initial value.

This implementation of redux store apart from a few minor [...] is the createStore we ship with redux.