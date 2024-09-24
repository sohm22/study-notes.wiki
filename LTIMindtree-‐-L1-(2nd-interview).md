## Spring Framework

- **Spring Circular Dependency**  
  Occurs when two or more beans depend on each other, creating a loop. It can be solved using `@Lazy` or redesigning the application structure.

- **Spring Qualifier and Primary Annotations**  
  `@Qualifier` helps resolve ambiguity when multiple beans of the same type exist. `@Primary` designates a default bean to be injected if no specific qualifier is provided.

- **Spring Bean Factory and ApplicationContext**  
  `BeanFactory` is a core interface for managing beans, offering basic DI features. `ApplicationContext` extends `BeanFactory`, adding more enterprise-specific functionality like event propagation and AOP.

- **Difference Between Bean and Component**  
  `@Bean` is used to manually define a bean in a configuration class. `@Component` is used for automatic detection and registration of beans via classpath scanning.

- **Difference Between Spring Scopes**  
  Scopes define the lifecycle of a bean. Common scopes include `singleton` (one instance per Spring container) and `prototype` (a new instance each time).

- **ControllerAdvice and RestControllerAdvice (Global Exception Handler and Custom Messages to End Users)**  
  `@ControllerAdvice` handles exceptions globally for controllers, while `@RestControllerAdvice` extends it for REST APIs, allowing custom error responses for users.

- **Interceptor and Filters**  
  Filters operate on requests and responses before they reach the controller, typically for security. Interceptors focus on pre/post-processing of handler methods.

- **Maven Transitive Dependency Using an Example in Spring**  
  Transitive dependencies are dependencies that your project inherits from other dependencies. For example, including Spring Web will also pull in dependencies like `spring-core` and `spring-beans`.

## Java Core Concepts

- **Checked vs Unchecked Exception (Compile vs Runtime Exception)**  
  Checked exceptions must be declared or handled at compile-time (e.g., `IOException`). Unchecked exceptions occur at runtime and don't need explicit handling (e.g., `NullPointerException`).

- **Inheritance in Case of Data Members**  
  Data members are inherited from parent classes, but child classes can override them. However, private data members are not directly accessible in child classes.

- **Static Method, Block Usage, and When its Execution Happens**  
  Static methods and blocks belong to the class, not instances, and are executed when the class is loaded. Static blocks run first, followed by static methods.

- **What Can Be Inherited and What Cannot**  
  Methods and variables can be inherited by subclasses, but constructors and private members cannot be inherited.

- **Predicate, Consumer, Supplier**  
  Predicate evaluates a condition and returns a boolean. Consumer performs an action with a single argument, and Supplier returns a result without taking any input.

- **Functional Programming**  
  Functional programming emphasizes immutability and pure functions, where operations are treated as first-class citizens. In Java, it is supported via lambdas and functional interfaces.

- **Use of Optional Class**  
  `Optional` is used to represent the possibility of a null value, helping to avoid `NullPointerException` by providing methods like `isPresent()` and `ifPresent()`.

- **Aggregation vs Composition vs Is-a and Has-a Relationship**  
  Aggregation is a weak association where the child can exist independently of the parent. Composition is a strong association where the child's lifecycle is tied to the parent.

## Java Collections & Concurrency

- **Collections Fail-Safe vs Fail-Fast, Thread-Safe vs Non-Thread-Safe**  
  Fail-fast collections throw `ConcurrentModificationException` if modified during iteration. Fail-safe collections (e.g., `CopyOnWriteArrayList`) don’t. Thread-safe collections can be accessed by multiple threads without issues.

- **Load Factor in HashMap**  
  The load factor determines when a `HashMap` should be resized. It controls the balance between memory usage and time complexity, defaulting to 0.75.

- **What is Hash Collision**  
  A hash collision occurs when two different keys produce the same hash code. HashMaps handle collisions using chaining (linked lists or trees).

## Java Streams

- **What Makes Stream Faster**  
  Streams are faster due to internal iterations and potential for parallelism. They leverage the power of multi-core processors by easily dividing tasks.

- **In Streams, What are Intermediary and Terminators**  
  Intermediary operations (e.g., `filter`, `map`) are lazy and do not execute until a terminal operation (e.g., `collect`, `forEach`) is invoked.

## HTTP Methods

- **PUT vs PATCH Difference**  
  `PUT` is used to update a resource entirely, while `PATCH` updates partial data. `PUT` replaces the whole resource, whereas `PATCH` modifies only specified fields.

## **Problem Statement: String Compression**

- Given a string `s` of uppercase letters, compress it by replacing consecutive repeating characters with the count followed by the character. 

### Example:
#### Input:
`AAFFFBBBRRR`
#### Output:
`2A3F3B3R`
