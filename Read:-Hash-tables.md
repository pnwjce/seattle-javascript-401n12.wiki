**Hash Tables**

Notes:

- Used to identify something unique in a group of similar items. 

- A key is used to easily search for a value. 

- Good hash function:
  * Easy to compute, should not be an algorithm. 
  * Should not cluster, should distribute evenly across the hash table. 
  * Collisions, which are not good, should be less. Collisions are when element pairs are mapped into the same value. 

- So many elements can have the same 'value' but contain differing strings, the index for the elements can be the same, but at differing points on the linked list. 

- The hash function assigns the value to an index. If you then search for that index location with the key, the hash function should return the assigned value. 