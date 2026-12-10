Creating Our First Spring Core Project

Before starting with Spring Core concepts, let's create our first Spring project.

In this lesson, we will learn how to create a Java Maven project in IntelliJ IDEA, add Spring dependencies, configure Spring using XML, and initialize the Spring IoC Container using `ApplicationContext`.

We will not use Spring Boot or annotations yet. We will start with traditional XML-based configuration to understand how Spring works internally.

## What Will We Learn?

1. Creating a Maven project in IntelliJ IDEA.
2. Understanding Maven Archetypes.
3. Understanding the Maven project structure.
4. Understanding the `pom.xml` file.
5. Adding Spring dependencies.
6. Creating an XML configuration file.
7. Understanding Spring Beans.
8. Understanding `ApplicationContext`.
9. Retrieving objects from the Spring Container.
10. Running our first Spring application.

---

# 1. Setting Up IntelliJ IDEA

First, open IntelliJ IDEA.

Follow these steps:

1. Open IntelliJ IDEA.
2. Click on **New Project** from the welcome screen.
3. Select **Maven Archetype** from the project creation options.
4. Configure the project details.

We are using Maven because it helps us manage project dependencies, build processes, and project structure.

## Why Are We Using Maven Archetype?

Before creating our project, let's understand Maven Archetype.

A Maven Archetype is a project template generator that helps us create a predefined project structure.

For example, whenever we create a Java project, we generally need folders such as:

- `src/main/java`
- `src/main/resources`
- `src/test/java`

We also need a `pom.xml` file to manage project dependencies.

Instead of creating everything manually, Maven Archetype generates the basic project structure automatically.

For this project, we will use:

**Maven Archetype: `maven-archetype-quickstart`**

This archetype generates a basic Java Maven project that we can customize according to our requirements.

## 2. Configure the Maven Project

While creating the project in IntelliJ IDEA, use the following configuration:

| Field | Value |
|---|---|
| Project Name | SpringCoreFirstProject |
| JDK | 17 or above |
| Catalog | Maven Central |
| Archetype GroupId | `org.apache.maven.archetypes` |
| Archetype ArtifactId | `maven-archetype-quickstart` |
| Archetype Version | `1.5` |
| Project GroupId | `com.example` |
| Project ArtifactId | `spring-core-first-project` |
| Project Version | `1.0-SNAPSHOT` |

After entering these details, click **Create**.

IntelliJ IDEA will generate the basic Maven project.

---

# 3. Understanding the Maven Project Structure

After creating the project, you will see a structure similar to this:

```text
spring-core-first-project/
│
├── pom.xml
│
└── src/
    │
    ├── main/
    │   │
    │   └── java/
    │       └── com/example/
    │           └── App.java
    │
    └── test/
        └── java/
            └── com/example/
                └── AppTest.java
```

Let's understand the important folders.

### 1. src/main/java

This folder contains our main Java source code.

We will create our Java classes inside this folder.

For example:

- `App.java`
- `Student.java`
- `StudentService.java`

### 2. src/main/resources

This folder contains configuration files and other application resources.

We will create our Spring XML configuration file inside this folder.

For example:

- `applicationContext.xml`
- Application properties files
- Other configuration files

If this folder does not exist, we will create it manually.

### 3. src/test/java

This folder contains Java files used for testing our application.

### 4. pom.xml

This is one of the most important files in a Maven project.

It stands for **Project Object Model**.

We use this file to configure:

- Project information
- Dependencies
- Build configuration
- Java compiler settings
- Plugins

---

# 4. Understanding Spring Dependencies

Now we need to add Spring Framework libraries to our project.

But where do we get these dependencies?

We use **Maven Central Repository**.

Maven Central is a public repository that contains thousands of Java libraries and frameworks.

Official Website:

https://central.sonatype.com/

Open the website and search for:

`spring-context`

## Why Are We Using spring-context?

Spring Framework contains different modules, and each module provides specific functionality.

For our first project, we need:

**Spring Context**

The `spring-context` module provides the ApplicationContext functionality and supports Spring's IoC Container and dependency management.

We will use it to create and manage Spring Beans.

## 5. Adding Spring Context Dependency

Open Maven Central:

https://central.sonatype.com/artifact/org.springframework/spring-context

Select version `7.1.0`.

Add the following dependency inside the `<dependencies>` section of your `pom.xml` file.

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>7.1.0</version>
</dependency>
```

We are using Java 17 or above with this Spring version.

## Complete pom.xml

Replace the existing content of your `pom.xml` with the following configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="
         http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>spring-core-first-project</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>

        <!-- Spring Context Dependency -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>7.1.0</version>
        </dependency>

    </dependencies>

</project>
```

## Understanding pom.xml Line by Line

### 1. modelVersion

```xml
<modelVersion>4.0.0</modelVersion>
```

This defines the POM model version used by Maven.

### 2. groupId

