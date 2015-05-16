Experiment with using event sourcing rather than the storing just the current state of each subject/object/key.

To do this will require 
* a new StoreInterface implementation 
* storing events, eg subject, object, key, timestamp, 'action' where action is added or removed,
* subscribing to an event queue rather than using http requests to alter state

The service will still need an api to get current state for clients to use.
Could allow clients to use the mutator api or send events.