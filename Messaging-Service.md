StraaS Messaging SDK provides basic feature to interact with StraaS Messaging Service.

## How to Install

#### CocoaPods

- Add following lines to your *Podfile*:

  ```
  use_framework!
  pod 'StraaS-iOS-SDK/Messaging'
  ```

- And run `pod install` in command line.

#### Manual Installation

- Download [latest release of StraaS-iOS-SDK](https://github.com/StraaS/StraaS-iOS-sdk/releases/latest).
- Extract zip file and add `StraaSMessagingSDK.framework` into your project as a linked framework.

- Install dependencies: [AFNetworking](https://github.com/AFNetworking/AFNetworking) and [Socket.IO-Client-Swift](https://github.com/socketio/socket.io-client-swift) as `AFNetworking.framework` & `SocketIOClientSwift.framewrok`.

<img src="linked_frameworks.png" width="720">

## Register Your StraaS App

- Please sign up [**StraaS.io** CMS](https://cms.straas.io) first.
- Contact [**StraaS.io** support](https://straas.io/#contact) to register your iOS app.
- Your **StraaS.io account ID** & **iOS app bundle identifier** are required for registration.
- An **app client ID** will be granted.

## Use Chat Room

#### StraaS Application

- Add key `STSSDKClientID` with **StraaS app client ID** as string value to the `Info.plist`.

  <img src="client_id.png" width="720">

- Configure your application with following code.

  ``` objc
  [STSApplication configureApplication:^(BOOL success, NSError *error) {
      // If success, StraaS iOS SDK are ready to use.
  }];
  ```

#### Initialize Chat Room Manager

- After successfully configured application, create an `STSChatManager` instance directly.

  ``` objc
  STSChatManager * manager = [STSChatManager new];
  ```

- `STSChatManager` supports multi-channel connection. You can create manager once and use it to manage all chat channel in the app.
- `STSChatManager` instance methods execute asynchronously. Delegate method or handler block will be called when operation completed.
- User identity
  - **StraaS.io** supports membership integration.
    - For add your existing member into **StraaS.io** service, please refer to [create a new StraaS member using server API](https://github.com/StraaS/web-document/wiki/Register-a-member-avatar-in-StraaS#create-a-new-member).
  - Each logged in StraaS member has a `JWT` as user indentity.
    - [Get a JWT for your member using server API](https://github.com/StraaS/web-document/wiki/Authentication#get-a-member-token).
  - Messaing Service also supports guest user, just use an empty string as `JWT`.

#### Join Chat Room

``` objc
NSString * JWT;
NSString * channelCode;
// and then set JWT & channelCode before connect to channel
```

``` objc
[manager connectToChannel:channelCode JWT:JWT autoCreate:YES eventDelegate:self];
```

``` objc
// set or remove event delegate using `setEventDelegate:forChannel:`
[manager setEventDelegate:nil forChannel:channelCode];
```

``` objc
#pragma mark STSChatEventDelegate

- (void)channelConnected:(NSString *)channelCode {
    // chat room is ready
}

- (void)channel:(NSString *)channelCode failToConnect:(NSError *)error {
    // can't connect to channel
}
```

#### Leave Chat Room

``` objc
[manager disconnectFromChannel:channelCode];
```

``` objc
#pragma mark STSChatEventDelegate

- (void)channelDisconnected:(NSString *)channelCode {
    // connection with chat room was closed
}
```

#### List Users

``` objc
NSArray * usersInChat;
[manager getUsersForChannel:channelCode success:^(NSArray<STSChatUser *> * users) {
    usersInChat = users;
} failure:^(NSError * error) {
    // error handling
}];
```

#### Load Messages

``` objc
NSArray * chatMessages;
[manager getMessagesForChannel:channelCode success:^(NSArray<STSChatMessage *> * messages) {
    chatMessages = messages;
} failure:^(NSError * error) {
    // error handling
}];
```

#### Update guest nickname

Try to update a member user name will end with failure.

``` objc
[manager updateGuestNickname:@"A girl has no name" channel:channelCode success:^() {
    // update success, next `channel:usersUpdated:` delegate method call should reflect this change
} failure:^(NSError * error) {
    // error handling
}];
```

``` objc
#pragma mark STSChatEventDelegate

- (void)channel:(nonnull NSString *)channelCode usersUpdated:(nonnull NSArray<STSChatUser *> *)users {
    // users updated
}
```

#### Post Message

Beware of `cooldown` of the chat room. Try to send message during before cooldown reset will end with failure.

``` objc
if ([manager cooldownForChannel:channelCode] == 0) {
    [manager sendMessage:@"Valar Morghulis" channel:channelCode success:^() {
        // message sent, `channel:messageAdded:` delegate method should be called right after.
    } failure:^(NSError * error) {
        // error handling
    }];
}
```

``` objc
#pragma mark STSChatEventDelegate

- (void)channel:(nonnull NSString *)channelCode messageAdded:(nonnull STSChatMessage *)message {
    // new message arrived
}
```

#### Connected channels, chat & current user

``` objc
NSSet * channels = [manager connectedChannels];
STSChat * chat = [manager chatForChannel:channelCode];
STSChatUser * currentUser = [manager currentUserForChannel:channelCode];
```
