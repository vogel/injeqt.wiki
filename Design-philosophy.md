### Single responsibility

Injeqt is created with only one task to do - to provide dependency injection for Qt-based applications that is similar in use to [Java Guice](https://github.com/google/guice). It is simple to use and uses configuration classes (modules) instead of external XML or Json files.

### Simplicity

Injeqt does not have any advanced features like scopes (these can be emualted with [subinjectors](../Subinjectors)), nor advanced bindings known from Guice.

Resolving objects is done only with types - if a given interface is requested, and only one registered object implements it - it is provided. If more than two objects implement that interface - exception is thrown.

### One feature at a time

Only one major feature is added to Injeqt between releases. This allows for careful testing and finding all corner cases. Before each Injeqt release a new [Kadu](http://www.kadu.im) is released that extensively uses that feature. This provides nice testing ground on big real-life application with plugins.

### Almost full test coverage

Injeqt's unit-test coverage approaches 95%. It is very important for this project to have all corner-cases checked and all behaviors unchanged between releases.