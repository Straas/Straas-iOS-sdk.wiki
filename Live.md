## Overview
- StraaS Live SDK provides an easy way to establish a Real-Time streaming to StraaS!
- Live SDK is the successor of the Streaming SDK, based on Apple's Metal GPU API instead of OpenGL compared to the previous version.
- Streaming SDK will stop major updates. Because Apple has deprecated OpenGL already, you should consider migrate quickly if still using Streaming SDK.
- Live SDK is developed by Swift. Full support for Objective-C, but more recommended using Swift.

## Installation
**Requires Swift 5.0/Xcode 12.2** or later.

#### CocoaPods

Add following lines to your *Podfile*:

```
pod 'StraaS-iOS-SDK/Live', '~> 1.0.0-beta' 
```

Then run `pod install` in the command line.  
(You might need to do `pod repo update` before `pod install`.)  

## Getting Started

**Note: Before using the SDK, you need to [configuration your application](https://github.com/StraaS/StraaS-iOS-sdk/wiki/SDK-Configuration) first.**

### Permission

StraaS Live SDK needs the permission of the camera and the microphone. You must add the **NSCameraUsageDescription** and **NSMicrophoneUsageDescription** key in your app's Info.plist to access the device's camera in iOS 10.0 and later.

### Initialize
After successfully configured application, create a STSLiveManager instance directly.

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
        config.maxResolution = .resolution720p
        config.fitAllCamera = false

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

### STSStreamingManagerDelegate
You can use [STSStreamingManagerDelegate](https://straas.github.io/Straas-iOS-sdk/StraaSStreamingSDK/Protocols/STSStreamingManagerDelegate.html) to add delegate about error and stream statistics update.

```swift
// LiveViewController.swift
streamingManager.delegate = self
```

### Start streaming

After prepare succeeds, you will be able to start streaming by the two steps below

- Use createLiveEvent to create a live event, and then use `startStreamingWithLiveId` to start streaming by live event id.
```swift
// LiveViewController.swift
private func startStreamingWithTitle(_ title: String) {
    let configuration = STSStreamingLiveEventConfig(title: trimmedTitle, listed: true)
    streamingManager.createLiveEvent(with: configuration, success: { [weak self] (liveId) in
        self?.startStreamingWithLiveId(liveId)
    }) { [weak self] (error, liveId) in
        // error handling
    }
}
```

- Create a live event on CMS, and then use `startStreamingWithStreamKey` to start streaming by streamKey.
```swift
// LiveViewController.swift
private func startStreamingWithStreamKey(_ streamKey: String) {
    streamingManager.startStreamingWithStreamKey(streamKey, success: { [weak self] in
        print("Did start streaming with given stream key.")
        self?.didStartStreaming()
    }, failure: { [weak self] (error) in
        // error handling
    })
}
```

### Stop streaming

You can call `stopStreaming` to stop streaming and preview.

```swift
private func stopStreaming() {
    self.streamingManager.stopStreaming(with: { [weak self] (liveId) in
        // UI update
    }) { [weak self] (error, liveId) in
        // error handling
    }
}
```

See [API Document](https://straas.github.io/StraaS-iOS-sdk/StraaSStreamingSDK) for more details.

### Get StreamStatsReport
- To get StreamStatsReport, you can call `getStreamingInfo` to retrieve the current stream statistics such as bitrate and fps from StreamStatsReport. You could use Handler to update streaming statistics periodically if you want.
- Alternatively, you could set `STSStreamingManagerDelegate` to receive `streamingManager(_ : StreamingManager, didUpdate statsReport: STSStreamingStatsReport)` callback.
```swift
streamingManager.delegate = self
```

You can see API document for more details.