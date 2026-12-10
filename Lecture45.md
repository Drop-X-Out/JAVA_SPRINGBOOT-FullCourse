# Primary, Bean Selection, Lazy Initialization and Bean Scopes in Spring XML

## 1. Why Do We Need Primary?

In our previous lesson, we created:

- `Computer` interface
- `Laptop` class
- `Desktop` class
- `ComputerUser` class

Both Laptop and Desktop implement the Computer interface.

Consider this XML configuration:

```xml
<bean id="laptop" class="com.example.Laptop"/>

<bean id="desktop" class="com.example.Desktop"/>

<bean id="computerUser"
      class="com.example.ComputerUser"
      autowire="byType"/>
```

Our `ComputerUser` class has a dependency of type `Computer`.

```java
private Computer laptop;

public void setLaptop(Computer laptop) {
    this.laptop = laptop;
}
```

Spring finds two matching beans:

1. Laptop
2. Desktop

Spring cannot decide which one should be injected.

Therefore, it throws a `NoUniqueBeanDefinitionException`.

We need a way to tell Spring which bean should be preferred.

This is where `primary` comes into the picture.

---

## 2. Using primary="true" in XML

Spring XML allows us to mark one bean as the primary candidate.

### Update applicationContext.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="laptop"
          class="com.example.Laptop"
          primary="true"/>

    <bean id="desktop"
          class="com.example.Desktop"/>

    <bean id="computerUser"
          class="com.example.ComputerUser"
          autowire="byType"/>

</beans>
```

### Understanding primary="true"

```xml
<bean id="laptop"
      class="com.example.Laptop"
      primary="true"/>
```

Here:

- `id="laptop"` identifies the bean.
- `class` tells Spring which Java class to instantiate.
- `primary="true"` marks this bean as the preferred candidate when Spring has multiple matching beans for a single dependency.

Now Spring finds two implementations of Computer, but Laptop is marked as primary.

Therefore, Spring injects Laptop into ComputerUser.

### Expected Output

```text
Laptop is starting...
```

### Important Points

1. Primary does not remove the other beans.
2. Both Laptop and Desktop beans still exist in the container.
3. Primary only gives preference during dependency resolution.
4. If multiple matching beans are marked primary, ambiguity can still occur.
5. If only one suitable bean exists, primary is not needed.

---

## 3. What is Qualifier?

Sometimes we do not want the default or primary bean.

We want a particular implementation.

For example:

- Laptop should be used in one class.
- Desktop should be used in another class.

In Spring's annotation-based configuration, we commonly use `@Qualifier`.

However, remember that our current course is focused on XML configuration.

### Selecting a Specific Bean Using XML

In XML, the simplest and most explicit way to select a particular bean is to use `ref`.

For example:

```xml
<bean id="laptop" class="com.example.Laptop"/>

<bean id="desktop" class="com.example.Desktop"/>

<bean id="computerUser" class="com.example.ComputerUser">

    <property name="laptop" ref="desktop"/>

</bean>
```

Notice something interesting:

The property name is `laptop`, but we are injecting the `desktop` bean.

This works because `ref="desktop"` explicitly identifies the bean to inject.

The Java setter still accepts a Computer object:

```java
public void setLaptop(Computer laptop) {
    this.laptop = laptop;
}
```

Since Desktop implements Computer, it can be injected.

### Is there a direct XML equivalent of @Qualifier?

Spring XML also supports a `<qualifier>` element for custom qualifier metadata, but it is not simply a `qualifier="desktop"` attribute. It generally works with custom qualifier annotations and corresponding injection-point metadata.

For this XML-focused course, use explicit `ref` when you want to select a particular bean by name.

**Remember:**

- `primary="true"`: Prefer one bean when multiple candidates match.
- `ref="desktop"`: Explicitly select a particular bean in XML.
- `@Qualifier`: Commonly used for selecting beans with annotation-based injection, which we are not covering in this XML-only section.

---

# PART 2: Lazy Initialization

## 4. What is Lazy Initialization?

By default, Spring creates singleton beans when the ApplicationContext is initialized.

Imagine we have five beans in our XML file.

When the Spring container starts, Spring normally creates all non-lazy singleton beans.

But what if we do not need a particular bean immediately?

We can tell Spring:

"Do not create this bean during container startup. Create it only when it is requested."

This is called **Lazy Initialization**.

## 5. Understanding Eager Initialization

Consider this configuration:

```xml
<bean id="student"
      class="com.example.Student"/>
