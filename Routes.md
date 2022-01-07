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