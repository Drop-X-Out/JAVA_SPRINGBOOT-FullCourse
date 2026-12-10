# Spring Core: Annotation-Based Configuration – Complete Practical Guide

## 1. Introduction

In our previous lessons, we created a Spring application using XML configuration.

We learned:

- Dependency Injection
- Setter Injection
- Constructor Injection
- Autowiring by Name
- Autowiring by Type
- Constructor Autowiring
- Primary and Qualifier
- Lazy Initialization
- Bean Scopes
- `getBean()`

Now we will implement the same concepts using annotations.

### What is Annotation-Based Configuration?

Annotations are metadata that we write directly in Java code to provide information to Spring.

For example, previously we registered a bean using XML:

```xml
<bean id="laptop" class="com.example.Laptop"/>
```

Now we can write:

```java
@Component
public class Laptop implements Computer {
}
```

Spring can discover this class and register it as a bean through component scanning.

Instead of configuring everything in an XML file, we configure beans and their dependencies using annotations.

---

# 2. Project Setup in IntelliJ IDEA

We will continue with the same Maven project.

**Project Name:** `spring-core-first-project`

### Folder Structure

```text
spring-core-first-project
│
├── src
│   └── main
│       ├── java
│       │   └── com
│       │       └── example
│       │           ├── App.java
│       │           ├── AppConfig.java
│       │           │
│       │           ├── Computer.java
│       │           ├── Laptop.java
│       │           ├── Desktop.java
│       │           │
│       │           ├── ComputerUser.java
│       │           ├── ComputerByTypeUser.java
│       │           ├── ConstructorComputerUser.java
│       │           │
│       │           └── Student.java
│       │
│       └── resources
│
└── pom.xml
```

Notice that we are no longer using `applicationContext.xml` for bean configuration.

Our configuration will be handled through Java annotations.

---

# 3. Maven Dependencies

Open `pom.xml`.

We need Spring Context and Jakarta Annotation API.

```xml
<dependencies>

    <!-- Spring Context -->
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>7.1.0</version>
    </dependency>

    <!-- Jakarta Resource Annotation -->
    <dependency>
        <groupId>jakarta.annotation</groupId>
        <artifactId>jakarta.annotation-api</artifactId>
        <version>3.0.0</version>
    </dependency>

</dependencies>
```

### Why do we need spring-context?

The `spring-context` dependency provides important Spring features, including:

- ApplicationContext
- Component scanning
- Dependency Injection
- Annotation-based configuration
- Bean management

### Why do we need jakarta.annotation-api?

We will use:

```java
@Resource(name = "laptop")
```

The `@Resource` annotation belongs to Jakarta Annotations.

We add its API dependency explicitly so that it is available to our application.

**Note:** We are continuing with the Spring Framework version used in our previous project. If your existing `pom.xml` already has the Spring Context dependency, keep the same version consistently rather than adding a second version.

---

# 4. Create the Computer Interface

**File:** `Computer.java`

```java
package com.example;

public interface Computer {

    void start();
}
```

### Explanation

We create an interface called `Computer`.

It declares one method:

```java
void start();
```

We will implement this method in Laptop and Desktop.

There is no annotation required on this interface.

---

# 5. Create Laptop.java

**File:** `Laptop.java`

```java
package com.example;

import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component
@Primary
public class Laptop implements Computer {

    @Override
    public void start() {
        System.out.println("Laptop is starting...");
    }
}
```

### Understanding the Annotations

**1. @Component**

```java
@Component
```

This annotation tells Spring that this class should be registered as a Spring-managed bean.

Previously, we wrote:

```xml
<bean id="laptop" class="com.example.Laptop"/>
```

Now `@Component` does this job when component scanning is enabled.

By default, Spring uses the class name with its first letter converted to lowercase as the bean name.

Therefore, the bean name will be:

```text
laptop
```

**2. @Primary**

```java
@Primary
```

This tells Spring to prefer this bean when multiple candidates are available for a single dependency.

Previously, we wrote:

```xml
<bean id="laptop"
      class="com.example.Laptop"
      primary="true"/>
```

Now we use `@Primary`.

---

# 6. Create Desktop.java

**File:** `Desktop.java`

```java
package com.example;

import org.springframework.stereotype.Component;

@Component
public class Desktop implements Computer {

    @Override
    public void start() {
        System.out.println("Desktop is starting...");
    }
}
```

### Explanation

`@Component` tells Spring to register Desktop as a bean.

Its default bean name is:

```text
desktop
```

Now we have two implementations of the same interface:

- Laptop
- Desktop

Both implement Computer.

Laptop is marked as the primary bean.

---

# 7. Setter Injection Using @Resource

In XML, we learned:

