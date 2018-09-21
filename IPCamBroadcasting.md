# Overview
StraaS CirCall SDK provides a easy way for host to share the scene from his/her IPCam to people.


# Getting Started
This shows you how to start step by step.  
You could read [javadoc](https://straas.github.io/StraaS-android-sdk-sample/) for more detail about the code this page mentions below.  

## Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version, CirCall Android SDK starting from StraaS SDK version [0.10.0](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md#version-0100). For the version information, see 
[CHANGELOG](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md)
```
compile 'io.straas.android.sdk:straas-circall:X.X.X'
```

## Credential
Fulfill [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable StraaS CirCall SDK.

## Initialize  CircallManager

* CircallManager is the main class to use CirCall service. It can be used to connect to a room, publish and subscribe streams, start and stop recording for a specific stream with a specified [CirCall token](https://github.com/StraaS/StraaS-circall/wiki/CirCall-Token). To get a CircallManager, you should call [CircallManager.initialize](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#initialize--). You will get a CircallManager if task succeeds.

```java
CircallManager.initialize().addOnSuccessListener(task -> {
    // Keep your CircallManager
    mCircallManager = task.getResult();
}).addOnFailureListener(task -> {
    // handle error
});
```

## Prepare

* After getting a [CircallManager](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html), you can use [prepareForUrl](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#prepareForUrl-android.content.Context-) to prepare and change the [Circall state](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#getCircallState--) to [STATE_PREPARED](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#STATE_PREPARED).

```java
mCircallManager.prepare(context).addOnSuccessListener(task -> {
    ...
}).addOnFailureListener(task -> {
    // Handle error
});
```


## Set listener
You can use [addEventListener](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#addEventListener-io.straas.android.sdk.circall.interfaces.EventListener-) to add listener about [error](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onError-java.lang.Exception-) and room events, see the [Events](events) section for more details.


## Connect to a room
After [prepareForUrl](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#prepareForUrl-android.content.Context-) succeeds, you will be able to connect to a room.
Then, you can interactive with other people in the same room:

* Use [connect](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#connect-io.straas.android.sdk.circall.CircallToken-) to connect to room with your specified [CirCall token](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallToken.html).

```
CircallToken token = new CircallToken("<token>");
mCircallManager.connect(token).addOnCompleteListener(task -> {
    if (task.isSuccessful()) {
        //success
    } else {
        //error handle
    }
});
```

## Publish

If you are in a room already, you can use [publishWithUrl](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#publishWithUrl-io.straas.android.sdk.circall.CircallPublishWithUrlConfig-) to publish the remote source(Should be RTSP, e.g. RTSP stream from a IPCam).  
* We use [Data Binding Library](https://developer.android.com/topic/libraries/data-binding/) for CirCall samples:

```
CircallPublishWithUrlConfig config = new CircallPublishWithUrlConfig.Builder().url("<RTSP URL>").build()

if (mCircallManager != null && mCircallManager.getCircallState() == CircallManager.STATE_CONNECTED) {
    mCircallManager.publishWithUrl(config).addOnCompleteListener(task -> {
        // update UI accordingly
        mBinding.setState(STATE_CONNECTED);
        mBinding.setShowActionButtons(true);
    });
}
```

## Subscribe

After [publish](#publish) succeeds, it means you are publishing the RTSP source as a stream to the room.  
Then, everyone in the same room, including you, can [subscribe](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#subscribe-io.straas.android.sdk.circall.CircallStream-) the stream:

* _If you are the one who publishes the stream._
```java
@Override
public void onStreamPublished(CircallStream stream) {
    if (mCircallManager != null && stream != null) {
        mCircallManager.subscribe(stream);
    }
}
```

* _If you are `not` the one who publishes the stream._
```java
@Override
public void onStreamAdded(CircallStream stream) {
    if (mCircallManager != null && stream != null) {
        mCircallManager.subscribe(stream);
    }
}
```

Moreover, remember to add this video streaming into your UI after subscription succeeds.  

* Use [CircallStream#setRenderer](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html#setRenderer-io.straas.android.sdk.circall.CircallPlayerView-io.straas.android.sdk.circall.CircallPlayConfig-) to do this:
```java
@Override
public void onStreamSubscribed(CircallStream stream) {
    mBinding.fullscreenVideoView.setVisibility(View.VISIBLE);
    stream.setRenderer(mBinding.fullscreenVideoView, CircallPlayConfig.ASPECT_FILL);
    mRemoteCircallStream = stream;
}
```


## Disconnect / destroy CirCallManager

Call [disconnect](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#disconnect--) when you want to leave the room.  
But before you disconnect, remember to call [unpublish](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#unpublish--) if you are publishing or [unsubscribe](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#unsubscribe-io.straas.android.sdk.circall.CircallStream-) for all [CircallStreams](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html) you are subscribing.

* Unsubscribe
```java
mCircallManager.unsubscribe(mSubscribedCircallStream);
```

* Unpublish
```java
mCircallManager.unpublish();
```

* Disconnect
```java
mCircallManager.disconnect();
```

* If you don't use [CircallManager](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html) any more, call [CircallManager#destroy](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#destroy--);
```java
mCircallManager.destroy();
```

## Events

The following list shows what events you are able to receive in a room.  
You could read [Set listener](#set-listener) to know how to register events.

 * [onStreamAdded](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamAdded-io.straas.android.sdk.circall.CircallStream-): Received when other people publish a stream to the room. You could subscribe the CircallStream if you want.
 * [onStreamPublished](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamPublished-io.straas.android.sdk.circall.CircallStream-): Received when you [publish](#publish) succeeds and and the CircallStream is ready for subscribing.
 * [onStreamSubscribed](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamSubscribed-io.straas.android.sdk.circall.CircallStream-): Received when you [subscribe](#subscribe) succeeds. It means you can add this video streaming into your UI.
 * [onStreamUpdated](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamUpdated-io.straas.android.sdk.circall.CircallStream-): Received when the information of a remote stream is updated.
 * [onStreamRemoved](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamRemoved-io.straas.android.sdk.circall.CircallStream-): Received when a remote stream unpublishes from the room. It means you can't receive this remote stream anymore.
 * [onError](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onError-java.lang.Exception-): Received when an error happens. The error could be one of NetworkException, PublishStreamException or SubscribeStreamException. Visit [CircallException](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/exception/CircallException.html) for more details.

You can refer to [EventListener docs](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html) for more details.


## Error Codes

* All async operations of StraaS Android CirCall SDK return [google gms task](https://developers.google.com/android/reference/com/google/android/gms/tasks/Task). When an error occurs, task  will be returned with [Exception](https://developers.google.com/android/reference/com/google/android/gms/tasks/Task.html#getException()). Please check [Circall.exception](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/exception/package-summary.html) to do error handling.

* As for the [onError](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onError-java.lang.Exception-) events you receive from EventListener, you could visit [CircallException](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/exception/CircallException.html) for error handling.

## Overall flow

The figure below shows the overall CirCall sample app usage flow: ![CirCall SDK flow](https://github.com/jasonchuang/pngs/blob/master/circall_sdk_flow.png)

1. [CircallManager.initialize](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#initialize--): call this to get a CircallManager instance.
1. [CircallManager.prepareForUrl](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#prepareForUrl-android.content.Context-): prepare something before you connect to a CirCall room.
1. [CircallManager.connect](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#connect-io.straas.android.sdk.circall.CircallToken-): connect to a CirCall room.
1. [CircallManager.publishWithUrl](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#publishWithUrl-io.straas.android.sdk.circall.CircallPublishWithUrlConfig-): publish the remote source(Should be RTSP, e.g. RTSP stream from a IPCam) to the CirCall room.
1. [CircallManager.subscribe](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#subscribe-io.straas.android.sdk.circall.CircallStream-) & [CircallStream.setRenderer](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html#setRenderer-io.straas.android.sdk.circall.CircallPlayerView-io.straas.android.sdk.circall.CircallPlayConfig-): subscribe and setRenderer upon [onStreamAdded](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamAdded-io.straas.android.sdk.circall.CircallStream-)/[onStreamPublished](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamPublished-io.straas.android.sdk.circall.CircallStream-) and [onStreamSubscribed](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamSubscribed-io.straas.android.sdk.circall.CircallStream-) respectively to view remote subscribed stream.


## Build CirCall demo app

```shell
# ./gradlew :circallDemo:assembleDebug
```


You can see [API document](https://straas.github.io/StraaS-android-sdk-sample/) for more details.