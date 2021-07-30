---
id: lsc-android-sdk-live-screen
title: Broadcast Live Screen
sidebar_label: Broadcast Live Screen
---

We have already included Broadcast Live Screen mentioned here. If it does not fulfill your use case and you want to create your own UI, this tutorial will guide you how you create a Broadcast Live Screen.

## Live Broadcast Screen Guides

If an event is live, users on your platform can watch the live event in real-time, and along with that, they can do several actions. This section will explain all actions you can perform and how you can implement them.


To create a Live Broadcast Screen, you need

* Real Time Events
* Broadcast Object
* Video Stream of the Host
* Other features like send message, send reaction, product spotlight, etc.

### Step 1: Import SDK

```
import import com.livebroadcasterapi.*
```

### Step 2: Real Time Events

We have a complete guide for real-time events. Please click here to go through the guide.

To get real time updates related to broadcasts, implement LiveBroadcasterEventStatusHandler on your Live Broadcast class and add 'addEventStatusHandler' callback in the onCreate method. 

```swift

class LiveEventActivity : AppCompatActivity(),LiveBroadcasterEventStatusHandler {
}
LiveBroadcast.getInstance().addEventStatusHandler(this)
```

### Step 3: Get Broadcast Object and Subscribe for real time events.

To get the broadcast object, call `getBroadcastDetail` method of SDK.

Get Broadcast Detail

```

    private fun callBroadcastDetailApi(broadcastId:String) {
        LiveBroadcast.getApiInstance().getBroadcastDetail(broadcastId,object : CompletionHandler<BroadcastItemResponse,LiveBroadcastError> {
            override fun onSuccess(result: BroadcastItemResponse) {

            }

            override fun onError(error: LiveBroadcastError?) {

            }
        })
    }
```

Subscribe Broadcast for Real Time Events

```swift
BroadcastItemResponse.subscribeEvents()
```

### Step 4: Start Watching Broadcast

To notify that you have start watching broadcast, call `startWatchingBroadcast` and `startWatchingConversation` methods of your broadcast model.

 **Note: `startWatchingConversation` is necessary to send chat message. If you didn't call this method, you will get error while sending chat messages.**

 ```
        LiveBroadcast.getApiInstance().startWatchingBroadcast(broadCastId,object :CompletionHandler<ResponseBody,LiveBroadcastError>{
            override fun onSuccess(result: ResponseBody) {
           }

            override fun onError(error: LiveBroadcastError?) {
           }
        })
 ```

 ```swift
        LiveBroadcast.getApiInstance().startWatchingConversation(conversationId,object:CompletionHandler<RequestResponse,LiveBroadcastError> 
           {
            override fun onSuccess(result: RequestResponse) {
           }

            override fun onError(error: LiveBroadcastError?) {
            }
        })
 ````

### Step 5: Show Host Video Stream.

To show the host Video stream, you need a view container. Also to get callbacks related to Host video Stream, you need to implement UserConnectionInterface.

Implement class with `UserConnectionInterface`

```
class LiveBroadcastScreen: UserConnectionInterface
```
To recieve callbacks related to Host Video Stream, you have the following callback methods.
```
    /**
     * Set remote video when user joins the channel
     */
    override fun onUserJoined(uid: Int) {
    }

    /**
     * Show alert dialog when host stream is paused.
     */
    override fun onUserOffline(uid: Int) {
    }
```


Call initialize and join functions of VideoStreamUtility class and pass view container and broadcast id in the same.

```
VideoStreamUtility.initialize(this,view,broadCastId)
VideoStreamUtility.join(this)
```

To show host video stream, call `setRemoteVideo` method of VideoStreamUtility and pass `uid` received in the onUserJoined callback.

```
    override fun onUserJoined(uid: Int) {
     VideoStreamUtility.setRemoteVideo(this,uid)
    }
