# Understanding IoC and Dependency Injection Before Spring

Before learning what the Spring Framework is, we need to understand two very important concepts:

1. Inversion of Control (IoC)
2. Dependency Injection (DI)

These two concepts are fundamental to understanding how Spring works.

Let's understand them step by step.

---

# 1. What Is Inversion of Control (IoC)?

First, let's understand what Control means in software development.

In a normal Java application, we generally create objects ourselves using the `new` keyword.

We decide:

- When an object should be created.
- Which object should be created.
- Which dependency should be used.
- How objects should be connected.

In simple words, our application code controls object creation and dependency management.

But what if we transfer this responsibility to an external system?

This is where **Inversion of Control (IoC)** comes into the picture.

### Definition

Inversion of Control (IoC) is a design principle in which the control of object creation, dependency management, and other responsibilities is transferred from application code to an external container or framework.

### Understand With a Simple Example

**Without IoC:**

Our application is responsible for creating and managing its dependencies.

```java
class EmailService {

    void sendEmail() {
        System.out.println("Email sent!");
    }

}

class NotificationService {

    EmailService emailService = new EmailService();

    void notifyUser() {
        emailService.sendEmail();
    }

}
```

Here, `NotificationService` creates its own `EmailService`.

Our application controls object creation.

**With IoC:**

Now imagine that an external container takes responsibility for creating and managing these objects.

Instead of creating dependencies ourselves, we receive the required objects from that container.

The control has moved from our application code to the external container.

This transfer of control is called Inversion of Control.

### What Control Are We Giving to Spring?

When we use Spring IoC Container, we delegate responsibilities such as:

- Creating objects (Beans).
- Managing object lifecycles.
- Resolving dependencies.
- Connecting dependent objects.

**Important:** IoC does not mean that we give complete control of our application to Spring. We delegate specific responsibilities, especially object management and dependency wiring.

---

# 2. What Is Dependency Injection (DI)?

Now that we understand IoC, let's understand Dependency Injection.

First, what is a Dependency?

A dependency is an object or service that another component needs to perform its work.

For example:

- A Car needs an Engine.
- An OrderService needs a PaymentService.
- A NotificationService needs an EmailService.

Now, what if a class does not create its dependency itself?

Instead, the required dependency is provided to it from outside.

This is called Dependency Injection.

### Definition

Dependency Injection (DI) is a design pattern in which the dependencies required by an object are provided from outside rather than being created by that object itself.

### Example: Without Dependency Injection

```java
class EmailService {

    void sendEmail() {
        System.out.println("Email sent!");
    }

}

class NotificationService {

    private EmailService emailService = new EmailService();

    void notifyUser() {
        emailService.sendEmail();
    }

}
```

Here, `NotificationService` creates its own dependency.

### Example: With Dependency Injection

```java
class EmailService {

    void sendEmail() {
        System.out.println("Email sent!");
    }

}

class NotificationService {

    private EmailService emailService;

    NotificationService(EmailService emailService) {
        this.emailService = emailService;
    }

    void notifyUser() {
        emailService.sendEmail();
    }

}

public class Main {

    public static void main(String[] args) {

        EmailService emailService = new EmailService();

        NotificationService notificationService =
                new NotificationService(emailService);

        notificationService.notifyUser();

    }

}
```

### Output

```text
Email sent!
```

### What's Different Here?

Look at this constructor:

```java
NotificationService(EmailService emailService) {
    this.emailService = emailService;
}
```

Notice that `NotificationService` is no longer creating its own `EmailService`.

Instead, the dependency is being provided from outside.

This is Dependency Injection.

Here, we are using Constructor Injection, one of the common ways to implement DI.

---

# 3. Relationship Between IoC and DI

Now let's understand the relationship between these two concepts.

| IoC | DI |
|---|---|
| It is a design principle. | It is a design pattern. |
| Transfers control to an external system. | Provides dependencies from outside. |
| A broader concept. | One way to implement IoC. |
| Controls how responsibilities are managed. | Focuses on providing required dependencies. |

### Remember This

**IoC = Who controls object creation and dependency management?**

**DI = How are required dependencies provided to an object?**

Dependency Injection is one of the ways to achieve Inversion of Control.

---

# 4. How Does Spring Help Us With IoC and DI?

Now comes the interesting part!

Spring provides an IoC Container that manages objects and their dependencies.

In Spring, the objects managed by the IoC Container are called **Spring Beans**.

Spring can:

1. Create required objects.
2. Manage their lifecycle.
3. Identify their dependencies.
4. Inject dependencies automatically based on configuration.

For example, instead of manually creating an `EmailService` and passing it to `NotificationService`, we can let Spring manage both objects and inject the dependency.

We will implement this practically in the upcoming Spring Core lessons.

---

# 5. What Exactly Is the Spring Framework?

Now that we understand IoC and Dependency Injection, let's introduce Spring.

Spring is a powerful, open-source application development framework for Java.

It provides infrastructure and tools that help developers build enterprise-level applications with less boilerplate code and better modularity.

Spring helps developers with:

- Dependency Injection
- Object and Lifecycle Management
- Database Integration
- Transaction Management
- Web Application Development
- Security
- Testing
- Microservices Development

Spring is not just an IoC and DI framework. These are only some of its core capabilities.

---

# 6. Spring Is More Than Just Spring Core

The Spring ecosystem contains multiple projects designed to solve different application development problems.

Some important projects are:

### 1. Spring Core

Provides the foundation of the Spring Framework, including IoC and Dependency Injection.

### 2. Spring MVC

Helps developers build web applications and REST APIs using the Model-View-Controller architecture.

### 3. Spring Boot

Makes it easier to create standalone, production-ready Spring applications with auto-configuration and embedded servers.

### 4. Spring Security

Provides authentication, authorization, and security features for applications.

### 5. Spring Data

Simplifies database access and data management.

### 6. Spring Cloud

Provides tools and patterns for building and managing distributed systems and microservices.

### 7. Spring Batch

Helps develop applications that process large amounts of data in batches.

### 8. Spring Integration

Supports communication and integration between different application components and external systems.

### 9. Spring WebFlux

Provides a reactive programming model for building non-blocking web applications.

We will explore these projects and understand their practical applications as we progress through our Spring learning journey.

---

# 7. What Will We Learn in This Course?

We will start with Spring Core and gradually move towards building complete real-world applications.

Our learning journey will cover:

- Spring Core
- Spring Boot
- REST API Development
- Spring Data JPA
- Hibernate Integration
- Spring Security
- Microservices
- Spring Cloud
- Real-World Projects

We will understand every concept with practical examples, complete project structures, and hands-on coding.

---

## Final Takeaway

Before moving forward, remember these three things:

1. **IoC:** Transfers control of object management from application code to an external container or framework.
2. **DI:** Provides the dependencies required by an object from outside.
3. **Spring Framework:** A comprehensive Java application development framework that provides IoC, DI, and many other capabilities.
