# What is a Hashtable?
* Data structure that utilize key value pairs. Every Node or Bucket has a key and a value.
* Ability to store the key into this data structure, and quickly retrieve the value. Done through a hash. 
* A hash is the ability to encode the key that will eventually map to a specific location in the data structure that can be looked at directly to retrieve the value.
* The hash method takes a key and returns an integer. That integer determines the placement of the key/value in the array.
* The hash code is used again to read from the hash map. Running the key through the hash code returns a number equal to the array index where the key/value are stored.

# Terminology
1. **Hash **- Result of algorithm taking incoming string and converting it into a value that could be used for either security or some other purpose. Used in hashtable to determine the index of the array.
2. **Buckets **- What is contained in each index of the array of the hashtable. Each indicie is a bucket. An indicie could potentially contain multiple key/value pairs if a collision occurs.
3. **Collisions **- What happens when more than one key gets hashed to the same location of the hashtable.  

# Best Uses
1. Holding unique values
2. Dictionary
3. Library
* Hashing the key gives a determination of the exact location where its value is stored leading to O(1) time complexity. 
* Ideal when quick lookups are required.
* Can contrast this to using a for loop to find the key -> takes O(n)

# Structure
## Hashing
* Turns a key into an integer.
* Important that hash codes are deterministic -> their output is solely determined by their input.
* Should never be random.
* A key should return the same hashed integer every time.
## Creating a Hash
* Traditionally created from an array of a size appropriate to the data being worked with.
* Design a logic flow to turn the key into a numeric value. Ex:
  1. Add or multiply all the ASCII values together.
  2. Multiply it by a prime number such as 599.
  3. Use modulo to get the remainder of the result, when divided by the chosen total size of the array.
## Storage in the Array
* Insert each key/value into the array at the hashed index.
* Each index of the array can hold many types of values. The trick is how the values are stored in comparison to efficiency.
* Each index of the array contain “buckets”. 
* Each “bucket” holds one key/value pair combination. 
* Buckets start null -> empty. The hash table overwrites its value once a key generates a hashCode that corresponds with its index in the array.