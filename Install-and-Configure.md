---
id: android-lsc-sdk-install-configure
title: Install and Configure
sidebar_label: Install and Configure
---

To integrate SDK in your Project, you need to first configure SDK with keys and Store Url.

To configure SDK you need to add the following code in `dependencies` function of your project's `build.gradle(:app)` file.

## Import SDKs

```
dependencies {
    implementation 'com.github.ChannelizeIO.Channelize-Android-livebroadcasterapi:1.0.0'
    implementation 'com.github.ChannelizeIO.Channelize-Android-livebroadcasterui:1.0.0'
}     
```

## Grant system permissions
To use all features of Android LiveBroadcast API SDK grant system permissions by adding the below lines of code to the AndroidManifest.xml file.

```
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.BLUETOOTH" />    
```

## Configure

```
        val liveBroadcasterConfig = LiveBroadcasterConfig.Builder(this)
            .setAccessToken(LiveBroadcasterPreferences.getAccessToken(this)?:"")
            .setPublicKey("YOUR_CHANNELIZE_PUBLIC_KEY")
            .setStoreUrl("YOUR_SHOPPIFY_STORE_URL")
            .setLoggingEnabled(false)
            .build()

        LiveBroadcast.initialize(liveBroadcasterConfig)
        LiveBroadcastUI.configure()

```
Note: Please configure LiveBroadcast before LiveBroadcastUI as show in above code snippet

