---
id: lsc-android-sdk-authentication
title: Authentication
sidebar_label: Authentication
---

This section will provide you a tutorial on how you can authenticate a user in the SDK.

## Overview

There are three type of users in LiveBroadcast SDK.

1. Anonymous User
2. Guest User
3. Normal User

### Anonymous User

Generally, When a user lands on any e-commerce store, The user is not logged in and the user keeps on browsing the platform without the login. A user when not logged in should be able to see the list of live shopping shows and watch them also. By default SDK works as `Anonymous` user.

As an anonymous user, you can perform below actions:

* See the list of upcoming, live, and completed shows.
* Watch a live show if allowed in Broadcast Object.
* Can see the chat Messages but cannot send them.
* Can see products list and add them to Cart.

### Guest User

An anonymous user is not allowed to send the messages in a live shopping show. If an anonymous user wants to send messages, the user must be changed to a guest user or normal user. Once the user is a guest user, the user is allowed to send message. A guest user can be created only using a name only which can be shown in the messages section for the messages posted by this guest user. The guest user can be created without any token or user id. Once Guest user is created, it is stored in `UserDefaults` so that you have not to create Guest User again.

As a guest user, you can perform below actions:

* All the anonymous Users actions
* Can send messages and reactions in allowed in Broadcast Object.

### Normal User

Normal user is a logged in user. You can login into SDK by two methods mentioned in next section. Normal user has full access to all features which anonymous and guest user don't have.


## Authentication

LiveBroadcast SDK provides two methods of Login / User-Authentication.

### Authentication with User ID

This is recommended method for authentication. You need to pass `userId` and `accessToken` for this method. You can create `accessToken` from your backend using Channelize.io Web APIs. [https://docs.channelize.io/platform-api-admin-access-tokens](https://docs.channelize.io/platform-api-admin-access-tokens). You should get this token in your app login API and after getting response you should authenticate LiveBroadcast SDK by passing `userId` and `accessToken`.

```
private val apiClient: LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }

val userId = "6fb661c0-d040-11eb-9e89-4179966becfa"
val token = "8Gt8HXbc6NDEMPUHD1DBQBzkUMnWuItTtTFGd1DddRyFrolMQ6Y1bypDMaixk"

   apiClient.loginWithUserId(userId,token, object : CompletionHandler<LoginResponse,LiveBroadcastError> {
            override fun onSuccess(result: LoginResponse) {
              // Handle login success response
            }

            override fun onError(error: LiveBroadcastError?) {
                Log.e(TAG, "errorMessage: ${error.message}")
            }

        })
```

### Authentication with Email and Password

This method is used when you are building stand alone app. You need email and password of the user for authentication.

```
private val apiClient: LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }

val email = "myemail@xyz.com"
val password = "12345678"
        apiClient.loginWithEmailPassword(email,password, object : CompletionHandler<LoginResponse,LiveBroadcastError> {
            override fun onSuccess(result: LoginResponse) {
              // Handle login success response
            }

            override fun onError(error: LiveBroadcastError?) {
                Log.e(TAG, "errorMessage: ${error.message}")
            }

        })
```

## Logout

To logout from SDK call `logout` method of SDK.

```
private val apiClient: LiveBroadcastApiClient by lazy {
        LiveBroadcast.getInstance().getLiveBroadcasterApiClient()
    }

 apiClient.logout(object : CompletionHandler<ResponseBody,LiveBroadcastError> {
            override fun onSuccess(result: ResponseBody) {
              // Handle logout success response
            }

            override fun onError(error: LiveBroadcastError?) {
                Log.e(TAG, "errorMessage: ${error.message}")
            }

        })
```