```xml
<groupId>com.example</groupId>
```

This identifies the group or organization associated with our project.

### 3. artifactId

```xml
<artifactId>spring-core-first-project</artifactId>
```

This is the name of our project artifact.

### 4. version

```xml
<version>1.0-SNAPSHOT</version>
```

This defines the current project version.

`SNAPSHOT` indicates that this is a development version rather than a final release.

### 5. properties

```xml
<properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
```

These properties configure the Java compiler release and source encoding.

We are using Java 17 as our compilation target.

### 6. dependencies

```xml
<dependencies>

    <!-- Dependencies go here -->

</dependencies>
```

This section contains the external libraries required by our application.

### 7. Spring Context Dependency

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>7.1.0</version>
</dependency>
```

This tells Maven to download the Spring Context library and its required transitive dependencies.

### What Happens After Adding the Dependency?

1. IntelliJ IDEA detects changes in `pom.xml`.
2. Click the Maven Reload button.
3. Maven reads the dependency configuration.
4. Maven downloads the required libraries from Maven Central.
5. The downloaded JAR files are stored in the local Maven repository.
6. Now we can use Spring classes in our Java application.

On Windows, the default local Maven repository is:

```text
C:\Users\YourUsername\.m2\repository
```

---

# 6. Creating Our First XML Configuration File

Now we will create our first Spring XML configuration file.

Follow these steps:

1. Right-click on `src/main`.
2. Select New → Directory.
3. Name the directory `resources`.
4. Right-click on the `resources` directory.
5. Select New → File.
6. Name the file `applicationContext.xml`.

Our structure will now look like this:

```text
spring-core-first-project/
│
├── pom.xml
│
└── src/
    │
    ├── main/
    │   │
    │   ├── java/
    │   │   └── com/example/
    │   │       └── App.java
    │   │
    │   └── resources/
    │       └── applicationContext.xml
    │
    └── test/
        └── java/
            └── com/example/
                └── AppTest.java
```

## What Is applicationContext.xml?

`applicationContext.xml` is our Spring XML configuration file.

We use this file to configure Spring Beans and their dependencies.

Spring reads this configuration and uses it to create and manage objects through its IoC Container.

## Write the Following XML Configuration

Open `applicationContext.xml` and add:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

</beans>
```

## Understanding XML Configuration Line by Line

### 1. XML Declaration

```xml
<?xml version="1.0" encoding="UTF-8"?>
```

This declares that our file follows XML version 1.0 and uses UTF-8 character encoding.

### 2. beans Element

```xml
<beans>
</beans>
```

This is the root element of Spring's XML Bean configuration.

All our Spring Bean definitions will be written inside this element.

### 3. Default Namespace

```xml
xmlns="http://www.springframework.org/schema/beans"
```

This defines the default XML namespace.

It tells the XML parser that we are using Spring's Bean configuration elements.

### 4. XML Schema Instance Namespace

```xml
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
```

This declares the XML Schema Instance namespace.

### 5. Schema Location

```xml
xsi:schemaLocation="
http://www.springframework.org/schema/beans
https://www.springframework.org/schema/beans/spring-beans.xsd"
```

This identifies the XML schema associated with the Spring Beans namespace.

The schema describes the valid XML elements and attributes that can be used in our configuration.

**Important:** This is the Spring XML schema reference. It is not the Maven dependency URL.

We have not defined any Bean yet. We will do that in the next step.

---

# 7. Understanding ApplicationContext

Now let's understand one of the most important concepts in Spring.

## What Is ApplicationContext?

`ApplicationContext` is the central IoC Container interface in Spring.

It is responsible for managing Spring Beans, their dependencies, and their lifecycle.

In simple words:

Instead of manually creating and managing every object ourselves, we can configure Spring to create and manage those objects for us.

Spring provides different implementations of ApplicationContext.

For XML-based configuration, we will use:

`ClassPathXmlApplicationContext`

This implementation loads Spring configuration files from the application classpath.

---

# 8. Creating Our First Spring Bean

Now let's create our first Java class.

Inside:

`src/main/java/com/example`

Create a new file:

`Student.java`

Add the following code:

```java
package com.example;

public class Student {

    public void study() {

        System.out.println("Student is studying using Spring!");

    }

}
```

This is a simple Java class.

It contains one method named `study()`.

Notice that we are not using any Spring annotations here.

## Configure Student as a Spring Bean

Now open:

`applicationContext.xml`

Add the following Bean configuration inside the `<beans>` element:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="student"
          class="com.example.Student"/>

</beans>
```

## Understanding the Bean Configuration

Look at this line:

```xml
<bean id="student"
      class="com.example.Student"/>
