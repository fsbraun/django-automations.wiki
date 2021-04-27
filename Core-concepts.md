# Automations are processes
Automations are nothing but well-defined processes. 

## Events

Events can start an automation or can change its course once it is running. Django automations can be started by Django signals (see [Django documentation](https://docs.djangoproject.com/en/3.1/topics/signals/) or programmatically by instantiating an automation and callings its `.run()` method.

## Activity

Activities describe work that has to be done, either by the Django application or by an user: Send an email or update a model instance are respective examples. 

Tasks are the single units of work that is not or cannot be broken down to a further level. It is referred to as an atomic activity. A task is the lowest level activity illustrated on a process diagram. A set of tasks may represent a high-level procedure. Tasks are are atomic transactions from a Django viewpoint.

Work to be done by a user are represented by Django forms where the user has to fill in the results of her work.

At this point in time Django automations does not offer undoing a task.

## Gateways

Gateways change the flow of an automation, e.g., depending on a codition. The `Split()`/`Join()` gateway allows to parallelize the automation.