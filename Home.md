# AWSMobilePushNotification

API Reference is available -> [API Reference]

## Overview
AWSMobilePushNotification is a .net server-side client for sending mobile push notifications to APNS and GCM. It **maps** your 'server-side defined `User` concept TO push notification sendable devices/platforms/endpoints and handles the management. Which gives you a ability to create a Mobile Push Notification service at your server-side only working and dealing with `Users` of your application.

`User` is a logical entity and can be anything. For example, a logged in user that has a any identifier at your application, or, simply a Device Identifer obtained from mobile devices. `User` can be decided with your application's structure. Its a collection of notification-sendable devices, which are called `Subscribers` in this library. A `Subscriber` is a unique entity and is represented with the tuple of UserId,NotificationToken. 

Each time a `Subscriber` is registered an SNS Endpoint is created/updated and stored. Publishing the notifications are carried out by publishing to these endpoints. 

When the notification is sent to a `User` it can be delievered to its many `Subscribers` if they are registered. (For ex, your application's User might be logged in many devices)

### Tagging

Optional `Tagging` mechanism is also provided. It uses 3 DynamoDB tables to operate. While adding a Tag you have define the type of the tag. Tagging can be done in **two** types, called `Iterative`, `SNSTopic`

`Iterative` tags are processed in a loop manner. DynamoDB stores the endpoints of `Subscribers` assigned to these sort of tags and when on publish it queries for all entries of the tag and iteratively published to those endpoints. It consumes DynamoDB throughput as it is carried out iteratively. This type of tag is suitable for frequently changing tags or frequently updated `Subscribers` assigned to this tag and suitable for small number of assigned `Subscribers`. Simply, its efficient to modify (add, remove) but less effiecient to publish. Example use case: ~50 users to be notified on a change event

`SNSTopic` tags are SNS Topics in Amazon SimpleNotificationService. All `Subscribers` are SNS Topic subscribers. Publishing notification to these tag will publish to that SNS Topic and therefore to all of its SNS Subscriptions instantly. This type of tag is suitable for batch notifications to larger number of endpoints. Frequently changing/updated tags also gets reassigned at SNS. Simply, its less efficient to modify(add, remove) but very efficient on batch notifications. Example use case: All of the users of my mobile application, 1000 users I need to notify on a change event...

### Logging

Optional `Logging` feature. It writes the successful sent notification to DynamoDB table with custom KeyValue pairs selected by you as DynamoDB Table attributes. 

`LoggingRequest` class can be used for each logging or static public class `PNLogger` can be used for a shortcut access.

Example 

```csharp
// Configure once
PNLogger.Configure(MY_IMPLEMENTATION_OF_INTERFACE);

// ... 
var result = await publishRequest.SendAsync();
await PNLogger.LogAsync(result);
```

[API Reference]: <API-Reference>