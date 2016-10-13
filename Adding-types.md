## Introduction

Injeqt must know about types that it will have to inject as dependencies into your objects. There are currently three ways to do it, depending on how the object are constructed:

* [By default constructor](#by-default-constructor)
* [By factory](#by-factory)
* [With already existing instance](#with-already-existing-instance)

All of these methods require calling appropriate method in [Module](Modules) constructor.

## By default constructor

To allow object of given type `T` to be created by their default constructor following requirements must be met:
* `T` must be derived from `QObject` (directly or indirectly)
* `T` must use `Q_OBJECT` macro
* `T` must have a default constructor marked with `Q_INVOKABLE`
* call to `add_type<T>()` must be present in exactly one module of injector

Objects created by default constructor have following properties:
* are owned by injector
* their dependencies are resolved and `INJEQT_SET` method called
* their `INJEQT_INIT` methods are called after all `INJEQT_SET` methods
* their `INJEQT_DONE` methods are called before destruction, when all dependencies are still available

For example, following class `Configuration` meets these requirements:

    class Configuration : public QObject
    {
        Q_OBJECT
    public:
        Q_INVOKABLE explicit Configuration();
    };

    class ConfigurationModule : public injeqt::module
    {
    public:
        ConfigurationModule()
        {
            add_type<Configuration>();
        }
    };

## By factory

To allow object of given type `T` to be created by factory `F` following requirements must be met:
* `T` must be derived from `QObject` (directly or indirectly)
* `T` must use `Q_OBJECT` macro
* `F` must be known to injector
* `F` must have exactly one method marked `Q_INVOKABLE` that returns `T*` and takes no parameters
* call to `add_factory<T, F>()` must be present in exactly one module of injector

Objects created by factory have following properties:
* are not owned by injector, it is advised to make them owned by their factory classes
* their `INJEQT_SET`, `INJEQT_INIT` and `INJEQT_DONE` methods are ignored

For example, following class `Configuration` meets these requirements:

    class Configuration : public QObject
    {
        Q_OBJECT
    public:
        explicit Configuration(QString path);
    };

    class ConfigurationFactory : public QObject
    {
        Q_OBJECT
    public:
        Q_INVOKABLE ConfigurationFactory();
        Q_INVOKABLE Configuration * createConfiguration() const;
    };

    class ConfigurationModule : public injeqt::module
    {
    public:
        ConfigurationModule()
        {
            add_type<ConfigurationFactory>();
            add_factory<Configuration, ConfigurationFactory>();
        }
    };

`std::unique_ptr<T>` cannot be used instead of `T` as a return type of factory method because of limitation in Qt reflection capabilities.

Factory class must be available to injector, but can be added in any module and in any of ways presented here.

## With already existing instance

Sometimes it is required to provide injector with already created instance of a type `T`. In such case it has to met following requirements:
* `T` must be derived from `QObject` (directly or indirectly)
* `T` must use `Q_OBJECT` macro

Objects added as ready have following properties:
* are not owned by injector, it is advised to make them owned by their module
* their `INJEQT_SET`, `INJEQT_INIT` and `INJEQT_DONE` methods are ignored

For example, following class `Configuration` meets these requirements:

    class Configuration : public QObject
    {
        Q_OBJECT
    public:
        explicit Configuration(QString path);
    };

    class ConfigurationModule : public injeqt::module
    {
       std::unique_ptr<Configuration> m_configuration;
    public:
        ConfigurationModule(QString path)
        {
            m_configuration = std::make_unique<Configuration>(path);
            add_ready_object<Configuration>(m_configuration.get());
        }
    };