```

By default, a singleton bean is eagerly initialized.

This means Spring creates the Student object during ApplicationContext initialization.

Even if we never call:

```java
context.getBean("student");
```

The object is normally already created.

## 6. Using lazy-init="true"

Now update the XML:

```xml
<bean id="student"
      class="com.example.Student"
      lazy-init="true"/>
```

This tells Spring not to create the singleton Student bean during normal container startup.

The bean will be created when it is first requested.

## 7. Practical Example of Lazy Initialization

### Create Student.java

```java
package com.example;

public class Student {

    public Student() {
        System.out.println("Student object created!");
    }

    public void study() {
        System.out.println("Student is studying...");
    }
}
```

### Update applicationContext.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="student"
          class="com.example.Student"
          lazy-init="true"/>

</beans>
```

### Update App.java

```java
package com.example;

import org.springframework.context.support.ClassPathXmlApplicationContext;

public class App {

    public static void main(String[] args) {

        System.out.println("Before Spring Container Creation");

        try (ClassPathXmlApplicationContext context =
                     new ClassPathXmlApplicationContext("applicationContext.xml")) {

            System.out.println("Spring Container Created");

            System.out.println("Before getBean()");

            Student student =
                    context.getBean("student", Student.class);

            System.out.println("After getBean()");

            student.study();
        }
    }
}
```

### Expected Output

```text
Before Spring Container Creation
Spring Container Created
Before getBean()
Student object created!
After getBean()
Student is studying...
```

### Understand the Execution

1. Java starts the main method.
2. The first message is printed.
3. Spring creates the ApplicationContext.
4. Spring reads the XML configuration.
5. Student is marked as lazy, so Spring does not create it during startup.
6. The message "Spring Container Created" is printed.
7. The message "Before getBean()" is printed.
8. `getBean()` requests the Student object.
9. Spring creates the Student object.
10. The constructor message is printed.
11. `getBean()` returns the object.
12. The remaining statements execute.

This demonstrates the purpose of lazy initialization.

## 8. Eager vs Lazy Initialization

| Eager Initialization | Lazy Initialization |
|---|---|
| Default for singleton beans | Must be enabled |
| Bean is created during container startup | Bean is created when first requested |
| Uses normal bean declaration | Uses `lazy-init="true"` |
| Can increase startup work | Can reduce startup work |
| Errors may appear during startup | Some errors may appear when the bean is first requested |

### Important: A Lazy Bean Can Still Be Created During Startup

Consider this situation:

- `student` is lazy.
- `studentService` is a non-lazy singleton.
- `studentService` requires `student`.

If Spring creates `studentService` during startup, it must also create its required Student dependency.

Therefore, the lazy Student bean may still be created during startup because an eagerly initialized bean depends on it.

**Lazy initialization is not a guarantee that an object will only ever be created after a direct `getBean()` call.**

## 9. Default Lazy Initialization for Multiple Beans

Spring also supports configuring lazy initialization at the `<beans>` level.

Example:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd"
       default-lazy-init="true">

    <bean id="student" class="com.example.Student"/>

    <bean id="teacher" class="com.example.Teacher"/>

</beans>
```

Here, beans are lazy by default unless their individual configuration overrides the default.

---

# PART 3: Bean Scopes

## 10. What is Bean Scope?

So far, we have learned how Spring creates objects and injects dependencies.

Now let's understand another important question:

**How many objects of a particular bean should Spring create?**

For example, consider this code:

```java
Student student1 = context.getBean("student", Student.class);

