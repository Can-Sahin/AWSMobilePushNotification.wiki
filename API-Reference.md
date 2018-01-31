# API Reference
AWSMobilePushNotification publicly exposes only 'request' clients and 'results' which are listed below and group by their category

Table of Contents:

- Client: 
    - Creating Required DynamoDB Tables
        - [CreateApplicationTablesRequest]
    - Registration
        - [RegisterSubscriberRequest]
        - [SwitchSubscriberRequest]
        - [UnRegisterSubscriberRequest]
        - [UnRegisterUserRequest]
    - Publish
        - [PublishToUserRequest]
        - [PublishToSubscriberRequest]
        - [PublishToTagRequest]
    - Tagging
        - [AddUserToTagRequest]
        - [RemoveUserFromTagsRequest]
        - [DeleteTagRequest]
    - Logging
        - [LoggingRequest]

- Classes: 
    - Results
        - [OperationResult]
        - [PublishResult]
        - [PublishToSNSResult]
        - [PublishToTagResult]
        - [PublishToSNSTopicTagResult]
        - [PublishToIterativeTagResult]

    - Misc public classes
        - [CreateApplicationTablesRequest.TableProperty]
        - [PNTag]
        - [PNAttributedTag]
        - [NotificationPayload]
        - [APNSNotificationPayload]
        - [GCMNotificationPayload]
        - [PushNotificationSubscriber]
        - [ErrorReason]



# Client 

All the requests have `SendAsync` method to make the request.

## CreateApplicationTablesRequest

Create required DynamoDB tables for library to work

Optional properties are for enabling `Tagging` or `Logging`

Property | Required | Type | Description
--- | --- | --- | ---
*SubscribersTable* | required | [CreateApplicationTablesRequest.TableProperty]| 'Subscribers' table properties
*TagsTable* | optional | [CreateApplicationTablesRequest.TableProperty] | 'Tags' table properties 
*IterativeTagsTable* | optional | [CreateApplicationTablesRequest.TableProperty]| 'IterativeTagsTable' table properties 
*SNSTopicTagsTable* | optional | [CreateApplicationTablesRequest.TableProperty] | 'SNSTopicTagsTable' table properties 
*LogTable* | optional | [CreateApplicationTablesRequest.TableProperty] | 'LogTable' table properties 

## RegisterSubscriberRequest

Register a `Subscriber` to a send notification later. `Subscriber` represents a single notification-sendable endpoint

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User`
*NotificationToken* | required | string | Token obtained from device
*Platform* | required | enum {APNS, GCM} | Platform of the subscriber
*ApplicationPlatformArn* | required | string | ARN obtained from AWS SNS Console 
*DeviceId* | optional | string | DeviceId to store in DynamoDB with the subscriber
*Tags* | optional | List<[PNAttributedTag]> | Tags to assign to this subscriber


## UnRegisterSubscriberRequest

Switch a `Subscriber` with a new one. `Subscriber` is represented with UserId,Token tuple. If either of these changes it will create another `Subscriber`. If this is not intended or another UserId,Token pair should represent the same `Subscriber` this is the request to make. 

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User` to switch from
*NotificationToken* | required | string | Token to switch from
*NewUserId* | required | enum {APNS, GCM} | New UserId to switch to
*NewNotificationToken* | required | string | New Token to switch to
*Platform* | required | enum {APNS, GCM} | Platform of the subscriber
*ApplicationPlatformArn* | required | string | ARN obtained from AWS SNS Console
*TagsToIgnore* | optional | List<[PNTag]> | Tags that will not be transfered while changing the subscriber to a new one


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

## PublishToUserRequest

Send a notification to a `User'. Configure the payload. APNS and GCM payloads can be configured seperately or mutual payload can be send to both of them

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User`
*TargetPlatform* | optional | enum {APNS, GCM}  | Specific platform that the notification will only be valid for.
*NotificationPayload* | optional | [NotificationPayload] | Mutual payload for both APNS and GCM
*APNSNotificationPayload* | optional | [APNSNotificationPayload] | Payload for only APNS
*GCMNotificationPayload* | optional | [GCMNotificationPayload] | Payload for only GCM
*TimeToLive* | optional | int? | AWS SNS TTL for the notification
*TargetEnvironment* | required | enum {None, Sandbox} | Determine the PushNotification's platform. It is required because 'Sandbox' requires APNS_SANDBOX field in an SNS Publish Message. Default 'None' 
*SnsDefaultMessage* | optional | string | AWS SNS default message


