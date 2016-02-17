# React Counter Example

In the simplest Counter example I update document body manually anytime the store state changes. But of course this approach does not scale to complex applications. So instead of manually updating the DOM, I'm going to use React.

I am adding two scripts [to hag?] coresponding to react and react-dom packages, and the root div to render to. so now I can call reactDom.render() with my root component. 

The render function is called anytime the store state changes. So i can safely pass the current state of store as a prop to my root component. Since this [trade] how the inside redux store, the counter component can be a simple function, which is a supported way declaring component since React 14. 

Now I want to add decrement and increment buttons to the component, but i don't want to hardcode the redux dependency into the component so i just add onIncrement and onDecrement props as callbacks. And in my render method i pass the callback that call store.dispatch() with apropriate actions. 

Now the application state is updated when i click the buttons. 

Now let's recap how this application works.

The Counter component is what i call a dumb component. It does not contain any business logic. It only specifies how the current application state transforms into a render-able output. and how the callbacks, passed via props, are bound to the event handlers. 

When we render a counter, we specify that its value should be taken from the redux store current state. And when the user presses increment or decrement (button), we dispatch coresponding action to the redux store.

Our reducers specify how the next state is calculated based on the current state and the action being dispatched. And finally we subscribe to the redux store. so our render function runs anytime the state changes. so the Counter gets the current state.
