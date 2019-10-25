# What is a Hashtable?
* Data structure/technique that utilizes key/value pairs to uniquely identify a specific object from a group of similar objects. Every Node or Bucket in the table can hold key/value pairs. The key and value are always stored together.
* Ability to store the key into this data structure, and quickly retrieve the value. Done through a hash. 
* A hash is the ability to encode the key that will eventually map to a specific location in the data structure that can be looked at directly to retrieve the value.
* The hash method takes a key and returns an integer. That integer determines the placement of the key/value in the array.
* The hash code is used again to read from the hash map. Running the key through the hash code returns a number equal to the array index where the key/value are stored.
* Hashing the key gives a determination of the exact location where its value is stored leading to O(1) time complexity. 
* Ideal when quick lookups are required.
* Can contrast this to using a for loop to find the key -> takes O(n)

# Terminology
1. **Hash** - Result of algorithm taking incoming string and converting it into a value that could be used for either security or some other purpose. Used in hashtable to determine the index of the array.
2. **Buckets** - What is contained in each index of the array of the hashtable. Each indicie is a bucket. An indicie could potentially contain multiple key/value pairs if a collision occurs. This is solved by storing key/value pairs within a LinkedList within the bucket.
3. **Collisions** - What happens when more than one key gets hashed to the same location of the hashtable.
    * Occurs when more than one key hashes to the same index.
    * A 'perfect hash' will never have collisions.
    * Worst case scenario: Every key hashes into the same index.
    * Multiple calls of .Add(key, value) to the same index would overwrite each other and key/values would be lost.
    * Solved by changing the initial state of the buckets to a LinkedList.
    * Key/Values from collisions are stored in nodes of the LinkedList within the correct index bucket.

# Hashing
* Turns a key into an integer.
* Important that hash codes are deterministic -> their output is solely determined by their input.
* Should never be random.
* A key should return the same hashed integer every time.

# Creating a Hash
* Created based on an array of a size appropriate to the data being worked with.
* Design a logic flow to turn the key into a numeric value. Ex:
  1. Add or multiply all the ASCII values together.
  2. Multiply it by a prime number such as 599.
  3. Always ends using modulo to get the remainder of the result, when divided by the chosen total size of the array.
* To achieve a good hashing mechanism design it with these basic requirements:
  1. Easy to compute: Should not become an algorithm in itself.
  2. Uniform distribution: Should not result in clustering.
  3. Less collisions: Avoid collisions as much as possible. 

# Collision Reduction Techniques
Additional maintenance of the hashtable's performance can be done with collision resolution techniques. 
  1. LinkedList: Each index in the array is a LinkedList that can stored any key/value pairs collided at that index
  2. Open Addressing: All data is stored in the array with no additional layer of data structure. If there is a collision at the hashed index the method proceeds with a defined probe sequence until it finds an unoccupied index."Open addressing" refers to the location of the element not being determined by its hash value.  
     * Linear Probing: Fixed interval for successive probes.  
     * Quadratic Probing: Traversal interval is computed by adding the successive value of an arbitrary polynomial in the original hash index.  
     * Double Hashing: Traversal interval is computer using two hash functions.  

# Computing the Load Factor
* Goal is to distribute entries uniformly across an array
* Larger array => more buckets -> decreased chance of collisions but may have extra empty space
* Smaller array => less buckets -> increased chance of collisions
* Load factor calculates how full the hash table is and allows the hash table to recognize when it is too full in order to add buckets to accommodate more data 
* Load factor => n elements & array size of b => n/b elements/index.
* Default load factor in Java before array is resized is .75. 

# Storage in the Array
* Insert each key/value into the array at the hashed index.
* Each index of the array can hold many types of values. The trick is how the values are stored in comparison to efficiency.
* Each index of the array contain “buckets”. 
* Each “bucket” holds one key/value pair combination. 
* Buckets start null -> empty. The hash table overwrites its value once a key generates a hashCode that corresponds with its index in the array.  

## Hash maps do this to store values:
1. Accept a key
2. Hash the key
3. Use modulus to convert the hash into an array index
4. Store the key with the value by appending both to the end of a linked list

## Hash maps do this to read values:
1. Accept a key
2. Hash the key
3. Use modulus to convert the hash into an array index
4. Use the array index to access bucket at that array index
5. Search through the bucket's LinkedList looking for a node with a key/value pair that matches the key given

# Internal Methods
* Hash functions are any function used to map a data set of an arbitrary size to a data set of a fixed size. Values returned are called hash values, hash codes, hash sums, hashes.
## Add()
When adding a new key/value pair to a hashtable:
1. Send key to GetHash method
2. Go to index calculated
3. If bucket at index contains key/value(s)
    * Add key/value if empty
    * If not empty add new key/value pair to the data structure within that bucket

## Find()
Takes in key, gets Hash, goes to the index location specified. Iterates through the bucket at the index location, sees if the key exists, and returns the value.

## Contains()
Accepts a key and returns a Boolean if that key exists inside the hashtable. Best way is to have the contains call GetHash and check the hashtable if the key exists in the table given the index returned.

## GetHash()
Accepts a key as a string, conducts hash, then returns the index of the array where the key/value should be placed.

# Applications
* Holding unique values
* Dictionaries
* Libraries
* Associative arrays: Commonly used to implement various types of in-memory tables. Used to implement associative arrays (arrays whose indices are arbitrary strings or other complicated objects).
* Database indexing: Used as disk-based data structures and database indices (such as in dbm).
* Caches: Used to implement caches (i.e. auxiliary data tables) that are used to speed up the access to data, which is primarily stored in slower media.
* Object representation: Several dynamic languages, such as Perl, Python, JavaScript, and Ruby use hash tables to implement objects.
* Hash Functions are used in various algorithms to make their computing faster.

# Resources
* https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-30/resources/Hashtables.html
* https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/