Method | Required To Call | Return Type | Parameters | Description
--- | --- | --- | --- | ---
*SetPayload* | optional | void | [NotificationPayload] | Set the mutual payload for this notification publish request
*SetPayload* | optional | void | [APNSNotificationPayload], [GCMNotificationPayload] | Set the payloads for this notification publish request

## PublishToSubscriberRequest

Send a notification to a `Subscriber'. Configure the payload. APNS and GCM payloads can be configured seperately or mutual payload can be send to both of them

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User`
*NotificationToken* | required | string | Token obtained from device
*TargetPlatform* | optional | enum {APNS, GCM}  | Specific platform that the notification will only be valid for.
*NotificationPayload* | optional | [NotificationPayload] | Mutual payload for both APNS and GCM
*APNSNotificationPayload* | optional | [APNSNotificationPayload] | Payload for only APNS
*GCMNotificationPayload* | optional | [GCMNotificationPayload] | Payload for only GCM
*TimeToLive* | optional | int? | AWS SNS TTL for the notification
*TargetEnvironment* | required | enum {None, Sandbox} | Determine the PushNotification's platform. It is required because 'Sandbox' requires APNS_SANDBOX field in an SNS Publish Message. Default 'None' 
*SnsDefaultMessage* | optional | string | AWS SNS default message


Method | Required To Call | Return Type | Parameters | Description
--- | --- | --- | --- | ---
*SetPayload* | optional | void | [NotificationPayload] | Set the mutual payload for this notification publish request
*SetPayload* | optional | void | [APNSNotificationPayload], [GCMNotificationPayload] | Set the payloads for this notification publish request

## PublishToTagRequest

Send a notification to a `User'. Configure the payload. APNS and GCM payloads can be configured seperately or mutual payload can be send to both of them

Property | Required | Type | Description
--- | --- | --- | ---
*Tag* | required | string | Tag to publish to.
*TargetPlatform* | optional | enum {APNS, GCM}  | Specific platform that the notification will only be valid for.
*NotificationPayload* | optional | [NotificationPayload] | Mutual payload for both APNS and GCM
*APNSNotificationPayload* | optional | [APNSNotificationPayload] | Payload for only APNS
*GCMNotificationPayload* | optional | [GCMNotificationPayload] | Payload for only GCM
*TimeToLive* | optional | int? | AWS SNS TTL for the notification
*TargetEnvironment* | required | enum {None, Sandbox} | Determine the PushNotification's platform. It is required because 'Sandbox' requires APNS_SANDBOX field in an SNS Publish Message. Default 'None' 
*SnsDefaultMessage* | optional | string | AWS SNS default message


Method | Required To Call | Return Type | Parameters | Description
--- | --- | --- | --- | ---
*SetPayload* | optional | void | [NotificationPayload] | Set the mutual payload for this notification publish request
*SetPayload* | optional | void | [APNSNotificationPayload], [GCMNotificationPayload] | Set the payloads for this notification publish request

## AddUserToTagRequest

Add a `User` to a `Tag`. 

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User`
*Tags* | required | List<[PNAttributedTag]> | Tags to assign to this user

## RemoveUserFromTagsRequest

Remove a `User` from a `Tag`. 

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Unique identifier of a `User`
*RemoveAllTags* | optional | string | Flag to remove the user from all of its tags. Overrides Tags fields
*Tags* | required | List<[PNTag]> | Tags to remove from this user


## DeleteTagRequest

Delete a `Tag` and therefore all of its assigned `Users`

Property | Required | Type | Description
--- | --- | --- | ---
*Tags* | required | [PNTag] | Tags to delete

## LoggingRequest

Write a successful sent notification to DynamoDB Logs table. 

Method | Required To Call | Return Type | Parameters | Description
--- | --- | --- | --- | ---
*SendAsync* | required | [OperationResult] | IEnumerable<[PublishResult]>, Amazon.DynamoDBv2.DocumentModel.Document  | Write a push notification result with a custom made Document (KeyValue pairs for DynamoDB attributes)
*SendAsync* | required | [OperationResult] | [PublishResult], Amazon.DynamoDBv2.DocumentModel.Document | Write a push notification result with a custom made Document (KeyValue pairs for DynamoDB attributes)notification publish request


# Classes

## Results

### OperationResult

Base class represents a result of an operation

