---
id: lsc-android-sdk-broadcasts-list-screen
title: Broadcasts List Screen
sidebar_label: Broadcasts List Screen
---

Our pre-built UI Kit provides a broadcast lists screen as mentioned here. If still it does not fulfils your use case and you want to build your own UI, please follow these guides.

For creating Broadcasts List Screen, you need:

* Get Broadcasts List
* Real Time Events. For **Real Time Events guide** please click here.

To get Broadcasts lists, create a `LiveBroadcastListQueryBuilder` object and assign query params to get broadcasts according to your requirement. If you don't assign any params then you will get default results from API Request.

```
// Specifies string array of broadcast IDs to retrieve.
private var id: Array<String>?=null

// Specifies status of Broadcasts to retrieve. Possible values are upcoming, live and completed
private var status: String?=null

// Specifies the maximum number of results to return.
private var limit: Int

//Specifies the number of results you want to skip from the beginning. (Useful in Pagination)
private var skip: Int

// Specifies the sorting criteria on the basis of broadcast creation date for the returned results. Allowed values are .ASC and .DESC.
private var sort: String?=null

// Filter broadcasts on the basis of recorded video. If true, will include only those broadcasts who have recorded video and false will include only those broadcasts who don't have recorded video.
private var recording: Boolean?=null
```

## Request Example

### All Broadcasts

```
 private val lscApi: LiveBroadcastApi by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }

 val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
            .setLimit(50)
            .setSkip(0)
            .setSort(LiveBroadcastConstants.DESC)
            .build()

 lscApi.getBroadcasts(
           liveBroadcastListQueryBuilder,
            object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                 // Handle broadcast list response
                }

                override fun onError(error: LiveBroadcastError?) {
                 // Handle failure response
                }
            })
```

### Live Broadcasts

```
   val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
            .setLimit(50)
            .setSkip(0)
            .setStatus(LiveBroadcastConstants.LIVE)
            .setSort(LiveBroadcastConstants.DESC)
            .build()

 lscApi.getBroadcasts(
           liveBroadcastListQueryBuilder,
            object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                 // Handle broadcast list response
                }

                override fun onError(error: LiveBroadcastError?) {
                 // Handle failure response
                }
            })
```

### Upcoming Broadcasts

```
   val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
            .setLimit(50)
            .setSkip(0)
            .setStatus(LiveBroadcastConstants.UPCOMING)
            .setSort(LiveBroadcastConstants.DESC)
            .build()

 lscApi.getBroadcasts(
           liveBroadcastListQueryBuilder,
            object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                 // Handle broadcast list response
                }

                override fun onError(error: LiveBroadcastError?) {
                 // Handle failure response
                }
            })
```

### Past Broadcasts

```swift
   val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
            .setLimit(50)
            .setSkip(0)
            .setStatus(LiveBroadcastConstants.COMPLETED)
            .setSort(LiveBroadcastConstants.DESC)
            .build()

 lscApi.getBroadcasts(
           liveBroadcastListQueryBuilder,
            object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                 // Handle broadcast list response
                }

                override fun onError(error: LiveBroadcastError?) {
                 // Handle failure response
                }
            })
```

## Full Example

Please note this example gives you an overview of how you can proceed with creating your own UI.

