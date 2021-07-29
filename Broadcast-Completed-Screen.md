---
id: lsc-android-sdk-Completed-screen
title: Broadcast Completed Screen
sidebar_label: Broadcast Completed Screen
---

In this guide, we will show you how to create a Broadcast Completed screen to show recorded broadcast.

On Preview screen, once you have fetched the event, You can show its basic information like title, description in the UI using different properties like title, description, products, recorded video, etc.

## Guide

### Step 1: Import SDKs

```swift
import com.livebroadcasterapi.*
```
### Step 2: Fetch Broadcast

Call `getBroadcastDetail` function to fetch the Broadcast data.

```
   private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
   val broadcastId = "354df6f1-e2fc-11eb-ba07-791f5f0cd584"
     apiClient.getBroadcastDetail(broadcastId,object : CompletionHandler<BroadcastItemResponse,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                }

                override fun onError(error: LiveBroadcastError?) {
                }
            })

```

### Step 3: Fetch Broadcast Products
```
 apiClient.getProducts(LiveBroadcast.getInstance().getStoreUrl().toString(),productsIds,
            object : CompletionHandler<ProductItemsResponse,LiveBroadcastError> {
            override fun onSuccess(result: ProductItemsResponse) { 
            }

            override fun onError(error: LiveBroadcastError?) {
            }
        })
```

### Step 4: Fetch Chat Messages
```
apiClient.getMessages(conversationId,object : CompletionHandler<List<MessageListResponse>,LiveBroadcastError>{
            override fun onSuccess(result: List<MessageListResponse>) {
            }

            override fun onError(error: LiveBroadcastError?) {
            }
        })
```

### Step 5: Subscribe Broadcast for real time events

Click here to get full Guide for Real Time Events.

To get real time updates related to broadcasts, implement LiveBroadcasterEventStatusHandler on your Live Broadcast class and add 'addEventStatusHandler' callback in the onCreate method.

```
class CompletedBroadcastPlayerActivity : AppCompatActivity(),LiveBroadcasterEventStatusHandler , Player.EventListener{

LiveBroadcast.getInstance().addEventStatusHandler(this)
```

Subscribe broadcast for real time events
```swift
BroadcastItemResponse.subscribeEvents()
```

## Full Example

Please note this example is just to give you an overview of how you can proceed with creating your own UI.

```
class CompletedBroadcastPlayerActivity : Activity(),LiveBroadcastProductsListingAdapter.IRecyclerViewClickListener ,
    LiveBroadcasterEventStatusHandler {

    private lateinit var streamUrl : String
    private lateinit var player: SimpleExoPlayer
    private lateinit var playerView: PlayerView

    private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }


    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_video_player)
        LiveBroadcast.getInstance().addEventStatusHandler(this)
        streamUrl = intent.getStringExtra(LiveBroadcastConstants.RECORDING_URL).toString()
       
        setProductRecycler()
        setCommentRecycler()
        getChatMessages()
        getProductList()
        onSubscribeTopics()
        clickListener

        player = ExoPlayerFactory.newSimpleInstance(applicationContext)

        playerView = findViewById(R.id.player)

        playerView.player = player
        playerView.resizeMode = AspectRatioFrameLayout.RESIZE_MODE_FILL
        playerView.controllerAutoShow = false

        val dataSourceFactory: DataSource.Factory = DefaultDataSourceFactory(
            applicationContext, Util.getUserAgent(
                applicationContext, applicationContext.getString(R.string.app_name)
            )
        )
        val progress = Utils.progressDialog(this)
        progress.show()
        val videoSource: MediaSource = HlsMediaSource.Factory(dataSourceFactory)
            .createMediaSource(Uri.parse(streamUrl))

        player.prepare(videoSource)
        player.playWhenReady = true
        player.addListener(object : Player.EventListener{
            override fun onPlayerStateChanged(playWhenReady: Boolean, playbackState: Int) {
                when (playbackState) {
                    Player.STATE_BUFFERING -> {
                        progress.show()
                        Log.e(TAG, "onPlayerStateChanged: buffering" )
                    }
                    Player.STATE_ENDED -> {
                        progress.dismiss()
                        Log.e(TAG, "onPlayerStateChanged: ended")
                    }
                    Player.STATE_IDLE -> {
                        Log.e(TAG, "onPlayerStateChanged: idle")
                    }
                    Player.STATE_READY -> {
                        Log.e(TAG, "onPlayerStateChanged: ready" )
                        progress.dismiss()
                    }
                    else -> {
                    }
                }
            }
        })
    }

    /**
     * Set comment recycler
     */
    private fun setCommentRecycler() {
        val layoutManager = LinearLayoutManager(this)
        layoutManager.orientation = LinearLayoutManager.VERTICAL
        layoutManager.stackFromEnd = true
        commentRecyclerView.layoutManager = layoutManager
        commentRecyclerView.adapter = lscCommentListAdapter
    }

    /**
     * Set product recycler
     */
    private fun setProductRecycler() {
        val linearLayoutManager = LinearLayoutManager(this, LinearLayoutManager.HORIZONTAL, false)
        rvProductList.layoutManager = linearLayoutManager
        rvProductList.adapter = productsItemAdapter
        productsItemAdapter.notifyDataSetChanged()
    }


    /**
     * Subscribe conversation topics
     */
    private fun onSubscribeTopics() {
        LiveBroadcast.getInstance().subscribeConversationTopicsForPastEvents(conversationId)
    }

    /**
     * Unsubscribe conversation topics
     */
    private fun unSubscribeTopic() {
        LiveBroadcast.getInstance().unSubscribeConversationTopicsForPastEvents(conversationId)
    }

    /**
     * Get messages api
     */
    private fun getChatMessages() {
        apiClient.getMessages(conversationId,object : CompletionHandler<List<MessageListResponse>,LiveBroadcastError> {
            override fun onSuccess(result: List<MessageListResponse>) {    
            }

            override fun onError(error: LiveBroadcastError?) {        
            }
        })
    }

    /**
     * Get products api
     */
    private fun getProductList() {
            apiClient.getProducts(
                LiveBroadcast.getInstance().getStoreUrl().toString(),
                productsIds,
                object : CompletionHandler<ProductItemsResponse,LiveBroadcastError> {
                    override fun onSuccess(result: ProductItemsResponse) {
                    }

                    override fun onError(error: LiveBroadcastError?) {
                    }
                })
        }
    }

    override fun onPause() {
        super.onPause()
        player.playWhenReady = false
    }

    override fun onDestroy() {
        player.release()
        super.onDestroy()
    }

    override fun onClick(position: Int, isRemoveFeature: Boolean) {
    }

    override fun onStartWatching(response: String?) {
    }

    override fun onStopWatching(response: String?) {
    }

    override fun onOpenConversationMessageReceived(response: String?) {
    }

    override fun onStop() {
        unSubscribeTopic()
        super.onStop()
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