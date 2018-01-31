# API Reference
AWSMobilePushNotification publicly exposes only 'request' clients and 'results' which are listed below and group by their category

Table of Contents:

- Creating Required DynamoDB Tables
    - [CreateApplicationTablesRequest]
- Registration
    - [RegisterSubscriberRequest](#RegisterSubscriberRequest)
    - [SwitchSubscriberRequest](#SwitchSubscriberRequest)
    - [UnRegisterSubscriberRequest](#UnRegisterSubscriberRequest)
    - [UnRegisterUserRequest](#UnRegisterUserRequest)
- Publish
    - [PublishToUserRequest](#PublishToUserRequest)
    - [PublishToSubscriberRequest](#PublishToSubscriberRequest)
    - [PublishToTagRequest](#PublishToTagRequest)
- Tagging
    - [AddUserToTagRequest](#AddUserToTagRequest)
    - [RemoveUserFromTagsRequest](#RemoveUserFromTagsRequest)
    - [DeleteTagRequest](#DeleteTagRequest)
- Logging
    -[LoggingRequest](#LoggingRequest)


# Requests 

## CreateApplicationTablesRequest

Create required DynamoDB tables for library to work

Optional properties are for enabling `Tagging` or `Logging`

Property | Required | Type | Description
--- | --- | --- | ---
*SubscribersTable* | required | [CreateApplicationTablesRequest.TableProperty](#CreateApplicationTablesRequest.TableProperty) | 'Subscribers' table properties
*TagsTable* | optional | [CreateApplicationTablesRequest.TableProperty](#CreateApplicationTablesRequest.TableProperty) | 'Tags' table properties 
*IterativeTagsTable* | optional | [CreateApplicationTablesRequest.TableProperty](#CreateApplicationTablesRequest.TableProperty) | 'IterativeTagsTable' table properties 
*SNSTopicTagsTable* | optional | [CreateApplicationTablesRequest.TableProperty](#CreateApplicationTablesRequest.TableProperty) | 'SNSTopicTagsTable' table properties 
*LogTable* | optional | [CreateApplicationTablesRequest.TableProperty](#CreateApplicationTablesRequest.TableProperty) | 'LogTable' table properties 

## RegisterSubscriberRequest

Register a `Subscriber` to a send notification later. `Subscriber` represents a single notification-sendable endpoint

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User`
*NotificationToken* | required | string | Token obtained from device
*Platform* | required | enum {APNS, GCM} | Platform of the subscriber
*ApplicationPlatformArn* | required | string | ARN obtained from AWS SNS Console 
*DeviceId* | optional | string | DeviceId to store in DynamoDB with the subscriber
*Tags* | optional | List<[PNAttributedTag](#PNAttributedTag)> | Tags to assign to this subscriber


## UnRegisterSubscriberRequest

Switch a `Subscriber` with a new one. `Subscriber` is represented with UserId,Token tuple. If either of these changes it will create another `Subscriber`. If this is not intended or another UserId,Token pair should represent the same `Subscriber` this the request to make. 

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User` to switch from
*NotificationToken* | required | string | Token to switch from
*NewUserId* | required | enum {APNS, GCM} | New UserId to switch to
*NewNotificationToken* | required | string | New Token to switch to
*Platform* | required | enum {APNS, GCM} | Platform of the subscriber
*ApplicationPlatformArn* | required | string | ARN obtained from AWS SNS Console
*TagsToIgnore* | optional | List<[PNTag](#PNTag)> | Tags that will not be transfered while changing the subscriber to a new one


## UnRegisterSubscriberRequest

Unregister(remove) `Subscriber`. 

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User`
*NotificationToken* | required | string | Token obtained from device

## UnRegisterUserRequest

Unregister(remove) `User` and all of its `Subscribers`. 

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User`


[CreateApplicationTablesRequest]: <#createapplicationtablesrequest>