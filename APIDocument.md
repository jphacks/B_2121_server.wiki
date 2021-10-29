# Goyotashi
This is the API specification of goyotashi server

## Version: 0.1.0

### /community/{id}

#### GET
##### Summary:

Get a community by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

#### PUT
##### Summary:

Update community infomation

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | long |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 401 | Forbidden |
| 404 | Not found |

### /community/{id}/token

#### GET
##### Summary:

Get an invite token

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /community

#### POST
##### Summary:

Create a new community

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /community/{id}/restaurants

#### GET
##### Summary:

List restaurants in a community

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
|  |  |  | No | [pageQuery](#pagequery) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

#### POST
##### Summary:

Add a restaurant to a community

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No Content |

### /community/{id}/restaurants/{restaurant_id}

#### DELETE
##### Summary:

Remove a restrant from the specified community

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | long |
| restaurant_id | path |  | Yes | long |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No content |
| 404 | Not found Community or restraunt is not registered, or the list of the specified community does not contain the specified restaurant.  |

### /community/{id}/restaurants/{restaurant_id}/comments

#### GET
##### Summary:

Get private comments for a restaurant

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| restaurant_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found Community or restraunt is not registered, or the list of the specified community does not contain the specified restaurant.  |

#### PUT
##### Summary:

Update comment of the restaurant

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| restaurant_id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | OK |

### /community/{id}/users

#### GET
##### Summary:

List users in a community

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
|  |  |  | No | [pageQuery](#pagequery) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found  |

### /community/search

#### GET
##### Summary:

Search communities using keyword and location

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
|  |  |  | No | [pageQuery](#pagequery) |
| keyword | query |  | Yes | string |
| center_lat | query |  | No | double |
| center_lng | query |  | No | double |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /restaurant/search

#### GET
##### Summary:

Search restaurants using keyword and location

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
|  |  |  | No | [pageQuery](#pagequery) |
| keyword | query |  | Yes | string |
| center_lat | query |  | No | double |
| center_lng | query |  | No | double |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /restaurant/{id}

#### GET
##### Summary:

Get information about the speicifed restaurant.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | long |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found |

### /restaurant/{id}/other

#### GET
##### Summary:

Get other communities which have the secified in thier lists

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | [long](#long) |
| community_id | query |  | Yes | [long](#long) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /user/{id}/communities

#### GET
##### Summary:

Get communities where the specified user joins

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | [long](#long) |
|  |  |  | No | [pageQuery](#pagequery) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /user/{id}/communities/{community_id}

#### DELETE
##### Summary:

Leave a community

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | [long](#long) |
| community_id | path |  | Yes | [long](#long) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No content Successfully leaved  |
| 404 | Not Found  |

### /user

#### POST
##### Summary:

Create a new user

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | Created |

### /user/me

#### GET
##### Summary:

Get my profile in detail

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

#### PUT
##### Summary:

Update my profile

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /user/me/communities

#### POST
##### Summary:

Join a community

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | NoContent |

### /user/profile

#### POST
##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

### /user/{id}/bookmark

#### GET
##### Summary:

Get bookmarking list of the specified user

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | [long](#long) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |

#### POST
##### Summary:

Create a new bookmark

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | [long](#long) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | Created |
| 404 | User or community not found |
| 409 | This community is already bookmarked by the specified user |

### /user/{id}/bookmark/{community_id}

#### DELETE
##### Summary:

Delete bookmark from the specified user

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | [long](#long) |
| community_id | path |  | Yes | [long](#long) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 204 | No content The bookmark was deleted successfully  |
| 404 | Not Found Community or restraunt is not registered, or the list of the specified community does not contain the specified restaurant.  |

### Models


#### location

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| lat | double | latitude | Yes |
| lng | double | longitude | Yes |

#### community

Goyotashi community

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | [long](#long) |  | Yes |
| name | string |  | Yes |
| description | string |  | Yes |
| location | [location](#location) |  | Yes |
| imageUrls | [ string ] |  | Yes |
| num_user | integer |  | Yes |
| num_restaurant | integer |  | Yes |

#### getOtherCommunityResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| communities | [ [community](#community) ] |  | Yes |

#### createCommunityRequest

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string |  | Yes |
| description | string |  | Yes |
| location | [location](#location) |  | Yes |

#### restaurant

Restaurant

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | [long](#long) |  | Yes |
| name | string |  | Yes |
| location | [location](#location) |  | Yes |
| image_url | string (uri) |  | No |

#### addRestaurantRequest

Add a restaurant to a community

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| restaurant_id | [long](#long) |  | Yes |

#### user

Reperesents user

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | [long](#long) |  | Yes |
| name | string |  | Yes |
| profile_image_url | string (uri) |  | No |

#### bookmark

Represents many to many relationsip of bookmark between users and communities

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| user_id | [long](#long) |  | Yes |
| community_id | [long](#long) |  | Yes |

#### affiliation

Represents many to many relationsip of affiliations between users and communities

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| user_id | [long](#long) |  | Yes |
| community_id | [long](#long) |  | Yes |

#### comment

Private comments for a restaurant

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| community_id | [long](#long) |  | No |
| restaurant_id | [long](#long) |  | No |
| body | string |  | No |
| updated_at | dateTime | Updated date and time | No |

#### updateCommentRequest

Update private comments for a restaurant

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| body | string |  | No |

#### pageInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| begin_cursor | integer |  | No |
| end_cursor | integer |  | No |
| has_previous | boolean |  | No |
| has_next | boolean |  | No |

#### long

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| long | integer |  |  |

#### authVendor

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| authVendor | string |  |  |

#### authInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| vendor | [authVendor](#authvendor) |  | Yes |
| token | string |  | Yes |

#### createUserRequest

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string |  | Yes |
| vendor | [authVendor](#authvendor) |  | Yes |

#### userDetail

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| userDetail |  |  |  |

#### createUserResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| user | [user](#user) |  | Yes |
| auth_info | [authInfo](#authinfo) |  | Yes |

#### uploadImageProfileResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| imageUrl | string |  | Yes |

#### listCommunityUsersResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| listCommunityUsersResponse |  |  |  |

#### searchCommunityResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| searchCommunityResponse |  |  |  |

#### listUserCommunityResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| listUserCommunityResponse |  |  |  |

#### listCommunityRestaurantsResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| listCommunityRestaurantsResponse |  |  |  |

#### searchRestaurantResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| searchRestaurantResponse |  |  |  |

#### listUserBookmarkResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| listUserBookmarkResponse |  |  |  |

#### joinCommunityRequest

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| invite_token | string |  | Yes |

#### getCommunityIdTokenResponse

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| invite_token | string |  | Yes |
| expires_in | integer | Token dulation (seconds) | Yes |

#### putUserMeRequest

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string |  | No |