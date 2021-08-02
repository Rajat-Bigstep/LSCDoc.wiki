---
id: lsc-android-sdk-configuration
title: Configuration
sidebar_label: Configuration
---

## Configure

```
        val liveBroadcastConfig = LiveBroadcastConfig.Builder(this)
            .setAccessToken(LiveBroadcast.getAccessToken()?:"")
            .setPublicKey("YOUR_CHANNELIZE_PUBLIC_KEY")
            .setStoreUrl("YOUR_SHOPPIFY_STORE_URL")
            .setLoggingEnabled(false)
            .build()

        LiveBroadcast.initialize(liveBroadcastConfig)
        
        val liveBroadcastUiConfig = LiveBroadcastUIConfig.Builder()
            .build()

        LiveBroadcastUI.initialize(liveBroadcastUiConfig)

```
Note: Please configure LiveBroadcast before LiveBroadcastUI as show in above code snippet

