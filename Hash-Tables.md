### Hash Tables

* Hashing is a technique that is used to uniquely identify a specific object from a group of similar objects. 

* Assume that you have an object and you want to assign a key to it to make searching easy. To store the key/value pair, you can use a simple array like a data structure where keys (integers) can be used directly as an index to store values. However, in cases where the keys are large and cannot be used directly as an index, you should use hashing.

* In hashing, large keys are converted into small keys by using hash functions. The values are then stored in a data structure called hash table. The idea of hashing is to distribute entries (key/value pairs) uniformly across an array. Each element is assigned a key (converted key). By using that key you can access the element in O(1) time. Using the key, the algorithm (hash function) computes an index that suggests where an entry can be found or inserted.

* Hashing is implemented in two steps:

  * An element is converted into an integer by using a hash function. This element can be used as an index to store the original element, which falls into the hash table.

  * The element is stored in the hash table where it can be quickly retrieved using hashed key.

```JavaScript
hash = hashfunc(key)
index = hash % array_size
```

* Buckets - A bucket is what is contained in each index of the array of the hashtable. Each indicie is a bucket. An indicie could potentially contain multiple key/value pairs if a collision occurs.

* Collisions - A collision is what happens when more than one key gets hashed to the same location of the hashtable.