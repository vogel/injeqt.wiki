### QObject based services

All classes that are to be injected or that should have its dependencies injected must derive from `QObject`. It is restriction of Qt library as only `QObject`-based classes have `QMetaObjects` that are used by Injeqt to get
reflection data.

### Setter-based injection

All dependencies are injected by setters. Setters are defined in `slots` section
of class and must be marked with [[INJEQT_SET]] tag (`INJEQT_SETTER` is also available for
backwards compatibility).

Additional slots can be marked with [[INJEQT_INIT]] and [[INJEQT_DONE]] tags. [[INJEQT_INIT]]
methods are called after all Injeqt setters are called - this allows for proper
initializing of objects. [[INJEQT_DONE]] methods are called before injector with all its
object is destroyed. This allows for graceful shutdown when all services are still
available. Objects are destroyed only after all known [[INJEQT_DONE]] methods are called.

### Several methods of object creation

Injeqt can create object using [[default constructor|injeqt::module::add_type]] or with [[custom factories|injeqt::module::add_factory]]. It is also possible to provide [[already prepared objects|injeqt::module::add_ready_object]]. However, Injeqt only resolves dependencies
of objects created with default constructor.

### Injection into existing objects

Injeqt can also call [[INJEQT_SET]] methods on objects created outside injector infrastructure.
Call [[injeqt::injector::inject_into]] to do that. It will also call [[INJEQT_INIT]] methods
after setting all services. No [[INJEQT_DONE]] methods are called before destruction of such object.

### Small interface

Injeqt exposes only very limited interface to allow internals to change freely while maintaining
ABI and API.
