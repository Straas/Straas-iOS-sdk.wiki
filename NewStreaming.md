## Overview
StraaS Streaming SDK provides an easy way to establish a Real-Time streaming to StraaS!

## Installation
**Requires Swift 5.0/Xcode 11.5** or later.

#### CocoaPods

Add following lines to your *Podfile*:

```
pod 'StraaS-iOS-SDK/Streaming'
```

Then run `pod install` in the command line.  
(You might need to do `pod repo update` before `pod install`.)  

## Getting Started

**Note: Before using the SDK, you need to [configuration your application](https://github.com/StraaS/StraaS-iOS-sdk/wiki/SDK-Configuration) first.**

### Permission

StraaS Streaming SDK needs the permission of the camera and the microphone. You must add the **NSCameraUsageDescription** and **NSMicrophoneUsageDescription** key in your app's Info.plist to access the device's camera in iOS 10.0 and later.

### Initialize
After successfully configured application, create a StreamingManager instance directly.

``` swift
self.streamingManager = StreamingManager.getInstance(with: self.memberJWT)
```
*JWT* is the broadcaster's member token. Each logged-in StraaS member has a JWT as user identity.
([How to get a JWT](https://github.com/StraaS/StraaS-web-document/wiki/Authentication#get-a-member-token))

StreamingManager instance methods execute asynchronously. Delegate method or handler block will be called when operation completed.

### Preparation

After getting a streaming manager, you should call `prepare` method to put configuration
in the streaming manager before starting to stream.

``` swift
@IBOutlet private weak var previewView: MTHKView?

private func prepare() {
   	let config = STSStreamingPrepareConfig()
	config.outputImageOrientation = UIApplication.shared.statusBarOrientation
	config.targetOutputSize = CGSize(width: 375, height: 667) // the output size you want

	streamingManager.prepare(previewView: self.previewView!, configuration: config, success: { [weak self] (outputSize) in
	    self?.startButton.isEnabled = true
	    self?.settingView.isHidden = false
	    print("prepare success with output size: \(NSCoder.string(for: outputSize))")
	}, failure: { [weak self] (error) in
	    self?.startButton.isEnabled = false
	    self?.settingView.isHidden = true

	    let errorMessage = "prepare failed with error: \(error.localizedDescription)"
	    self?.onError(with: "error", errorMessage: errorMessage)
	})
}
```

previewView is a MTHKView where you want to preview the live stream.

If you do not want to set outputSize directly, you can set `fitAllCamera` and `maxResolution` instead. The streaming manager will auto calculate the output size according to the aspect ratio of the preview view and these parameters.
``` swift
@IBOutlet private weak var previewView: MTHKView?

private func prepare() {
   	let config = STSStreamingPrepareConfig()
	config.outputImageOrientation = UIApplication.shared.statusBarOrientation
	config.targetOutputSize = CGSize(width: 375, height: 667) // the output size you want

	streamingManager.prepare(previewView: self.previewView!, configuration: config, success: { [weak self] (outputSize) in
	    self?.startButton.isEnabled = true
	    self?.settingView.isHidden = false
	    print("prepare success with output size: \(NSCoder.string(for: outputSize))")
	}, failure: { [weak self] (error) in
	    self?.startButton.isEnabled = false
	    self?.settingView.isHidden = true

	    let errorMessage = "prepare failed with error: \(error.localizedDescription)"
	    self?.onError(with: "error", errorMessage: errorMessage)
	})
}
```

### Start streaming

After successfully preparing, you will be able to start your stream.

#### One-Step Flow

``` objc
NSString *title = @"The title of the live event";
NSString *synopsis = @"The synopsis of the live event";
NSString *JWT = @"The member token you get from the server."

STSStreamingLiveEventConfig * configuration =
[STSStreamingLiveEventConfig liveEventConfigWithTitle:title listed:YES];
confguration.synopsis = synopsis;
// Set the live event category.
// confguration.categoryId = <#CATEGORY_ID_OF_LIVE_EVET#>
// Set the tags of the live event.
// confguration.tags = @[@"<#ANY_TAGS#>"];
[self.streamingManager startStreamingWithConfguration:configuration success:^(NSString * liveId) {
} failure:^(NSError * error, NSString * liveId){
}];
```

#### Two-Step Flow

If you need to get the live event id before streaming starts, you can create a live by calling [`createLiveEventConfguration:success:failure:`](https://straas.github.io/StraaS-iOS-sdk/StraaSStreamingSDK/Classes/STSStreamingManager.html#/c:objc(cs)STSStreamingManager(im)createLiveEventConfguration:success:failure:) method first.

``` objc
NSString *title = @"The title of the live event";
NSString *synopsis = @"The synopsis of the live event";
NSString *JWT = @"The member token you get from sever."

STSStreamingLiveEventConfig * configuration =
[STSStreamingLiveEventConfig liveEventConfigWithTitle:title listed:YES];
confguration.synopsis = synopsis;
// Set the live event category.
// confguration.categoryId = <#CATEGORY_ID_OF_LIVE_EVET#>
// Set the tags of the live event.
// confguration.tags = @[@"<#ANY_TAGS#>"];

[self.streamingManager createLiveEventConfguration:configuration success:^(NSString * liveId) {
} failure:^(NSError * error, NSString * liveId){
}];
```
Then start streaming by calling [`startStreamingWithliveId:success:failure:`](https://straas.github.io/StraaS-iOS-sdk/StraaSStreamingSDK/Classes/STSStreamingManager.html#/c:objc(cs)STSStreamingManager(im)startStreamingWithliveId:success:failure:) method.

```objc
NSString * liveId; //The liveId you get from the success block of `createLiveEventConfguration:success:failure:`.
[self.streamingManager startStreamingWithliveId:liveId success:^ {
} failure:^(NSError * error){
}];
```
### Stop streaming

You can call `stopStreaming` to stop streaming and preview.

``` objc
[streamingManager stopStreamingWithSuccess:^(NSString * liveId) {
} failure:^(NSError * error, NSString * liveId) {
}];
```

See [API Document](https://straas.github.io/StraaS-iOS-sdk/StraaSStreamingSDK) for more details.

## SkinBeautifyFilter
Streaming module is able to smooth and whitening faces on video.
For beautifying skin, you can use the class `STSSkinBeautifyFilter` or create your own filter, and then set it on property `GPUImageFilterGroup *filterGroup` in `STSStreamingManager.h`.

This is an example of initializing a proper `STSSkinBeautifyFilter` and `GPUImageFilterGroup`.
```
// STSStreamingViewController.m
self.skinBeautifyFilter = [STSSkinBeautifyFilter filter];

GPUImageFilterGroup *filterGroup = [[GPUImageFilterGroup alloc] init];
[filterGroup addFilter:self.skinBeautifyFilter];
[filterGroup setInitialFilters:@[self.skinBeautifyFilter]];
[filterGroup setTerminalFilter:self.skinBeautifyFilter];
self.skinBeautifyFilterGroup = filterGroup;
```