```xml
<bean id="computerUser" class="com.example.ComputerUser">
    <property name="laptop" ref="laptop"/>
</bean>
```

Now let's perform the same operation using an annotation.

## Create ComputerUser.java

**File:** `ComputerUser.java`

```java
package com.example;

import jakarta.annotation.Resource;
import org.springframework.stereotype.Component;

@Component
public class ComputerUser {

    private Computer laptop;

    @Resource(name = "laptop")
    public void setLaptop(Computer laptop) {
        this.laptop = laptop;
    }

    public void useComputer() {
        laptop.start();
    }
}
```

### Line-by-line Explanation

**1. @Component**

```java
@Component
```

Registers ComputerUser as a Spring bean.

**2. Dependency variable**

```java
private Computer laptop;
```

Our class depends on the Computer interface.

**3. @Resource**

```java
@Resource(name = "laptop")
```

This tells Spring to inject the bean named `laptop` into this property.

It is commonly used for name-based resource injection.

Previously, we used XML:

```xml
<bean id="laptop" class="com.example.Laptop"/>

<bean id="computerUser"
      class="com.example.ComputerUser"
      autowire="byName"/>
```

Now we explicitly specify the bean name using `@Resource`.

**4. Setter method**

```java
public void setLaptop(Computer laptop) {
    this.laptop = laptop;
}
```

Spring injects the dependency by calling this setter method.

**Important:** `@Resource(name = "laptop")` selects a bean by name. It is not the same annotation as `@Autowired`.

---

# 8. Autowiring by Type Using @Autowired

In our XML lessons, we used:

```xml
<bean id="computerUser"
      class="com.example.ComputerUser"
      autowire="byType"/>
```

Now we will use `@Autowired`.

## Create ComputerByTypeUser.java

**File:** `ComputerByTypeUser.java`

```java
package com.example;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class ComputerByTypeUser {

    private Computer computer;

    @Autowired
    public void setComputer(Computer computer) {
        this.computer = computer;
    }

    public void useComputer() {
        computer.start();
    }
}
```

### Understanding @Autowired

```java
@Autowired
public void setComputer(Computer computer)
```

`@Autowired` tells Spring to resolve the dependency automatically.

Spring looks for beans assignable to the Computer type.

It finds:

- Laptop
- Desktop

There are two candidates.

But Laptop has:

```java
@Primary
```

Therefore, Spring selects Laptop.

### Expected Behavior

Calling:

```java
user.useComputer();
```

prints:

```text
Laptop is starting...
```

### Important Point

`@Autowired` primarily resolves dependencies by type.

If multiple candidates exist, Spring can use additional information such as:

- `@Primary`
- `@Qualifier`

---

# 9. Constructor Injection Using @Autowired

Previously, we used:

```xml
<bean id="computerUser"
      class="com.example.ConstructorComputerUser"
      autowire="constructor"/>
```

Now let's implement constructor injection using annotations.

## Create ConstructorComputerUser.java

**File:** `ConstructorComputerUser.java`

```java
package com.example;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Component;

@Component
public class ConstructorComputerUser {

    private final Computer computer;

    @Autowired
    public ConstructorComputerUser(
            @Qualifier("desktop") Computer computer) {

        this.computer = computer;
    }

    public void useComputer() {
        computer.start();
    }
}
```

### Explanation

**1. @Component**

Registers the class as a Spring bean.

**2. Final dependency**

```java
private final Computer computer;
```

The dependency is declared as final because it must be assigned during object construction.

**3. Constructor**

```java
@Autowired
public ConstructorComputerUser(...)
```

Spring injects the dependency through the constructor.

Technically, since this class has only one constructor, Spring does not require `@Autowired` here. We are including it to make the injection mechanism explicit for learning.

**4. @Qualifier**

```java
@Qualifier("desktop")
```

This tells Spring to select the bean named `desktop`.

Although Laptop is marked `@Primary`, the explicit qualifier selects Desktop for this dependency.

### Expected Output

```text
Desktop is starting...
```

---

# 10. Understanding Primary and Qualifier Together

Let's understand this carefully.

Laptop:

```java
@Component
@Primary
public class Laptop implements Computer {
}
```

Desktop:

```java
@Component
public class Desktop implements Computer {
}
```

Now consider two dependencies.

**Dependency A:**

```java
@Autowired
public void setComputer(Computer computer) {
    this.computer = computer;
}
```

Spring finds two matching implementations.

Laptop is primary, so Spring injects Laptop.

**Dependency B:**

```java
@Autowired
public ConstructorComputerUser(
        @Qualifier("desktop") Computer computer) {
    this.computer = computer;
}
```

Spring selects Desktop because the qualifier explicitly identifies it.

### Difference

