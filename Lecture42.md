Creating and Configuring Spring Beans Using XML

In the previous lesson, we created our first Spring Core project using Maven and IntelliJ IDEA.

We also learned how to:

- Add Spring Context dependency.
- Create an XML configuration file.
- Initialize the Spring IoC Container using `ApplicationContext`.
- Retrieve an object using `getBean()`.

Now, let's understand Spring Beans in more detail.

In this lesson, we will create a separate Java Bean class, configure it inside our XML file, and understand how Spring creates and manages that object.

We will continue using the same project.

---

# 1. Understanding What We Are Going to Build

Before writing code, let's understand our example.

Imagine we are developing a simple Student Management Application.

We need a Student object that contains:

- Student ID
- Student Name
- Student Course

We will create a Java class named `Student` and configure it as a Spring Bean using XML.

Spring will create and manage its object through the IoC Container.

Our approach will be:

1. Create a Student Java class.
2. Add properties and methods.
3. Configure the Student class inside XML.
4. Initialize ApplicationContext.
5. Retrieve the Student Bean.
6. Display Student information.

---

# 2. Understanding the Project Folder Structure

We will continue with our existing Maven project.

Our project structure will look like this:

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

Let's understand the important files:

### Student.java

This file will contain our Student class.

It will define student-related properties and methods.

### applicationContext.xml

This is our Spring XML configuration file.

We will define our Student Bean inside this file.

### App.java

This is our main application class.

It will initialize Spring's ApplicationContext and retrieve the Student Bean.

**Important:** We are not creating another Maven project. We are continuing with the project from the previous lesson.

---

# 3. Creating the Student Bean Class

First, open:

`src/main/java/com/example`

Create a new Java class:

`Student.java`

Write the following code:

```java
package com.example;

public class Student {

    private int studentId;
    private String studentName;
    private String course;

    public void displayStudentInfo() {

        System.out.println("Student ID: " + studentId);
        System.out.println("Student Name: " + studentName);
        System.out.println("Course: " + course);

    }

}
```

Now let's understand this code line by line.

## Understanding Student.java

### 1. Package Declaration

```java
package com.example;
```

This defines the package in which our Student class belongs.

Our Student.java file is located inside the `com.example` package.

### 2. Class Declaration

```java
public class Student {
```

We are creating a Java class named `Student`.

This class will represent student information in our application.

### 3. Student ID

```java
private int studentId;
```

This variable stores the student's ID.

We are using `private` access because we want to control access to this variable.

### 4. Student Name

```java
private String studentName;
```

This variable stores the student's name.

### 5. Course

```java
private String course;
```

This variable stores the course in which the student is enrolled.

### 6. Display Method

```java
public void displayStudentInfo() {

    System.out.println("Student ID: " + studentId);
    System.out.println("Student Name: " + studentName);
    System.out.println("Course: " + course);

}
```

This method displays all student information on the console.

At this point, we have created a normal Java class.

We have not yet configured it as a Spring Bean.

---

# 4. Understanding JavaBean Properties and Setters

Before configuring our class in Spring, we need to understand how Spring can provide values to its properties.

For this, we will add setter methods.

Update your `Student.java` file:

```java
package com.example;

public class Student {

    private int studentId;
    private String studentName;
    private String course;

    public void setStudentId(int studentId) {
        this.studentId = studentId;
    }

    public void setStudentName(String studentName) {
        this.studentName = studentName;
    }

    public void setCourse(String course) {
        this.course = course;
    }

    public void displayStudentInfo() {

        System.out.println("Student ID: " + studentId);
        System.out.println("Student Name: " + studentName);
        System.out.println("Course: " + course);

    }

}
```

### What Are Setter Methods?

Setter methods are methods used to assign values to private variables.

For example:

```java
public void setStudentName(String studentName) {
    this.studentName = studentName;
}
```

Here:

- `setStudentName()` is a setter method.
- `studentName` is the parameter.
- `this.studentName` refers to the instance variable.
- `studentName` on the right side refers to the parameter value.

We will use these setter methods in our XML configuration.

**Note:** We are using JavaBean-style properties and setters here. In Spring, the configured object will be a Spring Bean.

---

# 5. Configuring Student as a Spring Bean

Now open:

`src/main/resources/applicationContext.xml`

Previously, we created an empty Spring XML configuration file.

Now we will define our Student Bean inside it.

Write the following code:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="student"
          class="com.example.Student">

        <property name="studentId" value="101"/>

        <property name="studentName" value="Rahul Sharma"/>

        <property name="course" value="Java Full Stack"/>

    </bean>

</beans>
```

Now let's understand every important part.

---

# 6. Understanding the XML Bean Configuration

## 6.1 The beans Element

```xml
<beans>
</beans>
```

This is the root element of our Spring XML configuration.

All Spring Bean definitions are written inside this element.

## 6.2 The bean Element

```xml
<bean id="student"
      class="com.example.Student">