```


package com.livebroadcasterui.home

import android.os.Bundle
import androidx.annotation.Nullable
import androidx.appcompat.app.AppCompatActivity
import androidx.fragment.app.Fragment
import androidx.fragment.app.FragmentManager
import androidx.fragment.app.FragmentPagerAdapter
import androidx.viewpager.widget.ViewPager
import com.livebroadcasterapi.LiveBroadcastConstants
import com.livebroadcasterui.R
import com.livebroadcasterui.home.fragments.LiveEventsFragment
import com.livebroadcasterui.home.fragments.PastEventsFragment
import com.livebroadcasterui.home.fragments.UpcomingEventsFragment
import kotlinx.android.synthetic.main.activity_home.*

class HomeActivity : AppCompatActivity() {
    private val liveEventsFragment = LiveEventsFragment()
    private val upcomingEventsFragment = UpcomingEventsFragment()
    private val pastEventsFragment = PastEventsFragment()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_home)
        setSupportActionBar(toolbar)
        supportActionBar?.setDisplayShowTitleEnabled(false)
        setupViewPager(tab_viewpager)
        tabLayout.setupWithViewPager(tab_viewpager)
        tab_viewpager.offscreenPageLimit = 3
    }

    private fun setupViewPager(viewpager: ViewPager) {
        val adapter = ViewPagerAdapter(supportFragmentManager)
        adapter.addFragment(liveEventsFragment, LiveBroadcastConstants.LIVE)
        adapter.addFragment(upcomingEventsFragment, LiveBroadcastConstants.UPCOMING)
        adapter.addFragment(pastEventsFragment, LiveBroadcastConstants.PAST)
        viewpager.adapter = adapter
    }


    class ViewPagerAdapter(supportFragmentManager: FragmentManager) :
        FragmentPagerAdapter(supportFragmentManager) {

        private var fragmentList1: ArrayList<Fragment> = ArrayList()
        private var fragmentTitleList1: ArrayList<String> = ArrayList()

        override fun getItem(position: Int): Fragment {
            return fragmentList1[position]
        }

        @Nullable
        override fun getPageTitle(position: Int): CharSequence {
            return fragmentTitleList1[position]
        }

        override fun getCount(): Int {
            return fragmentList1.size
        }

        fun addFragment(fragment: Fragment, title: String) {
            fragmentList1.add(fragment)
            fragmentTitleList1.add(title)
        }
    }

}
```

```
import android.content.Context
import android.os.Bundle
import android.util.Log
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import androidx.recyclerview.widget.LinearLayoutManager
import com.google.gson.Gson
import com.livebroadcasterapi.LiveBroadcast
import com.livebroadcasterapi.LiveBroadcastConstants
import com.livebroadcasterapi.model.BroadcastItemResponse
import com.livebroadcasterapi.model.LiveBroadcastError
import com.livebroadcasterapi.model.LiveBroadcastListQueryBuilder
import com.livebroadcasterapi.model.messageModel.Message
import com.livebroadcasterapi.network.api.LiveBroadcastApi
import com.livebroadcasterapi.network.mqtt.LiveBroadcasterEventStatusHandler
import com.livebroadcasterapi.network.response.CompletionHandler
import com.livebroadcasterui.R
import com.livebroadcasterui.Utils
import com.livebroadcasterui.home.adapters.EventsBroadCastListingAdapter
import kotlinx.android.synthetic.main.fragment_live_events.*

class LiveEventsFragment : Fragment(), EventsBroadCastListingAdapter.IRecyclerViewClickListener ,
    LiveBroadcasterEventStatusHandler {

    private lateinit var mContext :Context
    private val lscApi: LiveBroadcastApi by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }

    override fun onAttach(context: Context) {
        super.onAttach(context)
        mContext = context
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        return inflater.inflate(R.layout.fragment_live_events, container, false)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        initRecyclerView()
        LiveBroadcast.getInstance().addEventStatusHandler(this)
    }

    override fun onResume() {
        super.onResume()
        callLiveBroadcastApi()
    }

    private fun initRecyclerView() {
        rvLiveEventsRecyclerview.layoutManager = LinearLayoutManager(mContext)
        rvLiveEventsRecyclerview.adapter = eventsBroadCastListingAdapter
    }

    fun callLiveBroadcastApi() {
        val progress = Utils.progressDialog(mContext)
        progress.show()

        val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
            .setLimit(50)
            .setSkip(0)
            .setStatus(LiveBroadcastConstants.LIVE)
            .setSort(LiveBroadcastConstants.DESC)
            .build()

        lscApi.getBroadcasts(
           liveBroadcastListQueryBuilder,
            object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                   
                }

                override fun onError(error: LiveBroadcastError?) {
                  
                }
            })
    }

    override fun onClick(position: Int, buttonClicked: String, eventStartTime: String) {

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

    companion object{
        private val TAG = LiveEventsFragment::class.qualifiedName
    }

}
```