| Annotation | Purpose |
|---|---|
| `@Primary` | Marks a preferred bean |
| `@Qualifier` | Selects a particular bean |
| `@Autowired` | Resolves and injects a dependency |
| `@Resource` | Injects a named resource |

---

# 11. Configuration Using @Configuration

In XML, we had an `applicationContext.xml` file.

Now we need a Java configuration class.

Create:

**File:** `AppConfig.java`

```java
package com.example;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan(basePackages = "com.example")
public class AppConfig {

}
```

### Understanding @Configuration

```java
@Configuration
```

This tells Spring that the class contains configuration information.

It acts as a source of bean definitions.

### Understanding @ComponentScan

```java
@ComponentScan(basePackages = "com.example")
```

This tells Spring to scan the `com.example` package and discover classes annotated with stereotypes such as:

- `@Component`
- `@Service`
- `@Repository`
- `@Controller`

This is important because `@Component` alone does not automatically register a bean unless Spring discovers it through component scanning or another configuration mechanism.

### XML Comparison

Previously, we used XML to declare each bean.

Now we use:

```java
@Configuration
@ComponentScan(basePackages = "com.example")
```

Spring scans the package and registers the discovered components.

---

# 12. Loading the Spring Container

Previously, we used:

```java
ApplicationContext context =
        new ClassPathXmlApplicationContext("applicationContext.xml");
```

Now we use:

```java
AnnotationConfigApplicationContext
```

This implementation loads configuration from Java classes.

## Update App.java

**File:** `App.java`

```java
package com.example;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class App {

    public static void main(String[] args) {

        try (AnnotationConfigApplicationContext context =
                     new AnnotationConfigApplicationContext(AppConfig.class)) {

            ComputerUser user =
                    context.getBean(ComputerUser.class);

            user.useComputer();

            ComputerByTypeUser byTypeUser =
                    context.getBean(ComputerByTypeUser.class);

            byTypeUser.useComputer();

            ConstructorComputerUser constructorUser =
                    context.getBean(ConstructorComputerUser.class);

            constructorUser.useComputer();
        }
    }
}
```

### Understanding the Important Lines

**1. Create the container**

```java
new AnnotationConfigApplicationContext(AppConfig.class)
```

Spring loads the Java configuration class.

It reads the component scanning instruction and discovers the components.

**2. Retrieve the bean**

```java
context.getBean(ComputerUser.class);
```

Retrieves the ComputerUser bean.

Here, we are using the class type instead of the bean name.

**3. Call the method**

```java
user.useComputer();
```

Executes the business logic.

### Expected Output

```text
Laptop is starting...
Laptop is starting...
Desktop is starting...
```

We have demonstrated three different dependency injection styles in the same application.

---

# PART 2: Lazy Initialization Using @Lazy

## 13. What is @Lazy?

In XML, we used:

```xml
<bean id="student"
      class="com.example.Student"
      lazy-init="true"/>
```

Now we can use:

```java
@Lazy
```

This tells Spring to delay the initialization of a bean until it is needed.

## 14. Create Student.java

```java
package com.example;

import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@Component
@Lazy
public class Student {

    public Student() {
        System.out.println("Student object created!");
    }

    public void study() {
        System.out.println("Student is studying...");
    }
}
```

### Explanation

**@Component**

Registers Student as a bean.

**@Lazy**

Tells Spring not to eagerly initialize this singleton bean during normal application-context startup.

**Constructor**

```java
public Student() {
    System.out.println("Student object created!");
}
```

This allows us to observe exactly when the object is created.

## 15. Test Lazy Initialization

Add this code to `App.java`:

```java
System.out.println("Before getting Student");

Student student = context.getBean(Student.class);

System.out.println("After getting Student");

student.study();
```

Expected output for this section:

```text
Before getting Student
Student object created!
After getting Student
Student is studying...
```

The Student object is created when it is first requested.

**Important:** If another non-lazy singleton bean requires Student during startup, Spring may still create Student while initializing that dependent bean.

---

# PART 3: Bean Scopes Using Annotations

## 16. What is @Scope?

In XML, we used:

```xml
<bean id="student"
      class="com.example.Student"
      scope="singleton"/>
```

And:

```xml
<bean id="student"
      class="com.example.Student"
      scope="prototype"/>
```

Now we use:

```java
@Scope("singleton")
```

or:

```java
@Scope("prototype")
```

## 17. Singleton Scope

Update Student.java:

```java
package com.example;

import org.springframework.context.annotation.Lazy;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

@Component
@Lazy
@Scope("singleton")
public class Student {

    public Student() {
        System.out.println("Student object created!");
    }

    public void study() {
        System.out.println("Student is studying...");
    }
}
```

### Explanation