```

### What Is a Spring Bean?

A Spring Bean is an object that is instantiated, configured, and managed by the Spring IoC Container.

### Understanding id

```xml
id="student"
```

This defines the identifier of our Bean.

We will use this identifier to retrieve the Bean from the Spring Container.

### Understanding class

```xml
class="com.example.Student"
```

This specifies the fully qualified class name.

Spring uses this information to identify which Java class it needs to instantiate.

In our case, Spring will create an object of:

`com.example.Student`

We have now configured our first Spring Bean.

---

# 9. Loading XML Configuration Using ApplicationContext

Now let's connect everything.

Open the generated `App.java` file.

Replace its existing code with:

```java
package com.example;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class App {

    public static void main(String[] args) {

        // Load Spring XML Configuration
        ApplicationContext context =
                new ClassPathXmlApplicationContext(
                        "applicationContext.xml"
                );

        // Get Student Bean from Spring Container
        Student student = context.getBean(
                "student",
                Student.class
        );

        // Call Student Method
        student.study();

        // Close Spring Container
        ((ClassPathXmlApplicationContext) context).close();

    }

}
```

## Understanding App.java Line by Line

### 1. Import ApplicationContext

```java
import org.springframework.context.ApplicationContext;
```

We import the ApplicationContext interface from Spring.

This interface represents the Spring IoC Container.

### 2. Import ClassPathXmlApplicationContext

```java
import org.springframework.context.support.ClassPathXmlApplicationContext;
```

This is the implementation we use to load XML configuration files from the classpath.

### 3. Initialize ApplicationContext

```java
ApplicationContext context =
        new ClassPathXmlApplicationContext(
                "applicationContext.xml"
        );
```

This is one of the most important statements in our application.

What happens here?

1. Spring looks for `applicationContext.xml` in the classpath.
2. Spring reads the XML configuration.
3. It identifies the configured Beans.
4. It creates the required objects.
5. It manages those objects inside the IoC Container.

By default, non-lazy singleton Beans are created during ApplicationContext initialization.

### 4. Retrieve the Student Bean

```java
Student student = context.getBean(
        "student",
        Student.class
);
```

This statement retrieves the Student Bean from the Spring Container.

There are two important arguments:

- `"student"` is the Bean ID defined in XML.
- `Student.class` specifies the expected Java type.

Notice that we are not writing:

```java
Student student = new Student();
```

Instead, we are asking Spring to provide the configured object.

### 5. Call the Student Method

```java
student.study();
```

Now we can use the object returned by Spring.

We call the `study()` method.

### 6. Close the ApplicationContext

```java
((ClassPathXmlApplicationContext) context).close();
```

This closes the Spring Container and releases its managed resources.

We use this explicit close operation because our application is a simple standalone Java application.

---

# 10. Running Our First Spring Application

Now everything is ready.

Follow these steps:

1. Open `App.java`.
2. Right-click inside the editor.
3. Select Run `App.main()`.
4. Wait for the application to execute.

## Expected Output

```text
Student is studying using Spring!
```

Congratulations!

You have successfully created and executed your first Spring Core application.

---

# 11. Understanding What Happened Internally

Let's understand the complete execution flow.

```text
              applicationContext.xml
                       |
                       |
                Spring Configuration
                       |
                       |
               ApplicationContext
                       |
                       |
                 Spring IoC Container
                       |
                       |
                Creates Student Bean
                       |
                       |
                 Student Object
                       |
                       |
                context.getBean()
                       |
                       |
                 Student Reference
                       |
                       |
                  student.study()
                       |
                       |
                Console Output
```

The important thing to understand is that Spring creates and manages the configured Student object.

Our application simply retrieves that object and uses it.

This is our first practical introduction to Spring's IoC Container.

---

# 12. Final Project Structure

After completing all the steps, our project should look like this:

```text
spring-core-first-project/
│
├── pom.xml
│
└── src/
    │
    ├── main/
    │   │
    │   ├── java/
    │   │   └── com/example/
    │   │       ├── App.java
    │   │       └── Student.java
    │   │
    │   └── resources/
    │       └── applicationContext.xml
    │
    └── test/
        └── java/
            └── com/example/
                └── AppTest.java
```

---

# 13. What Did We Learn?

In this lesson, we learned:

| Concept | What We Did |
|---|---|
| Maven Archetype | Generated a Java project |
| Maven | Managed project dependencies |
| pom.xml | Added Spring Context |
| Maven Central | Downloaded Spring libraries |
| XML Configuration | Created applicationContext.xml |
| Spring Bean | Configured Student as a Bean |
| ApplicationContext | Initialized Spring IoC Container |
| getBean() | Retrieved the Student object |
| ClassPathXmlApplicationContext | Loaded XML configuration |

---

# 14. What Will We Learn Next?

We have successfully created our first Spring Core project.

However, we have only created one Bean so far.

In the next lesson, we will understand how Spring manages dependencies between multiple objects.

We will create a practical example where one class depends on another class.

Then we will implement Dependency Injection using XML configuration.

**Next Lesson: Dependency Injection in Spring Using XML Configuration**

Let's continue learning Spring Core step by step!
