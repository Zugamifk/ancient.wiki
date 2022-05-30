# Summery
* Avoid events and callbacks
* Composition over inheritance
* Use immutable types
* Keep Unity code in a single assembly
* Keep data and ScriptableObjects in a single assembly
* Keep state model in a single assembly
* Encapsulate state changing actions using the Command pattern
* Prefer instantiable behaviour classes over singletons
* Do not cache states outside the ViewModel;
* Use singletons to reference Unity engine behaviours - game loop lifecycle, assetdatabase, Application etc.
* Encapsulate complex behaviours in separate assemblies with minimal public interfaces.
* All strings should be public consts in an easily accessible shared assembly

# Main Ideas
##  Prefer components over inheritance
* https://stackoverflow.com/questions/49002/prefer-composition-over-inheritance

Composition is an architectural pattern where shared behaviours are encapsulated in types with the sole function of handling that behaviour.
Specialized or complex types are built by composing the behaviour of other types to create new behaviours.

Composition is an pattern that can be used in conjustion with inheritance but it solves the same problems and mixing the two approaches confuses the architecture overall. It is better to choose one approach for a given module.

There are many problems with using inheritance, which composition solves.

### It is difficult to understand type hierarchies.
Type hierarchies are created out of necessity, but there is no rule about how many layer of abstraction may exist in the hierarchy, or from which point in the hierarchy a new type should derive. 
Composition allows putting shared behavior into a type that each specialized type can instantiate as needed. Base class behaviours can be broken up into multiple classes and each concrete class can implement only the behaviours it depends on.

### Difficult to modify behaviour of base classes - must consider the effects on all inherited classes. This also makes deciding the best place for a given behaviour in the hierarchy difficult to decide.
### Abstract classes re unintuitive and exist as boilerplate. Base class behaviours are created to share code and avoid duplication. 
### With only a single base class allowed, multiple inheritance is partially supported using interfaces which require duplication of code where shared behaviours are needed. 
### Unless all classes are marked abstract or sealed, deciding the needed type for a variable becomes difficult. If only a less derived behaviour is needed, only the declaring type needs to be instantiated. This will need to be changed later as an instance's requirements change which will cascade changes to type declarations on all its dependencies.
### Managing collections of abstract types introduces unneeded complications.
### Handling generics with large type hierarchies is difficult.
### Inherited serializable types do not serialize safely. 
