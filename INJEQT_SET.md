### Description

`INJEQT_SET` is a tag added to slot method that is used to set dependency on an object.

### Syntax

    private slots:
        INJEQT_SET void name(Type *);

Method tagged with `INJEQT_SET` must be declared as slot (usually private), because such a method must be available in `QMetaObject` and it is not possible to tag a methods that is already tagged with `Q_INVOKABLE`.

### Call order

All `INJEQT_SET` methods of an object (defined it its type or in its ancestors) are called before any of the `INJEQT_INIT` methods. Order of calling `INJEQT_SET` methods in unspecified.

`INJEQT_SET` methods are called for objects:
* added with [[injeqt::injector::add_type]]
* added with [[injeqt::injector::add_factory]]
* passed as parameters to [[injeqt::injector::injeqt_into]]

`INJEQT_SET` methods are not called for objects:
* added with [[injeqt::injector::add_ready_object]]

### Example

    private slots:
        INJEQT_SET void setParser(Parser *parser) { m_parser = parser; }
