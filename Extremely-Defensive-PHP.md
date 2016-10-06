http://ocramius.github.io/extremely-defensive-php

---

**TL;DR:**
- trust no code
- reduce features to minimum
- strict invariants

---

> be considerate about what you release

- **Poka yoke** = only ne way to do things
  - avoid Mistakes
  - fool Proofing

> Code is not reusable, abstractions are reusable

> Code for your use-case (not for re-use)

- SOLID, YAGNI, [calisthenics](https://github.com/ondrejbouda/knowledge/wiki/Object-calisthenics)
- immutable state of objects
- no setters
- no uninitialized properties
- no optional dependencies
- no unnecessary public methods
- no logic switch parameters (flags)
- no leaking state - `clone DateTime`
- state is private
- public methods are transactions, make it single public api:
  - `payBill() = addMoney() + markBillPaid()`

- **Assert!**

  - `
$this->wagons = (function (Wagon ...$wagons) {
        return $wagons;
    })(...$wagons);
`

  - `beberlei/assert`
  - no mixed parameter types

- **Value objects**
  - consistency
  - data validation in one place (`class EmailAddress`)
  - no mixed return types

- no fluent interfaces - break encapsulation, (im)mutability, decorators, composition: http://ocramius.github.io/blog/fluent-interfaces-are-evil/

- final classes by default

- **Extension is a different use case**
  - Does extending add meaning? If not, do not use extends.

- no traits
- ensure deep cloning, serializing

- **Testing**
  - test all scenarios
  - CRAP score < 2 => less features :)