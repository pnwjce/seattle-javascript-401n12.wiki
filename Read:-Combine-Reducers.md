**Combine Reducers**

(Note: Remember this is about breaking down your reduction function into multiple functions that COMBINE to effect the state.)


Example: Mama Function is like the combineReducer(), she is the one in charge of the house. She has delegated tasks to the kiddos. Together the 3 kiddos now take care of dishes, laundry, and mowing the lawn. They are all tasks that Mama used to do herself, but now she just calls them by their name and the tasks get done. She can see the tasks done by the individual children, but outside people just see the clean house/yard. 

MamaFunction
     {
         BillyChild: { dishes: done },
         SarahChild: { lawnMowed: done },
         SamChild: { laundry: done },
     }


Notes:
* If using combineReducer, instead of writing your own root reducers, there are some requirements.
  - if the action is not recognized in must return the state.
  - it must never return undefined. Watch your returns!!
  - if the state given to it cannot be undefined either.





