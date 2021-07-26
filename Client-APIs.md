---
id: lsc-android-sdk-Client-APIs
title: Client APIs
sidebar_label: Client APIs
---

This section contains Client APIs

## Get Broadcasts List

Retrieves Broadcast List

**Function**
```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
  
    apiClient.getBroadcasts(liveBroadcastListQueryBuilder, object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                   //Handle success response
                  
                }

                override fun onError(error: LiveBroadcastError?) {
                   //Handle failure response
                }
            })
```

**Function Params**
| Name | Type | Required | Description |
| ---- | ---- | ---- | ---- |
|queryBuilder | `LiveBroadcastListQueryBuilder` | Yes | Query Builder to generate parameters to call Api |

**LBBroadCastsListQueryBuilder** variables
| Name | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| ids | `[String]?` | No | Specifies string array of broadcast IDs to retrieve. |
| status | `String?` | No | Specifies status of Broadcasts to retrieve. Possible values are `upcoming`, `live`, `completed` |
| limit | `Int?` | No | Specifies the number of results to return. | 
| skip | `Int?` | No | Specifies the number of results you want to skip from the beginning. (Useful in Pagination) |
| sort | `String?` | No | Specifies the sorting criteria on the basis of broadcast creation date for the returned results. Allowed values are .ASC and .DESC. |
| recording | `Boolean?` | No |Filter broadcasts on the basis of recorded video. true to include only those broadcasts who have recorded video. false to include only those broadcasts who have no recorded video. nil will include both |

**Note: If you don't assign any Params then you will get default results from API Request.**

**Request Example**
```
// Live Broadcasts

     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
      val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
        liveBroadcastListQueryBuilder.setLimit(30)
        liveBroadcastListQueryBuilder.setSkip(0)
        liveBroadcastListQueryBuilder.setStatus(LiveBroadcastConstants.LIVE)
        liveBroadcastListQueryBuilder.setSort("DESC")
        liveBroadcastListQueryBuilder.build()
  
    apiClient.getBroadcasts(liveBroadcastListQueryBuilder, object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                   //Handle success response
                  
                }

                override fun onError(error: LiveBroadcastError?) {
                   //Handle failure response
                }
            })

// Upcoming Broadcasts

     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
      val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
        liveBroadcastListQueryBuilder.setLimit(30)
        liveBroadcastListQueryBuilder.setSkip(0)
        liveBroadcastListQueryBuilder.setStatus(LiveBroadcastConstants.UPCOMING)
        liveBroadcastListQueryBuilder.setSort("ASC")
        liveBroadcastListQueryBuilder.build()
  
    apiClient.getBroadcasts(liveBroadcastListQueryBuilder, object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                   //Handle success response
                  
                }

                override fun onError(error: LiveBroadcastError?) {
                   //Handle failure response
                }
            })

// Past Broadcasts

     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
      val liveBroadcastListQueryBuilder = LiveBroadcastListQueryBuilder.Builder()
        liveBroadcastListQueryBuilder.setLimit(30)
        liveBroadcastListQueryBuilder.setSkip(0)
        liveBroadcastListQueryBuilder.setStatus(LiveBroadcastConstants.COMPLETED)
        liveBroadcastListQueryBuilder.setSort("DESC")
        liveBroadcastListQueryBuilder.build()
  
    apiClient.getBroadcasts(liveBroadcastListQueryBuilder, object : CompletionHandler<List<BroadcastItemResponse>,LiveBroadcastError> {
                override fun onSuccess(result: List<BroadcastItemResponse>) {
                   //Handle success response
                  
                }

                override fun onError(error: LiveBroadcastError?) {
                   //Handle failure response
                }
            })

```

**Completion Handler**
* `broadcasts`: `[BroadcastItemResponse]` array if successful api response
* `error`: `LiveBroadcastError` object for failed api response


## Get Broadcast with id

Retrieves information about a specific broadcast.

**Function**

```
apiClient.getBroadcastDetail(broadcastId,object : CompletionHandler<BroadcastItemResponse,LiveBroadcastError> {
             }
```

**Function Parameters**
| Name | Type | Required | Description | 
| ---- | ---- | ---- | ---- |
| broadcastId | `String` | Yes | The unique ID of the broadcast. |

**Request Example**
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
```

**Completion Handler**
* `broadcast`: `BroadcastItemResponse` Object for successful API response
* `error`: `LiveBroadcastError` objcet for failed API response


## Create a guest User

Create a guest user to send Chat messages and reactions in a public broadcast

**Function**
```swift
  apiClient.createGuestUser(displayName, object : CompletionHandler<CreateUserResponse,LiveBroadcastError>{
  }
```

**Function Parameters**
| Name | Type | Required | Description | 
| ---- | ---- | ---- | ---- |
| displayName | `String` | Yes | Display Name for the guest User. |

**Request Example**
```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
     
     val displayName = "Andrew Symonds"
            apiClient.createGuestUser(displayName, object : CompletionHandler<CreateUserResponse,LiveBroadcastError>{
            override fun onSuccess(result: CreateUserResponse) {
              //Handle success response
            }

            override fun onError(error: LiveBroadcastError?) {
              //Handle error response
            }

        })
```

**Completion Handler**
* `user`: `CreateUserResponse` object for successful API Call else nil
* `error`: `LiveBroadcastError` object for failed API Call else nil


## Get User Info

Retrieves information of a user.

**Function**
```
     apiClient.getUserInfo(userId, object : CompletionHandler<LiveBroadcastUser,LiveBroadcastError>{
     }
```

**Function Params**

| Name | Type | Required | Description | 
| ---- | ---- | ---- | ---- |
| userId | `String` | Yes | The unique ID of the user whose info is required. |

**Request Example**

```
     private val apiClient:LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }
    
     
     val userId = "4923610"
            apiClient.getUserInfo(userId, object : CompletionHandler<LiveBroadcastUser,LiveBroadcastError>{
            override fun onSuccess(result: LiveBroadcastUser) {
              //Handle success response
            }

            override fun onError(error: LiveBroadcastError?) {
              //Handle error response
            }

        })
```

**Completion Handler**
* `user`: `LiveBroadcastUser` object for successful API Call else nil
* `error`: `LiveBroadcastError` object for failed API Call else nil


## Other SDK References

### Is Logout User

Check wether User is Logged in or Logged out. Return `true` for normal user and guest user. Return `false` for anonymous user.

```
val isLogout = LiveBroadcast.getInstance().isLogoutUser()
if isLogout {
    print("User is Logged Out")
} else {
    print("User is Logged In")
}
```

### Get Current User Role

Get current User Role. Will return any of these three values
* `anonymous` => Anonymous User
* `guest` => Guest User
* `user` => Normal User

```
let currentUserRole = LiveBroadcast.getInstance().getUserRole()
```