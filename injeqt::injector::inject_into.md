### Description

`injeqt::injector::inject_into` injects dependencies into existing object, usually created without using injector. It first calls all `INJEQT_SET` methods available in `object` with proper dependencies (instantiating them if necessary), then it call all `INJEQT_INIT` methods available in `object` with unspecified order.

### Syntax

    inject_into(QObject *object);

### Call site

`inject_into` is typically called after a new object was created without use of injector.

### Example

    injector.inject_into(widget);

### Requirements

* `object` must have not have any invalid `INJEQT_SET` or `INJEQT_INIT` method

### Throws

* `invalid_setter` if any tagged setter of `object` has parameter that is not a `QObject`-derived pointer
* `invalid_setter` if any tagged setter of `object` has parameter that is a `QObject` pointer
* `invalid_setter` if any tagged setter of `object` has parameter that is a `QObject`-derived pointer of not configured type
* `invalid_setter` if any tagged setter of `object` has other number of parameters than one
