---
id: lsc-android-sdk-usage
title: Usage
sidebar_label: Usage
---

After integration and configuration lets have a look how to use the SDK.

Channelize.io LiveBroadcast and LiveBroadcastUI SDKs includes a lot of features like Broadcasts Lists, Live Broadcast Screen, Broadcast preview screen and completed broadcast recorded video playing screen, sending chat messages, sending reactions, products list, product spotlight, etc.

Using pre-build UI SDK is very simple to use with just a few lines of codes.

## Broadcasts List Screen

Broadcast List screen contains list of Live, Upcoming and Past Broadcasts. Use below code to open the screen.

### Use Code

```
val intent = Intent(this, BroadcastListActivity::class.java)
startActivity(intent)
```

## Opening a Specific Broadcast

If you have a Broadcast Id, you can directly see that broadcast without navigating to List Screen. If broadcast is Live, it will show you live screen, if broadcast is completed, then it will show you recorded video along with chat messages and products list and if broadcast has not started yet, it will show you preview mode. Also it will automatically switch view according to broadcast status. For e.g, if broadcast was in upcoming state and host started the broadcast, then it will switch its view from preview mode to live mode. Use below code to open the screen.

## Call Broadcast Detail Api:

```
        LiveBroadcast.getApiInstance().getBroadcastDetail(broadcastId,object : CompletionHandler<BroadcastItemResponse,LiveBroadcastError> {
            override fun onSuccess(result: BroadcastItemResponse) {
                Log.e(ContentValues.TAG, "onSuccess: " + Gson().toJson(result))
                eventListResponse = result
                if(eventListResponse.status==LiveBroadcastConstants.LIVE){ //Show Live Broadcast
                        if(System.currentTimeMillis()<Utils.getMilliFromDate(eventListResponse.endTime)) {
                            navigateToLiveBroadcast()
                        }else {
                            //If broadcast end time is past the current time but broadcast not ended
                            Utils.showAlert(this@MainActivity,getString(R.string.event_finished),
                            getString(R.string.event_not_available),false)
                        }
                    }else if(eventListResponse.status==LiveBroadcastConstants.UPCOMING){ //Show Upcoming Broadcast
                        navigateToPreviewBroadcast()
                    }else if(eventListResponse.status==LiveBroadcastConstants.COMPLETED){ // Show Broadcast Recording
                        navigateToBroadcastRecording()
                    }
                }

            override fun onError(error: LiveBroadcastError?) {
                Log.e(TAG, "errorMessage: ${error?.error?.message}")
            }
        })
```

## For Live Broadcast:

```
    private fun navigateToLiveBroadcast() {
        Utils.showLiveBroadcast(this, eventListResponse, false)
    }
```

## For Upcoming Broadcast:

```
    private fun navigateToPreviewBroadcast() {
        Utils.showBroadcastPreview(this,eventListResponse)
    }
```

## For Recorded Broadcast:

```
    private fun navigateToBroadcastRecording() {
        Utils.showBroadcastRecording(this,eventListResponse)
    }
```

## Product Info and Checkout

During Live Broadcast, any user can check product description and buy it. Your app needs to handle this. We will post a notification when user tap on products card. Notification data will have product id and product URL. Either you can show your app screen for product description and buy process or open it in browser or webView using URL. 

### Add Notification Observer

You need to add a Notification Observer for notification name `LiveBroadcastUINotification.lb_product_tapped.rawValue` in your app for this functionality. You should put this code in `didFinishLaunchingWithOptions` method of `AppDelegate.swift` file.

```swift
NotificationCenter.default.addObserver(self, selector: #selector(didTapProductInfo(notification:)), name: NSNotification.Name.init(rawValue: LiveBroadcastUINotification.lb_product_tapped.rawValue), object: nil)
```

### Use Notification Data

```swift
@objc
private func didTapProductInfo(notification: NSNotification) {
    let productId = notification.userInfo?["productId"] as? String
    let productUrl = notification.userInfo?["productUrl"] as? String
    
    // Show Product Screen or Open URL either in Browser or WebView
}
```

If our Pre-built UI Kit does not fulfils your use case and you want to build UI completely, please follow Custom UI Guides.