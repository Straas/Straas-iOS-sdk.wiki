StraaS Messaging SDK provides basic feature to interact with StraaS Messaging Service.

## Use StraaSMessagingSDK

###### Be sure to [fill up our SDK credential](https://github.com/StraaS/StraaS-iOS-sdk/wiki/SDK-Credential#configure-your-application) and read [Installation](https://github.com/StraaS/StraaS-iOS-sdk/wiki/Messaging-Installation).

#### Initialize Chat Room Manager

- After successfully configured application, create an `STSChatManager` instance directly.

  ``` objc
  STSChatManager * manager = [STSChatManager new];
  ```

- `STSChatManager` supports multi-connection. You can create manager once and use it to manage all chat rooms in the app.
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
NSString * chatRoomName;
// and then set JWT & chatRoomName before connect to chat room
```

``` objc
[manager connectToChatRoom:chatRoomName JWT:JWT autoCreate:YES eventDelegate:self];
```

``` objc
// set or remove event delegate using `setEventDelegate:forChatRoom:`
[manager setEventDelegate:nil forChatRoom:chatRoomName];
```

``` objc
#pragma mark STSChatEventDelegate

- (void)chatRoomConnected:(NSString *)chatRoomName {
    // chat room is ready
}

- (void)chatRoom:(NSString *)chatRoomName failToConnect:(NSError *)error {
    // can't connect to chat room
}
```

#### Leave Chat Room

``` objc
[manager disconnectFromChatRoom:chatRoomName];
```

``` objc
#pragma mark STSChatEventDelegate

- (void)chatRoomDisconnected:(NSString *)chatRoomName {
    // connection with chat room was closed
}
```

#### List Users

``` objc
NSArray * usersInChat;
[manager getUsersForChatRoom:chatRoomName success:^(NSArray<STSChatUser *> * users) {
    usersInChat = users;
} failure:^(NSError * error) {
    // error handling
}];
```

#### Load Messages

``` objc
NSArray * chatMessages;
[manager getMessagesForChatRoom:chatRoomName success:^(NSArray<STSChatMessage *> * messages) {
    chatMessages = messages;
} failure:^(NSError * error) {
    // error handling
}];
```

#### Update guest nickname

Try to update a member user name will end with failure.

``` objc
[manager updateGuestNickname:@"A girl has no name" chatRoom:chatRoomName success:^() {
    // update success, next `chatRoom:usersUpdated:` delegate method call should reflect this change
} failure:^(NSError * error) {
    // error handling
}];
```

``` objc
#pragma mark STSChatEventDelegate

- (void)chatRoom:(nonnull NSString *)chatRoomName usersUpdated:(nonnull NSArray<STSChatUser *> *)users {
    // users updated
}
```

#### Post Message

Beware of `cooldown` of the chat room. Try to send message during before cooldown reset will end with failure.

``` objc
if ([manager cooldownForChatRoom:chatRoomName] == 0) {
    [manager sendMessage:@"Valar Morghulis" chatRoom:chatRoomName success:^() {
        // message sent, `chatRoom:messageAdded:` delegate method should be called right after.
    } failure:^(NSError * error) {
        // error handling
    }];
}
```

``` objc
#pragma mark STSChatEventDelegate

- (void)chatRoom:(nonnull NSString *)chatRoomName messageAdded:(nonnull STSChatMessage *)message {
    // new message arrived
}
```

#### Connected chat room names, chat & current user

``` objc
NSSet * chatRoomNameSet = [manager connectedChatRoomNames];
STSChat * chat = [manager chatForChatRoom:chatRoomName];
STSChatUser * currentUser = [manager currentUserForChatRoom:chatRoomName];
```
