###  Prefer components over inheritance
* https://stackoverflow.com/questions/49002/prefer-composition-over-inheritance

There are many problems with using inheritance:
* Difficult to understand type hierarchies.
* Difficult to modify behaviour of base classes - must consider the effects on all inherited classes. This also makes deciding the best place for a given behaviour in the hierarchy difficult to decide.
* Abstract classes re unintuitive and exist as boilerplate. Base class behaviours are created to share code and avoid duplication. 
* With only a single base class allowed, multiple inheritance is partially supported using interfaces which require duplication of code where shared behaviours are needed. 
* Unless all classes are marked abstract or sealed, deciding the needed type for a variable becomes difficult. If only a less derived behaviour is needed, only the declaring type needs to be instantiated. This will need to be changed later as an instance's requirements change which will cascade changes to type declarations on all its dependencies.
* Managing collections of abstract types introduces unneeded complications.
* Handling generics with large type hierarchies is difficult.
* Inherited serializable types do not serialize safely. 