Student student2 = context.getBean("student", Student.class);
```

Will both variables refer to the same object?

Or will Spring create two separate Student objects?

The answer depends on the Bean Scope.

Bean Scope defines the lifecycle and visibility of a bean instance managed by Spring.

## 11. Types of Bean Scopes

Spring Framework supports these standard scopes:

| Scope | Description |
|---|---|
| Singleton | One shared instance per Spring container |
| Prototype | A new instance each time the bean is requested |
| Request | One instance per HTTP request |
| Session | One instance per HTTP session |
| Application | One instance per ServletContext |
| WebSocket | One instance per WebSocket session |

For our current Spring Core lessons, we will first focus on Singleton and Prototype.

The remaining scopes require a web-aware Spring environment and will be demonstrated when we study Spring Web.

---

# PART 4: Singleton Scope

## 12. What is Singleton Scope?

Singleton is the default scope in Spring.

When a bean is configured as singleton, Spring creates one shared instance of that bean per container.

For example:

```xml
<bean id="student"
      class="com.example.Student"
      scope="singleton"/>
```

If we request this bean multiple times, Spring returns the same object.

### Create Student.java

```java
package com.example;

public class Student {

    public Student() {
        System.out.println("Student object created!");
    }

    public void study() {
        System.out.println("Student is studying...");
    }
}
```

### Update applicationContext.xml

```xml
<bean id="student"
      class="com.example.Student"
      scope="singleton"/>
```

### Update App.java

```java
package com.example;

import org.springframework.context.support.ClassPathXmlApplicationContext;

public class App {

    public static void main(String[] args) {

        try (ClassPathXmlApplicationContext context =
                     new ClassPathXmlApplicationContext("applicationContext.xml")) {

            System.out.println("Getting first object");

            Student student1 =
                    context.getBean("student", Student.class);

            System.out.println("Getting second object");

            Student student2 =
                    context.getBean("student", Student.class);

            System.out.println(student1 == student2);
        }
    }
}
```

### Expected Output

```text
Student object created!
Getting first object
Getting second object
true
```

### Why is the output true?

Because both `student1` and `student2` refer to the same Student object.

The constructor is called only once for this singleton bean in this container.

Also notice that the constructor message appears before "Getting first object".

Why?

Because singleton beans are eagerly created when the ApplicationContext starts, unless lazy initialization is enabled.

---

# PART 5: Prototype Scope

## 13. What is Prototype Scope?

Prototype scope works differently from Singleton.

When a bean is configured as prototype, Spring creates a new object every time that bean is requested from the container.

Example:

```xml
<bean id="student"
      class="com.example.Student"
      scope="prototype"/>
```

### Update applicationContext.xml

```xml
<bean id="student"
      class="com.example.Student"
      scope="prototype"/>
```

### Keep the same App.java

```java
package com.example;

import org.springframework.context.support.ClassPathXmlApplicationContext;

public class App {

    public static void main(String[] args) {

        try (ClassPathXmlApplicationContext context =
                     new ClassPathXmlApplicationContext("applicationContext.xml")) {

            System.out.println("Getting first object");

            Student student1 =
                    context.getBean("student", Student.class);

            System.out.println("Getting second object");

            Student student2 =
                    context.getBean("student", Student.class);

            System.out.println(student1 == student2);
        }
    }
}
```

### Expected Output

```text
Getting first object
Student object created!
Getting second object
Student object created!
false
```

### Understand the Output

1. Spring loads the XML configuration.
2. The Student bean is prototype-scoped.
3. Spring does not create the Student object during normal container startup.
4. First `getBean()` call creates the first Student object.
5. Second `getBean()` call creates another Student object.
6. Both objects have different memory identities.
7. Therefore, `student1 == student2` returns false.

### Important Point

Prototype beans are created when requested.

Spring manages their creation and dependency injection, but it does not manage their complete destruction lifecycle in the same way as singleton beans.

In particular, Spring does not automatically invoke configured destruction callbacks for prototype beans.

The client is responsible for cleaning up resources held by prototype objects.

---

# PART 6: Comparing Singleton and Prototype

## 14. Singleton vs Prototype

| Feature | Singleton | Prototype |
|---|---|---|
| Default scope | Yes | No |
| Number of instances | One per container | New instance per request |
| Object creation | Normally during container startup | When requested |
| Repeated `getBean()` | Same object | Different objects |
| Destruction callbacks | Managed by Spring | Not automatically managed |
| XML configuration | `scope="singleton"` | `scope="prototype"` |

### Quick Memory Trick

**Singleton:**

One shared object.

**Prototype:**

New object whenever requested from the container.

---

# PART 7: Understanding getBean()

## 15. What is getBean()?

`getBean()` is a method provided by Spring's BeanFactory and ApplicationContext APIs.

It allows us to retrieve an object managed by the Spring container.

Example:

```java
Student student =
        context.getBean("student", Student.class);
