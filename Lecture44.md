# Autowiring in Spring Framework (XML Configuration)

## 1. What is Autowiring?

In previous lessons, we learned Setter Injection and Constructor Injection.

For example, in Setter Injection, we explicitly configured a dependency:

```xml
<bean id="computerUser" class="com.example.ComputerUser">
    <property name="computer" ref="laptop"/>
</bean>
```

Here, we explicitly tell Spring:

- Create the `ComputerUser` object.
- Find the bean named `laptop`.
- Inject that bean using the `setComputer()` method.

But what if Spring could identify and inject the dependency automatically?

This is called **Autowiring**.

Autowiring is a feature of the Spring IoC container that allows Spring to automatically resolve and inject dependencies between beans.

Instead of explicitly specifying every dependency using `ref`, we can ask Spring to find a suitable bean.

In XML configuration, we use the `autowire` attribute inside the `<bean>` tag.

## 2. Types of Autowiring

Spring XML supports the following autowiring modes:

| Mode | How Spring Finds the Dependency |
|---|---|
| `no` | No automatic injection (default) |
| `byName` | Matches the property name with a bean ID |
| `byType` | Matches the property type with a bean type |
| `constructor` | Matches constructor parameter types with bean types |

We will understand each mode with a practical example.

---

## 3. Practical Example: Computer, Laptop and Desktop

Imagine we are developing a computer system.

We have:

- `Computer` – an interface.
- `Laptop` – implements Computer.
- `Desktop` – implements Computer.
- `ComputerUser` – depends on the Computer interface.

Our class structure:

```text
             Computer
             Interface
                 |
          +------+------+
          |             |
        Laptop        Desktop
          |
          |
     ComputerUser
     (Dependency)
```

The important point is that `ComputerUser` depends on the `Computer` interface, not directly on `Laptop` or `Desktop`.

## 4. Project Folder Structure

We will continue using our existing Maven project.

```text
spring-core-first-project
│
├── src
│   └── main
│       ├── java
│       │   └── com
│       │       └── example
│       │           ├── App.java
│       │           ├── Computer.java
│       │           ├── Laptop.java
│       │           ├── Desktop.java
│       │           ├── ComputerUser.java
│       │           └── ConstructorComputerUser.java
│       │
│       └── resources
│           └── applicationContext.xml
│
└── pom.xml
```

We already have Spring dependencies in our `pom.xml`, so no new dependency is required.

---

# PART 1: Autowiring byName

## 5. What is byName Autowiring?

In `byName` autowiring, Spring matches the name of a property in the dependent class with the ID of another bean in the XML configuration.

For example:

```java
private Computer laptop;

public void setLaptop(Computer laptop) {
    this.laptop = laptop;
}
```

Here, the property name is `laptop`.

Spring searches for a bean whose ID is also `laptop`.

If it finds a matching bean, it injects that bean through the setter method.

**Remember: Property name = Bean ID.**

## 6. Create Computer.java

**File:** `Computer.java`

```java
package com.example;

public interface Computer {

    void start();
}
```

### Explanation

- We create an interface named `Computer`.
- It contains a method named `start()`.
- We do not provide its implementation here.
- The implementing classes will define how their respective computers start.

## 7. Create Laptop.java

**File:** `Laptop.java`

```java
package com.example;

public class Laptop implements Computer {

    @Override
    public void start() {
        System.out.println("Laptop is starting...");
    }
}
```

### Explanation

- `Laptop` implements the `Computer` interface.
- It provides an implementation of the `start()` method.
- When the method is called, it prints a laptop-specific message.

## 8. Create Desktop.java

**File:** `Desktop.java`

```java
package com.example;

public class Desktop implements Computer {

    @Override
    public void start() {
        System.out.println("Desktop is starting...");
    }
}
```

### Explanation

- `Desktop` also implements the `Computer` interface.
- It provides its own implementation of `start()`.
- Both Laptop and Desktop can be treated as Computer objects.

## 9. Create ComputerUser.java

**File:** `ComputerUser.java`

```java
package com.example;

public class ComputerUser {

    private Computer laptop;

    public void setLaptop(Computer laptop) {
        this.laptop = laptop;
    }

    public void useComputer() {
        laptop.start();
    }
}
```

### Line-by-line Explanation

**1. Dependency declaration**

```java
private Computer laptop;
```

We declare a variable of type `Computer`.

Notice that we are using the interface instead of the concrete `Laptop` class.

**2. Setter method**

```java
public void setLaptop(Computer laptop) {
    this.laptop = laptop;
}
```

This setter allows Spring to inject a Computer implementation into the object.

**3. Business method**

```java
public void useComputer() {
    laptop.start();
}
```

This method calls the `start()` method on the injected Computer object.

## 10. Configure applicationContext.xml

