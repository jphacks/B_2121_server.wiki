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

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Not found  |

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

### /user

#### POST
##### Summary:

Create a new user

##### Responses

| Code | Description |
| ---- | ----------- |
| 201 | Created |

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
| description | string |  | No |
| location | [location](#location) |  | No |

#### createCommunityRequest

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| createCommunityRequest | object |  |  |

#### restaurant

Restaurant

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | [long](#long) |  | Yes |
| name | string |  | Yes |
| location | [location](#location) |  | Yes |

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

#### authVender

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| authVender | string |  |  |

#### authInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| vender | [authVender](#authvender) |  | Yes |
| token | string |  | Yes |

#### createUserRequest

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string |  | Yes |
| vender | [authVender](#authvender) |  | Yes |