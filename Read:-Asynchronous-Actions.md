**Asynchronous Actions**

(Reminder: Asychronous - of or requiring a form of computer control timing protocol in which a specific operation begins upon receipt of an indication (signal) that the preceding operation has been completed.)


Notes:

- With asynchronous actions the organization/handling of the state shape is more important. 

- Common uses:

  * Lists - make sure to design your flow so that you can see the changes to state. 

- Redux thunk middleware:

  * action creator returns a function -> function gets run by thunk middle ware. "This function doesn't need to be pure; it is thus allowed to have side effects, including executing asynchronous API calls. The function can also dispatch actions—like those synchronous actions we defined earlier."
   
  * Thunks can dispatch to each other. 
