Rails Conf 2013 The Magic Tricks of Testing by Sandi Metz
* https://www.youtube.com/watch?v=URSWYvyc42M

* test everything in just one place
* create as few tests as possible
* make it safe and cheap to refactor

### Types of messages (= interactions of class with its environment) and how to test them
* **Incoming** (= public methods of tested class)
  * **Query** - return value(s), no state change
    * Assert result of method call
  * **Command** - no return value, state change of object
    * Assert public side effects on tested object
* **Sent to self** (= private methods)
  * ignore, do not test
* **Outgoing** (= method calls from within tested class)
  * **Query**
    * do not test
    * do not expect (it is binding to future changes in implementation)
  * **Command**
    * expect external method call with a mock (test double)