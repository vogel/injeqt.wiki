### Description

`injeqt::module::add_factory` adds a type to injector that will be instantiated using a factory method of other object.

### Syntax

    add_factory<T, F>();

### Call site

`add_factory` is typically only called from constructors of types inheriting from [[injeqt::module]]. Calls to `add_factory` made after module is passed to [[injeqt::injector]] constructor are meaningless and have no effect.

### Example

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

### Requirements

* `T` must be derived from `QObject` (directly or indirectly)
* `T` must use `Q_OBJECT` macro
* `F` must be known to injector
* `F` must have exactly one method marked `Q_INVOKABLE` that returns `T*` and takes no parameters
* call to `add_factory<T, F>()` must be present in exactly one module of injector

### Throws

* `qobject_type` when `T` is `QObject`, not derived from it
* `qobject_type` when `F` is `QObject`, not derived from it
* `unique_factory_method_not_found` when F does not have exactly one method marked `Q_INVOKABLE` that returns `T*` and takes no parameters

### Object initialization

* when object of type `T` is requested, injector ensures that `F` is instantiated and all dependencies of `T` are also instantiated
* `F` factory method returning `T *` is called
* all [[INJEQT_SET]] methods are called for each dependency of `T` with valid objects (with unspecified order)
* all [[INJEQT_INIT]] methods of `T` are called (with unspecified order)

### Object destruction

* object is only destructed if it was created before
* when injector object is about to be destructed, all [[INJEQT_DONE]] methods of `T` are called (with unspecified order)
* object is destructed
