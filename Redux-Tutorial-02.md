# Describing State Changes with Actions

The second principle of redux, is that the state tree is read-only. You cannot modify or write to it. Instead anytime you want to change the state, you need to dispatch an action. 

An action is a plain javascript object describing the change. Just like the state is the minimal representation of the data in your app, the action is the minimal representation of the change to data.

The structure of the action object is up to you. The only requirement is that it has a type property, which is not undefined, and we recommend strings because they are serializable.

In different apps, you are going to have different type of actions. For example, in a Counter app we have only INCREMENT and DECREMENT actions, and we don't pass any additional information because this is all that needed to describe the changes.

Say, for a Counter List example, we have more actions. We have "Add counter" action. We have "Remove counter" action. And anytime i change the individual counter, you can see that the INCREMENT and DECREMENT actions, now have indexes. Because we need to describe which particular counter was changed. 

This approach scales well to medium complex actions. Anytime i add a todo, the components don't really know how exactly it being added. All they know is they need to dispatch an action with a type of ADD_TODO, and a text of todo, and a sequantial id.

And if i toggle a todo, again, the components don't know how it happenes. All they need to do is to dispatch an action, with the type TOGGLE_TODO, and passing the id of the todo I want to toggle.

The same is true for the visibility filter. Anytime I click on this control to change the current visible todos, what really happens, is that this component dispatches an action, with type SET_VISIBILity_FILTER and passing the desired filter in string as filter field.

But these are all plain objects, describing what happens in our app.

Now you know the second principle in redux, the state is read-only. The only way to change the state tree, is by dispatching an action. And an action is a plain javascript object, describing in the minimal way what changes in the application, whether it is initiated by a network _duplex_ or user interaction. Any data that gets into the redux application gets there by actions.
