# Annotations
## Quick Snippets
### Generate UUID identity
```java
 @Id
    @Column(columnDefinition = "BINARY(16)")
    @GeneratedValue(generator = "system-uuid", strategy = GenerationType.IDENTITY)
    @GenericGenerator(name = "system-uuid", strategy = "org.hibernate.id.UUIDGenerator")
```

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

## Validation
### [javax.validation.constraints](https://docs.jboss.org/hibernate/beanvalidation/spec/2.0/api/javax/validation/constraints/package-summary.html)


Annotation Type | Description
-- | --
AssertFalse | The annotated element must be false.
AssertFalse.List | Defines several AssertFalse annotations on the same element.
AssertTrue | The annotated element must be true.
AssertTrue.List | Defines several AssertTrue annotations on the same element.
DecimalMax | The annotated element must be a number whose value must be lower or equal to the specified maximum.
DecimalMax.List | Defines several DecimalMax annotations on the same element.
DecimalMin | The annotated element must be a number whose value must be higher or equal to the specified minimum.
DecimalMin.List | Defines several DecimalMin annotations on the same element.
Digits | The annotated element must be a number within accepted range.
Digits.List | Defines several Digits annotations on the same element.
Email | The string has to be a well-formed email address.
Email.List | Defines several @Email constraints on the same element.
Future | The annotated element must be an instant, date or time in the future.
Future.List | Defines several Future annotations on the same element.
FutureOrPresent | The annotated element must be an instant, date or time in the present or in the future.
FutureOrPresent.List | Defines several FutureOrPresent annotations on the same element.
Max | The annotated element must be a number whose value must be lower or equal to the specified maximum.
Max.List | Defines several Max annotations on the same element.
Min | The annotated element must be a number whose value must be higher or equal to the specified minimum.
Min.List | Defines several Min annotations on the same element.
Negative | The annotated element must be a strictly negative number (i.e.
Negative.List | Defines several Negative constraints on the same element.
NegativeOrZero | The annotated element must be a negative number or 0.
NegativeOrZero.List | Defines several NegativeOrZero constraints on the same element.
NotBlank | The annotated element must not be null and must contain at least one non-whitespace character.
NotBlank.List | Defines several @NotBlank constraints on the same element.
NotEmpty | The annotated element must not be null nor empty.
NotEmpty.List | Defines several @NotEmpty constraints on the same element.
NotNull | The annotated element must not be null.
NotNull.List | Defines several NotNull annotations on the same element.
Null | The annotated element must be null.
Null.List | Defines several Null annotations on the same element.
Past | The annotated element must be an instant, date or time in the past.
Past.List | Defines several Past annotations on the same element.
PastOrPresent | The annotated element must be an instant, date or time in the past or in the present.
PastOrPresent.List | Defines several PastOrPresent annotations on the same element.
Pattern | The annotated CharSequence must match the specified regular expression.
Pattern.List | Defines several Pattern annotations on the same element.
Positive | The annotated element must be a strictly positive number (i.e.
Positive.List | Defines several Positive constraints on the same element.
PositiveOrZero | The annotated element must be a positive number or 0.
PositiveOrZero.List | Defines several PositiveOrZero constraints on the same element.
Size | The annotated element size must be between the specified boundaries (included).
Size.List | Defines several Size annotations on the same element.

---

## Lombok
### ***Needs to be above micronaut annotations on classpath in gradle***
```groovy
  annotationProcessor 'org.projectlombok:lombok:1.18.24'
```

### ***For lombok to recognize micronaut annotations and inject into constructor***

> create lombok.config at root, insert line:
> 
>> ```propeties
>>    lombok.copyableannotations += io.micronaut.core.annotation.Nullable
>> ```