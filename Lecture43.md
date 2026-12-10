# Constructor Injection in Spring Framework (XML Configuration)

## 1. What is Constructor Injection?

Constructor Injection is a type of Dependency Injection in which Spring provides the required dependency to a class through its constructor.

In simple words:

- A class needs another class to perform some work.
- Instead of creating the dependency manually using `new`, we pass it through the constructor.
- Spring creates the required objects and injects them automatically using XML configuration.

**Remember:** In Setter Injection, Spring uses setter methods. In Constructor Injection, Spring uses constructors.

---

## 2. Understanding the Example

Let's create a simple example:

- `Engine` – represents an engine.
- `Car` – represents a car that requires an engine.
- `App` – loads the Spring container and retrieves the Car bean.

Our objective is to inject the `Engine` object into the `Car` object using Constructor Injection.

## 3. Project Folder Structure

```text
spring-core-first-project
│
├── src
│   └── main
│       ├── java
│       │   └── com
│       │       └── example
│       │           ├── App.java
│       │           ├── Engine.java
│       │           └── Car.java
│       │
│       └── resources
│           └── applicationContext.xml
│
└── pom.xml
```

We are adding two new Java classes:

1. `Engine.java`
2. `Car.java`

---

## 4. Create Engine.java

**File:** `src/main/java/com/example/Engine.java`

```java
package com.example;

public class Engine {

    public void start() {
        System.out.println("Engine started successfully!");
    }
}
```

### Line-by-line explanation

**Line 1:**
```java
package com.example;
```
Defines the package in which our Engine class belongs.

**Line 3:**
```java
public class Engine {
```
Creates a public Java class named `Engine`.

**Line 5:**
```java
public void start() {
```
Defines a method named `start()` that represents starting the engine.

**Line 6:**
```java
System.out.println("Engine started successfully!");
```
Prints a message when the engine starts.

---

## 5. Create Car.java

**File:** `src/main/java/com/example/Car.java`

```java
package com.example;

public class Car {

    private Engine engine;

    public Car(Engine engine) {
        this.engine = engine;
    }

    public void drive() {
        engine.start();
        System.out.println("Car is running!");
    }
}
```

### Line-by-line explanation

**Line 1:**
```java
package com.example;
```
Defines the package.

**Line 3:**
```java
public class Car {
```
Creates a class named `Car`.

**Line 5:**
```java
private Engine engine;
```
Creates an instance variable of type `Engine`.

Our Car class depends on the Engine class. Without an Engine object, the Car cannot perform its driving operation.

**Line 7:**
```java
public Car(Engine engine) {
```
This is the constructor of the Car class.

Notice that we are accepting an `Engine` object as a constructor parameter.

**Line 8:**
```java
this.engine = engine;
```
Stores the Engine object received through the constructor in the instance variable.

**Line 11:**
```java
public void drive() {
```
Defines a method to simulate driving the car.

**Line 12:**
```java
engine.start();
```
Calls the start method of the injected Engine object.

**Line 13:**
```java
System.out.println("Car is running!");
```
Prints the message indicating that the car is running.

### Important observation

We have not created an Engine object inside the Car class using:

```java
Engine engine = new Engine();
```

Instead, the Engine object is received through the constructor.

Spring will take responsibility for creating and injecting this dependency.

---

## 6. Configure Constructor Injection in applicationContext.xml

**File:** `src/main/resources/applicationContext.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- Creating Engine Bean -->
    <bean id="engine" class="com.example.Engine"/>

    <!-- Creating Car Bean and Injecting Engine -->
    <bean id="car" class="com.example.Car">

        <constructor-arg ref="engine"/>

    </bean>

</beans>
```

### Understanding the XML Configuration

**1. Engine Bean**

```xml
<bean id="engine" class="com.example.Engine"/>
```

- `bean`: Declares an object managed by Spring.
- `id="engine"`: Gives this bean its name.
- `class="com.example.Engine"`: Specifies the Java class whose object Spring should create.

Spring creates an Engine object and registers it in its container under the bean name `engine`.

**2. Car Bean**

```xml
<bean id="car" class="com.example.Car">
```

Spring creates a Car bean using the `Car` class.

**3. Constructor Argument**

```xml
<constructor-arg ref="engine"/>
```

This is the most important line in this example.

- `constructor-arg`: Tells Spring to provide an argument to the constructor.
- `ref="engine"`: Refers to the bean whose ID is `engine`.

Spring finds the Engine bean and passes it to the Car constructor.

Conceptually, Spring performs an operation similar to:

```java
Engine engine = new Engine();

Car car = new Car(engine);
```

**Important:** This is only a conceptual representation. We are not writing these object-creation statements ourselves. Spring manages the objects using the XML configuration.

