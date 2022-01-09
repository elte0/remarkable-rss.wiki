# /api/user
## POST

**Description:** Create a new user

**Endpoint:** `POST /api/user`

**Authorization:** None

**Params:** None

**Body:**
```js
{
  username: string // "janedoe"
  password: string // "mypassword"
}
```

**Returns:**

* Success
  * **Status:** `201`
  * **Cookie:** `{token: string}`
  * **Body:** `{success: true}`
* Bad Request
  * **Status:** `400`
  * **Body:** `{success: false}`
* User already exists
  * **Status:** `409`
  * **Body:** `{success: true}`

## GET

**Description:** Get current user

**Endpoint:** `GET /api/user`

**Authorization:** Bearer Token

**Params:** None

**Body:** None

**Returns:**

* Success
  * **Status:** `200`
  * **Body:**

        {
            success: true,
            user: {
                username: string // "janedoe"
                hasDeviceToken: boolean
                feeds: {
                    title: string,
                    url: string,
                }[]
            }
        }

* Unauthorized
  * **Status:** `401`
  * **Body:** `{success: false}`
* User doesn't exist
  * **Status:** `404`
  * **Body:** `{success: false}`

## /login
### POST

**Description:** Login an existing user.

**Endpoint:** `POST /api/user/login`

**Authorization:** None

**Params:** None

**Body:**
```js
{
  username: string // "janedoe"
  password: string // "mypassword"
} 
```

**Returns:**

* Success
  * **Status:** `200`
  * **Cookie:** `{token: string}`
  * **Body:** `{success: true}`
* Bad Request
  * **Status:** `400`
  * **Body:** `{success: false}`
* Wrong password
  * **Status:** `401`
  * **Body:** `{success: false}`
* User doesn't exist
  * **Status:** `404`
  * **Body:** `{success: false}`

## /logout
### POST

**Description:** Logout user.

**Endpoint:** `POST /api/user/logout`

**Authorization:** None

**Params:** None

**Body:** None

**Returns:**

* Success
  * **Status:** `200`
  * **Cookie:** `{token: "deleted", expires: Date(0)}`
  * **Body:** `{success: true}`

## /device_token
### POST

**Description:** Create a connection to the reMarkable Cloud.

- Receives a reMarkable one-time code
- Requests a device token from the reMarkable Cloud
- Saves the device token to the database
- Creates a directory in the reMarkable Cloud `remarkable-rss`

**Endpoint:** `POST /api/user/device_token`

**Authorization:** Bearer Token

**Params:** None

**Body:**

```
{
  oneTimeCode: String
}
```

**Returns:**

* Success
  * **Status:** `201`
  * **Body:** `{success: true}`
* Bad Request (Invalid one-time code)
  * **Status:** `400`
  * **Body:** `{success: false}`
* Server Error (e.g. communication with rM cloud failed)
  * **Status:** `500`
  * **Body:** `{success: false}`

## /feed

### POST

**Description:** Create a new feed

**Endpoint:** `POST /api/user/feed`

**Authorization:** Bearer Token

**Params:** None

**Body:**
```js
{
  url: string // "https://www.spiegel.de/politik/index.rss"
}
```

**Returns:**

* Success
  * **Status:** `201`
  * **Body:** `{success: true}`
* Bad Request
  * **Status:** `400`
  * **Body:** `{success: false}`
* Feed already exists
  * **Status:** `409`
  * **Body:** `{success: true}`

### GET

**Description:** Get current user's feeds.
**Endpoint:** `GET /api/user/feed`

**Authorization:** Bearer Token

**Params:** None

**Body:** None

**Returns:**

* Success
  * **Status:** `200`
  * **Body:** 

        {
          "success": true,
          "feeds": [
            {
              "url": "https://www.spiegel.de/politik/index.rss",
              "title": "DER SPIEGEL - Politik",
            },
            ...
          ]
        }

* Unauthorized
  * **Status:** `401`
  * **Body:** `{success: false}`

### DELETE

**Description:** Deletes a single feed.
**Endpoint:** `DELETE /api/user/feed/:id`

**Authorization:** Bearer Token

**Params:** None

**Body:** None

**Returns:**

* Success
  * **Status:** `200`
  * **Body:** `{"success": true}`
* Unauthorized
  * **Status:** `401`
  * **Body:** `{success: false}`
* Feed does not exist
  * **Status:** `404`
  * **Body:** `{success: false}`
  