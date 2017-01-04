StraaS Messaging SDK provides basic feature to interact with StraaS Messaging Service.

## Use StraaSMessagingSDK

###### Be sure to [fill up our SDK Configuration](https://github.com/StraaS/StraaS-iOS-sdk/wiki/SDK-Configuration#configure-your-application) and read [Installation](https://github.com/StraaS/StraaS-iOS-sdk/wiki/Messaging-Installation).

#### Initialize Chatroom Manager

- After successfully configured application, create an `STSChatManager` instance directly.

  ``` objc
  STSChatManager * manager = [STSChatManager new];
  ```

- `STSChatManager` supports multi-connection. You can create manager once and use it to manage all chat rooms in the app.
- `STSChatManager` instance methods execute asynchronously. Delegate method or handler block will be called when operation completed.
- `STSChatManager` support connect to personal chat & connect with data channel.
- User identity
  - **StraaS.io** supports membership integration.
    - For add your existing member into **StraaS.io** service, please refer to [create a new StraaS member using server API](https://github.com/StraaS/web-document/wiki/Register-a-member-avatar-in-StraaS#create-a-new-member).
  - Each logged in StraaS member has a `JWT` as user indentity.
    - [Get a JWT for your member using server API](https://github.com/StraaS/web-document/wiki/Authentication#get-a-member-token).
  - Messaing Service also supports guest user, just use an empty string as `JWT`.

#### Join Chatroom

``` objc
NSString * JWT;
NSString * chatroomName;
STSChatroomConnectionOptions connectionOptions;
// and then set JWT & chatroomName & connectionOptions before connect to chat room
```

``` objc
[manager connectToChatroom:chatroomName JWT:JWT options:self.connectionOptions eventDelegate:self];

// If connect to chatroom success, STSChatManager would notify delegate by calling `chatroomConnected:`
- (void)chatroomConnected:(STSChat *)chatroom {
  //chatroom has connected.
}
// If not connect success, STSChatManager would notify delegate by calling `chatroom:failToConnect`
- (void)chatroom:(STSChat *)chatroom failToConnect:(NSError *)error {
  //failed to connect chatroom.
}

```
#### Retrieve STSChat/STSChatUser object
``` objc
// STSChatManager will need the STSChat object to do other command. This is the way to get the STSChat object you want.

- (BOOL)isPersonalChat {
    return connectionOptions & STSChatroomConnectionIsPersonalChat;
}

//This method would return the chat with chatroomName and isPersonalChat or not.
- (STSChat *)chat {
    return [self.manager chatForChatroomName:chatroomName isPersonalChat:self.isPersonalChat];
}

//This method would return the user who use the `JWT` to connect to the chat.
- (STSChatUser *)chatUser {
    return [self.manager currentUserForChatroom:self.chat];
}

//call `self.chat` will return the STSChat object that you connected before.
```

#### Change or remove event delegate
``` objc
// set or remove event delegate using `setEventDelegate:forChatRoom:`
[manager setEventDelegate:nil forChatroom:self.chat];
```

#### Leave Chat Room

``` objc
[manager disconnectFromChatroom:self.chat];

// If success to disconnect from chat, STSChatManager would notify delegate by calling chatRoomDisconnected:
- (void)chatroomDisconnected:(STSChat *)chatroom {
    // connection with chat room was closed
}
```

#### List Users

``` objc
NSArray * usersInChat;
[manager getUsersForChatroom:self.chat success:^(NSArray<STSChatUser *> * users) {
    usersInChat = users;
} failure:^(NSError * error) {
    // error handling
}];
```

#### Load Messages

``` objc
NSArray * chatMessages;
[manager getMessagesForChatroom:self.chat configuration:nil success:^(NSArray<STSChatMessage *> * messages) {
    //messages would be page 1 with default 10 message items.
    chatMessages = messages;
} failure:^(NSError * error) {
    // error handling
}];

//If you want to custom get messages for chatroom, you can use STSGetMessagesConfiguration to fulfill, for example:
STSGetMessagesConfiguration * messagesConfiguration = [STSGetMessagesConfiguration new];
messagesConfiguration.page = 2;
messagesConfiguration.perPage = 50;
[manager getMessagesForChatroom:self.chat configuration:messagesConfiguration success:^(NSArray<STSChatMessage *> * messages) {
    //messages would be page 2 with 50 message items if the chat contains so many messages.
    chatMessages = messages;
} failure:^(NSError * error) {
    // error handling
}];
```

#### Update guest nickname

Try to update a member user name will end with failure.

``` objc
[manager updateGuestNickname:@"A girl has no name" chatroom:self.chat success:^() {
    // update success, next `chatroom:usersUpdated:` delegate method call should reflect this change
} failure:^(NSError * error) {
    // error handling
}];

// STSChatManager also notify delegate `chatroom:usersUpdated:` if user update successfully.
- (void)chatroom:(STSChat *)chatroom usersUpdated:(NSArray<STSChatUser *> *)users {
  //users contain the one who is just updated their nickname.
}

```

#### Post Message

Beware of `cooldown` of the chat room. Try to send message during before cooldown reset will end with failure.

``` objc
if ([manager cooldownForChatroom:self.chat] == 0) {
    [manager sendMessage:@"Valar Morghulis" chatroom:self.chat success:^() {
        // message sent, `chatroom:messageAdded:` delegate method should be called right after.
    } failure:^(NSError * error) {
        // error handling
    }];
}

// STSChatManager would notify delegate `chatroom:messageAdded:` if message sent successfully.
- (void)chatroom:(nonnull STSChat *)chatroom messageAdded:(nonnull STSChatMessage *)message {
    // new message arrived
}
```
