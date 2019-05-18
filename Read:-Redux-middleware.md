** Redux Middleware ** 

A faster middleman between the sending the action and the getting to the reducer.

**Notes:**


**Multiple Options that are not ideal, but will work. **

* It can work as a log of all changes to the state. Either with logging manually, with store.dispatch(<function name>()). Or you can create a function to log the action. Also there is something called monkeypatching, which I need to investigate more. 

* We can log errors and crashes. We can also have crash reporting. 

* There are multiple ways to handle the monkeypatching stuff, which again, needs more investigation on my part. 

**The more ideal version. **

* Creating a function that run actions through a logging function and a crash-reporting function, as they are dispatched to the store. 