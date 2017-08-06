source : Patterns of Enterprise Application Architecture (Fowler) p. 133

* pattern for organizing business logic

> Defines an **application boundary** with a layer of services that establishes a **set of available operations** [...]

* interfaces for different clients need to use common interactions with the application
* interactions are complex:
  * encapsulation of business logic
  * controlling transactions
  * coordinating responses

### How to implement

**domain facade**
* a set of thin facades over domain model
* a set of operations
* no business logic

**operation script**
[...]

### Operations

* straightforward
* fulfill needs of clients, use cases
* often CRUD
* coordinate notification of other syastems
* atomic transaction
* grouped by related operations (usually subsystems)

### When not to use

* only one client
* no multiple transactional resources

