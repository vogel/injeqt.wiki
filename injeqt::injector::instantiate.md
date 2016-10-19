### Description

`injeqt::injector::instantiate` instantiates object of given type with all of its dependencies. If object has already been instantiated, nothing is done.

### Syntax

    instantiate<T>();

### Call site

`instantiate` is typically called after injector creation to run service objects.

### Example

    injector.instantiate<HttpListenerService>();

### Requirements

* `T` or type derived from `T` must be defined in exactly one of injector's [[modules|injeqt::module]]

### Throws

* `unknown_type` when `T` was not configured in injector
* `instantiation_failed` if instantiation of `T` or one of its dependencies failed
