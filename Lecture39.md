# Before Learning Spring Framework

Before understanding the Spring Framework, let's first understand how we create and manage objects in a normal Java application.

## 1. How Do We Create Objects in Java?

In Java, we commonly use the `new` keyword to create objects.

For example, imagine we are building a simple application that sends notifications.

We have a `EmailService` that sends emails and a `NotificationService` that needs `EmailService` to send notifications.

Let's see how we do this in normal Java.

### Example: Without Spring

```java
class EmailService {

    public void sendEmail() {
        System.out.println("Email sent successfully!");
    }

}

class NotificationService {

    EmailService emailService = new EmailService();

    public void sendNotification() {
        emailService.sendEmail();
    }

}

public class Main {

    public static void main(String[] args) {

        NotificationService notificationService =
                new NotificationService();

        notificationService.sendNotification();

    }

}
```

### Output

```text
Email sent successfully!
```

### What's Happening Here?

Look at this line inside `NotificationService`:

```java
EmailService emailService = new EmailService();
```

Here, we are manually creating an object of `EmailService` using the `new` keyword.

Our `NotificationService` directly depends on `EmailService`.

This means `NotificationService` is responsible for creating its own dependency.

## 2. What Is Tight Coupling?

Now imagine that tomorrow we want to send SMS notifications instead of emails.

We create another service:

```java
class SmsService {

    public void sendSms() {
        System.out.println("SMS sent successfully!");
    }

}
```

But our `NotificationService` is directly creating an `EmailService` object.

To switch to SMS, we need to modify the `NotificationService` code.

As our application grows and more services depend on each other, managing these dependencies becomes difficult.

This situation is known as **Tight Coupling**.

In simple words:

Tight Coupling means two classes are highly dependent on each other, making changes and maintenance difficult.

## 3. What Is the Problem With This Approach?

When we manually create dependent objects using `new`, we may face several challenges:

- Classes become tightly coupled.
- Changing implementations requires modifying existing code.
- Managing dependencies becomes difficult.
- Object creation and management become our responsibility.
- Maintaining large applications becomes harder.

So, we need a better approach.

## 4. Can We Solve This Problem?

Think about this:

What if we don't have to create dependent objects manually?

What if an external system creates the required objects and provides them to our classes whenever needed?

What if that system also manages the lifecycle of those objects?

Wouldn't that make our application easier to maintain?

**Yes! This is exactly where the Spring Framework comes into the picture.**

---
