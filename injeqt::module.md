### Description

`injeqt::module` is a base class for creating Injeqt modules.

Module is an object that collects types for injection. Usually injector is created with more than one module - each should group classes by their usage. For example, if your application has configuration and stores some data about users and books, then it could define these modules: ConfigurationModule, UserModule and BookModule.

### Syntax

    class <module_name> : public injeqt::module
    {
    public:
        explicit <module_name>(<module_parameters>)
        {
            <set of add_type, add_factory and add_ready_object calls>
        }
    };

### Example

    class ConfigurationModule : public injeqt::module
    {
    public:
        ConfigurationModule()
        {
            add_type<ConfigurationManager>();
            add_type<ConfigurationReader>();
            add_type<ConfigurationWriter>();
        }
    };

This class makes three types available to injector: `ConfigurationManager`, `ConfigurationReader` and `ConfigurationWriter`.

### Methods

 * [[injeqt::module::add_type]]
 * [[injeqt::module::add_factory]]
 * [[injeqt::module::add_ready_object]]

## Responsibilities

Providing list of class is not the only one responsibility of module. If [[injeqt::module::add_ready_object]] method is used, then it is generally a good idea to make module an owner of object added with that method (e.g. make module responsible for destroying this object at end of module lifetime).

This responsibility can also be moved to owner of injector, which in such a case should ensure that any object added with [[injeqt::module::add_ready_object]] method outlives the injector.
