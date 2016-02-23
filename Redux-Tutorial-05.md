# Writing an Counter Reducer with Tests

The first function we are going to write is the reducer for the Counter example.

A reducer accepts state and action as arguments and returns the next state.

But before jumping in implementation, we are going to make certain assertion, using michale jackson's expect library. 

We are going to assert that when the state of the counter is zero, and you passed an INCREMENT action, it should return one.

And similarly it should return two when the state is one and your increment. 

We are going to add a couple of tests that tests how DECREMENT works which is to decrement two to one, and for one to zero. 

And we are going to add log to tell if our tests are successful.

So if we run these tests, they are actually going to fail because we havn't even begun to implement our reducer. 

We are going to start by checking the action's type. And if the action type is INCREMENT, we are going to return state plus one. But if it is DECREMENT, we are going to return state minus one. 

If your run the tests, we will find that this is enough to get them to pass. However there are still some flaws in our current implementation of the counter reducer.

For example, i think that if we dispatch an action that it does not understand, it should return the current state of the application. However if we check for that, we will see that this test fails, because currently we don't handle unknown actions.

So i am going to add an else clause that returns the current state. and the tests pass now.

Another issue is that rather reducer is normally in control of the application state, currently it does not specify the initial state. In case of Counter example that would be zero.

The convention we used in redux, is that, either reducer receives undefined as the state argument, if must returns what is considered to be the initial state of the application. In this case, it would be zero.

[...] with switch statement and i'm going to replace the condition with ES6 default augument. which looks better. I'm also going to replace the function declaration with an arrow function, which has clearer semantics in ES6.

# Example Code in JS Bin

## HTML

https://github.com/mjackson/expect

You need to add Michael Jackson's Expect library into html:

```
<script src="https://npmcdn.com/expect/umd/expect.min.js"></script>
```

as following:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>JS Bin</title>
  <script src="https://npmcdn.com/expect/umd/expect.min.js"></script>
</head>
<body>

</body>
</html>
```

## JavaScript

1. select javascript and console tab. 
2. uncheck `Auto-run JS` in the top-right corner.
3. select `ES6/Babel` (instead of default `JavaScript`) in JavaScript panel. 

```js
'use strict';

var counter = function counter(state, action) {
  
  if (typeof state === 'undefined') {
    return 0;
  }
  
  switch (action.type) {
    case 'INCREMENT':
      return state + 1;
    case 'DECREMENT':
      return state - 1;
    default:
      return state;
  }
};

expect(
  counter(0, { type: 'INCREMENT'})
).toEqual(1);

expect(
  counter(1, { type: 'INCREMENT'})
).toEqual(2);

expect(
  counter(2, { type: 'DECREMENT'})
).toEqual(1);

expect(
  counter(1, { type: 'DECREMENT'})
).toEqual(0);

expect(
  counter(1, { type: "SOMETHING_ELSE"})
).toEqual(1);

expect(
  counter(undefined, {})
).toEqual(0);

console.log("Test Passed!");
```