```

Here:

- `"student"` is the bean name.
- `Student.class` is the expected type.
- The returned object is assigned to the student variable.

## 16. When Does getBean() Actually Get Called?

Consider this code:

```java
System.out.println("Application Starting");

ClassPathXmlApplicationContext context =
        new ClassPathXmlApplicationContext("applicationContext.xml");

System.out.println("Container Created");

Student student =
        context.getBean("student", Student.class);

System.out.println("Bean Retrieved");
```

Execution order:

```text
Application Starting
        |
        v
Create ApplicationContext
        |
        v
Load XML Configuration
        |
        v
Create Non-Lazy Singleton Beans
        |
        v
Container Created
        |
        v
Call getBean()
        |
        v
Retrieve or Create Requested Bean
        |
        v
Bean Retrieved
```

The important distinction:

- ApplicationContext initialization loads the bean definitions and normally creates non-lazy singleton beans.
- `getBean()` retrieves a bean from the container.
- If the requested bean has not been created yet, Spring creates it when required.

## 17. getBean() with Different Scopes

### Example A: Singleton

```java
Student s1 = context.getBean("student", Student.class);

Student s2 = context.getBean("student", Student.class);

System.out.println(s1 == s2);
```

Output:

```text
true
```

### Example B: Prototype

```java
Student s1 = context.getBean("student", Student.class);

Student s2 = context.getBean("student", Student.class);

System.out.println(s1 == s2);
```

Output:

```text
false
```

This is why understanding bean scope is important when using `getBean()`.

---

# PART 8: Combining Lazy Initialization and Scope

## 18. Singleton + Lazy Initialization

```xml
<bean id="student"
      class="com.example.Student"
      scope="singleton"
      lazy-init="true"/>
```

Behavior:

- Only one instance is created per container.
- It is not created during normal container startup.
- The first request causes Spring to create it.
- Subsequent requests return the same instance.

## 19. Prototype + Lazy Initialization

```xml
<bean id="student"
      class="com.example.Student"
      scope="prototype"
      lazy-init="true"/>
```

Behavior:

- A new object is created for each request.
- Prototype beans are already created on demand, so `lazy-init` does not provide the same additional startup benefit as it does for singleton beans.

---

# PART 9: Important Concepts to Remember

## 20. Quick Revision

| Concept | XML Syntax |
|---|---|
| Primary Bean | `primary="true"` |
| Explicit Bean Selection | `ref="beanId"` |
| Lazy Initialization | `lazy-init="true"` |
| Singleton Scope | `scope="singleton"` |
| Prototype Scope | `scope="prototype"` |
| Default Lazy Setting | `default-lazy-init="true"` |

## 21. Practice Assignments

### Assignment 1: Primary

Create:

- `Payment` interface
- `CreditCardPayment` class
- `UPIPayment` class
- `PaymentService` class

Register both implementations and mark one bean as primary.

Use `autowire="byType"` and observe which implementation is injected.

### Assignment 2: Lazy Initialization

Create three beans:

- Student
- Teacher
- Course

Print a message from each constructor.

Configure one bean with `lazy-init="true"` and observe when it is created.

### Assignment 3: Singleton vs Prototype

Create a `Ticket` class.

Request the bean three times and compare object references.

First use singleton scope, then prototype scope.

### Assignment 4: Combined Experiment

Create a lazy singleton bean and a prototype bean.

Observe constructor execution when:

1. The container is initialized.
2. The first `getBean()` call happens.
3. The second `getBean()` call happens.

---

## 22. What We Learned

In this lesson, we covered:

- Resolving multiple matching beans using `primary`.
- Selecting a specific bean using XML `ref`.
- Lazy initialization.
- Eager initialization.
- Singleton scope.
- Prototype scope.
- Other web-related bean scopes.
- How `getBean()` works.
- When Spring creates bean objects.
- The relationship between scope and lazy initialization.


- `default-destroy-method`.
- How Spring manages singleton bean lifecycle.
- Why prototype destruction behaves differently.
