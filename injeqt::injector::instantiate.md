### Description

`injeqt::injector::get` instantiates object of given type with all of its dependencies and then returns that object. If object has already been instantiated, it is returned.

### Syntax

    auto o = get<T>();

### Call site

`get` is typically called after injector creation to run application or do additional setup.

### Example

    injector.instantiate<Application>()->exec();

### Requirements

* `T` or type derived from `T` must be defined in exactly one of injector's [[modules|injeqt::module]]

### Throws

* `unknown_type` when `T` was not configured in injector
* `instantiation_failed` if instantiation of `T` or one of its dependencies failed
