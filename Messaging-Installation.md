## Overview

StraaS Messaging SDK provides a easy way to establish a Real-Time chatroom or message board
<img src="https://camo.githubusercontent.com/78add1bbacd025250c0039a0a81278a4bd9c4fa0/687474703a2f2f63756c746f667468657061727479706172726f742e636f6d2f706172726f74732f66617374706172726f742e676966">

`StraaSMessagingSDK` only provides non-UI part of a chat room.
We also provides [ChatRoom](https://github.com/StraaS/StraaS-iOS-sdk/tree/master/Examples/VideoChat/ChatRoom) to build Messaging-UI. This chapter will guide you to install whichever you want to use.

## Install StraaSMessagingSDK
**Requires Swift 4.0/Xcode 9.3** or later.

If you need Swift 3.x/Xcode 9.2(or eariler) use the v0.13.0.


#### CocoaPods
- Suggest CocoaPods version upper than 1.1.0
- Add following lines to your *Podfile*:

  ```
  use_frameworks!
  post_install do |installer|
      installer.pods_project.targets.each do |target|
          target.build_configurations.each do |config|
              config.build_settings['SWIFT_VERSION'] = '4.0'
          end
      end
  end

  target '<YOUR_TARGET_NAME>' do
      pod 'StraaS-iOS-SDK/Messaging', '~> 0.7.1'
  end
  ```

- Then run `pod install` in the command line. (You might need to do `pod repo update` before `pod install`.)

#### Manual Installation

- Download [latest release of StraaS-iOS-SDK](https://github.com/StraaS/StraaS-iOS-sdk/releases/latest).
- Extract zip file and add `StraaSMessagingSDK.framework` into your project as a linked framework.

- Install [AFNetworking](https://github.com/AFNetworking/AFNetworking)
  - [Installation with Carthage](https://github.com/AFNetworking/AFNetworking#installation-with-carthage)
  - Or download `AFNetworking.framework` from [AFNetworking releases](https://github.com/AFNetworking/AFNetworking/releases)

- Install [Socket.IO-Client-Swift](https://github.com/socketio/socket.io-client-swift)
  - Add `github "socketio/socket.io-client-swift"` to `Cartfile`
  - Run `carthage update socket.io-client-swift --platform ios`
  - You will find `SocketIO.framework` in `Carthage/Build/`

- Add both `AFNetworking.framework` and `SocketIO.framework` into your project.

<img src="embedded_binary.png" width="720">


## Integrate Chatroom as message UI

To integrate our Message UI example, we suggest to use  [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) to make our UI example as a vendor. This can not only keep you tracking our latest UI update but also make you customized your own UI version.

Before we getting started, make sure you've read the previous chapter [Use Chat Room](https://github.com/StraaS/StraaS-iOS-sdk/wiki/Messaging-Service#use-chat-room), and set your STSSDKClientID properly.

#### Install the 3rd party libraries used by our sample into your project
Since Message UI example also use CocoaPods 3rd party libraries to complete a great experience sample, you should add those libraries into your project Podfile too.

```
   target '<#YOUR_TARGET_NAME#>' do
      pod 'StraaS-iOS-SDK/Messaging'
      pod 'SDWebImage'
      pod 'SlackTextViewController'
      pod 'TTTAttributedLabel'
   end

```
run `Pod install` in command line.

[SDWebImage](https://github.com/rs/SDWebImage) is used to handle cache image and asynchronous downloading.

[SlackTextViewController](https://github.com/slackhq/SlackTextViewController) is an awesome message UI library.

You can go to their github page to see what those libraries can achieve and how to modify if you want to build your own feature.


#### Integration with Submodule
First, you should fork [StraaS-iOS-sdk](https://github.com/StraaS/StraaS-iOS-sdk) to your github account.

Use command line to go to your project folder which will use our UI example, and do:

1. create a folder to manage submodule

  `mkdir <#your_submodules_files#>`

2. cd to <#your_submodules_files#> folder

  `cd <#your_submodules_files#>`

3. Add StraaS-iOS-sdk you just forked as submodule

  `git submodule add https://github.com/<#your_github_account#>/StraaS-iOS-sdk StraaS-iOS-sdk`

  Open your submodule file, you should see `StraaS-iOS-sdk` there waiting to serve you.

4. Drag the ChatRoom directory into your project.

That's all you have to do. To see how to use message UI, [here](https://github.com/StraaS/StraaS-iOS/wiki/Messaging-UI) will tell you more details.
