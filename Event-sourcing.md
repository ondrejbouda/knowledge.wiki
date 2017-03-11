## source
- https://martinfowler.com/eaaDev/EventSourcing.html (main)

---

> Capture all changes to an application state as a sequence of events.

- a change is stored as an event object
- in the sequence they were applied
- now we have a log of changes

> The key to Event Sourcing is that we guarantee that all changes to the domain objects are initiated by the event objects.

## Needed for

- complete rebuild - rerun events on empty application
- temporal query - rerun events up to particular time
- event replay - reverse, fix past event, replay

## Storage

- cache state
- state is derivable from log, can be replayed

## Where to put the handling logic

- domain logic - manipulate state
- selection logic - choose which domain logic to run

> All things being equal you want the processing selection logic in the event itself, since that's the thing that varies with the type of event.

- if we don't want reversable events, domain model can be ignorant of the event log
- otherwise domain model needs to store and retireve state, be aware of the log

## Reversing

- straightforward - difference (add $10, not set balance to $XX)
- store everything needed in event

## External systems

- updates - use a gateway, disable during replay
- queries (exchange rate) - ask for past data, remember on gateway
- interactions - worst

## When to use - benefits

- audit log (accounting)
- debugging
- parallel models, retroactive events (?)
- more loosely coupled, event-driven systems (scalability)

---
## other sources
- https://medium.com/@assertchris/event-sourcing-153cb9c354c3#.9ezm3h4v7
- https://www.reddit.com/r/PHP/comments/2av14q/a_summary_of_event_sourcing_in_php/
- https://www.phproundtable.com/episode/event-sourcing-in-php
- https://nicolaswidart.com/blog/get-up-and-running-with-event-sourcing
- https://github.com/broadway/broadway/