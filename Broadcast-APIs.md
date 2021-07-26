---
id: lsc-android-sdk-broadcast-api-references
title: Broadcast APIs
sidebar_label: Broadcast APIs
---

This Section contains all Broadcast related APIs

## Start Watching

Start watching a broadcast.

**Function**

```
apiClient.startWatchingBroadcast(broadCastId,object :CompletionHandler<ResponseBody,LiveBroadcastError>{}
```

**Request Example**
```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
     
     val broadCastId = ""
        apiClient.startWatchingBroadcast(broadCastId,object :CompletionHandler<ResponseBody,LiveBroadcastError>{
            override fun onSuccess(result: ResponseBody) {
                Log.e(TAG, "onSuccess: $result" )
            }

            override fun onError(error: LiveBroadcastError?) {
                Log.e(TAG, "errorMessage: ${error?.error?.message}")
            }
        })
```

**Completion Handler**
* `success`: `ResponseBody` if API Successful
* `error`: `LiveBroadcastError` object for failed API call


## Start Watching Broadcast Conversation

Join Broadcast Conversation to send chat messages.

**Function**

```
 apiClient.startWatchingConversation(conversationId,object :CompletionHandler<ResponseBody,LiveBroadcastError>{
```

**Request Example**
```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
     
     val conversationId = ""
        apiClient.startWatchingConversation(conversationId,object :CompletionHandler<RequestResponse,LiveBroadcastError>{
            override fun onSuccess(result: RequestResponse) {
               //Handle success result
            }

            override fun onError(error: LiveBroadcastError?) {
               //Handle failure result
            }
        })
```

**Completion Handler**
* `success`: `ResponseBody` if API Successful
* `error`: `LiveBroadcastError` object for failed API call


## Stop Watching

Stop watching a broadcast.

**Function**

```
 apiClient.stopWatchingBroadcast(broadCastId,object : CompletionHandler<ResponseBody,LiveBroadcastError>{}
```

**Request Example**
```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
     
     val broadCastId = ""
        apiClient.stopWatchingBroadcast(broadCastId,object :CompletionHandler<RequestResponse,LiveBroadcastError>{
            override fun onSuccess(result: RequestResponse) {
               //Handle success result
            }

            override fun onError(error: LiveBroadcastError?) {
               //Handle failure result
            }
        })
```

**Completion Handler**
* `success`: `ResponseBody` if API Successful
* `error`: `LiveBroadcastError` object for failed API call


## Stop Watching Broadcast Conversation

Leave Broadcast Conversation to send chat messages.

**Function**

```
 apiClient.stopWatchingConversation(conversationId,object : CompletionHandler<RequestResponse,LiveBroadcastError>{}
```

**Request Example**
```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
     
     val conversationId = ""
         apiClient.stopWatchingConversation(conversationId,object : CompletionHandler<RequestResponse,LiveBroadcastError>{
            override fun onSuccess(result: RequestResponse) {
               //Handle success result
            }

            override fun onError(error: LiveBroadcastError?) {
               //Handle failure result
            }
        })
```

**Completion Handler**
* `success`: `ResponseBody` if API Successful
* `error`: `LiveBroadcastError` object for failed API call


## Add Reaction

Add a reaction to Live Broadcast

**Function**

```
   apiClient.addReaction(broadCastId,reaction,object : CompletionHandler<ResponseBody,LiveBroadcastError>{}
```

**Function Parameters**
| Name | Type | Required | Description | 
| ---- | ---- | ---- | ---- |
| broadCastId | `String` | Yes | Specific id of the broadcast  |
| reaction | `String` | Yes | Reaction Type. For e.g "heart" |

**Request Example**
```
val reaction = "heart"
val broadCastId = "fgff4543kgdflgdf6854ggf"
        apiClient.addReaction(broadCastId,reaction,object : CompletionHandler<ResponseBody,LiveBroadcastError>{
            override fun onSuccess(result: ResponseBody) {
              //Handle success result
            }

            override fun onError(error: LiveBroadcastError?) {
              //Handle failure result
            }
        })
```

