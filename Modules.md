## What is a module?

Module is an object that collects types for injection. Usually injector is created with more than one modules - each should group classes by their usage. For example, if your application has configuration and stores some data about users and books, then it could define these modules: `ConfigurationModule`, `UserModule` and `BookModule`.

## Definition

Module classes must derive from `injeqt::module` and do all their work in constructor. Here is a simple example:

    class KADUAPI ConfigurationModule : public injeqt::module
    {
    public:
        ConfigurationModule()
        {
            add_type<ConfigurationManager>();
            add_type<ConfigurationReader>();
            add_type<ConfigurationWriter>();
        }

        virtual ~ConfigurationModule() = default;
    };

This module makes three types available to each injector that includes that module.

## Responsibilities

Providing list of class is not the only one responsibility of module. If `add_ready_object` method is used, then it is generally a good idea to make module an owner of object added with that method (e.g. make module responsible for destroying this object at end of module lifetime).

This responsibility can also be moved to owner of injector, which in such a case should ensure that any object added with `add_ready_object` method outlives the injector.

## Adding modules to injector

When all your modules are ready, it is time to add them into injector. Injector accepts modules as vector of `std::make_unique<injeqt::module>`:

    auto modules = std::vector<std::unique_ptr<injeqt::module>>{};
    modules.emplace_back(std::make_unique<ConfigurationModule>());
    modules.emplace_back(std::make_unique<UserModule>());
    modules.emplace_back(std::make_unique<BookModule>());

    auto injector = injeqt::injector{std::move(modules)};

And injector is ready to use.

