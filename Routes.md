# /api/user
## post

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
  * **Body:** `{token: string}`
* Bad Request
  * **Status:** `400`
  * **Body:** None
* User already exists
  * **Status:** `409`
  * **Body:** None

## get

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
            username: string // "janedoe"
            hasDeviceToken: boolean
            feeds: {
              title: string,
              url: string,
            }[]
          }

* Unauthorized
  * **Status:** `401`
  * **Body:** None
* User doesn't exist
  * **Status:** `404`
  * **Body:** None