Property | Type | Description
--- | --- | ---
*IsSuccessful* | bool | Flag for determining if the operation has succeded or failed
*ErrorMessage* | string | Error message produced if the operation has failed
*ErrorAlias* | enum [ErrorReason] | Alias for the reason of operation's failure

### PublishResult
Parent: [OperationResult]

Abstract class represents the result of a Publish operation. Result has to be of type of one of the followings: [PublishToSNSResult], [PublishToTagResult].
 
Property | Type | Description
--- | --- | ---
*IsSuccessful* | bool | Flag for determining if the operation has succeded or failed
*ErrorMessage* | string | Error message produced if the operation has failed
*ErrorAlias* | enum [ErrorReason] | Alias for the reason of operation's failure
*MessageId* | string | MessageId returned from AWS SNS Publish

### PublishToSNSResult
Parent: [PublishResult]

Abstract class represents the result of a Publish operation to a SNS Endpoint

Property | Type | Description
--- | --- | ---
*IsSuccessful* | bool | Flag for determining if the operation has succeded or failed
*ErrorMessage* | string | Error message produced if the operation has failed
*ErrorAlias* | enum [ErrorReason] | Alias for the reason of operation's failure
*MessageId* | string | MessageId returned from AWS SNS Publish
*UserId* | string | UserId that was published to


### PublishToTagResult
Parent: [PublishResult]

Abstract class represents the result of a Publish operation to a Tag. Result has to be of type of one of the followings: [PublishToSNSTagResult], [PublishToIterativeTagResult]. It can be casted to one of them by examining the 'ResultType' field

Property | Type | Description
--- | --- | ---
*IsSuccessful* | bool | Flag for determining if the operation has succeded or failed
*ErrorMessage* | string | Error message produced if the operation has failed
*ErrorAlias* | enum [ErrorReason] | Alias for the reason of operation's failure
*MessageId* | string | MessageId returned from AWS SNS Publish
*Tag* | string | Tag that was published to
*ResultType* | enum{PublishedToSNSTopic,PublishedToEndpoints} | Type of the tag that was published


### PublishToSNSTopicTagResult
Parent: [PublishToTagResult]

Represent a successful publish to SNSTopicTag

Property | Type | Description
--- | --- | ---
*IsSuccessful* | bool | Flag for determining if the operation has succeded or failed
*ErrorMessage* | string | Error message produced if the operation has failed
*ErrorAlias* | enum [ErrorReason] | Alias for the reason of operation's failure
*MessageId* | string | MessageId returned from AWS SNS Publish
*Tag* | string | Tag that was published to
*ResultType* | enum{PublishedToSNSTopic,PublishedToEndpoints} | Always returns PublishedToSNSTopic

### PublishToIterativeTagResult
Parent: [PublishToTagResult]

Represent a successful publish to IterativeTag

Property | Type | Description
--- | --- | ---
*IsSuccessful* | bool | Flag for determining if the operation has succeded or failed
*ErrorMessage* | string | Error message produced if the operation has failed
*ErrorAlias* | enum [ErrorReason] | Alias for the reason of operation's failure
*MessageId* | string | Always returns null
*Tag* | string | Tag that was published to
*ResultType* | enum{PublishedToSNSTopic,PublishedToEndpoints} | Always returns PublishedToEndpoints
*EndpointResults* | IEnumerable<Tuple<[PublishToSNSResult], [PushNotificationSubscriber]> | Result retrieved from publishing to each endpoint


## Misc public classes

### CreateApplicationTablesRequest.TableProperty

Defines properties for a DynamoDB table to create

Property | Required | Type | Description
--- | --- | --- | ---
*ReadCapacity* | required | int | Provisioned Read Capacity
*WriteCapacity* | required | int | Provisioned Write Capacity
*TTLEnabled* | required | bool | Flag to enable TimeToLive

### PNTag

Represents a PushNotification Tag 

Property | Required | Type | Description
--- | --- | --- | ---
*Tag* | required | string | Tag name of type string


### PNAttributedTag
Parent: [PNTag]

Represents a PushNotification Tag and specifies its type (Iterative , SNSTopic )

Property | Required | Type | Description
--- | --- | --- | ---
*Tag* | required | string | Tag name of type string
*TagMethod* | required | enum{Iterative, SNSTopic} | Type of the Tag


### NotificationPayload

Collection of KeyValue pairs for both APNS and GCM PushNotificationPayload

