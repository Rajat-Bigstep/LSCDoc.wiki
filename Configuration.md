
---
id: android-lsc-sdk-configuration
title: Configuration
sidebar_label: Configuration
---

To use SDK in your Project, you need to first configure SDK with keys and Store Url.

To configure SDK you need to add the following code in `didFinishLaunchingWithOptions` function of your project's `AppDelegate.swift` file.

## Import SDKs

```swift
import LiveBroadcast
import LiveBroadcastUI
```

## Configure

```swift
var config = LBConfig()
config.apiPublicKey = "YOUR_CHANNELIZE_PUBLIC_KEY"
config.storeUrl = "YOUR_SHOPPIFY_STORE_URL"
LiveBroadcast.configure(with: config)
LiveBroadcastUI.configure()
```

**Note: Please configure LiveBroadcast before LiveBroadcastUI as show in above code snippet**