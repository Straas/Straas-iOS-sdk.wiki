## Overview

StraaS Configuration implements authentication of developer. Only after passing the validation, developer can start using services in StraaS SDK.

## Getting Started

This chapter will show you hot to initialize StraaS configuration module.

## Configure your application

Configure StraaS app settings in [StraaS CMS](https://cms.straas.io/#/applications), and you will get a client id for your iOS app.

Add key STSSDKClientID with client_id as string value to the Info.plist.
<img src="client_id.png" width="720">

Then configure your application with following code.

``` objc
[STSApplication configureApplication:^(BOOL success, NSError *error) {
    // If success, StraaS iOS SDK are ready to use.
}];
```