Property | Required | Type | Description
--- | --- | --- | ---
*CustomPayload* | optional | Dictionary<string, object> | Custom Key Value pairs added to the payload
*Title* | optional | string | 'title' field of the payload
*Body* | optional | string | 'body' field of the payload
*Badge* | optional | int? | 'badge' field of the payload
*Sound* | optional | string | 'sound' field of the payload

### APNSNotificationPayload
Parent: [NotificationPayload]

Collection of KeyValue pairs for both APNS and GCM PushNotificationPayload

Property | Required | Type | Description
--- | --- | --- | ---
*CustomPayload* | optional | Dictionary<string, object> | Custom Key Value pairs added to the payload
*Title* | optional | string | 'title' field of the payload
*Body* | optional | string | 'body' field of the payload
*Badge* | optional | int? | 'badge' field of the payload
*Sound* | optional | string | 'sound' field of the payload
*Content_Available* | optional | int? | 'content-available' field of the payload
*Mutable_Content* | optional | int? | 'mutable-content' field of the payload
*Category* | optional | string | 'category' field of the payload
*Thread_Id* | optional | string | 'thread-id' field of the payload
*Title_Loc_Key* | optional | string | 'title-loc-key' field of the payload
*Title_Loc_Args* | optional | string | 'title-loc-args' field of the payload
*Action_Loc_Key* | optional | string | 'loc-key' field of the payload
*Loc_Key* | optional | string | 'Sound' field of the payload
*Loc_Args* | optional | string[] | 'loc-args' field of the payload
*Launch_Image* | optional | string | 'launch-image' field of the payload


### GCMNotificationPayload
Parent: [NotificationPayload]

Collection of GCM Keys for Push Notification's payload

Property | Required | Type | Description
--- | --- | --- | ---
*CustomPayload* | optional | Dictionary<string, object> | Custom Key Value pairs added to the payload
*Title* | optional | string | 'title' field of the payload
*Body* | optional | string | 'body' field of the payload
*Badge* | optional | int? | 'badge' field of the payload
*Sound* | optional | string | 'sound' field of the payload

### PushNotificationSubscriber

Subscriber representing a User and NotificationToken tuple. 

Property | Required | Type | Description
--- | --- | --- | ---
*UserId* | required | string | Id of the User
*Token* | required | string | Notification Token of the user retrived from mobile devices

### ErrorReason

Type Enum. Collection of reasons for the operation's failure

Case: UserNotFound, OverrideExistingTagType, SubscriberNotFound, TagNotFound, PlatformUnknown, PlaformUnmatched, TaggingNotAvailable, APNSGCMMessageNull, ModelInvalid, SNSEndpointDisabled, SNSEndpointNotFound, SNSNotificationMessageNullException


[CreateApplicationTablesRequest]: <#createapplicationtablesrequest>
[RegisterSubscriberRequest]: <#registersubscriberrequest>
[SwitchSubscriberRequest]: <#switchsubscriberrequest>
[UnRegisterSubscriberRequest]: <#unregistersubscriberrequest>
[UnRegisterUserRequest]: <#unregisteruserrequest>

[PublishToUserRequest]: <#publishtouserrequest>
[PublishToSubscriberRequest]: <#publishtosubscriberrequest>
[PublishToTagRequest]: <#publishtotagrequest>
[AddUserToTagRequest]: <#addusertotagrequest>
[RemoveUserFromTagsRequest]: <#removeuserfromtagsrequest>
[DeleteTagRequest]: <#deletetagrequest>
[LoggingRequest]: <#loggingRequest>


[OperationResult]: <#operationresult>
[PublishResult]: <#publishresult>
[PublishToSNSResult]: <#publishtosnsresult>
[PublishToTagResult]: <#publishtotagresult>
[PublishToSNSTopicTagResult]: <#publishtosnstopictagresult>
[PublishToIterativeTagResult]: <#publishtoiterativetagresult>
[CreateApplicationTablesRequest.TableProperty]: <#createApplicationTablesRequest.tableProperty>
[PNTag]: <#pntag>
[PNAttributedTag]: <#pnattributedtag>
[NotificationPayload]: <#notificationpayload>
[APNSNotificationPayload]: <#apnsnotificationpayload>
[GCMNotificationPayload]: <#gcmnotificationpayload>
[PushNotificationSubscriber]: <#pushnotificationsubscriber>
[ErrorReason]: <#errorreason>
