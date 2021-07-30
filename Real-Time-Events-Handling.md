---
id: lsc-android-sdk-real-time-events
title: Real Time Events Handling
sidebar_label: Real Time Events Handling
---

## Overview

LiveBroadcast SDK provides a simple way to notify client applications for real-time events happening related to broadcasts. You can observe following events

* Server Connection Established
* Server Connection Disconnected
* Start watching Broadcast
* Stop watching Broadcast
* Broadcast is Live
* Broadcast is Complete
* New Chat Message
* Reaction Added to Broadcast
* Product Spotlight On
* Product Spotlight off
* Message Deleted from Chat


## Guide

To receive events happening for broadcasts from Channelize.io server confirm your class with `LiveBroadcastConnectionHandler` for connection related events and `LiveBroadcastEventStatusHandler` for broadcast related events .

### Implement your class like below example.

```
class CompletedBroadcastPlayerActivity : AppCompatActivity(),LiveBroadcastConnectionStatusHandler,LiveBroadcastEventStatusHandler {
}
```

### Add broadcast to Observe

To observe any Broadcast related events, call `subscribeEvents` method of broadcast object.

```
BroadcastItemResponse.subscribeEvents()
```

### Stop Observing Broadcast

When you no longer want to observe real time events related to a broadcast, call `unSubscribeEvents` method of broadcast object.

```
BroadcastItemResponse.unSubscribeEvents()
```

## Real Time Events CallBack Functions

Here is list of all functions defined in `LiveBroadcastDelegate` protocol. All methods are optional. You can use any of them according to your requirements.

```
interface LiveBroadcastConnectionHandler {

    /**
     * Method gets invoked when the mqtt connection established.
     */
    fun onConnected()
    
    /**
     * Method gets invoked when the mqtt lost the connection.
     */
    fun onDisconnected()
}


interface LiveBroadcastEventStatusHandler {
    /**
     * Method gets invoked when a user starts watching broadcast .
     *
     * @param response
     */
    fun onStartWatching(response: String?)

    /**
     * Method gets invoked when a user stops watching broadcast .
     *
     * @param response
     */
    fun onStopWatching(response: String?)

    /**
     * Method gets invoked when a message comes via open conversation(Live Streaming Broadcast Commerce Open Conversation).
     *
     * @param response response in which that message exist.
     */
    fun onOpenConversationMessageReceived(response: String?)

    /**
     * Method gets invoked when a single or multiple messages has been deleted in a conversation for everyone.
     */
    fun onMessagesDeletedForEveryOne(mMessageList: MutableList<Message>)

    /**
     * Method gets invoked when a broadcast is live.
     */
    fun onBroadcastLiveStatusUpdate(response: String?)

    /**
     * Method gets invoked when status of a broadcast is completed.
     */
    fun onBroadcastCompleteStatusUpdate(response: String?)

    /**
     * Method gets invoked when a product is marked as featured.
     */
    fun onProductFeatured(response: String?)

    /**
     * Method gets invoked when a product is marked as unFeatured.
     */
    fun onProductUnFeatured(response: String?)

    /**
     * Method gets invoked when a reaction is added by audience.
     */
    fun onReactionAdded(response: String?)
    
}
```

## Methods Description

### Server Connection Established

This is called when SDK Connection with Channelize.io server is established for real-time events.

**Function**
```
fun onConnected()
```

### Server Connection Disconnected

This is called when SDK Connection with Channelize.io server is Disabled for real-time events.

**Function**
```
fun onDisconnected()
```

### Broadcast is Live

This event is called when a host goes Live. Status of broadcast changes from `upcoming` to `live`.

**Function**
```
fun onBroadcastLiveStatusUpdate(response: String?)
```

**LiveBroadcastUpdateResponse** Properties

```
data class LiveBroadcastUpdateResponse(

    @SerializedName("liveBroadcast")
    val liveBroadcastX: LiveBroadcastX,

    @SerializedName("user")
    val liveBroadcastUser: LiveBroadcastUser,

    @SerializedName("timestamp")
    val timestamp: String,

    @SerializedName("type")
    val type: String,

    @SerializedName("rtcUserId")
    val rtcUserId: String,

    @SerializedName("watcher")
    val watcher: Watcher
)
```

### Broadcast is Complete

This event is called when a host ended the broadcast. Status of broadcast changes from `live` to `completed`.

**Function**
```
fun onBroadcastCompleteStatusUpdate(response: String?)
```

### Start watching Broadcast

This event is called when a user starts watching a broadcast . It can be used to update the watchers count for the broadcast.

**Function**

```
fun onStartWatching(response: String?)
```

### Stop watching Broadcast

This event is called when a user stops watching a broadcast . It can be used to update the watchers count for the broadcast.

**Function**

```
fun onStopWatching(response: String?)
```


### New Reaction is Added to the Broadcast

This event is called when any audience send a reaction.

