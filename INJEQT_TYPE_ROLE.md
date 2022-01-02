### Description

`INJEQT_TYPE_ROLE` is a tag added to class that should be instantiated with call to [[injeqt::injector::instantiate_all_with_type_role]].

### Syntax

    class Name : public QObject
    {
        Q_OBJECT
        INJEQT_TYPE_ROLE("ROLE")
    }

### Example

    class HttpListenerService : public QObject
    {
        Q_OBJECT
        INJEQT_TYPE_ROLE("SERVICE")
    }

    injector.instantiate_all_with_type_role("SERVICE");