---

## 7. Update App.java

**File:** `src/main/java/com/example/App.java`

```java
package com.example;

import org.springframework.context.support.ClassPathXmlApplicationContext;

public class App {

    public static void main(String[] args) {

        try (ClassPathXmlApplicationContext context =
                     new ClassPathXmlApplicationContext("applicationContext.xml")) {

            Car car = context.getBean("car", Car.class);

            car.drive();
        }
    }
}
```

### Line-by-line explanation

**1. Import Spring Application Context**

```java
import org.springframework.context.support.ClassPathXmlApplicationContext;
```

Imports the class that loads Spring beans from an XML file available on the classpath.

**2. Load XML Configuration**

```java
new ClassPathXmlApplicationContext("applicationContext.xml")
```

Creates the Spring container and loads the bean definitions from `applicationContext.xml`.

Spring reads the XML file, creates the Engine bean, and creates the Car bean by passing the Engine dependency through its constructor.

**3. Retrieve Car Bean**

```java
Car car = context.getBean("car", Car.class);
```

Retrieves the Car object from the Spring container.

- `car`: The bean ID defined in XML.
- `Car.class`: The expected Java type.

**4. Call the Method**

```java
car.drive();
```

Calls the `drive()` method of the Car object.

**5. Close the Container**

The try-with-resources block automatically closes the Spring application context when execution finishes.

---

## 8. Expected Output

```text
Engine started successfully!
Car is running!
```

---

## 9. How Does Constructor Injection Work Internally?

Let's understand the complete flow:

```text
             App.java
                |
                |
                v
       Spring Container
                |
                v
       applicationContext.xml
                |
          +-----+-----+
          |           |
          v           v
      Engine Bean   Car Bean
          |           |
          |           |
          +-----------+
                |
                v
      Constructor Injection
                |
                v
        Car(Engine engine)
                |
                v
          car.drive()
```

### Execution Steps

1. The application starts.
2. `ClassPathXmlApplicationContext` loads the XML configuration.
3. Spring reads the Engine bean definition.
4. Spring creates the Engine object.
5. Spring reads the Car bean definition.
6. Spring finds `constructor-arg ref="engine"`.
7. Spring passes the Engine object to the Car constructor.
8. The Car object is created and managed by Spring.
9. We retrieve the Car bean and call `drive()`.

---

## 10. Constructor Injection with Multiple Arguments

A constructor can also accept multiple dependencies.

For example:

```java
public class Car {

    private Engine engine;
    private String model;

    public Car(Engine engine, String model) {
        this.engine = engine;
        this.model = model;
    }

    public void drive() {
        engine.start();
        System.out.println("Car Model: " + model);
    }
}
```

XML configuration:

```xml
<bean id="engine" class="com.example.Engine"/>

<bean id="car" class="com.example.Car">

    <constructor-arg ref="engine"/>
    <constructor-arg value="BMW X5"/>

</bean>
```

Here:

- `ref="engine"` passes another Spring bean.
- `value="BMW X5"` passes a literal value.

Spring uses these arguments to invoke the constructor.

---

## 11. Difference Between Setter Injection and Constructor Injection

| Setter Injection | Constructor Injection |
|---|---|
| Uses setter methods | Uses constructors |
| Configured using `<property>` | Configured using `<constructor-arg>` |
| Dependency is provided after object construction | Dependency is provided during object construction |
| Can be useful for optional dependencies | Usually preferred for required dependencies |
| Object can be created before setting the dependency | Required dependency can be established at construction time |

### When should we use Constructor Injection?

Use Constructor Injection when a dependency is mandatory for the object to work correctly.

For example, a Car cannot perform its intended operation without an Engine.

---

## 12. Practice Assignment

Create the following example yourself:

**Classes:**
- `Address`
- `Student`

Requirements:

1. Create an `Address` class with city and state.
2. Create a `Student` class with student name and an Address dependency.
3. Pass the Address object through the Student constructor.
4. Configure both beans in `applicationContext.xml`.
5. Retrieve the Student bean from the Spring container.
6. Display the student's name, city, and state.

**Challenge:** Try configuring the same constructor injection using `index` and `type` attributes of `<constructor-arg>`.

---

## 13. What We Learned

By completing this lesson, we learned:

- What Constructor Injection is.
- How Spring injects dependencies through constructors.
- How to configure `<constructor-arg>` in XML.
- Difference between `ref` and `value`.
- How Spring creates and manages dependent beans.
- Difference between Setter Injection and Constructor Injection.

**Next Lesson:** Autowiring in Spring Framework using XML Configuration — `byName`, `byType`, and `constructor`.