```



### Step 6: Other Features.

To implement other features, please check API Reference Guides.

#### Fetch Old Chat Messages.

To fetch messages which were sent before you join the broadcast, call loadChatMessages method of broadcast model.

```
    private fun getChatMessages() {
        LiveBroadcast.getApiInstance().getMessages(conversationId,object : CompletionHandler<List<MessageListResponse>,LiveBroadcastError>{
            override fun onSuccess(result: List<MessageListResponse>) {

            }

            override fun onError(error: LiveBroadcastError?) {
            
            }
        })
```

#### Send Reactions

```
val reaction = "heart"
val broadCastId = "fgff4543kgdflgdf6854ggf"
        LiveBroadcast.getApiInstance().addReaction(broadCastId,reaction,object : CompletionHandler<ResponseBody,LiveBroadcastError>{
            override fun onSuccess(result: ResponseBody) {
              //Handle success result
            }

            override fun onError(error: LiveBroadcastError?) {
              //Handle failure result
            }
        })
```

#### Send messages

Only Guest users (if allowed in Broadcast settings) and Normal users can send chat messages.

Before sending chat messages, check current user role by calling getUserRole instance method of SDK.

```
val currentUserRole = LiveBroadcast.getInstance().getUserRole()
```

If currentUserRole is .anonymous, you can either Login or create a guest User. After creating guest user or login, you can call sendMessage method of broadcast model. Check below code Snippet.

```swift
val currentUserRole = LiveBroadcast.getInstance().getUserRole()
 if (LiveBroadcast.getInstance().getUserRole() == LiveBroadcastConstants.ANONYMOUS) {

    // Check If Guest User is allowed to Chat using 'handleLiveEventPermission' function in Utils class.
 
    // If condition is true
        // Create Guest User
     val displayName = "Andrew Symonds"
            LiveBroadcast.getApiInstance().createGuestUser(displayName, object : CompletionHandler<CreateUserResponse,LiveBroadcastError>{
            override fun onSuccess(result: CreateUserResponse) {
              //Handle success response
            }

            override fun onError(error: LiveBroadcastError?) {
              //Handle error response
            }

        })

            // If Guest User is created Successfully then send message

    val conversationId = ""
        val commentData = MessageCommentData()
        commentData.body = message
        commentData.conversationId = conversationId
        commentData.type = "normal"
        LiveBroadcast.getApiInstance().sendMessage(commentData,object : CompletionHandler<ResponseBody,LiveBroadcastError>{
            override fun onSuccess(result: ResponseBody) {
               //Handle success result
            }

            override fun onError(error: LiveBroadcastError?) {
                //Handle failure result
            }
        })
    } else {
        // Show Alert For Login as Guest user cannot send chat message
    }
} else {
    // User is Normal User. He can send message
 
        val commentData = MessageCommentData()
        commentData.body = message
        commentData.conversationId = conversationId
        commentData.type = "normal"
        LiveBroadcast.getApiInstance().sendMessage(commentData,object : CompletionHandler<ResponseBody,LiveBroadcastError>{
            override fun onSuccess(result: ResponseBody) {
               //Handle success result
            }

            override fun onError(error: LiveBroadcastError?) {
                //Handle failure result
            }
        })
}
```


### Step 7: Stop Watching Broadcast

Call `stopWatchingBroadcast`, `stopWatchingConversation` apis and `stopVideoStream` method of VideoStreamUtility class. After that you can finish your activity.

```
    /**
     * End broadcast
     */
    private fun endBroadcast() {
        VideoStreamUtility.stopVideoStream()
        stopWatchingLiveBroadcast()
        stopWatchingLiveConversation()
        finish()
    }
