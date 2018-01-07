## Context, preconditions
* an architecture, which places complex logic into services, not into entities (need not be strictly anemic model, just "reasonable")
* entities cannot or should not have dependecies and therefore cannot use services (typically Doctrine entities)

## Problem
* I have a polymorphic set of entity types, e.g.:
```php
class Cat implements Animal;
class Dog implements Animal;
```
* I need to run different complex operations for different types of entities

### Goal: how to separate the logic from entity and
* not violate open/closed principle
* not violate single responsiblility principle
* not violate encapsulation
* not impair code readibility and navigation through codebase too much

## Solutions

### 1. Explicitly resolving specialized service depending on type
```php
if ($animal instanceof Cat) {
    $catHandler->handle($entity );
} elseif ($animal instanceof Dog) {
    $dogHandler->handle($entity );
}
```
Pros:
* easy, straightforward

Cons:
* ugly
* will grow over time
* will be repeated in various places
* violates SRP - does more things, has more reasons to change
* violates open/closed principle - must be changed when new type is added, can easily be broken

It is best to keep logic choosing which service to use at highest level possible. Ideally there should be only one place with service choosing logic, e.g. an abstract factory.

### 2. Specialized services and resolving handler
* a more formalized version of previous solution
* specialized handler service for each type
* resolver that chooses correct specialized service
* when new type is added, new service is added and registered in resolver - can be done in container configuration
```php
interface AnimalHandler {
    function supportsTypes();
    function handle(Animal $animal);
}

class CatHandler implements AnimalHandler {
    function supportsTypes() {
        return [Cat::class];
    }
    function handle(Animal $animal) {
        $if (!($animal instanceof Cat)) {
            throw new \LogicException('Cannot handle cats...:(');
        } 
        // some logic
    }
}

class ResolvingHandler {
    /** @var AnimalHandler[] **/
    $handlersByType;
    function handle(Animal $animal) {
        $type = get_class($animal);
        $this->handlersByType[$type]->handle();
    }
}
```

Pros:
* does not violate any principles

Cons:
* there's no guarantee that every type has a handler
* not strict type security: usual implementation has interface that accepts general type and casts it to specialized, as seen in example above

It is best to keep resolving handler at highest level possible. It is even possible to wire whole service trees separately for different types, thus needing only one resolver. Navigation through codebase is seriously impaired then, though.

### 3. Inject dependency into entity via method
```php
interface Animal {
    function makeNoiseWith(NoiseMaker $noisemaker);
}

class Cat implements Animal {
    function makeNoiseWith(NoiseMaker $noiseMaker) {
        $noiseMaker->makeCatNoise();
    }
}
```
Pros:
* entity is responsible for choosing behaviour
* do not violate any principles

Cons:
* subjectively a little "dirty" - circumvents the "no dependencies" rule
* some types may not need the injected service, but must adhere to interface, thus having a misleading method signature

This is good for choosing a strategy. E.g. `User` entity gets a `PasswordEncryptionStrategy` as a method argument when asked to verify a password.

### 4. Visitor pattern
* a more formalized version of previous solution
* entity implements `visit` method, can be visited by visitor
* common `Visitor` interface, entity method can choose which method of visitor to use
* visitor doesn't know about different entity types
* there can be more Visitors doing different things
```php
interface AnimalVisitor {
    function handleCat();
    function handleDog();
}

class NoiseMakingVisitor implements AnimalVisitor {
    // implement methods
}

interface Animal {
    function accept(AnimalVisitor $visitor);
}

Dog implements Animal {
    function accept(Visitor $visitor) {
        $visitor->handleDog($this);
    }
}
```
Cons:
* a little convulted
* it is difficult to return a value, it cannot be declared in entity method signature
* it is difficult to declare throwing an exception

Pros:
* adheres to all principles
* type safe - entity must choose existing method
* cannot add new type without choosing existing functionality or implementing a new one
* visitor is an interface, more implementations can exist and only one place (entity method) chooses behaviour

This solution is good for outputting or collecting data from each of polymorphic type.
Implementation is much simpler in languages with method overloading, e.g. Java.

## Conclusion

Every solution has its pros and cons. The first one usually gets used initially, but should be exchanged for more robust one eventually, as soon as need arises to alter or extend existing code.

The more robust solutions (2 and 4) introduce significant cognitive load on reader of code, because it is not straightforward which class/method gets used in the end. It is hidden behind interface and may be configured in container. On the other hand, ideally the implementation details of different services should not be relevant.


## Sources
* all solutions presented are used in [Dáme jídlo](https://damejidlo.cz) codebase
* https://stackoverflow.com/questions/7527481/how-to-deal-with-java-polymorphism-in-service-oriented-architecture
* Clean Code, Robert Martin (page 37 - Switch statements, 299 - rule G23: Prefer polymorphism to if/else or switch/case)
* Visitor pattern: https://en.wikipedia.org/wiki/Visitor_pattern