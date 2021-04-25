# Welcome to the django-automations reference guide
## flow.Automation
## flow.Node
`flow.Node` is the base class for all nodes. **It is never directly used in any automation.**

It defines the following modifiers
* `.Next(node)` sets the node to continue with after finishing this node. If omitted the automation continues with the chronologically next node of the class. `.Next` resembles a goto statement.
* `.AsSoonAs(condition)` waits for condition before continuing the automation. If condition is `False` the automation is interrupted and `condition` is checked the next time the automation instance is run.
* `.AfterWaitingUntil(datetime)` stops the automation until the specific datetime has passed. Note that depending on how the scheduler runs the automation there might be a significant time slip between `datetime` and the real execution time. It is only guaranteed that the node is not executed before. `datetime` may be a callable.
* `.AfterPausingFor(timedelta)` stops the automation for a specific amount of time. This is equivalent to `.AfterWaitingUntil(lambda x: now()+timedelta)`.

