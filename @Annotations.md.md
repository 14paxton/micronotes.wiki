# Annotations
## Core
### [io.micronaut.core.annotation](https://docs.micronaut.io/3.4.2/api/index.html?io/micronaut/core/annotation/package-summary.html)

Blocking | A marker annotation for methods that are blocking.
-- | --
Creator | An annotation applicable to a constructor that provides a hint as to which constructor is the primary constructor.
EntryPoint | EntryPoint is a meta-annotation used on other annotations to indicate that the annotated element is an entry point into the framework from the outside.
Experimental | Annotates a class or method as being experimental and subject to change or removal.
Generated | A marker annotation for methods that are generated though an annotation processor.
Indexed | An annotation that can be used on types where there may be many implementations of a particular interface.
Indexes | Allows Indexed to be repeatable.
InstantiatedMember | An annotation that can be used on another annotation member that returns a class to indicate that the value of the annotation should be populated as an instance of the specified class.
Internal | Annotates a class or method regarded as internal and not for public consumption.
Introspected | An annotation that indicates a type should produce a BeanIntrospection at compilation time.
Introspected.IndexedAnnotation | Allow pre-computed indexes for property lookups based on an annotation and a member.
NonBlocking | A marker annotation for methods that are non-blocking.
NonNull | A common annotation to declare that annotated elements cannot be null.
Nullable | A common annotation to declare that annotated elements can be null under some circumstance.
Order | Annotation for objects that are ordered.
ReflectiveAccess | Descriptive annotation that can be used to declare a field, method, constructor and types for reflective access.
TypeHint | The type hint annotation is a general annotation that can be used on interfaces to provide additional information about types used at runtime.
UsedByGeneratedCode | A marker annotation indicating that a method is used by generated code and should not be modified or removed otherwise a binary compatibility problem will be introduced.

---

## [Data](https://micronaut-projects.github.io/micronaut-data/latest/guide/) 
### [io.micronaut.data.annotation](https://micronaut-projects.github.io/micronaut-data/1.0.x/api/io/micronaut/data/annotation/package-summary.html)


Annotation Type | Description
-- | --
AutoPopulated | Meta annotation to identity annotations that are auto-populated by the Micronaut Data.
DataTransformer | Generic version of allowing transformations to be applied when reading or writing data to and from the a database.
DateCreated | Can be applied to date type to indicate the property should be populated when it is first inserted.
DateUpdated | Can be applied to date type to indicate the property should be populated when it was last updated.
Embeddable | Annotation to be used on POJOs that are embeddable in MappedEntity types.
EmbeddedId | Annotation that specifies the embedded ID.
GeneratedValue | Designates a property as a generated value.
Id | Designates a field or method that is annotated with the Id of an entity.
Join | A @Join defines how a join for a particular association path should be generated.
MappedEntity | Designates a class as being persisted.
MappedProperty | Designates a method or field that is mapped as a persistent property.
Query | Defines the query string such as SQL, JPA-QL, Cypher etc that should be executed.
QueryHint | Provides a query hint to the underlying query implementation.
Relation | Annotation used to indicate a field or method is a relation to another type.
Repository | Designates a type of a data repository.
RepositoryConfiguration | Models compilation time configuration for the repository.
Transient | Annotation used to indicate a field or method is transient and not persisted.
TypeDef | Type definitions allow associated existing types with a specify DataType.
TypeRole | A type role indicates a method element in a repository that plays a role in query execution and should not be factored into query calculation but instead made available at runtime using the specified role name.
Version | Designates a field or method that is used to version an entity.
Where | There Where annotation allows augmenting the WHERE statement of generated queries with additional criterion.


***In the case of using JPA only a subset of annotations are supported including the following:***

- Basic: @Table @Id @Version @Column @Transient @Enumerated

- Embedded definition: @Embedded @EmbeddedId @Embeddable

- Relationship mapping: @OneToMany @OneToOne @ManyToOne @ManyToMany

- Join specification: @JoinTable @JoinColumn

- Type converters: @Convert @Converter and AttributeConverter interface


---

## Lombok
### ***Needs to be above micronaut annotations on classpath***

### ***For lombok to recognize micronaut annotations and inject into constructor***

> create lombok.config at root, insert line:
> 
>> ```propeties
>>    lombok.copyableannotations += io.micronaut.core.annotation.Nullable
>> ```