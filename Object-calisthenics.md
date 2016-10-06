http://williamdurand.fr/2013/06/03/object-calisthenics/

1. **Only one level of indentation per method**
  - refactoring; extract method pattern
  - increased readability

2. **Don’t use the `ELSE` keyword**
  - **early return**
  - optimistic (return) or defensive (throw exception)
  - help: Null Object, State, Strategy patterns

3. **Wrap all primitives and strings**
  - especially true for Domain Driven Design
  - **Value Objects**

4. **First class collections**
  - set of elements should be wrapped in its own class
  - related behaviors then have a home

5. **One dot per line** (`->` in PHP)
  - no method chaining
  - Law of Demeter: **only talk to your immediate friends**

6. **Don't abbreviate**
  - if you cannot find decent name, something is wrong

7. **Keep all entities small**
  - 50/150 lines per class
  - 10 files per package

8. **No classes with more than two instance variables**
  - high cohesion
  - better encapsulation
  - relies on encapsulating primitives

9. **No getters/setters/properties**
  - **tell, don't ask**
  - don't use result of accessors to make decisions
  - any decisions based entirely upon the state of one object should be made inside the object itself
  - violates open/closed principle: `setScore(getScore() + 1))` vs. `addscore()`
