http://ocramius.github.io/blog/when-to-declare-classes-final/

> Make your classes always final, if they implement an interface, and no other public methods are defined

> final should be used whenever possible.

* prevents inheritance chains
* encourages composition
* forces developer to think about api, shrink public api
* can be always changed in future, but cannot be changed back
