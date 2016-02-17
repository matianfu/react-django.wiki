# Avoid Array Mutations with concat, slice and spread

In this lesson i use expect libray to make test assertions, and deep-freeze to make sure my code is free of mutations.

Let's say I want to implement a Counter List application. I will need to write a few functions operating on the state and the state is an array of javascript numbers, representing the individual counters.

The first function I want to write is called addCounter(). and all it to do is to append a zero at the end of passed array.

At first, i use the array push method, to add a new item at the end of the array. and it works.

However we need to learn to avoid mutations in the redux, and i am enforcing this, by calling deepFreeze on the original array. Now my attempt to push does not work. It can not add a new property to a frozen object. 

Instead of push, i am going to use the concat() method, which does not modify the original array. Now the test passed without mutations.

And i also can use the new ES6 array spread operator to write the same code in a more concise way.

My next function is called removeCounter(), and it accepts two arguments, an array of numbers and the index of the number to skip from the array.

So if i get three numbers and i'm passing one as the second argument, I expect to receive an array with two numbers with the second item skipped in the result array.

Usually to delete an item from the array i would like to use this splice method. However is a mutating method. So you can't use it in redux. I'm going to deepFreeze the array object and now we need to figure out a different way to remove an item from the array without mutating it.

I'm using a method called slice() here and it doesn't has anything to do with splice. It does not mutating and it gives me a part of the array from some beginning to some end index. So what i am doing is that i am taking the parts before the index i want to skip and after the index i want to skip. and i can concat them to get a new array.

Finally instead of writing it as a method chain that concats calls, I can use ES6 array spread operator to write it more concisely.

Now that we have implemented removing counters, let's implement incrementing the counter. The incrementCounter function takes two arguments. The array and the index of the counter that should be incremented. So the returned value has the same count of items, but one of them is incremented.

Directly setting the array value at index works, but this is a mutation. So if i add deepFreeze call, it's not going to work any more.

So how do we replace a single value in the array without mutating it?

It turns out the answer is really similar to how we remove an item. We want to take the slice before the index, concating it with a single item array with the new value, and then concat it with the rest of the original array.

Finally with the ES6 spread operator, we can spread over the left part of the array, specify the new item, and then spread over the right part of the array. And this looks much nicer. 

In this lesson you learned how to use the concat method or the spread operator, and the slice method to add, remove, and change items in arrays without mutating them, and how to protect itself with deepFreeze from mutation in your tests.