```


## Sample Code

This is a sample code. You have to create your own UI.

```
class LiveEventActivity : AppCompatActivity(), LiveBroadcastProductsListingAdapter.IRecyclerViewClickListener,
    LiveBroadcasterEventStatusHandler, UserConnectionInterface {
    private lateinit var broadCastId: String

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_live_event)
        LiveBroadcast.getInstance().addEventStatusHandler(this)
        broadCastId = intent.getStringExtra(LiveBroadcastConstants.BROADCAST_ID).toString()

        VideoStreamUtility.initialize(this,cslBroadcastContainer,broadCastId)
        VideoStreamUtility.join(this)

        //Call broadcast detail api.....
        callBroadcastDetailApi(broadCastId)

    }


    /**
     * Get event detail api
     */
    private fun callBroadcastDetailApi(broadcastId:String) {
        LiveBroadcast.getApiInstance().getBroadcastDetail(broadcastId,object : CompletionHandler<BroadcastItemResponse,LiveBroadcastError> {
            override fun onSuccess(result: BroadcastItemResponse) {

            }

            override fun onError(error: LiveBroadcastError?) {

            }
        })
    }


    /**
     * UnMute audio/video stream on resume
     */
    override fun onResume() {
        super.onResume()
        startWatchingLiveBroadcast()
        VideoStreamUtility.muteAudioVideoStream(false)
    }

    /**
     * Mute audio/video stream on pause
     */
    override fun onPause() {
        super.onPause()
        stopWatchingLiveBroadcast()
        VideoStreamUtility.muteAudioVideoStream(true)
    }


    /**
     * Call Create Guest User Api
     */
    private fun callCreateGuestUserApi(guestUserName: String, comment: String) {
        LiveBroadcast.getApiInstance().createGuestUser(guestUserName, object : CompletionHandler<CreateUserResponse,LiveBroadcastError>{
            override fun onSuccess(result: CreateUserResponse) {
           
            }

            override fun onError(error: LiveBroadcastError?) {
            
            }

        })
    }


    /**
     * End broadcast
     */
    private fun endBroadcast() {
        VideoStreamUtility.stopVideoStream()
        stopWatchingLiveBroadcast()
        stopWatchingLiveConversation()
        finish()
    }


    /**
     * Call stop watching conversation api
     */
    private fun stopWatchingLiveConversation() {
        LiveBroadcast.getApiInstance().stopWatchingConversation(conversationId,object :CompletionHandler<RequestResponse,LiveBroadcastError> 
           {
            override fun onSuccess(result: RequestResponse) {
            }

            override fun onError(error: LiveBroadcastError?) {
              
            }

        })
    }

    /**
     * Call stop watching broadcast api
     */
    private fun stopWatchingLiveBroadcast() {
        LiveBroadcast.getApiInstance().stopWatchingBroadcast(broadCastId,object : CompletionHandler<ResponseBody,LiveBroadcastError>{
            override fun onSuccess(result: ResponseBody) {
            
            }

            override fun onError(error: LiveBroadcastError?) {
               
            }
        })
    }

    /**
     * Call start watching conversation api
     */
    private fun startWatchingLiveConversation() {
        LiveBroadcast.getApiInstance().startWatchingConversation(conversationId,object:CompletionHandler<RequestResponse,LiveBroadcastError> 
          {
            override fun onSuccess(result: RequestResponse) {
             
            }

            override fun onError(error: LiveBroadcastError?) {
              
            }
        })
    }

    /**
     * Call start watching broadcast api
     */
    private fun startWatchingLiveBroadcast() {
        LiveBroadcast.getApiInstance().startWatchingBroadcast(broadCastId,object :CompletionHandler<ResponseBody,LiveBroadcastError>{
            override fun onSuccess(result: ResponseBody) {
             
            }

            override fun onError(error: LiveBroadcastError?) {
               
            }
        })
    }


    /**
     * Call get messages api
     */
    private fun getChatMessages() {
        LiveBroadcast.getApiInstance().getMessages(conversationId,object : CompletionHandler<List<MessageListResponse>,LiveBroadcastError>{
            override fun onSuccess(result: List<MessageListResponse>) {

            }

            override fun onError(error: LiveBroadcastError?) {
            
            }
        })
    }


    companion object{
        fun getInstance():LiveEventActivity{
            var instance:LiveEventActivity?=null
            if(instance==null){
                instance = LiveEventActivity()
            }
            return instance
        }
    }

    override fun onClick(position: Int, isRemoveFeature: Boolean) {

    }

    /**
     * Set remote video when user joins the channel
     */
    override fun onUserJoined(uid: Int) {
      
    }

    /**
     * Show dialog when host stream is paused.
     */
    override fun onUserOffline(uid: Int) {
      
    }

    override fun onDestroy() {
        endBroadcast()
        super.onDestroy()
    }

    override fun onStartWatching(response: String?) {

    }

    override fun onStopWatching(response: String?) {

    }

    override fun onOpenConversationMessageReceived(response: String?) {

    }

    override fun onMessagesDeletedForEveryOne(mMessageList: MutableList<Message>) {

    }

    override fun onBroadcastLiveStatusUpdate(response: String?) {

    }

    override fun onBroadcastCompleteStatusUpdate(response: String?) {
      
    }


    override fun onProductFeatured(response: String?) {
    
    }

    override fun onProductUnFeatured(response: String?) {
    
    }

    override fun onReactionAdded(response: String?) {
  
    }
}

```