**Completion Handler**
* `success`: `ResponseBody` if API Successful
* `error`: `LiveBroadcastError` object for failed API call


## Send Chat Message

Send a chat Message in Live Broadcast

**Function**

```
apiClient.sendMessage(commentData,object : CompletionHandler<ResponseBody,LiveBroadcastError>{}
```

**Function Parameters**
| Name | Type | Required | Description | 
| ---- | ---- | ---- | ---- |
| message | `String` | Yes | Text message to be send. |
| conversationId | `String` | Yes | Conversation id of the broadcast in which message is to be send. |
| type | `String` | Yes | Text message type to be set normal. |


**Request Example**

```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
    val conversationId = ""
        val commentData = MessageCommentData()
        commentData.body = message
        commentData.conversationId = conversationId
        commentData.type = "normal"
        apiClient.sendMessage(commentData,object : CompletionHandler<ResponseBody,LiveBroadcastError>{
            override fun onSuccess(result: ResponseBody) {
               //Handle success result
            }

            override fun onError(error: LiveBroadcastError?) {
                //Handle failure result
            }
        })
```

**Completion Handler**
* `message`: `ResponseBody?` object if API Successful else nil
* `error`: `LiveBroadcastError` object for failed API call else nil


## Load Chat Messages

Load messages from Broadcast conversation

**Function**

```
   apiClient.getMessages(conversationId,object : CompletionHandler<List<MessageListResponse>,LiveBroadcastError>{}
```

**Function Parameters**
| Name | Type | Required | Description | 
| ---- | ---- | ---- | ---- |
| conversationId | `String` | Yes | Conversation Id of broadcast to fetch Messages |

**Request Example**

```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
    val conversationId = ""
        apiClient.getMessages(conversationId,object : CompletionHandler<List<MessageListResponse>,LiveBroadcastError>{
            override fun onSuccess(result: List<MessageListResponse>) {
              //Handle success result
            }

            override fun onError(error: LiveBroadcastError?) {
                 //Handle error result
            }
        })
```

**Completion Handler**
* `messages`: `List<MessageListResponse?` array if API Successful else nil
* `error`: `LiveBroadcastError` object for failed API call else nil


## Load Broadcast Products

Load Broadcast Products.

**Function**

```
apiClient.getProducts(LiveBroadcast.getInstance().getStoreUrl().toString(),productsIdsCommaSeparated,object : CompletionHandler<ProductItemsResponse,LiveBroadcastError>{}
```

**Request Examples**

```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }

       val productsIdsCommaSeparated: String = productsIds.let { productsId ->
       var id = ""
            productsId?.forEach { productIds ->
                id = if (id.isBlank()) {
                    id.plus(productIds)
                } else {
                    id.plus(",$productIds")
                }
            }
            id
        }


        if(!TextUtils.isEmpty(productsIdsCommaSeparated)){
            apiClient.getProducts(LiveBroadcast.getInstance().getStoreUrl().toString(),productsIdsCommaSeparated,object : 
            CompletionHandler<ProductItemsResponse,LiveBroadcastError>{
                override fun onSuccess(result: ProductItemsResponse) {
                     //Handle success result
                }

                override fun onError(error: LiveBroadcastError?) {
                  //Handle error result
                }

            })
        }
```

**Completion Handler**
* `products`: `[ProductItemsResponse]?` array if API Successful 
* `error`: `LiveBroadcastError` objcet for failed API call


## Subscribe Broadcast Events

Subscribe a Broadcast real time events

**Function**

```
public fun subscribeAllTopics(item)
```

**Request Example**

```
   val item = BroadcastItemResponse()
   LiveBroadcast.getInstance().subscribeAllTopics(item)
```

## UnSubscribe Broadcast Events

UnSubscribe a Broadcast real time events

**Function**

```
public fun unSubscribeAllTopics(item)
```

**Request Example**

```
 val item = BroadcastItemResponse()
 LiveBroadcast.getInstance().unSubscribeAllTopics(item)
```