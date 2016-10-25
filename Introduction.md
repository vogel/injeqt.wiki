Dependency injection is used to increase program modularity, extendability and testability.

For example, if you need a class that manipulates data (lets make in contacts) from database, you may be tempted to implement it as follows:

    class ContactsModel
    {
    public:
        ContactsModel()
        {
            mDatabase = std::make_unique<ContactDatabase>(...);
        }
        void addContact(const Contact &contact);
        ...
    };

This implementation bounds `ContactsModel` with specific implementation of `ContactDatabase`. It also hides dependency on `ContactDatabase` from interface, making it harder to reason about and do unit tests.

Here is version which uses Injeqt for dependency injection:

    class ContactsModel : public QObject
    {
        Q_OBJECT
    public:
        Q_INVOKABLE ContactsModel() {}
        void addContact(const Contact &contact);
        ...
    public slots:
        INJEQT_SET void setContactsDatabase(ContactDatabase *db)
        {
            mDatabase = db;
        }
    };

This version clearly exposes `ContactDatabase` as runtime dependency of `ContactsModel`. It is also easy to turn `ContactDatabase` into interface and provide real implementation with proper configuration of an Injeqt [[module|injeqt::module]]. Modularity increased, and testing becomes easy, as you can now make `ContactsModel` use mocked version of `ContactDatabase`.

There is a lot of dependency injection frameworks for bytecode based languages like Java and C#, for instance Guice and Spring. C++ lacks reflection facilities that make dependency injection so powerfull in these languages.

Injeqt is an attempt to build a powerful and reliable dependency injection framework on Qt's reflection based on MOC (meta-object compiler). For version 0.1 some basic features were implemented.