**File:** `src/main/resources/applicationContext.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="laptop"
          class="com.example.Laptop"/>

    <bean id="computerUser"
          class="com.example.ComputerUser"
          autowire="byName"/>

</beans>
```

### Important Explanation

**Laptop bean:**

```xml
<bean id="laptop" class="com.example.Laptop"/>
```

Spring creates an object of the Laptop class and registers it with the bean ID `laptop`.

**ComputerUser bean:**

```xml
<bean id="computerUser"
      class="com.example.ComputerUser"
      autowire="byName"/>
```

Here, `autowire="byName"` tells Spring to find a bean whose ID matches a writable property name in `ComputerUser`.

Our property is:

```java
private Computer laptop;
```

And our setter is:

```java
public void setLaptop(Computer laptop)
```

Therefore, Spring searches for a bean named `laptop`.

It finds:

```xml
<bean id="laptop" class="com.example.Laptop"/>
```

Spring automatically injects this Laptop bean using `setLaptop()`.

Notice that we did not write:

```xml
<property name="laptop" ref="laptop"/>
```

Spring resolves it automatically.

## 11. Update App.java

**File:** `App.java`

```java
package com.example;

import org.springframework.context.support.ClassPathXmlApplicationContext;

public class App {

    public static void main(String[] args) {

        try (ClassPathXmlApplicationContext context =
                     new ClassPathXmlApplicationContext("applicationContext.xml")) {

            ComputerUser user =
                    context.getBean("computerUser", ComputerUser.class);

            user.useComputer();
        }
    }
}
```

### Expected Output

```text
Laptop is starting...
```

### What happened internally?

1. Spring loaded `applicationContext.xml`.
2. Spring created the Laptop bean.
3. Spring created the ComputerUser bean.
4. Spring found the property named `laptop`.
5. Spring searched for a bean with ID `laptop`.
6. Spring found the Laptop bean.
7. Spring called `setLaptop()` and injected the object.
8. We retrieved ComputerUser and called `useComputer()`.

### Important Experiment

Change the Laptop bean ID:

```xml
<bean id="myLaptop" class="com.example.Laptop"/>
```

Keep:

```java
private Computer laptop;
```

What will happen?

Spring will not find a bean named `laptop`. Because `byName` cannot resolve the dependency, the property remains uninjected.

When `useComputer()` is called, the application will encounter a `NullPointerException`.

This demonstrates why the property name and bean ID must match in `byName` autowiring.

---

# PART 2: Autowiring byType

## 12. What is byType Autowiring?

In `byType` autowiring, Spring searches for a bean whose Java type matches the type of the property in the dependent class.

For example:

```java
private Computer laptop;
```

The property type is `Computer`.

Spring searches the container for a bean assignable to the `Computer` type.

If exactly one suitable bean is available, Spring injects it using the setter.

**Remember: Property Type = Bean Type (or an assignable implementation).**

## 13. Update applicationContext.xml

For this experiment, replace the previous XML configuration with:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="myLaptop"
          class="com.example.Laptop"/>

    <bean id="computerUser"
          class="com.example.ComputerUser"
          autowire="byType"/>

</beans>
```

Notice the changes:

- Bean ID is now `myLaptop`.
- Autowiring mode is `byType`.
- We do not need to match the property name with the bean ID.

Our property is still:

```java
private Computer laptop;
```

Spring sees that its type is `Computer`.

It finds one bean of type `Laptop`, which implements `Computer`.

Therefore, Spring injects the Laptop object.

### Expected Output

```text
Laptop is starting...
```

Notice that the bean ID is `myLaptop`, but the property name is `laptop`.

It still works because Spring is matching by type, not by name.

## 14. What Happens When Multiple Beans Have the Same Type?

Now let's add another bean:

```xml
<bean id="myLaptop"
      class="com.example.Laptop"/>

<bean id="myDesktop"
      class="com.example.Desktop"/>

<bean id="computerUser"
      class="com.example.ComputerUser"
      autowire="byType"/>
```

Now Spring finds:

- One Laptop bean.
- One Desktop bean.

Both implement the `Computer` interface.

Our property is:

```java
private Computer laptop;
```

Spring finds two suitable candidates for the same dependency.

Which one should Spring inject?

It cannot decide automatically.

As a result, Spring throws a `NoUniqueBeanDefinitionException` while trying to resolve the dependency.

This is an important problem that we will solve in our upcoming lesson on bean selection using XML configuration.

---

# PART 3: Autowiring by Constructor

## 15. What is Constructor Autowiring?

In constructor autowiring, Spring tries to identify suitable beans based on the parameter types of the class constructors.

Instead of injecting a dependency through a setter method, Spring passes the dependency while creating the object.

For example:

```java
public ComputerUser(Computer computer) {
    this.computer = computer;
}
```

Spring looks for a suitable bean of type `Computer` and passes it to the constructor.

## 16. Create ConstructorComputerUser.java

**File:** `ConstructorComputerUser.java`

```java
package com.example;

