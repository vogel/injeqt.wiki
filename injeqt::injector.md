### Description

[[injeqt::injector]] is main class of Injeqt. Its main purpose is to gather list of types and dependencies between them, and then instantiating objects of these types in proper order and resolving these dependencies.

To teach injector of types in your application, create it with list of [[modules|injeqt::module]].

### Constructors

#### `explicit injector(std::vector<std::unique_ptr<module>> modules)`

This constructor creates injector that knows about all of types added in constructor of `modules` objects. Injector takes ownership of all `modules` objects. No other objects are instantiated at this moment.

#### `explicit injector(std::vector<injector *> super_injectors, std::vector<std::unique_ptr<module>> modules)`

This constructor creates injector that knows about all of types added in constructor of `modules` objects and also of all types that `super_injectors` know of. Injector takes ownership of all `modules` objects. No other objects are instantiated at this moment. When an object belonging to one of `super_injectors` types is requested, then instance from that `super_injector` is used. This allows for reusing of existing master objects in subinjectors.

### Methods

* [[injeqt::injector::get]]
* [[injeqt::injector::inject_into]]
* [[injeqt::injector::instantiate]]
* [[injeqt::injector::instantiate_all_with_type_role]]

## Responsibilities

As injector owns [[modules|injeqt::module]] it also indirectly owns all objects that [[modules|injeqt::module]] own. It means all objects whose types were added with [[injeqt::module::add_type]] or [[injeqt::module::add_factory]]. If [[injeqt::module::add_ready_object]] method is used, then injector only own this object, if [[module|injeqt::module]] does it explicitly, for example by using `std::unique_ptr` for it.
