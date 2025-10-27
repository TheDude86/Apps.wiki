# Intro
To get started building with Apps, you first need to understand the `Environment` and `App` concepts.  These will be the first two Apps classes you will implement in your project.

### Environment
Your app's `Environment` is what you register with the Apps API using this code block:

Kotlin
```
AppInjector.register(YourEnvironment())
```

Java
```
AppInjector.INSTANCE.register(YourEnvironment())
```

When you are registering your `Environment`, you are also initializing your app's `Environment` as well.  This instance of your `Environment` should it's only instance and once it's created, it will persist until the server shuts down (or a server reload but that's discouraged).

The `Environment` class is useful for apps that communicate between players.  As you will see, an `App` instance is only created when a user opens your app and that instance is destroyed when the player closes Apps.  The `Environment` class allows you to keep data in memory that then can be referenced by multiple instances of `App`.

You will also need to implement several methods when creating your `Environment` class that are important for how Apps interacts with your app but we will cover those methods in the next section.

### App
The `App` class is the containing object for your app.  A new instance of `App` is created when a player opens your app from the home screen and it is destroyed when the player closes Apps. The `App` class is also where you define your app's entry point and config screen (if you set your app to be configurable) and which screen will be displayed first when the player opens your app.

# Next:
Now that you have an understanding of how your app gets initialized, we can look at how to create screens for your app and how to navigate between screens.