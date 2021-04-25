# Welcome to the django-automations reference guide
## flow.Automation
## flow.Node
`flow.Node` is the base class for all nodes. **It is never directly used in any automation.**

### Modifiers for all nodes

It defines the following **modifiers**
* `.Next(node)` sets the node to continue with after finishing this node. If omitted the automation continues with the chronologically next node of the class. `.Next` resembles a goto statement.
* `.AsSoonAs(condition)` waits for condition before continuing the automation. If condition is `False` the automation is interrupted and `condition` is checked the next time the automation instance is run.
* `.AfterWaitingUntil(datetime)` stops the automation until the specific datetime has passed. Note that depending on how the scheduler runs the automation there might be a significant time slip between `datetime` and the real execution time. It is only guaranteed that the node is not executed before. `datetime` may be a callable.
* `.AfterPausingFor(timedelta)` stops the automation for a specific amount of time. This is equivalent to `.AfterWaitingUntil(lambda x: now()+timedelta)`.

### flow.End
`flow.End` ends an automation. All finite automations need an `.End()` node. 

### flow.Repeat
`flow.Repeat` allows for repetitive automations (which do not need an `.End()` node. The repetition patter is described by **modifiers**:
* `.EveryDayAt(hour, minute)` for daily automations which need to run at a certain hour and minute.
* `.EveryHour(no_of_hours=1)` for hourly automations or automations that need to run every `no_of_hours` hour.
* `.EveryNMinutes(minutes)` for regular automations that need to run every `minutes` minutes.

### flow.Execute
`flow.Execute` runs a callable, typically a method of the automation. The method gets passed a parameter, called `task_instance` which is an instance of the `AutomationTaskModel`. It gives the method access to the processes json dataspace. 

Subclass `flow.Execute` to create your own executable nodes, e.g. `class SendEMail(flow.Execute)`. Implement a method named `method`. It gets passed a `task_instance` and all parameters of the node.

The `.OnError(next_node)` modifier defines a node to continue with in case the Execute node fails with an exception. 

### flow.If
`flow.If(condition)` is a conditional node which needs at least the `.Then()` modifier and optionally can contain an `.Else()` modifier. The  `.Then` modifier notes either a callable that is Executed (see `flow.Execute`) or another node where the automation is continued, if the condition is `True`. Correspondingly the `.Else` modifiers specifies what is to be done in case the condition is `False`. If it is omitted the automation continues with the next node.

### flow.Split()
`flow.Split()` spawns two or more paths which are to be executed independently. These nodes are given by one or more `.Next()` modifiers. (Example `flow.Split().Next(this.path1).Next(this.path2).Next(this.path3)`). These paths all need to end in a `flow.Join()` node.

### flow.Join()
`flow.Join()` stops the automation until all paths spawned by the same `flow.Split()` have arrived at this node. 