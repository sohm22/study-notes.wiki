
Java’s ability to handle overloaded methods, autoboxing, and unboxing can sometimes be confusing, especially when dealing with method calls involving different types. This guide explains how the Java compiler determines which method to call in various scenarios.

## Scenario 1

```start-java
fun1(5);

Integer fun(Integer a) { return a; }
```end-java

### Explanation:

- In this scenario, a method call `fun1(5)` is made with the integer literal `5`.
- The only method defined is `Integer fun(Integer a)`.
- Since there is no method named `fun1`, this will result in a **compilation error** due to the method name mismatch.
- If the call were corrected to `fun(5)`, the compiler would convert the `int` literal `5` to `Integer` due to **autoboxing** (converting a primitive `int` to an `Integer` object).
- Thus, `fun(5)` would successfully call `Integer fun(Integer a)`.

## Scenario 2

```start-java
fun(Integer.valueOf(6));

int fun(int a) { return a; }
```end-java

### Explanation:

- In this scenario, `fun(Integer.valueOf(6))` is called, passing an `Integer` object.
- The defined method is `int fun(int a)`, which takes a primitive `int`.
- Java automatically performs **unboxing**, converting the `Integer` object to a primitive `int`.
- As a result, `fun(Integer.valueOf(6))` calls `int fun(int a)`.

## Scenario 3: Both Methods Are Present

```start-java
fun1(5);
fun(Integer.valueOf(6));

Integer fun(Integer a) { return a; }
int fun(int a) { return a; }
```end-java

### Explanation:

- Both overloaded versions of the `fun` method are present: one accepting an `Integer` and the other an `int`.
- For the call `fun1(5)` (assuming it is meant to be `fun(5)`):
  - The argument `5` is an `int`, so the compiler chooses `int fun(int a)` because it matches exactly without requiring boxing.
- For the call `fun(Integer.valueOf(6))`:
  - The argument is an `Integer`, so the compiler calls `Integer fun(Integer a)`.

## Key Points

1. **Method Overloading**: Java resolves overloaded methods based on argument types.
2. **Autoboxing**: Converts primitives (`int`) to their corresponding wrapper types (`Integer`).
3. **Unboxing**: Converts wrapper types (`Integer`) back to their primitive types (`int`).
4. **Exact Match Preference**: The compiler prioritizes exact type matches over autoboxing or unboxing.

These rules help the Java compiler decide which method to call, ensuring the most efficient and correct behavior based on the method signatures provided.
