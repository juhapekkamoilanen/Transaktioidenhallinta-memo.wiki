# Why transactions?

### Problems:
* _Long `UPDATE` query was interupted because of an error - only half of the employees got the payraise!_
* _Database server lost newly inserted rows in power failure._
* _Client-end software was making a set of `UPDATE` queries but it crashed and now some integrity constrains are not met._
* _Two processes are reading the balance of a bank account. Both withdraw all the funds!_  

### Solution:
* **[Transaction](https://github.com/juhapekkamoilanen/Transaktioidenhallinta-memo/wiki/1.1.-Concept-of-transaction)**
* A set of database operations to be atomically executed

### Requirements:
* **Atomicity**
  * all or nothing
* **Consistency**
  * Keeps database consistent
* **Isolation**
  * Concurrecy controlled
* **Durability**
  * Committed changes remain in database

Transactions will ensure that these requirements are filled. There are two types of situations when these are jeopardized:
* System crashes, power failures, malfunctions, etc
* Concurrent processes accessing database

> If these two problems didn't exist - transactions would not be needed! (In the same sense as they now are.)

**This wiki has 4 topics:**  
  1. General information about transactions and databases  
  2. Dealing with failures = ensuring _atomicity, consistency and durability_  
  3. Dealing with concurrency = ensuring _isolation_
  4. Alternatives and advanced methods