</bean>
```

This tells Spring that we want to configure a Bean using the Student class.

Let's understand its attributes.

### id Attribute

```xml
id="student"
```

This defines the identifier of our Bean.

We will use this ID to retrieve the Bean from the Spring Container.

For example:

```java
context.getBean("student");
```

### class Attribute

```xml
class="com.example.Student"
```

This specifies the fully qualified class name.

It tells Spring which Java class should be instantiated.

In our example:

- Package: `com.example`
- Class: `Student`

Therefore, the fully qualified class name is:

`com.example.Student`

---

# 7. Understanding the property Element

Now look at this line:

```xml
<property name="studentId" value="101"/>
```

This is used to configure a property of our Bean through its setter method.

Let's understand both attributes.

### name Attribute

```xml
name="studentId"
```

This identifies the JavaBean property that we want to configure.

Spring looks for the corresponding setter method:

```java
setStudentId()
```

### value Attribute

```xml
value="101"
```

This is the value that Spring will pass to the setter method.

Spring converts the XML string value into the required Java type where necessary.

So internally, Spring performs the equivalent of:

```java
student.setStudentId(101);
```

Similarly:

```xml
<property name="studentName" value="Rahul Sharma"/>

<property name="course" value="Java Full Stack"/>
```

These configurations correspond to:

```java
student.setStudentName("Rahul Sharma");

student.setCourse("Java Full Stack");
```

We are not writing these setter calls manually in our application code. Spring handles the property configuration based on our XML definitions.

---

# 8. Understanding the Complete Bean Creation Process

When Spring loads the XML configuration, the following happens:

1. Spring reads `applicationContext.xml`.
2. It finds the Bean definition with ID `student`.
3. It identifies the `com.example.Student` class.
4. It creates the Student object using its default constructor.
5. It calls the configured setter methods.
6. It assigns the provided values to the properties.
7. It manages the resulting object as a Spring Bean.

By default, a Spring Bean has singleton scope.

This means Spring creates one shared instance per Bean definition per ApplicationContext.

---

# 9. Retrieving the Student Bean in App.java

Now let's open:

`src/main/java/com/example/App.java`

Replace the existing code with:

```java
package com.example;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class App {

    public static void main(String[] args) {

        // Initialize Spring Container
        ApplicationContext context =
                new ClassPathXmlApplicationContext(
                        "applicationContext.xml"
                );

        // Retrieve Student Bean
        Student student = context.getBean(
                "student",
                Student.class
        );

        // Display Student Information
        student.displayStudentInfo();

        // Close Spring Container
        ((ClassPathXmlApplicationContext) context).close();

    }

}
```

## Understanding App.java

### Step 1: Import ApplicationContext

```java
import org.springframework.context.ApplicationContext;
```

We import the ApplicationContext interface.

It represents the Spring IoC Container.

### Step 2: Import ClassPathXmlApplicationContext

```java
import org.springframework.context.support.ClassPathXmlApplicationContext;
```

This implementation loads our XML configuration from the classpath.

### Step 3: Initialize the Container

```java
ApplicationContext context =
        new ClassPathXmlApplicationContext(
                "applicationContext.xml"
        );
```

Here Spring:

- Loads the XML file.
- Reads the Bean configuration.
- Creates the Student object.
- Sets the configured properties.
- Manages the Bean inside the container.

### Step 4: Retrieve the Bean

```java
Student student = context.getBean(
        "student",
        Student.class
);
```

Here we retrieve the Student Bean using its ID.

The first argument is the Bean identifier.

The second argument specifies the expected Java type.

### Step 5: Display Student Information

```java
student.displayStudentInfo();
```

We call the method on the object retrieved from Spring.

### Step 6: Close the Container

```java
((ClassPathXmlApplicationContext) context).close();
```

We close the ApplicationContext to release managed resources.

---

# 10. Run Our Application

Now right-click on `App.java` and select Run.

Expected output:

```text
Student ID: 101
Student Name: Rahul Sharma
Course: Java Full Stack
```

Congratulations! We have successfully created and configured our Student Bean using XML configuration.

---

# 11. Final Project Structure

Our final project structure should look like this:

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

# 12. What Did We Learn?

| Concept | Explanation |
|---|---|
| Spring Bean | An object managed by Spring |
| Bean ID | Unique identifier used to retrieve a Bean |
| class Attribute | Specifies which Java class to instantiate |
| property Element | Configures a JavaBean property |
| name Attribute | Identifies the property |
| value Attribute | Specifies the property value |
| Setter Method | Assigns values to object properties |
| ApplicationContext | Spring IoC Container |
| getBean() | Retrieves an object from the container |

---

# 13. Practice Assignment

Try completing these tasks yourself:

1. Add a new property named `email` to the Student class.
2. Create its setter method.
3. Configure its value inside `applicationContext.xml`.
4. Display the email in `displayStudentInfo()`.
5. Change the student's name and course from XML without modifying the Java class.

### Challenge Question

What happens if you change the Bean ID from:

```xml
<bean id="student"
      class="com.example.Student">
```

to:

```xml
<bean id="myStudent"
      class="com.example.Student">
```

Will this code still work?

```java
Student student = context.getBean(
        "student",
        Student.class
);
```

Think about why the answer is yes or no.

---
We will create two classes and understand how Spring connects them using XML configuration.
