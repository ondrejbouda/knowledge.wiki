* https://www.slideshare.net/rosstuck/models-and-service-layers-hemoglobin-and-hobgoblins
* https://www.youtube.com/watch?v=ajhqScWECMo

---

> Problem with anemic domain model is that they incur costs of domain model with no benefits.

## CRUD
* anemic model
* hard to maintain
* bad testability
* SRP violation
* BUT: easy, sometimes best

## Service layer / Application service / DDD
* can service more user interfaces
* decoupled from frameworks
* "in-between" controller and model
* throws domain specific exceptions
* PROS: extendability, protection, readability, discoverability

## Transaction scripts
> Organizes business logic by procedures, where each procedure handles a single request from the presentation.
- orchestration - transactions, security, notifications
- facade
- fat model, skinny controller

## Repository
- hide behind interface
- decouple
- decorate (cache)
- use criteria

## Inverse Biggie Law
- more classes
- more decoupling and reduced design issues

## Avoid lasagna code
- sparse services, not for all objects
- use aggregate roots
- use interfaces

## Domain events
- observer pattern
- "raise" event, release events, dispatch events
- logic in one place, can be handled by several listeners
- sometimes not easy to debug

## Separate model from controller
- view model, use DTOs
- do not let cotroller manipulate domain objects

## Commands
- command objects
- execute method
- handlers or execute itself, whatever
- common command bus, routing
- command bus can have multiple implementation - validation, logging, transactions
- PROs: fewer dependencies, simple layers, easy to test

# CQRS
- two models, two systems
- change data, read data
- commands + view models
- entities + sql queries (for example)
- different repositories
- commands cannot return state -> UUID
- can use separate databases (mysql, redis)

## PROs, CONs
- big mental leap
- more LOC
- not for every domain
> If domain has no inherent race condition, probably doesn't need CQRS.
- easy to scale
- bears complexity
- better async operations
- event sourcing

## Sources
- https://github.com/beberlei/litecqrs-php
- https://github.com/broadway/broadway
- https://github.com/gregoryyoung/m-r

## Event sourcing
- store domain events, not state itself
- snapshots, debugging, audit logs, bisness intelligence

# Change
> A foolish consistency is the hobgoblin of little minds.
- do best today, if tommorow brings change, do not feel bad
- strong techniques, weakly held

