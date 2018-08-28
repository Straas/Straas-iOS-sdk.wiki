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

## Play a Low Latency Live Stream
You should read [StraaS Player SDK](https://github.com/StraaS/StraaS-iOS-sdk/wiki/Player-sdk) first for the basic knowledge of [playing a stream](https://github.com/StraaS/StraaS-iOS-sdk/wiki/Player-sdk#live).

You could call the method `loadLiveWithId: lowLatencyFirst:` in [`STSSDKPlayerView`](https://straas.github.io/StraaS-iOS-sdk/StraaSPlayerSDK/Classes/STSSDKPlayerView.html) to play a low latency live with `lowLatencyFirst` and prepare your own `STSLowLatencyPlayer` manually in advance. For example:

```objC

 - (IBAction)loadLive:(id)sender {
    STSSDKPlayerView * playerView = [STSSDKPlayerView new];
    playerView.liveEventDelegate = self;
    playerView.delegate = self;
    [playerView setupLowLatencyPlayerIfNecessary:lowLatencyFirst];
    [playerView loadLiveWithId:@"<#the_Live_id_you_want_to_play#>" lowLatencyFirst:lowLatencyFirst];
}
 - (void)setupLowLatencyPlayerIfNecessary:(BOOL)lowLatencyFirst {
     if (lowLatencyFirst && !self.playerView.lowLatencyPlayer) {
         STSLowLatencyPlayer * lowLatencyPlayer = [STSLowLatencyPlayer new];
         self.playerView.lowLatencyPlayer = (id<STSPlayerPlayback>)lowLatencyPlayer;
     }
 }
```
