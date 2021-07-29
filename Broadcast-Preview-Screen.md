---
id: lsc-android-sdk-preview-screen
title: Broadcast Preview Screen
sidebar_label: Broadcast Preview Screen
---

In this guide, we will show you how to create a broadcast Preview screen.

On Preview screen, once you have fetched the event, You can show its basic information like title, description in the UI using different properties like title, description, start time, products, video preview etc.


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
                   //Handle success response
                  
                }

                override fun onError(error: LiveBroadcastError?) {
                   //Handle failure response
                }
            })

    // Subscribe Broadcast for Real time events
    self.broadcast?.subscribeEvents()

```

### Step 3: Fetch Broadcast Products
```
 apiClient.getProducts(LiveBroadcast.getInstance().getStoreUrl().toString(),productsIds,
            object : CompletionHandler<ProductItemsResponse,LiveBroadcastError> {
            override fun onSuccess(result: ProductItemsResponse) { 
                }
            }

            override fun onError(error: LiveBroadcastError?) {
            }
        })
```

### Step 4: Subscribe Broadcast for real time events
BroadcastItemResponse.subscribeEvents()

Click here to get full Guide for Real Time Events.

To get real time updates related to broadcasts, implement LiveBroadcasterEventStatusHandler on your Live Broadcast class and add 'addEventStatusHandler' callback in the onCreate method.

```swift
class PreviewActivity : AppCompatActivity(),LiveBroadcasterEventStatusHandler , Player.EventListener{

LiveBroadcast.getInstance().addEventStatusHandler(this)
```

Subscribe broadcast for real time events
```swift
BroadcastItemResponse.subscribeEvents()
```

## Full Example

Please note this example is just to give you an overview of how you can proceed with creating your own UI.

```swift
class PreviewActivity : AppCompatActivity(),LiveBroadcasterEventStatusHandler , Player.EventListener ,
    LiveBroadcastProductsListingAdapter.IRecyclerViewClickListener{

    private lateinit var broadcastId : String
    private lateinit var conversationId : String
    private lateinit var streamUrl : String
    private lateinit var bannerImgUrl : String
    private val TAG = PreviewActivity::class.java.canonicalName
    lateinit var player: SimpleExoPlayer
    lateinit var playerView: PlayerView

    private val apiClient: LiveBroadcastApi by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_preview)
        
        LiveBroadcast.getInstance()?.addEventStatusHandler(this)
        
        playerView = findViewById(R.id.player)
        player = ExoPlayerFactory.newSimpleInstance(applicationContext)
        playerView.player = player
        playerView.resizeMode = AspectRatioFrameLayout.RESIZE_MODE_FIXED_HEIGHT
        
        setProductRecycler()

        // Call Api
        broadcastId = intent.getStringExtra(LiveBroadcastConstants.BROADCAST_ID).toString()
        callEventDetailApi(broadcastId)

        //Get video url
        streamUrl = intent.getStringExtra(LiveBroadcastConstants.BANNER_URL).toString()


        //Get banner image
        bannerImgUrl = intent.getStringExtra(LiveBroadcastConstants.BANNER_IMG).toString()
        val displayMetrics = this.resources.displayMetrics
        val screenWidth = displayMetrics.widthPixels
        ImageLoader.showImage(
            bannerImgUrl,
            ivBannerImage,
            width = screenWidth,
            height = resources.getDimensionPixelSize(R.dimen.dimen_300)
        )
        clickListener
    }

        val dataSourceFactory: DataSource.Factory = DefaultDataSourceFactory(applicationContext, Util.getUserAgent(applicationContext,
            applicationContext.getString(R.string.live_broadcast_audience)))
        val videoSource: MediaSource = ProgressiveMediaSource.Factory(dataSourceFactory).createMediaSource(Uri.parse(streamUrl))
        player.prepare(videoSource)
        player.playWhenReady = false
        player.addListener(object : Player.EventListener {
            override fun onPlayerStateChanged(playWhenReady: Boolean, playbackState: Int) {
                when (playbackState) {
                    Player.STATE_BUFFERING -> {
                        Log.e(TAG, "onPlayerStateChanged: buffering" )
                    }
                    Player.STATE_ENDED -> {
                        Log.e(TAG, "onPlayerStateChanged: ended")
                    }
                    Player.STATE_IDLE -> {
                        Log.e(TAG, "onPlayerStateChanged: idle")
                    }
                    Player.STATE_READY -> {
                        Log.e(TAG, "onPlayerStateChanged: ready" )
                    }
                    else -> {
                    }
                }
            }
        })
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

    private val clickListener : Unit
        get(){

            notifyMeTextView.setOnClickListener{
                //Open Google calendar
                Utils.openGoogleCalendar(this,startDate,endDate,eventTitle)
            }


        }

    /**
     * Get event detail api
     */
    private fun callEventDetailApi(broadcastId:String) {
        apiClient.getBroadcastDetail(broadcastId,object : CompletionHandler<BroadcastItemResponse,LiveBroadcastError> {
            override fun onSuccess(result: BroadcastItemResponse) {

            }

            override fun onError(error: LiveBroadcastError?) {
                Log.e(TAG, "errorMessage: ${error?.error?.message}")
            }
        })
    }

    /**
     * Get product list api
     */
    private fun getProductList() {
          apiClient.getProducts(LiveBroadcast.getInstance().getStoreUrl().toString(),productsIds,
            object : CompletionHandler<ProductItemsResponse,LiveBroadcastError> {
            override fun onSuccess(result: ProductItemsResponse) { 
                }
            }

            override fun onError(error: LiveBroadcastError?) {
            }
        })
    }


    override fun onPlayerError(error: ExoPlaybackException?) {
        super.onPlayerError(error)
        Log.e(TAG, "onPlayerError: $error")
    }

    override fun onPlayerStateChanged(playWhenReady: Boolean, playbackState: Int) {
        super.onPlayerStateChanged(playWhenReady, playbackState)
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

    override fun onClick(position: Int, isRemoveFeature: Boolean) {
    }

    override fun onPause() {
        super.onPause()
        player.playWhenReady = false
    }

    override fun onDestroy() {
        player.release()
        super.onDestroy()
    }

}
```