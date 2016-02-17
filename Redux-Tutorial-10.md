# Avoiding Object Mutations with Object.assign() and spread

Like in previous example I use expect and deepFreeze libraries from npm to make my test assertions.

And this time I am testing a function called toggleTodo that takes a todo object and flips its completed field.

So if completed is false, it should be true in the returned value; and if it is true, it should be false.

Just like in the previous lesson I'm going to start by writing a mutating version that passed the current test. So the mutating version just flips the completed field, reassigns it in the passed object.

And while it works, we now the mutations are not allowed in the redux. so to enforce this, I am calling deepFreeze on my todo object and i am not allowed to change the completed field anymore.

One way how to do this would be to create a new object with every field copied from the original object, except the completed field, which will be flipped.

However if we later add new properties to todo object, we might forget to update this piece of code to include them.

This is why I suggest you to use Object.assign() method, which is new to ES6, and it lets you assign properties of several objects onto the target objects.

Note how the object assigned argument order correspond to that of the javascript assignment operator. The left argument is the one to which property is going to be assigned, so its going to be mutated. This is why we pass an empty object as the first argument. So we don't mutate an existing state either. Every further argument to Object.assign() will be considered as the source object, whose property would be copied to the target object.

It is important that if several sources specify different values for the same property, the last one wins. And this is what we used to overwrite the completed field despite what the origial todo object has.

Finally you need to remember that Object.assign() is a new method in ES6. So it's not natively available to old browsers. You should use a polyfill, either the one that ships with babel, or a standalone Object.assign() polyfill, to use it without risking crashing your web site.

Another option that doesn't require a polyfill, is to use the new object spread operator, which is not part of ES6. However it is proposed for ES7. It is highly popular and it is enabled by babel if you use the stage-2 preset.