```
import android.content.Context
import android.os.Bundle
import android.util.Log
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import androidx.recyclerview.widget.LinearLayoutManager
import com.google.gson.Gson
import com.livebroadcasterapi.LiveBroadcast
import com.livebroadcasterapi.LiveBroadcastConstants
import com.livebroadcasterapi.model.BroadcastItemResponse
import com.livebroadcasterapi.model.LiveBroadcastError
import com.livebroadcasterapi.model.LiveBroadcastListQueryBuilder
import com.livebroadcasterapi.model.messageModel.Message
import com.livebroadcasterapi.network.api.LiveBroadcastApi
import com.livebroadcasterapi.network.mqtt.LiveBroadcasterEventStatusHandler
import com.livebroadcasterapi.network.response.CompletionHandler
import com.livebroadcasterui.R
import com.livebroadcasterui.Utils
import com.livebroadcasterui.home.adapters.EventsBroadCastListingAdapter
import kotlinx.android.synthetic.main.fragment_upcoming_events.*

class UpcomingEventsFragment : Fragment(), EventsBroadCastListingAdapter.IRecyclerViewClickListener ,
    LiveBroadcasterEventStatusHandler {

    private lateinit var mContext :Context
    private val lscApi: LiveBroadcastApi by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }

    override fun onAttach(context: Context) {
        super.onAttach(context)
        mContext = context
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        return inflater.inflate(R.layout.fragment_upcoming_events, container, false)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        initRecyclerView()
        LiveBroadcast.getInstance().addEventStatusHandler(this)
    }

    override fun onResume() {
        super.onResume()
        callUpcomingBroadcastApi()
    }

    private fun initRecyclerView() {
        rvUpcomingEventsRecyclerview.layoutManager = LinearLayoutManager(mContext)
        rvUpcomingEventsRecyclerview.adapter = eventsBroadCastListingAdapter
    }

    fun callUpcomingBroadcastApi() {
        val progress = Utils.progressDialog(mContext)
        progress.show()

        val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
            .setLimit(50)
            .setSkip(0)
            .setStatus(LiveBroadcastConstants.UPCOMING)
            .setSort(LiveBroadcastConstants.DESC)
            .build()

        lscApi.getBroadcasts(
           liveBroadcastListQueryBuilder,
            object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                   
                }

                override fun onError(error: LiveBroadcastError?) {
                  
                }
            })
    }

    override fun onClick(position: Int, buttonClicked: String, eventStartTime: String) {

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

    companion object{
        private val TAG = UpcomingEventsFragment::class.qualifiedName
    }

}
```

```
import android.content.Context
import android.os.Bundle
import android.util.Log
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import androidx.recyclerview.widget.LinearLayoutManager
import com.google.gson.Gson
import com.livebroadcasterapi.LiveBroadcast
import com.livebroadcasterapi.LiveBroadcastConstants
import com.livebroadcasterapi.model.BroadcastItemResponse
import com.livebroadcasterapi.model.LiveBroadcastError
import com.livebroadcasterapi.model.LiveBroadcastListQueryBuilder
import com.livebroadcasterapi.model.messageModel.Message
import com.livebroadcasterapi.network.api.LiveBroadcastApi
import com.livebroadcasterapi.network.mqtt.LiveBroadcasterEventStatusHandler
import com.livebroadcasterapi.network.response.CompletionHandler
import com.livebroadcasterui.R
import com.livebroadcasterui.Utils
import com.livebroadcasterui.home.adapters.EventsBroadCastListingAdapter
import kotlinx.android.synthetic.main.fragment_upcoming_events.*

class PastEventsFragment : Fragment(), EventsBroadCastListingAdapter.IRecyclerViewClickListener ,
    LiveBroadcasterEventStatusHandler {

    private lateinit var mContext :Context
    private val lscApi: LiveBroadcastApi by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }

    override fun onAttach(context: Context) {
        super.onAttach(context)
        mContext = context
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        return inflater.inflate(R.layout.fragment_upcoming_events, container, false)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        initRecyclerView()
        LiveBroadcast.getInstance().addEventStatusHandler(this)
    }

    override fun onResume() {
        super.onResume()
        callCompletedBroadcastApi()
    }

    private fun initRecyclerView() {
        rvPastEventsRecyclerview.layoutManager = LinearLayoutManager(mContext)
        rvPastEventsRecyclerview.adapter = eventsBroadCastListingAdapter
    }

    fun callCompletedBroadcastApi() {
        val progress = Utils.progressDialog(mContext)
        progress.show()

        val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
            .setLimit(50)
            .setSkip(0)
            .setStatus(LiveBroadcastConstants.COMPLETED)
            .setSort(LiveBroadcastConstants.DESC)
            .build()

        lscApi.getBroadcasts(
           liveBroadcastListQueryBuilder,
            object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                   
                }

                override fun onError(error: LiveBroadcastError?) {
                  
                }
            })
    }

    override fun onClick(position: Int, buttonClicked: String, eventStartTime: String) {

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

    companion object{
        private val TAG = PastEventsFragment::class.qualifiedName
    }

}
```