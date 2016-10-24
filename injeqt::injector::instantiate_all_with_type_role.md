### Description

`injeqt::injector::instantiate` instantiates object of all types registered using [[INJEQT_TYPE_ROLE]] with given role and all of theirs dependencies.

### Syntax

    instantiate_all_with_type_role(role);

### Call site

`instantiate` is typically called after injector creation to run service objects.

### Example

    injector.instantiate_all_with_type_role("STARTUP");
    injector.instantiate_all_with_type_role("SERVICE");

### Throws

* `instantiation_failed` if instantiation of types registered with given role failed
