Typical DI frameworks can have a few problems.

1. **Ambiguous construction.**  It isn't always obvious, looking at the way the DI system is arranged how individual components will be constructed.  Simple rules are very helpful.

2. **Extraneous components.** Defining components and registering types into the framework which are never actually used by the application can be difficult to detect.  Classes which should be deleted from the codebase still appear to be used.

3. **Impossible build detection.** It's often possible to define registrations which the system won't be able to resolve: dependencies on unregistered interfaces, no accessible constructors, circular dependencies, etc.  When these happen, most DI systems don't provide feedback until the last possible moment: when the impossible dependency is actually resolved.  Ideally this would be detected before the system runs; failing that there should be some way to request a complete check of all registrations.

4. **Error Messaging**.  Errors will occur while building an object graph.  When this happens, understanding what happened can be difficult.  What object is being constructed and why was it being constructed?  What was the root object and what chain of dependencies led to this failing component?  What dependencies were built successfully before the failing one?
