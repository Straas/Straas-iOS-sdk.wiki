## Overview
StraaS PlayerLowLatencyExtension SDK is an extension for [StraaS player library]((https://github.com/StraaS/StraaS-iOS-sdk/wiki/Player-sdk)) for the purpose of viewing `low latency Real-Time streaming live`.

## Installation
**Requires Swift 4.0/Xcode 9.3** or later.

If you need Swift 3.x/Xcode 9.2(or eariler) use the v0.13.0.  

#### CocoaPods

Add following lines to your *Podfile*:

```
pod 'StraaS-iOS-SDK/PlayerLowLatencyExtension'
```

Then run `pod install` in the command line.  
(You might need to do `pod repo update` before `pod install`.)  

## Getting Started

**Note: Before using the SDK, you should read [StraaS Player SDK](https://github.com/StraaS/StraaS-iOS-sdk/wiki/Player-sdk) first.**

## Play a Low Latency Stream
iOS StraaSPlay is simple to be used. We have implement the basic view as
`STSSDKPlayerView`, which include the basic function a player should have,
like play, puase, seek, and replay. You should conform the [**STSPlayerPlaybackEventDelegate**](https://straas.github.io/StraaS-iOS-sdk/StraaSPlayerSDK/Protocols/STSPlayerPlaybackEventDelegate.html) and [**STSSDKPlayerViewDelegate**](https://straas.github.io/StraaS-iOS-sdk/StraaSPlayerSDK/Protocols/STSSDKPlayerViewDelegate.html) protocols
in the ViewController you want to contain **STSSDKPlayerView**. This two protocols will be needed in whatever mode you want to play.

#### live
You can call the method `loadLiveWithId:` in [`STSSDKPlayerView`](https://straas.github.io/StraaS-iOS-sdk/StraaSPlayerSDK/Classes/STSSDKPlayerView.html)  to play a live. For example:
```objC
STSSDKPlayerView * playerView = [STSSDKPlayerView new];
playerView.liveEventDelegate = self;
playerView.delegate = self;
[playerView loadLiveWithId:@"<#the_Live_id_you_want_to_play#>"];
```
The `delegate` property in [STSSDKPlayerView](https://straas.github.io/StraaS-iOS-sdk/StraaSPlayerSDK/Classes/STSSDKPlayerView.html) will send basic playback event which defined in [`STSPlayerPlaybackEventDelegate`](https://straas.github.io/StraaS-iOS-sdk/StraaSPlayerSDK/Protocols/STSPlayerPlaybackEventDelegate.html). [`STSSDKPlayerViewDelegate`](https://straas.github.io/StraaS-iOS-sdk/StraaSPlayerSDK/Protocols/STSSDKPlayerViewDelegate.html) also needed.

The [`liveEventDelegate`](https://straas.github.io/StraaS-iOS-sdk/StraaSPlayerSDK/Protocols/liveEventDelegate.html) property in [`STSSDKPlayerView`](https://straas.github.io/StraaS-iOS-sdk/StraaSPlayerSDK/Classes/STSSDKPlayerView.html) will send several callback event let you easily catch the live related event and do something needed when callback receive.