public class ConstructorComputerUser {

    private Computer computer;

    public ConstructorComputerUser(Computer computer) {
        this.computer = computer;
    }

    public void useComputer() {
        computer.start();
    }
}
```

### Explanation

**1. Dependency variable**

```java
private Computer computer;
```

Declares the dependency using the Computer interface.

**2. Constructor**

```java
public ConstructorComputerUser(Computer computer) {
    this.computer = computer;
}
```

The constructor accepts a Computer object.

Spring will provide the matching implementation while creating this bean.

**3. Business method**

```java
public void useComputer() {
    computer.start();
}
```

Calls the `start()` method of the injected object.

## 17. Configure applicationContext.xml

For this experiment, use:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="laptop"
          class="com.example.Laptop"/>

    <bean id="computerUser"
          class="com.example.ConstructorComputerUser"
          autowire="constructor"/>

</beans>
```

### Understanding the Configuration

```xml
autowire="constructor"
```

This tells Spring to resolve the constructor arguments automatically.

Spring identifies the constructor:

```java
public ConstructorComputerUser(Computer computer)
```

It searches for a suitable bean assignable to `Computer`.

It finds the Laptop bean and passes it to the constructor.

We do not need to write:

```xml
<constructor-arg ref="laptop"/>
```

Spring resolves the dependency automatically.

## 18. Update App.java

```java
package com.example;

import org.springframework.context.support.ClassPathXmlApplicationContext;

public class App {

    public static void main(String[] args) {

        try (ClassPathXmlApplicationContext context =
                     new ClassPathXmlApplicationContext("applicationContext.xml")) {

            ConstructorComputerUser user =
                    context.getBean("computerUser", ConstructorComputerUser.class);

            user.useComputer();
        }
    }
}
```

### Expected Output

```text
Laptop is starting...
```

### What if two Computer implementations exist?

Suppose we configure:

```xml
<bean id="laptop" class="com.example.Laptop"/>

<bean id="desktop" class="com.example.Desktop"/>

<bean id="computerUser"
      class="com.example.ConstructorComputerUser"
      autowire="constructor"/>
```

The constructor requires one `Computer` object.

Spring finds two matching candidates:

- Laptop
- Desktop

Spring cannot select one automatically and reports a dependency ambiguity.

We will learn how to resolve this in the next lesson.

---

# PART 4: Understanding the Difference

## 19. byName vs byType vs constructor

| Feature | byName | byType | constructor |
|---|---|---|---|
| Matching based on | Bean ID and property name | Property type | Constructor parameter type |
| Injection method | Setter | Setter | Constructor |
| Setter required | Yes | Yes | No |
| Constructor required | No | No | Yes |
| Multiple matching beans | Name identifies the candidate | Ambiguous unless resolved | Ambiguous unless resolved |
| Main XML attribute | `autowire="byName"` | `autowire="byType"` | `autowire="constructor"` |

## 20. One More Important Concept: Default Autowiring

If we write:

```xml
<bean id="computerUser"
      class="com.example.ComputerUser"/>
```

Spring uses the default autowiring mode, which is:

```xml
autowire="no"
```

That means Spring will not automatically inject the dependency.

We must configure it explicitly using `<property>` or `<constructor-arg>`.

---

# PART 5: Important Rules to Remember

1. `byName` matches a writable property name with a bean ID.
2. `byType` matches the property type with a suitable bean type.
3. `constructor` matches constructor parameter types with suitable beans.
4. `byName` and `byType` require setter methods for the properties being injected.
5. If Spring finds multiple suitable candidates, dependency resolution can fail.
6. Explicit XML configuration using `ref` is still available.
7. Autowiring does not mean that Spring creates a new dependency object every time. Bean scope and lifecycle determine object creation.

## 21. Practice Assignments

### Assignment 1: byName

Create:

- `Printer` interface.
- `LaserPrinter` class.
- `PrinterUser` class.

Configure `byName` and make sure the bean ID matches the property name.

### Assignment 2: byType

Use the same example but change the bean ID.

Configure `byType` and observe that it still works.

### Assignment 3: constructor

Create a `PrinterUser` class with a constructor that accepts a Printer dependency.

Configure `autowire="constructor"`.

### Assignment 4: Multiple Implementations

Create two implementations:

- `LaserPrinter`
- `InkjetPrinter`

Register both in XML and observe what happens with `byType` and `constructor` autowiring.

---


In the next lesson, we will continue with the same Computer example and learn how to select a specific implementation when multiple beans implement the same interface.

We will also explore the relevant XML configuration options and their limitations.
