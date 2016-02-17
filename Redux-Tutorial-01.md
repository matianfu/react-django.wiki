# The Single Immutable State Tree

The first principle of redux is that whether you app is a really simple one, as this counter example, or a complex application that a lot of ui and data state you are going to represent the whole state of your application as a single javascript object.

All mutations and changes (of) the state in redux are explicit. so it is possible to give  track follow of them. In this case i am logging every state change in the application in the console.

You can see that (arh..) in the counter example, there isn't really much state to keep track of. so it can be represented by a javascript number.

Here is a different example, a list of independent counters that i can add and remove. in this case a single number is not enough to represent the state of the application, so we use an array of javascript numbers.

In a more complex application, there is more state to keep track of. This is a typical todo app where i can add todos, i can cross them as completed ones, and i can change their current filter.

Looking back at the history of state changes, we can see that the initial state of the app was javascript object, containing an array under the todos key, and a string saying show_all under visibilityFilter.

And when I added the first todo, it was added to the todos array inside our state object. And the todo itself is decribed by a plain javascript object, saying it was not completed, and the text was hey.

And every further change to the app, whether when i was crossing out the todos, or when i changed the visibility filter, resulted in this change to this state object describing our whole application.

Now you know the first principle of redux, which is that everything that changes in your application, including the data and ui state, is contained in a single object, we called the state, or the state tree.