```java
@Scope("singleton")
```

Creates one shared instance of Student per Spring container.

Now test:

```java
Student student1 = context.getBean(Student.class);

Student student2 = context.getBean(Student.class);

System.out.println(student1 == student2);
```

Expected result:

```text
Student object created!
true
```

Both references point to the same object.

## 18. Prototype Scope

Now change the scope:

```java
@Component
@Lazy
@Scope("prototype")
public class Student {

    public Student() {
        System.out.println("Student object created!");
    }

    public void study() {
        System.out.println("Student is studying...");
    }
}
```

Run the same code:

```java
Student student1 = context.getBean(Student.class);

Student student2 = context.getBean(Student.class);

System.out.println(student1 == student2);
```

Expected result:

```text
Student object created!
Student object created!
false
```

Every call to `getBean()` returns a new prototype instance.

### Important

- Singleton is the default scope.
- Prototype creates a new instance for every request.
- Lazy initialization controls when a bean is initialized.
- Scope controls how many instances are created and shared.

A prototype bean is already created on demand, so `@Lazy` generally adds no useful delay to its normal creation behavior.

---

# PART 4: XML vs Annotation Quick Comparison

## 19. Complete Comparison Table

| Concept | XML Configuration | Annotation Configuration |
|---|---|---|
| Bean creation | `<bean>` | `@Component` |
| Configuration | XML file | `@Configuration` |
| Component scanning | XML context configuration | `@ComponentScan` |
| Setter injection | `<property>` | `@Autowired` on setter |
| Constructor injection | `<constructor-arg>` | `@Autowired` on constructor |
| Name-based injection | `autowire="byName"` | `@Resource(name = "...")` |
| Type-based injection | `autowire="byType"` | `@Autowired` |
| Primary | `primary="true"` | `@Primary` |
| Specific bean selection | `ref="beanId"` | `@Qualifier` |
| Lazy initialization | `lazy-init="true"` | `@Lazy` |
| Singleton | `scope="singleton"` | `@Scope("singleton")` |
| Prototype | `scope="prototype"` | `@Scope("prototype")` |
| Container loading | `ClassPathXmlApplicationContext` | `AnnotationConfigApplicationContext` |

---

# PART 5: What Happens to getBean()?

## 20. Does getBean() Change?

No. The basic purpose of `getBean()` remains the same.

In XML configuration:

```java
ApplicationContext context =
        new ClassPathXmlApplicationContext("applicationContext.xml");
```

In annotation configuration:

```java
AnnotationConfigApplicationContext context =
        new AnnotationConfigApplicationContext(AppConfig.class);
```

But retrieving the bean is still:

```java
Student student = context.getBean(Student.class);
```

The difference is how Spring discovers and configures the beans, not the basic purpose of `getBean()`.

---

# 21. Important Notes for Students

1. `@Component` registers a class as a candidate Spring bean.
2. `@ComponentScan` tells Spring where to discover components.
3. `@Autowired` resolves dependencies primarily by type.
4. `@Resource(name = "...")` selects a named bean.
5. `@Primary` identifies a preferred candidate.
6. `@Qualifier` selects a specific candidate.
7. `@Lazy` delays initialization of a bean.
8. `@Scope` controls bean scope.
9. `@Configuration` defines Java-based configuration.
10. `AnnotationConfigApplicationContext` loads annotation-based configuration.

## 22. Practice Assignments

### Assignment 1: Setter Injection

Create:

- `Printer` interface
- `LaserPrinter` implementation
- `PrinterUser` class

Use `@Component` and `@Resource` to inject the LaserPrinter.

### Assignment 2: Constructor Injection

Create:

- `Payment` interface
- `UPIPayment` implementation
- `PaymentService` class

Inject UPIPayment using constructor injection.

### Assignment 3: Primary and Qualifier

Create two implementations of Payment:

- CreditCardPayment
- UPIPayment

Mark one with `@Primary`.

Use `@Qualifier` to explicitly select the other implementation.

### Assignment 4: Lazy Initialization

Create a Course class and mark it with `@Lazy`.

Print constructor messages and observe when the bean is created.

### Assignment 5: Scope

Create a Product class.

Test:

- Singleton
- Prototype

Call `getBean()` multiple times and compare object references.

---

# 23. Final Revision

We have now implemented the concepts from our XML lessons using annotations.

The biggest difference is:

**XML Configuration:** We configure beans and their dependencies in an external XML file.

**Annotation-Based Configuration:** We place configuration metadata directly in Java classes and let Spring discover it.

Both approaches use the same Spring IoC container and Dependency Injection principles.

**Our next immediate focus should be Spring Bean Lifecycle**, so students understand exactly how Spring creates, initializes, uses, and destroys objects.
