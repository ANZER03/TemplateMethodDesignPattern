# Template Method Design Pattern

This project demonstrates the implementation of the **Template Method** design pattern. The Template Method pattern defines the skeleton of an algorithm in a base class, allowing subclasses to override specific steps of the algorithm without changing its structure.

## Key Concepts

- **Abstract Class**: Contains the template method and defines the algorithm's structure.
- **Concrete Classes**: Implement the specific steps of the algorithm.

## Class Diagram

The following Mermaid diagram illustrates the structure of the Template Method design pattern:

```mermaid
classDiagram
    class Template {
        +TemplateMethod(a: int, b: int) void
        #step1() int
        #step2(a: int) int
        #step3(b: int) int
    }
    class TemplateImpl1 {
        +step1() int
        +step2(a: int) int
        +step3(b: int) int
    }
    class TemplateImpl2 {
        +step1() int
        +step2(a: int) int
        +step3(b: int) int
    }

    Template <|-- TemplateImpl1
    Template <|-- TemplateImpl2
```

## How It Works

1. The `Template` abstract class defines the `TemplateMethod`, which outlines the algorithm's structure.
2. Subclasses (`TemplateImpl1` and `TemplateImpl2`) implement the specific steps of the algorithm by overriding the `step1`, `step2`, and `step3` methods.

## Example Usage

Here is an example of how to use the `Template` class and its implementations:

```java
public class Main {
    public static void main(String[] args) {
        Template template1 = new TemplateImpl1();
        Template template2 = new TemplateImpl2();

        System.out.println("Using TemplateImpl1:");
        template1.TemplateMethod(5, 10);

        System.out.println("\nUsing TemplateImpl2:");
        template2.TemplateMethod(5, 10);
    }
}
```

## How to Run

1. Clone the repository.
2. Open the project in your favorite IDE (e.g., IntelliJ IDEA).
3. Run the `Main` class to see the Template Method pattern in action.

## References

- [Template Method Pattern - Wikipedia](https://en.wikipedia.org/wiki/Template_method_pattern)
- [Design Patterns: Elements of Reusable Object-Oriented Software](https://en.wikipedia.org/wiki/Design_Patterns)