**Function**
```
fun onReactionAdded(response: String?)
```

**LiveBroadcastReactionData** Properties

```
data class LiveBroadcastReactionData(

    @SerializedName("liveBroadcast")
    val liveBroadcast: LiveBroadcastX,

    @SerializedName("reaction")
    val reaction: Reaction,

    @SerializedName("timestamp")
    val timestamp: String,

    @SerializedName("type")
    val type: String
)

data class LiveBroadcastX(

    @SerializedName("id")
    val id: String,

    @SerializedName("reactionsCount")
    val reactionsCount: ReactionsCount,

    @SerializedName("title")
    val title: String
)

data class Reaction(

    @SerializedName("createdAt")
    val createdAt: String,

    @SerializedName("id")
    val id: String,

    @SerializedName("type")
    val type: String,

    @SerializedName("user")
    val user: User,

    @SerializedName("userId")
    val userId: String
)

data class ReactionsCount(

    @SerializedName("star")
    val star: Int
)

data class User(

    @SerializedName("displayName")
    val displayName: String,

    @SerializedName("id")
    val id: String,

    @SerializedName("profileImageUrl")
    val profileImageUrl: String
)
```


### New Chat Message

This event is called when a new message is added to chat by any user

**Function**

```
fun onOpenConversationMessageReceived(response: String?)
```

**MessageResponse** Properties

```
data class MessageResponse(

    @SerializedName("message")
    val message: Message,

    @SerializedName("timestamp")
    val timestamp: String,

    @SerializedName("type")
    val type: String
)
```


### Message Deleted from Broadcast

This event is called when Broadcast moderator deleted a message from chat.

**Function**
```
fun onMessagesDeletedForEveryOne(mMessageList: MutableList<Message>)
```


### Product Spotlight On

This event is called when the host puts a product in spotlight .

**Function**
```
fun onProductFeatured(response: String?)
```
### Product Spotlight Off

This event is called when the host remove a product from spotlight.

**Function**
```
 fun onProductUnFeatured(response: String?)
```

**LiveBroadcastProductFeaturedResponse** Properties

```
data class LiveBroadcastProductFeaturedResponse(
    val liveBroadcast: LiveBroadcast,
    val products: List<Product>,
    val timestamp: String,
    val type: String,
    val user: User
):Serializable

data class LiveBroadcast(
    val id: String,
    val title: String
):Serializable

data class Product(
    var featured: Boolean,
    val id: String
):Serializable

data class User(
    val displayName: String,
    val id: String
):Serializable
```

## Example Code

```

class CompletedBroadcastPlayerActivity : Activity(),LiveBroadcastEventStatusHandler {
    
    private lateinit var broadcastItemResponse: BroadcastItemResponse

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_video_player)
        LiveBroadcast.getInstance().addEventStatusHandler(this)
      
    }
    

    private fun callBroadcastDetailApi(broadcastId:String) {
        LiveBroadcast.getApiInstance().getBroadcastDetail(broadcastId,object : CompletionHandler<BroadcastItemResponse,LiveBroadcastError> {
            override fun onSuccess(result: BroadcastItemResponse) {
            broadcastItemResponse = result
            broadcastItemResponse.subscribeEvents()
            }

            override fun onError(error: LiveBroadcastError?) {
                Log.e(TAG, "errorMessage: ${error?.error?.message}")
            }
        })
    }

    override fun onStop() {
        broadcastItemResponse.unSubscribeEvents()
        super.onStop()
    }
    
    
    override fun onStartWatching(response: String?) {
        response?.let { liveUserCountResponse ->
            showLiveUserCount(liveUserCountResponse)
        }
    }

    override fun onStopWatching(response: String?) {
        response?.let { liveUserCountResponse ->
            showLiveUserCount(liveUserCountResponse)
        }
    }

    override fun onMessagesDeletedForEveryOne(mMessageList: MutableList<Message>) {
       //Handle response as per your use case
    }

    override fun onBroadcastLiveStatusUpdate(response: String?) {
     val res = Gson().fromJson(response, LiveBroadcastUpdateResponse::class.java)
     //Handle response as per your use case
    }

    override fun onBroadcastCompleteStatusUpdate(response: String?) {
      val res = Gson().fromJson(response, LiveBroadcastUpdateResponse::class.java)
     //Handle response as per your use case
    }

    override fun onProductFeatured(response: String?) {
      val res = Gson().fromJson(response, LiveBroadcastProductFeaturedResponse::class.java)
     //Handle response as per your use case
    }

    override fun onProductUnFeatured(response: String?) {
     val res = Gson().fromJson(response, LiveBroadcastProductFeaturedResponse::class.java)
     //Handle response as per your use case
    }

    override fun onReactionAdded(response: String?) {
      val res = Gson().fromJson(response, LiveBroadcastReactionData::class.java)
     //Handle response as per your use case
    }
}
```