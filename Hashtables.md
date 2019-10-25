# What is a Hashtable?
* Data structure that utilize key value pairs. Every Node or Bucket has a key and a value.
* Ability to store the key into this data structure, and quickly retrieve the value. Done through a hash. 
* A hash is the ability to encode the key that will eventually map to a specific location in the data structure that can be looked at directly to retrieve the value.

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

# ************