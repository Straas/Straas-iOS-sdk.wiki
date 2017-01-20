## Overview
StraaS Streaming SDK provides a easy way to establish a Real-Time streaming to StraaS!

## Installation
**Requires Swift 3/Xcode 8.x** or later.

#### CocoaPods

Add following lines to your *Podfile*:

```
pod 'StraaS-iOS-SDK/Streaming'
```

Then run pod install in command line.

## Getting Started

**Note: Before using the SDK, you need to [configuration your application](https://github.com/StraaS/StraaS-iOS-sdk/wiki/SDK-Configuration) first.**

### Permission

StraaS Streaming SDK needs the permission of the camera and the microphone. You must add the **NSCameraUsageDescription** and **NSMicrophoneUsageDescription** key in your app's Info.plist to access the device's camera in iOS 10.0 and later.

### Initialize
After successfully configured application, create an STSStreamingManager instance directly.

``` objc
STSStreamingManager *streamingManager = [STSStreamingManager new];
```
STSStreamingManager instance methods execute asynchronously. Delegate method or handler block will be called when operation completed.

### Preparation

After getting a streaming manager, you should call `prepareWithVideoSize:previewView:outputImageOrientation:success:failure:` to put configuration
in the streaming manager before starting to stream.

``` objc
UIView *yourPreviewView = [UIView view];
UIInterfaceOrientation theOrientationYouWant = UIDeviceOrientationPortrait;
[streamingManager prepareWithVideoSize:CGSizeMake(kSTSStreamingVideoWidth, kSTSStreamingVideoHeight)
                           previewView:yourPreviewView
                outputImageOrientation:theOrientationYouWant
                               success:^{
                                   // If success, the streaming manager is ready to stream.
                               } failure:^(NSError * error) {
                                   NSLog(@"Error: %@", error);
                               }];
```

previewView is a UIView where you want to preview the live stream.

### Start streaming

After successfully preparing , you will be able to start your stream.
``` objc
NSString *title = @"The title of the live event";
NSString *synopsis = @"The synopsis of the live event";
NSString *JWT = @"The member token you get from sever."
NSString *title = self.titleInput.text;

STSStreamingLiveEventConfig * confguration =
[STSStreamingLiveEventConfig liveEventConfigWithTitle:title listed:YES];
confguration.synopsis = synopsis;
// Set the live event category.
// confguration.categoryId = <#CATEGORY_ID_OF_LIVE_EVET#>
// Set the tags of the live event.
// confguration.tags = @[@"<#ANY_TAGS#>"];

[self.streamingManager startStreamingWithJWT:self.JWT
                                confguration:confguration
                              reuseLiveEvent:reuseLiveEvent];
```

*JWT* is the broadcaster's member token. Each logged-in StraaS member has a JWT as user indentity.
([How to get a JWT](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-a-member-token))
### Stop streaming

You can call `stopStreaming` to stop streaming and preview.

``` objc
[streamingManager stopStreaming];
```

See [API Document](https://straas.github.io/StraaS-iOS-sdk/StraaSStreamingSDK) for more details.
