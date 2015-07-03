Dependency Injection
====================

These are the things I want from a dependency framework.  There are a few problems I've seen with typical DI systems: see **TODO**.

Define Scopes
-------------

I want the system to support nested "scopes".  E.g., a root scope opened when the server starts
and a "request scope" opened for each incoming Http request.

Scopes are a tree.  There's one common root scope but any number of possible child scopes.

I'd prefer to define all the scopes I'll be using up front at the start of the application.

I could imagine this looking as such:

```cs
public static class ApplicationScopes
{
  public static ScopeKey Root;
  public static ScopeKey Request;
  public static ScopeKey BackgroundProcess;

  static ApplicationScopes()
  {
    Root = ScopeKey.Root;
    Request = new ScopeKey(Root);
    BackgroundProcess = new ScopeKey(Root);
  }
}
```

Register Services
-----------------

Once scopes are defined I'd want to register components into each scope.  A component
is a concrete type, with a build plan and a sharing plan.

A component can expose 1 or more "services".  Defining a service basically is a way of
saying "when someone asks for _service_, give them _component_".  Primarily a service
is an interface (type) which will be needed, but could also contain other metadata.

Components have build plans.  A build plan specifies how the component will be created.
In order to have a functioning system I want a few basic build plans:

1. **Constructor** - component is build by calling the component type's constructor.
   Any parameters to the constructor are resoved as components.

   Classes may commonly have multiple constructors.  If so, the one with the most
   parameters will be used.  If that is ambiguous then the registration will fail.

2. **Expression** - component is registered with a lambda expression:

  ```cs
  thingIRegisterInto.Register(
    scope => MyClass.Create(scope.Resolve<IFoo>()));
  ```

  This is an `Expression<Func<IScope, T>>`.  The container can analyze this expression
  to determine which components will be needed to satisfy the registration.

3. **Premade Singleton** - the code doing the registration may already have access to
  a premade object.  It should be able to hand this over as a singleton to be used.

4. **Handoff** - Similarly, there are cases where the object to be shared in a scope
  may need to be provided from the outside, but where said object isn't available
  until the scope is actually created.  For instance, making a `HttpRequestBase`
  available at a request scope is common, but the actual object needs to be provided
  by Asp.Net.  It's available as the request scope begins, but not during application
  start.

  I want to define that the handoff will occur at application start so that the system
  can verify that all the build plans are sensible.  I want the scopes which require
  a handoff to fail if the handoff isn't provided when the scope is opened.

### Conflicting Registrations

If you register the same service twice, which component will be used?  There are a few
scenarios here.

Multiple registrations may imply that what's actually desired is an array of services.
The *actual* service is `IEnumerable<T>`.  To support this the initial registration
for the service should specify that the registration is intended for use in a collection.

Multiple registrations may imply that the service will be resolved by metadata.  This,
I'd argue, means that although the service's .Net type is the same it's actually a different
service.  There's no ambiguity, callers will have to resolve the service by metadata;
they won't be able to resolve by type alone.

Multiple registrations may imply a decorator.  One component is intended as the *root*
while the rest of the registrations decorate the root and each other.  This seems complex,
but it allows for adding pluggable aspects to systems: logging, throttling, retry, etc.
If a registration is intended to be a decorator it shouldn't be an issue to declare such;
you'd identify which service you're decorating, not which component.

Multiple registrations may occur when registrations are placed at multiple scopes.
For example, I may define an ILogger service at the root scope for basic logging and
another at request scope which can additionally log the user information.

Completing registration
------------------------

When registration is completed the root scope is opened.  At this time the registrations
are checked to ensure that each component can conceivably be resolved.  Optionally,
a set of services can be identified as the ones which will be requested from outside;
if provided the system can verify that no extraneous services or components are registered.

A scope is `IDisposable`.  Components registered into a scope live for the duration of
their scope and are disposed at the end of the scope.

Scopes provide methods to open nested scopes, who should have been defined during application
start.  Opening a nested scope does not trigger a registration check; the root scope handled
all of that already.










   d

   d

   d

   d

   d

   d
