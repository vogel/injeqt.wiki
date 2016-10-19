### Description

`injeqt::module::add_ready_object` adds a type to injector with already instantiated object.

### Syntax

    add_ready_object<T>(object);

### Call site

`add_ready_object` is typically only called from constructors of types inheriting from [[injeqt::module]]. Calls to `add_ready_object` made after module is passed to [[injeqt::injector]] constructor are meaningless and have no effect.

### Example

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

### Requirements

* `T` must be derived from `QObject` (directly or indirectly)
* `T` must use `Q_OBJECT` macro
* `object` must be pointer to object of type `T` or type derived from `T`

### Throws

	 * @throw qobject_type when passed type @p T represents QObject
	 * @throw invalid_qobject when passed @p object is nullptr or does not have valid QMetaObject
	 * @throw interface_not_implemented when passed @p object does not implements type @p T

* `qobject_type` when `T` is `QObject`, not derived from it
* `invalid_qobject` when `object` is `nullptr`
* `interface_not_implemented` when `object` does not points to object of type `T` or type derived from `T`

### Object initialization

* `object` is already initialized, injector does nothing
* no [[INJEQT_SET]] methods of `object` are called
* no [[INJEQT_INIT]] methods of `object` are called

### Object destruction

* object is not owned by injector so it has to be destructed by other means
* as injector does not know when object will be destructed, no [[INJEQT_DONE]] method is called
* object can be explicitly owned by [[injeqt::module]] class (as in example, in `std::unique_ptr` wrapper), then it will be destructed along with injector (but still no [[INJEQT_DONE]] method is called)
