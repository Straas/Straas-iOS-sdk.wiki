StraaS Messaging SDK provides basic feature to interact with StraaS Messaging Service.

## How to Install

#### CocoaPods

- Add this line to your *Podfile*: `pod 'STSSDK/Messaging'`.
- And run `pod install` in command line.

#### Manual Installation

- Download [latest release of STSSDK](https://github.com/StraaS/ios-sdk/releases/latest).
- Extract zip file and add `STSMessagingSDK.framework` into your project.

## Register Your StraaS App

1. Sign up [StraaS CMS](https://cms-staging.straas.io) first.
2. Open **StraaS CMS Dashboard**.
3. Select **Applications**.
4. Click **New Application**, and put your app bundle identifier in the **Bundle ID** field.
5. Click **Submit** to complete registration. StraaS CMS will generate an access token for your iOS app.

## Use Chat Room

#### Initialize Chat Room Manager

- Please get a **CMS vendor access token** before initialize `STSSDKChatRoomManager`.
- User identity
  - If user is a logged in member, a `JWT` is needed.
    - If your member is not in StraaS, [create a new member in StraaS](https://github.com/StraaS/web-document/wiki/Register-a-member-avatar-in-StraaS#create-a-new-member).
    - Then [create a JWT for your member using server API](https://github.com/StraaS/web-document/wiki/Authentication#get-a-member-token).
  - Set `JWT` to `nil` for guest user.
- Then create an `STSSDKChatRoomManager` instance using factory method.

``` objc
NSString * accessToken = @"6d2eb151363ed0a10c53df11b7631e7b2e213b30";
NSString * JWT = @"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZW1iZXJfbmFtZSI6Im51bWJlciIsIm5pY2tfbmFtZSI6InN0cmluZyJ9.Un5mqs7lWHyzMaNv7-zVH0ZEDQMPdwQDIAfPHaA5trA";

STSSDKChatRoomManager * manager = [STSSDKChatRoomManager managerWithAccessToken:accessToken
                                                                            JWT:JWT];
```

#### Join Chat Room

- `STSSDKChatRoomManager` will post an `STSSDKChatRoomDidConnectNotification` if the chat room successfully connected.
- Once chat room is connected, all properties(expect `JWT`) or other methods are ready to use.
- If another channel was connected previously, `connectToChannel:` will reset all properties(expect `JWT`).

``` objc
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(connected:)
                                             name:STSSDKChatRoomDidConnectNotification
                                           object:nil];
[manager connectToChannel:@"hash code"];
```
``` objc
- (void)connected:(NSNotification *)notification {
    // chat room is ready
}
```

#### List Users

- `listUsersWithMaxCount:` can fetch at most 200 users.
- `memberCount` & `guestCount` reflect chat room user changes immediately.

``` objc
NSArray * users = [manager listUsersWithMaxCount:50];
NSUInteger userCount = manager.memberCount + manager.guestCount;
```

#### Load Messages

- `STSSDKChatRoomManager` update messages in real-time. An `STSSDKChatRoomMessagesDidChangeNotification` will be posted if new messages has arrived or old messages has been removed.
- The `allMessages` reflect the changes immediately, and it contains all messages since chat room connected.

``` objc
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(messagesChanged:)
                                             name:STSSDKChatRoomMessagesDidChangeNotification
                                           object:nil];
```
``` objc
- (void)messagesChanged:(NSNotification *)notification {
    // there are new messages, or some messages were removed
}
```

#### Post Message

- Call `sendMessage:` to post message.
- Beware of `cooldown` of the chat room. Try to send message during before cooldown reset will end with failure.

``` objc
[manager sendMessage:@"Welcome!"];
```

#### Leave Chat Room

- `STSSDKChatRoomManager` will post an `STSSDKChatRoomDidDisconnectNotification` if the chat room disconnected.
- All properties keep the loaded data after disconnected. Methods other than `connectToChannel:` will perform the early return.

``` objc
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(disconnected:)
                                             name:STSSDKChatRoomDidDisconnectNotification
                                           object:nil];
[manager disconnct];
```
``` objc
- (void)disconnected:(NSNotification *)notification {
    // connection with chat room was closed
}
```
