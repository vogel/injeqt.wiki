## Adding modules to new injector

When all your [modules](Modules) are ready, it is time to add them into injector. Injector accepts modules as vector of `std::make_unique<injeqt::module>`:

    auto modules = std::vector<std::unique_ptr<injeqt::module>>{};
    modules.emplace_back(std::make_unique<ConfigurationModule>());
    modules.emplace_back(std::make_unique<UserModule>());
    modules.emplace_back(std::make_unique<BookModule>());

    auto injector = injeqt::injector{std::move(modules)};

And it is ready to use.

Unfortunately it is not possible to use initializer list to initialize vector, because initializer lists use copy construction, and `std::unique_ptr`s are not copyable.
