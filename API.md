<!-- Generator: Widdershins v4.0.1 -->

<h1 id="leaderboardbackend">LeaderboardBackend v1</h1>

<h1 id="leaderboardbackend-bans">Bans</h1>

## get\__api_Bans_leaderboard_{leaderboardId}

`GET /api/Bans/leaderboard/{leaderboardId}`

_Gets all Bans associated with a Leaderboard ID._

<h3 id="get__api_bans_leaderboard_{leaderboardid}-parameters">Parameters</h3>

| Name          | In   | Type           | Required | Description                                                |
| ------------- | ---- | -------------- | -------- | ---------------------------------------------------------- |
| leaderboardId | path | integer(int64) | true     | The ID of the `Leaderboard` whose `Ban`s should be listed. |

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "createdAt": {},
    "deletedAt": {},
    "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
    "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
    "leaderboardId": 0,
    "reason": "string"
  }
]
```

<h3 id="get__api_bans_leaderboard_{leaderboardid}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                                           | Schema                                  |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The list of `Ban`s was retrieved successfully. The result can be an empty collection. | Inline                                  |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                                                           | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Leaderboard` with the requested ID could be found.                                | [ProblemDetails](#schemaproblemdetails) |

<h3 id="get__api_bans_leaderboard_{leaderboardid}-responseschema">Response Schema</h3>

Status Code **200**

| Name            | Type                      | Required | Restrictions | Description                                                                                           |
| --------------- | ------------------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------- |
| _anonymous_     | [[Ban](#schemaban)]       | false    | none         | [Represents a site-scoped or `Leaderboard`-scoped `Ban` tied to a `User`.]                            |
| » id            | integer(int64)            | false    | none         | The unique identifier of the `Ban`.<br /><br>Generated on creation.                                   |
| » createdAt     | [Instant](#schemainstant) | true     | none         | none                                                                                                  |
| » deletedAt     | [Instant](#schemainstant) | false    | none         | none                                                                                                  |
| » banningUserId | string(uuid)¦null         | false    | none         | The ID of the `User` who issued the `Ban`.<br /><br>Must be a _Moderator_ or _Administrator_.         |
| » bannedUserId  | string(uuid)              | true     | none         | The ID of the `User` who received the `Ban`.                                                          |
| » leaderboardId | integer(int64)¦null       | false    | none         | ID of the `Leaderboard` the `Ban` belongs to.<br /><br>If this value is null, the `Ban` is site-wide. |
| » reason        | string                    | true     | none         | The reason for the issued `Ban`.<br /><br>Must not be null.                                           |

<aside class="success">
This operation does not require authentication
</aside>

## get\__api_Bans_leaderboard_{bannedUserId}

`GET /api/Bans/leaderboard/{bannedUserId}`

_Gets all Bans associated with a User ID._

<h3 id="get__api_bans_leaderboard_{banneduserid}-parameters">Parameters</h3>

| Name         | In   | Type         | Required | Description                                         |
| ------------ | ---- | ------------ | -------- | --------------------------------------------------- |
| bannedUserId | path | string(uuid) | true     | The ID of the `User` whose `Ban`s should be listed. |

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "createdAt": {},
    "deletedAt": {},
    "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
    "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
    "leaderboardId": 0,
    "reason": "string"
  }
]
```

<h3 id="get__api_bans_leaderboard_{banneduserid}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                                           | Schema                                  |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The list of `Ban`s was retrieved successfully. The result can be an empty collection. | Inline                                  |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                                                           | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `User` with the requested ID could be found.                                       | [ProblemDetails](#schemaproblemdetails) |

<h3 id="get__api_bans_leaderboard_{banneduserid}-responseschema">Response Schema</h3>

Status Code **200**

| Name            | Type                      | Required | Restrictions | Description                                                                                           |
| --------------- | ------------------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------- |
| _anonymous_     | [[Ban](#schemaban)]       | false    | none         | [Represents a site-scoped or `Leaderboard`-scoped `Ban` tied to a `User`.]                            |
| » id            | integer(int64)            | false    | none         | The unique identifier of the `Ban`.<br /><br>Generated on creation.                                   |
| » createdAt     | [Instant](#schemainstant) | true     | none         | none                                                                                                  |
| » deletedAt     | [Instant](#schemainstant) | false    | none         | none                                                                                                  |
| » banningUserId | string(uuid)¦null         | false    | none         | The ID of the `User` who issued the `Ban`.<br /><br>Must be a _Moderator_ or _Administrator_.         |
| » bannedUserId  | string(uuid)              | true     | none         | The ID of the `User` who received the `Ban`.                                                          |
| » leaderboardId | integer(int64)¦null       | false    | none         | ID of the `Leaderboard` the `Ban` belongs to.<br /><br>If this value is null, the `Ban` is site-wide. |
| » reason        | string                    | true     | none         | The reason for the issued `Ban`.<br /><br>Must not be null.                                           |

<aside class="success">
This operation does not require authentication
</aside>

## get\__api_Bans_{id}

`GET /api/Bans/{id}`

_Gets a Ban by its ID._

<h3 id="get__api_bans_{id}-parameters">Parameters</h3>

| Name | In   | Type           | Required | Description                                    |
| ---- | ---- | -------------- | -------- | ---------------------------------------------- |
| id   | path | integer(int64) | true     | The ID of the `Ban` which should be retrieved. |

> Example responses

> 200 Response

```json
{
  "id": 0,
  "createdAt": {},
  "deletedAt": {},
  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
  "leaderboardId": 0,
  "reason": "string"
}
```

<h3 id="get__api_bans_{id}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                    | Schema                                  |
| ------ | ---------------------------------------------------------------- | ---------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `Ban` was found and returned successfully. | [Ban](#schemaban)                       |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                    | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                   | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                      | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Ban` with the requested ID could be found. | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## delete\__api_Bans_{id}

`DELETE /api/Bans/{id}`

_Lifts a Leaderboard-scoped or site-scoped Ban.
This request is restricted to Administrators._

<h3 id="delete__api_bans_{id}-parameters">Parameters</h3>

| Name | In   | Type           | Required | Description                    |
| ---- | ---- | -------------- | -------- | ------------------------------ |
| id   | path | integer(int64) | true     | The ID of the `Ban` to remove. |

> Example responses

> 400 Response

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "property1": null,
  "property2": null
}
```

<h3 id="delete__api_bans_{id}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                           | Schema                                  |
| ------ | ---------------------------------------------------------------- | ----------------------------------------------------- | --------------------------------------- |
| 204    | [No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)  | The `Ban` was removed successfully.                   | None                                    |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                           | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | The requesting `User` is not logged-in.               | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | The requesting `User` is unauthorized to lift `Ban`s. | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Ban` with the requested ID could be found.        | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Bans

`POST /api/Bans`

_Issues a site-scoped Ban.
This request is restricted to Administrators._

> Body parameter

```json
{
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "reason": "Abusive or hateful conduct."
}
```

<h3 id="post__api_bans-parameters">Parameters</h3>

| Name | In   | Type                                                | Required | Description                                                         |
| ---- | ---- | --------------------------------------------------- | -------- | ------------------------------------------------------------------- |
| body | body | [CreateSiteBanRequest](#schemacreatesitebanrequest) | false    | The `CreateSiteBanRequest` instance from which to create the `Ban`. |

> Example responses

> 201 Response

```json
{
  "id": 0,
  "createdAt": {},
  "deletedAt": {},
  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
  "leaderboardId": 0,
  "reason": "string"
}
```

<h3 id="post__api_bans-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                                     | Schema                                  |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------- |
| 201    | [Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)     | The `Ban` was created and returned successfully.                                | [Ban](#schemaban)                       |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | The request was malformed.                                                      | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | The requesting `User` is unauthorized to issue site-scoped `Ban`s.              | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | The `User` to be banned was also an Administrator. This operation is forbidden. | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | The `User` to be banned was not found.                                          | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Bans_leaderboard

`POST /api/Bans/leaderboard`

_Issues a Leaderboard-scoped Ban.
This request is restricted to Moderators and Administrators._

> Body parameter

```json
{
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "reason": "Abusive or hateful conduct.",
  "leaderboardId": 0
}
```

<h3 id="post__api_bans_leaderboard-parameters">Parameters</h3>

| Name | In   | Type                                                              | Required | Description                                                                |
| ---- | ---- | ----------------------------------------------------------------- | -------- | -------------------------------------------------------------------------- |
| body | body | [CreateLeaderboardBanRequest](#schemacreateleaderboardbanrequest) | false    | The `CreateLeaderboardBanRequest` instance from which to create the `Ban`. |

> Example responses

> 201 Response

```json
{
  "id": 0,
  "createdAt": {},
  "deletedAt": {},
  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
  "leaderboardId": 0,
  "reason": "string"
}
```

<h3 id="post__api_bans_leaderboard-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                                     | Schema                                  |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------- |
| 201    | [Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)     | The `Ban` was created and returned successfully.                                | [Ban](#schemaban)                       |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | The request was malformed.                                                      | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | The requesting `User` is unauthorized to issue `Leaderboard`-scoped `Ban`s.     | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | The `User` to be banned was also an Administrator. This operation is forbidden. | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | The `User` to be banned was not found.                                          | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## delete\__api_Bans_{id}_leaderboards_{leaderboardId}

`DELETE /api/Bans/{id}/leaderboards/{leaderboardId}`

_Lift a Leaderboard-scoped Ban.
This request is restricted to Moderators and Administrators._

<h3 id="delete__api_bans_{id}_leaderboards_{leaderboardid}-parameters">Parameters</h3>

| Name          | In   | Type           | Required | Description                                         |
| ------------- | ---- | -------------- | -------- | --------------------------------------------------- |
| id            | path | integer(int64) | true     | The ID of the `Ban` to remove.                      |
| leaderboardId | path | integer(int64) | true     | The ID of the `Leaderboard` the `Ban` is scoped to. |

> Example responses

> 400 Response

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "property1": null,
  "property2": null
}
```

<h3 id="delete__api_bans_{id}_leaderboards_{leaderboardid}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                           | Schema                                  |
| ------ | ---------------------------------------------------------------- | ----------------------------------------------------- | --------------------------------------- |
| 204    | [No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)  | The `Ban` was removed successfully.                   | None                                    |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                           | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | The requesting `User` is not logged-in.               | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | The requesting `User` is unauthorized to lift `Ban`s. | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Ban` with the requested ID could be found.        | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="leaderboardbackend-categories">Categories</h1>

## get\__api_Categories_{id}

`GET /api/Categories/{id}`

_Gets a Category by its ID._

<h3 id="get__api_categories_{id}-parameters">Parameters</h3>

| Name | In   | Type           | Required | Description                                         |
| ---- | ---- | -------------- | -------- | --------------------------------------------------- |
| id   | path | integer(int64) | true     | The ID of the `Category` which should be retrieved. |

> Example responses

> 200 Response

```json
{
  "id": 0,
  "leaderboardId": 0,
  "name": "Foo Bar Baz%",
  "slug": "foo-bar-baz",
  "rules": "Video proof is required.",
  "playersMin": 0,
  "playersMax": 0
}
```

<h3 id="get__api_categories_{id}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                         | Schema                                  |
| ------ | ---------------------------------------------------------------- | --------------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `Category` was found and returned successfully. | [Category](#schemacategory)             |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                         | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                        | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                           | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Category` with the requested ID could be found. | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Categories

`POST /api/Categories`

_Creates a new Category.
This request is restricted to Moderators._

> Body parameter

```json
{
  "name": "Foo Bar Baz%",
  "slug": "foo-bar-baz",
  "rules": "Video proof is required.",
  "playersMin": 1,
  "playersMax": 1,
  "leaderboardId": 0
}
```

<h3 id="post__api_categories-parameters">Parameters</h3>

| Name | In   | Type                                                  | Required | Description                                                               |
| ---- | ---- | ----------------------------------------------------- | -------- | ------------------------------------------------------------------------- |
| body | body | [CreateCategoryRequest](#schemacreatecategoryrequest) | false    | The `CreateCategoryRequest` instance from which to create the `Category`. |

> Example responses

> 201 Response

```json
{
  "id": 0,
  "leaderboardId": 0,
  "name": "Foo Bar Baz%",
  "slug": "foo-bar-baz",
  "rules": "Video proof is required.",
  "playersMin": 0,
  "playersMax": 0
}
```

<h3 id="post__api_categories-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                   | Schema                                  |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------------------- | --------------------------------------- |
| 201    | [Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)     | The `Category` was created and returned successfully.         | [Category](#schemacategory)             |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | The request was malformed.                                    | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                                  | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                                     | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | The requesting `User` is unauthorized to create a `Category`. | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="leaderboardbackend-judgements">Judgements</h1>

## get\__api_Judgements_{id}

`GET /api/Judgements/{id}`

_Gets a Judgement by its ID._

<h3 id="get__api_judgements_{id}-parameters">Parameters</h3>

| Name | In   | Type           | Required | Description                                          |
| ---- | ---- | -------------- | -------- | ---------------------------------------------------- |
| id   | path | integer(int64) | true     | The ID of the `Judgement` which should be retrieved. |

> Example responses

> 200 Response

```json
{
  "id": 0,
  "approved": true,
  "createdAt": "2022-01-01T12:34:56Z / 2022-01-01T12:34:56+01:00",
  "note": "string",
  "modId": "0aeba34e-b992-424e-9c3d-bdb4652ba7ca",
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73"
}
```

<h3 id="get__api_judgements_{id}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                          | Schema                                          |
| ------ | ---------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `Judgement` was found and returned successfully. | [JudgementViewModel](#schemajudgementviewmodel) |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                          | [ProblemDetails](#schemaproblemdetails)         |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Judgement` with the requested ID could be found. | [ProblemDetails](#schemaproblemdetails)         |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Judgements

`POST /api/Judgements`

_Creates a new Judgement for a Run.
This request is restricted to Moderators._

> Body parameter

```json
{
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
  "note": "The video proof is not of sufficient quality.",
  "approved": true
}
```

<h3 id="post__api_judgements-parameters">Parameters</h3>

| Name | In   | Type                                                    | Required | Description                                                                 |
| ---- | ---- | ------------------------------------------------------- | -------- | --------------------------------------------------------------------------- |
| body | body | [CreateJudgementRequest](#schemacreatejudgementrequest) | false    | The `CreateJudgementRequest` instance from which to create the `Judgement`. |

> Example responses

> 201 Response

```json
{
  "id": 0,
  "approved": true,
  "createdAt": "2022-01-01T12:34:56Z / 2022-01-01T12:34:56+01:00",
  "note": "string",
  "modId": "0aeba34e-b992-424e-9c3d-bdb4652ba7ca",
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73"
}
```

<h3 id="post__api_judgements-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                   | Schema                                          |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------------------- | ----------------------------------------------- |
| 201    | [Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)     | The `Judgement` was created and returned successfully.        | [JudgementViewModel](#schemajudgementviewmodel) |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | The request was malformed.                                    | [ProblemDetails](#schemaproblemdetails)         |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                                  | [ProblemDetails](#schemaproblemdetails)         |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | The requesting `User` is unauthorized to create `Judgement`s. | [ProblemDetails](#schemaproblemdetails)         |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Run` with the ID from the request could be found.         | [ProblemDetails](#schemaproblemdetails)         |

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="leaderboardbackend-leaderboards">Leaderboards</h1>

## get\__api_Leaderboards_{id}

`GET /api/Leaderboards/{id}`

_Gets a Leaderboard by its ID._

<h3 id="get__api_leaderboards_{id}-parameters">Parameters</h3>

| Name | In   | Type           | Required | Description                                            |
| ---- | ---- | -------------- | -------- | ------------------------------------------------------ |
| id   | path | integer(int64) | true     | The ID of the `Leaderboard` which should be retrieved. |

> Example responses

> 200 Response

```json
{
  "id": 0,
  "name": "Foo Bar",
  "slug": "foo-bar",
  "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
}
```

<h3 id="get__api_leaderboards_{id}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                            | Schema                                  |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------------ | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `Leaderboard` was found and returned successfully. | [Leaderboard](#schemaleaderboard)       |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                            | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Leaderboard` with the requested ID could be found. | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## get\_\_api_Leaderboards

`GET /api/Leaderboards`

_Gets Leaderboards by their IDs._

<h3 id="get__api_leaderboards-parameters">Parameters</h3>

| Name | In    | Type           | Required | Description                                              |
| ---- | ----- | -------------- | -------- | -------------------------------------------------------- |
| ids  | query | array[integer] | false    | The IDs of the `Leaderboard`s which should be retrieved. |

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "name": "Foo Bar",
    "slug": "foo-bar",
    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
  }
]
```

<h3 id="get__api_leaderboards-responses">Responses</h3>

| Status      | Meaning                                                 | Description                                                                       | Schema |
| ----------- | ------------------------------------------------------- | --------------------------------------------------------------------------------- | ------ |
| 200         | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | The list of `Leaderboard`s was retrieved successfully. The result can be an empty |
| collection. | Inline                                                  |

<h3 id="get__api_leaderboards-responseschema">Response Schema</h3>

Status Code **200**

| Name        | Type                                | Required | Restrictions | Description                                                                                                                                        |
| ----------- | ----------------------------------- | -------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| _anonymous_ | [[Leaderboard](#schemaleaderboard)] | false    | none         | [Represents a collection of `Category` entities.]                                                                                                  |
| » id        | integer(int64)                      | false    | none         | The unique identifier of the `Leaderboard`.<br /><br>Generated on creation.                                                                        |
| » name      | string                              | true     | none         | The display name of the `Leaderboard` to create.                                                                                                   |
| » slug      | string                              | true     | none         | The URL-scoped unique identifier of the `Leaderboard`.<br /><br>Must be [2, 80] in length and consist only of alphanumeric characters and hyphens. |
| » rules     | string¦null                         | false    | none         | The general rules for the Leaderboard.                                                                                                             |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Leaderboards

`POST /api/Leaderboards`

_Creates a new Leaderboard.
This request is restricted to Administrators._

> Body parameter

```json
{
  "name": "Foo Bar",
  "slug": "foo-bar"
}
```

<h3 id="post__api_leaderboards-parameters">Parameters</h3>

| Name | In   | Type                                                        | Required | Description                                                                     |
| ---- | ---- | ----------------------------------------------------------- | -------- | ------------------------------------------------------------------------------- |
| body | body | [CreateLeaderboardRequest](#schemacreateleaderboardrequest) | false    | The `CreateLeaderboardRequest` instance from which to create the `Leaderboard`. |

> Example responses

> 201 Response

```json
{
  "id": 0,
  "name": "Foo Bar",
  "slug": "foo-bar",
  "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
}
```

<h3 id="post__api_leaderboards-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                     | Schema                                  |
| ------ | ---------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------- |
| 201    | [Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)     | The `Leaderboard` was created and returned successfully.        | [Leaderboard](#schemaleaderboard)       |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | The request was malformed.                                      | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                                    | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                                       | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | The requesting `User` is unauthorized to create `Leaderboard`s. | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="leaderboardbackend-modships">Modships</h1>

## get\__api_Modships_{id}

`GET /api/Modships/{id}`

_Gets a Modship by its ID._

<h3 id="get__api_modships_{id}-parameters">Parameters</h3>

| Name | In   | Type         | Required | Description                                                   |
| ---- | ---- | ------------ | -------- | ------------------------------------------------------------- |
| id   | path | string(uuid) | true     | The ID of the _Moderator_ (`User`) which should be retrieved. |

> Example responses

> 200 Response

```json
{
  "id": 0,
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "user": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "J'on-Doe",
    "email": "john.doe@example.com",
    "about": "string",
    "admin": true,
    "bansGiven": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "bansReceived": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "modships": [
      {
        "id": 0,
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "user": {},
        "leaderboardId": 0,
        "leaderboard": {
          "id": 0,
          "name": "Foo Bar",
          "slug": "foo-bar",
          "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
        }
      }
    ],
    "participations": [
      {
        "id": 0,
        "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
        "runner": {},
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "playedOn": {
            "calendar": {
              "id": "string",
              "name": "string",
              "minYear": 0,
              "maxYear": 0,
              "eras": [
                {
                  "name": "string"
                }
              ]
            },
            "year": 0,
            "month": 0,
            "day": 0,
            "dayOfWeek": 0,
            "yearOfEra": 0,
            "era": {
              "name": "string"
            },
            "dayOfYear": 0
          },
          "submittedAt": {},
          "status": 0,
          "judgements": [
            {
              "id": 0,
              "createdAt": {},
              "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
              "run": {},
              "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
              "judge": {},
              "approved": true,
              "note": "The video proof is not of sufficient quality."
            }
          ],
          "participations": [{}],
          "categoryId": 0,
          "category": {
            "id": 0,
            "leaderboardId": 0,
            "name": "Foo Bar Baz%",
            "slug": "foo-bar-baz",
            "rules": "Video proof is required.",
            "playersMin": 0,
            "playersMax": 0
          }
        },
        "comment": "string",
        "vod": "string"
      }
    ]
  },
  "leaderboardId": 0,
  "leaderboard": {
    "id": 0,
    "name": "Foo Bar",
    "slug": "foo-bar",
    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
  }
}
```

<h3 id="get__api_modships_{id}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                        | Schema                                  |
| ------ | ---------------------------------------------------------------- | -------------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `Modship` was found and returned successfully. | [Modship](#schemamodship)               |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                        | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                       | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                          | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `User` with the requested ID could be found.    | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Modships

`POST /api/Modships`

_Promotes a User to Moderator for a Leaderboard.
This request is restricted to Administrators._

> Body parameter

```json
{
  "leaderboardId": 0,
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b"
}
```

<h3 id="post__api_modships-parameters">Parameters</h3>

| Name | In   | Type                                                | Required | Description                                                              |
| ---- | ---- | --------------------------------------------------- | -------- | ------------------------------------------------------------------------ |
| body | body | [CreateModshipRequest](#schemacreatemodshiprequest) | false    | The `CreateModshipRequest` instance from which to perform the promotion. |

> Example responses

> 400 Response

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "property1": null,
  "property2": null
}
```

<h3 id="post__api_modships-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                      | Schema                                  |
| ------ | ---------------------------------------------------------------- | ---------------------------------------------------------------- | --------------------------------------- |
| 201    | [Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)     | The `User` was promoted successfully. The `Modship` is returned. | None                                    |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | The request was malformed.                                       | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                                     | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                                        | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | The requesting `User` is unauthorized to promote other `User`s.  | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## delete\_\_api_Modships

`DELETE /api/Modships`

_Demotes a Moderator to User for a Leaderboard.
This request is restricted to Administrators._

> Body parameter

```json
{
  "leaderboardId": 0,
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b"
}
```

<h3 id="delete__api_modships-parameters">Parameters</h3>

| Name | In   | Type                                                | Required | Description                                                             |
| ---- | ---- | --------------------------------------------------- | -------- | ----------------------------------------------------------------------- |
| body | body | [RemoveModshipRequest](#schemaremovemodshiprequest) | false    | The `RemoveModshipRequest` instance from which to perform the demotion. |

> Example responses

> 400 Response

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "property1": null,
  "property2": null
}
```

<h3 id="delete__api_modships-responses">Responses</h3>

| Status                                                     | Meaning                                                          | Description                                                                          | Schema                                  |
| ---------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------- |
| 204                                                        | [No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)  | The `User` was demoted successfully.                                                 | None                                    |
| 400                                                        | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | The request was malformed.                                                           | [ProblemDetails](#schemaproblemdetails) |
| 401                                                        | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                                                         | [ProblemDetails](#schemaproblemdetails) |
| 403                                                        | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                                                            | [ProblemDetails](#schemaproblemdetails) |
| 404                                                        | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `User`, `Leaderboard`, or `Modship` with the requested IDs could be found, or the |
| requesting `User` is unauthorized to demote other `User`s. | [ProblemDetails](#schemaproblemdetails)                          |

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="leaderboardbackend-participations">Participations</h1>

## get\__api_Participations_{id}

`GET /api/Participations/{id}`

_Gets a Participation by its ID._

<h3 id="get__api_participations_{id}-parameters">Parameters</h3>

| Name | In   | Type           | Required | Description                                              |
| ---- | ---- | -------------- | -------- | -------------------------------------------------------- |
| id   | path | integer(int64) | true     | The ID of the `Participation` which should be retrieved. |

> Example responses

> 200 Response

```json
{
  "id": 0,
  "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
  "runner": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "J'on-Doe",
    "email": "john.doe@example.com",
    "about": "string",
    "admin": true,
    "bansGiven": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "bansReceived": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "modships": [
      {
        "id": 0,
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "user": {},
        "leaderboardId": 0,
        "leaderboard": {
          "id": 0,
          "name": "Foo Bar",
          "slug": "foo-bar",
          "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
        }
      }
    ],
    "participations": [
      {
        "id": 0,
        "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
        "runner": {},
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "playedOn": {
            "calendar": {
              "id": "string",
              "name": "string",
              "minYear": 0,
              "maxYear": 0,
              "eras": [
                {
                  "name": "string"
                }
              ]
            },
            "year": 0,
            "month": 0,
            "day": 0,
            "dayOfWeek": 0,
            "yearOfEra": 0,
            "era": {
              "name": "string"
            },
            "dayOfYear": 0
          },
          "submittedAt": {},
          "status": 0,
          "judgements": [
            {
              "id": 0,
              "createdAt": {},
              "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
              "run": {},
              "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
              "judge": {},
              "approved": true,
              "note": "The video proof is not of sufficient quality."
            }
          ],
          "participations": [{}],
          "categoryId": 0,
          "category": {
            "id": 0,
            "leaderboardId": 0,
            "name": "Foo Bar Baz%",
            "slug": "foo-bar-baz",
            "rules": "Video proof is required.",
            "playersMin": 0,
            "playersMax": 0
          }
        },
        "comment": "string",
        "vod": "string"
      }
    ]
  },
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
  "run": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "playedOn": {
      "calendar": {
        "id": "string",
        "name": "string",
        "minYear": 0,
        "maxYear": 0,
        "eras": [
          {
            "name": "string"
          }
        ]
      },
      "year": 0,
      "month": 0,
      "day": 0,
      "dayOfWeek": 0,
      "yearOfEra": 0,
      "era": {
        "name": "string"
      },
      "dayOfYear": 0
    },
    "submittedAt": {},
    "status": 0,
    "judgements": [
      {
        "id": 0,
        "createdAt": {},
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {},
        "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
        "judge": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "username": "J'on-Doe",
          "email": "john.doe@example.com",
          "about": "string",
          "admin": true,
          "bansGiven": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "bansReceived": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "modships": [
            {
              "id": 0,
              "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
              "user": {},
              "leaderboardId": 0,
              "leaderboard": {
                "id": 0,
                "name": "Foo Bar",
                "slug": "foo-bar",
                "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
              }
            }
          ],
          "participations": [
            {
              "id": 0,
              "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
              "runner": {},
              "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
              "run": {},
              "comment": "string",
              "vod": "string"
            }
          ]
        },
        "approved": true,
        "note": "The video proof is not of sufficient quality."
      }
    ],
    "participations": [
      {
        "id": 0,
        "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
        "runner": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "username": "J'on-Doe",
          "email": "john.doe@example.com",
          "about": "string",
          "admin": true,
          "bansGiven": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "bansReceived": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "modships": [
            {
              "id": 0,
              "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
              "user": {},
              "leaderboardId": 0,
              "leaderboard": {
                "id": 0,
                "name": "Foo Bar",
                "slug": "foo-bar",
                "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
              }
            }
          ],
          "participations": [{}]
        },
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {},
        "comment": "string",
        "vod": "string"
      }
    ],
    "categoryId": 0,
    "category": {
      "id": 0,
      "leaderboardId": 0,
      "name": "Foo Bar Baz%",
      "slug": "foo-bar-baz",
      "rules": "Video proof is required.",
      "playersMin": 0,
      "playersMax": 0
    }
  },
  "comment": "string",
  "vod": "string"
}
```

<h3 id="get__api_participations_{id}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                              | Schema                                  |
| ------ | ---------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `Participation` was found and returned successfully. | [Participation](#schemaparticipation)   |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                              | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Participation` with the requested ID could be found. | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Participations

`POST /api/Participations`

_Creates a Participation for a User._

> Body parameter

```json
{
  "comment": "string",
  "vod": "string",
  "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
  "isSubmitter": true
}
```

<h3 id="post__api_participations-parameters">Parameters</h3>

| Name | In   | Type                                                            | Required | Description                                                                         |
| ---- | ---- | --------------------------------------------------------------- | -------- | ----------------------------------------------------------------------------------- |
| body | body | [CreateParticipationRequest](#schemacreateparticipationrequest) | false    | The `CreateParticipationRequest` instance from which to create the `Participation`. |

> Example responses

> 400 Response

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "property1": null,
  "property2": null
}
```

<h3 id="post__api_participations-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                | Schema                                  |
| ------ | ---------------------------------------------------------------- | ---------------------------------------------------------- | --------------------------------------- |
| 201    | [Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)     | The `Participation` was created and returned successfully. | None                                    |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                                | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                               | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                                  | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `User` or `Run` with the requested IDs could be found.  | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## put\_\_api_Participations

`PUT /api/Participations`

_Updates the Participation of a User for a Run._

A comment and VOD link must be provided.

> Body parameter

```json
{
  "comment": "string",
  "vod": "string"
}
```

<h3 id="put__api_participations-parameters">Parameters</h3>

| Name | In   | Type                                                            | Required | Description                                                                   |
| ---- | ---- | --------------------------------------------------------------- | -------- | ----------------------------------------------------------------------------- |
| body | body | [UpdateParticipationRequest](#schemaupdateparticipationrequest) | false    | The `UpdateParticipationRequest` instance from which to perform the demotion. |

> Example responses

> 400 Response

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "property1": null,
  "property2": null
}
```

<h3 id="put__api_participations-responses">Responses</h3>

| Status | Meaning                                                          | Description                                              | Schema                                  |
| ------ | ---------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `Participation` was updated successfully.            | None                                    |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                              | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                                | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Participation` with the requested ID could be found. | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="leaderboardbackend-runs">Runs</h1>

## get\__api_Runs_{id}

`GET /api/Runs/{id}`

_Gets a Run by its ID._

<h3 id="get__api_runs_{id}-parameters">Parameters</h3>

| Name | In   | Type         | Required | Description                                          |
| ---- | ---- | ------------ | -------- | ---------------------------------------------------- |
| id   | path | string(uuid) | true     | The ID of the `Run` which should be retrieved.<br /> |

|

#### Detailed descriptions

**id**: The ID of the `Run` which should be retrieved.<br />
It must be possible to parse this to `long` for this request to complete.

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "playedOn": {
    "calendar": {
      "id": "string",
      "name": "string",
      "minYear": 0,
      "maxYear": 0,
      "eras": [
        {
          "name": "string"
        }
      ]
    },
    "year": 0,
    "month": 0,
    "day": 0,
    "dayOfWeek": 0,
    "yearOfEra": 0,
    "era": {
      "name": "string"
    },
    "dayOfYear": 0
  },
  "submittedAt": {},
  "status": 0,
  "judgements": [
    {
      "id": 0,
      "createdAt": {},
      "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
      "run": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "playedOn": {
          "calendar": {
            "id": "string",
            "name": "string",
            "minYear": 0,
            "maxYear": 0,
            "eras": [
              {
                "name": "string"
              }
            ]
          },
          "year": 0,
          "month": 0,
          "day": 0,
          "dayOfWeek": 0,
          "yearOfEra": 0,
          "era": {
            "name": "string"
          },
          "dayOfYear": 0
        },
        "submittedAt": {},
        "status": 0,
        "judgements": [],
        "participations": [
          {
            "id": 0,
            "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
            "runner": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "username": "J'on-Doe",
              "email": "john.doe@example.com",
              "about": "string",
              "admin": true,
              "bansGiven": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "bansReceived": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "modships": [
                {
                  "id": 0,
                  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
                  "user": {},
                  "leaderboardId": 0,
                  "leaderboard": {
                    "id": 0,
                    "name": "Foo Bar",
                    "slug": "foo-bar",
                    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
                  }
                }
              ],
              "participations": [{}]
            },
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {},
            "comment": "string",
            "vod": "string"
          }
        ],
        "categoryId": 0,
        "category": {
          "id": 0,
          "leaderboardId": 0,
          "name": "Foo Bar Baz%",
          "slug": "foo-bar-baz",
          "rules": "Video proof is required.",
          "playersMin": 0,
          "playersMax": 0
        }
      },
      "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
      "judge": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [
          {
            "id": 0,
            "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
            "user": {},
            "leaderboardId": 0,
            "leaderboard": {
              "id": 0,
              "name": "Foo Bar",
              "slug": "foo-bar",
              "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
            }
          }
        ],
        "participations": [
          {
            "id": 0,
            "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
            "runner": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "playedOn": {
                "calendar": {
                  "id": "string",
                  "name": "string",
                  "minYear": 0,
                  "maxYear": 0,
                  "eras": [{}]
                },
                "year": 0,
                "month": 0,
                "day": 0,
                "dayOfWeek": 0,
                "yearOfEra": 0,
                "era": {
                  "name": "string"
                },
                "dayOfYear": 0
              },
              "submittedAt": {},
              "status": 0,
              "judgements": [],
              "participations": [{}],
              "categoryId": 0,
              "category": {
                "id": 0,
                "leaderboardId": 0,
                "name": "Foo Bar Baz%",
                "slug": "foo-bar-baz",
                "rules": "Video proof is required.",
                "playersMin": 0,
                "playersMax": 0
              }
            },
            "comment": "string",
            "vod": "string"
          }
        ]
      },
      "approved": true,
      "note": "The video proof is not of sufficient quality."
    }
  ],
  "participations": [
    {
      "id": 0,
      "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
      "runner": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [
          {
            "id": 0,
            "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
            "user": {},
            "leaderboardId": 0,
            "leaderboard": {
              "id": 0,
              "name": "Foo Bar",
              "slug": "foo-bar",
              "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
            }
          }
        ],
        "participations": [{}]
      },
      "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
      "run": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "playedOn": {
          "calendar": {
            "id": "string",
            "name": "string",
            "minYear": 0,
            "maxYear": 0,
            "eras": [
              {
                "name": "string"
              }
            ]
          },
          "year": 0,
          "month": 0,
          "day": 0,
          "dayOfWeek": 0,
          "yearOfEra": 0,
          "era": {
            "name": "string"
          },
          "dayOfYear": 0
        },
        "submittedAt": {},
        "status": 0,
        "judgements": [
          {
            "id": 0,
            "createdAt": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {},
            "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
            "judge": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "username": "J'on-Doe",
              "email": "john.doe@example.com",
              "about": "string",
              "admin": true,
              "bansGiven": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "bansReceived": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "modships": [
                {
                  "id": 0,
                  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
                  "user": {},
                  "leaderboardId": 0,
                  "leaderboard": {
                    "id": 0,
                    "name": "Foo Bar",
                    "slug": "foo-bar",
                    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
                  }
                }
              ],
              "participations": [{}]
            },
            "approved": true,
            "note": "The video proof is not of sufficient quality."
          }
        ],
        "participations": [],
        "categoryId": 0,
        "category": {
          "id": 0,
          "leaderboardId": 0,
          "name": "Foo Bar Baz%",
          "slug": "foo-bar-baz",
          "rules": "Video proof is required.",
          "playersMin": 0,
          "playersMax": 0
        }
      },
      "comment": "string",
      "vod": "string"
    }
  ],
  "categoryId": 0,
  "category": {
    "id": 0,
    "leaderboardId": 0,
    "name": "Foo Bar Baz%",
    "slug": "foo-bar-baz",
    "rules": "Video proof is required.",
    "playersMin": 0,
    "playersMax": 0
  }
}
```

<h3 id="get__api_runs_{id}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                    | Schema                                  |
| ------ | ---------------------------------------------------------------- | ---------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `Run` was found and returned successfully. | [Run](#schemarun)                       |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                    | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                   | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                      | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Run` with the requested ID could be found. | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Runs

`POST /api/Runs`

_Creates a new Run._

> Body parameter

```json
{
  "playedOn": {
    "calendar": {},
    "year": 0,
    "month": 0,
    "day": 0,
    "dayOfWeek": 0,
    "era": {}
  },
  "submittedAt": {},
  "status": 0,
  "categoryId": 0
}
```

<h3 id="post__api_runs-parameters">Parameters</h3>

| Name | In   | Type                                        | Required | Description                                                     |
| ---- | ---- | ------------------------------------------- | -------- | --------------------------------------------------------------- |
| body | body | [CreateRunRequest](#schemacreaterunrequest) | false    | The `CreateRunRequest` instance from which to create the `Run`. |

> Example responses

> 400 Response

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "property1": null,
  "property2": null
}
```

<h3 id="post__api_runs-responses">Responses</h3>

| Status | Meaning                                                          | Description                                      | Schema                                  |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------ | --------------------------------------- |
| 201    | [Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)     | The `Run` was created and returned successfully. | None                                    |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                      | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                     | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                        | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | Not Found                                        | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## get\__api_Runs_{id}\_participations

`GET /api/Runs/{id}/participations`

_Gets all Participations associated with a Run ID._

<h3 id="get__api_runs_{id}_participations-parameters">Parameters</h3>

| Name | In   | Type         | Required | Description                                                           |
| ---- | ---- | ------------ | -------- | --------------------------------------------------------------------- |
| id   | path | string(uuid) | true     | The ID of the `Run` whose `Participation`s should be retrieved.<br /> |

|

#### Detailed descriptions

**id**: The ID of the `Run` whose `Participation`s should be retrieved.<br />
It must be possible to parse this to `long` for this request to complete.

> Example responses

> 200 Response

```json
[
  {
    "id": 0,
    "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
    "runner": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "username": "J'on-Doe",
      "email": "john.doe@example.com",
      "about": "string",
      "admin": true,
      "bansGiven": [
        {
          "id": 0,
          "createdAt": {},
          "deletedAt": {},
          "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
          "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
          "leaderboardId": 0,
          "reason": "string"
        }
      ],
      "bansReceived": [
        {
          "id": 0,
          "createdAt": {},
          "deletedAt": {},
          "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
          "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
          "leaderboardId": 0,
          "reason": "string"
        }
      ],
      "modships": [
        {
          "id": 0,
          "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
          "user": {},
          "leaderboardId": 0,
          "leaderboard": {
            "id": 0,
            "name": "Foo Bar",
            "slug": "foo-bar",
            "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
          }
        }
      ],
      "participations": [{}]
    },
    "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
    "run": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "playedOn": {
        "calendar": {
          "id": "string",
          "name": "string",
          "minYear": 0,
          "maxYear": 0,
          "eras": [
            {
              "name": "string"
            }
          ]
        },
        "year": 0,
        "month": 0,
        "day": 0,
        "dayOfWeek": 0,
        "yearOfEra": 0,
        "era": {
          "name": "string"
        },
        "dayOfYear": 0
      },
      "submittedAt": {},
      "status": 0,
      "judgements": [
        {
          "id": 0,
          "createdAt": {},
          "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
          "run": {},
          "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
          "judge": {
            "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
            "username": "J'on-Doe",
            "email": "john.doe@example.com",
            "about": "string",
            "admin": true,
            "bansGiven": [
              {
                "id": 0,
                "createdAt": {},
                "deletedAt": {},
                "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                "leaderboardId": 0,
                "reason": "string"
              }
            ],
            "bansReceived": [
              {
                "id": 0,
                "createdAt": {},
                "deletedAt": {},
                "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                "leaderboardId": 0,
                "reason": "string"
              }
            ],
            "modships": [
              {
                "id": 0,
                "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
                "user": {},
                "leaderboardId": 0,
                "leaderboard": {
                  "id": 0,
                  "name": "Foo Bar",
                  "slug": "foo-bar",
                  "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
                }
              }
            ],
            "participations": [{}]
          },
          "approved": true,
          "note": "The video proof is not of sufficient quality."
        }
      ],
      "participations": [{}],
      "categoryId": 0,
      "category": {
        "id": 0,
        "leaderboardId": 0,
        "name": "Foo Bar Baz%",
        "slug": "foo-bar-baz",
        "rules": "Video proof is required.",
        "playersMin": 0,
        "playersMax": 0
      }
    },
    "comment": "string",
    "vod": "string"
  }
]
```

<h3 id="get__api_runs_{id}_participations-responses">Responses</h3>

| Status            | Meaning                                                          | Description                                                                     | Schema                                  |
| ----------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------- |
| 200               | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The list of `Participation`s was retrieved successfully.                        | Inline                                  |
| 400               | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                                                     | [ProblemDetails](#schemaproblemdetails) |
| 401               | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized                                                                    | [ProblemDetails](#schemaproblemdetails) |
| 403               | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden                                                                       | [ProblemDetails](#schemaproblemdetails) |
| 404               | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `Run` with the requested ID could be found or the `Run` does not contain any |
| `Participation`s. | [ProblemDetails](#schemaproblemdetails)                          |

<h3 id="get__api_runs_{id}_participations-responseschema">Response Schema</h3>

Status Code **200**

| Name              | Type                                         | Required | Restrictions | Description                                                                                                                                                                                                                                                                                                                                                                                                         |
| ----------------- | -------------------------------------------- | -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _anonymous_       | [[Participation](#schemaparticipation)]      | false    | none         | [Represents the participation of a `User` on a `Run`.]                                                                                                                                                                                                                                                                                                                                                              |
| » id              | integer(int64)                               | false    | none         | The unique identifier of the `Participation`.<br /><br>Generated on creation.                                                                                                                                                                                                                                                                                                                                       |
| » runnerId        | string(uuid)                                 | true     | none         | The ID of the `User` who is participating.                                                                                                                                                                                                                                                                                                                                                                          |
| » runner          | [User](#schemauser)                          | true     | none         | Represents a user account registered on the website.                                                                                                                                                                                                                                                                                                                                                                |
| »» id             | string(uuid)                                 | false    | none         | The unique identifier of the `User`.<br /><br>Generated on creation.                                                                                                                                                                                                                                                                                                                                                |
| »» username       | string                                       | true     | none         | The username of the `User`. It:<br><ul><li>must be [2, 25] in length;</li><li>must be made up of alphanumeric characters around zero or one of:</li><ul><li>hyphen;</li><li>underscore; or</li><li>apostrophe</li></ul></ul><br>Usernames are saved case-sensitively, but matcehd against case-insensitively.<br>A `User` may not register with the name 'Cool' when another `User` with the name 'cool'<br>exists. |
| »» email          | string                                       | true     | none         | The `User`'s email address.                                                                                                                                                                                                                                                                                                                                                                                         |
| »» about          | string¦null                                  | false    | none         | The `User`'s personal description, displayed on their profile.                                                                                                                                                                                                                                                                                                                                                      |
| »» admin          | boolean                                      | true     | none         | The `User`'s administrator status.                                                                                                                                                                                                                                                                                                                                                                                  |
| »» bansGiven      | [[Ban](#schemaban)]¦null                     | false    | none         | The `Ban`s the `User` has issued.                                                                                                                                                                                                                                                                                                                                                                                   |
| »»» id            | integer(int64)                               | false    | none         | The unique identifier of the `Ban`.<br /><br>Generated on creation.                                                                                                                                                                                                                                                                                                                                                 |
| »»» createdAt     | [Instant](#schemainstant)                    | true     | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» deletedAt     | [Instant](#schemainstant)                    | false    | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» banningUserId | string(uuid)¦null                            | false    | none         | The ID of the `User` who issued the `Ban`.<br /><br>Must be a _Moderator_ or _Administrator_.                                                                                                                                                                                                                                                                                                                       |
| »»» bannedUserId  | string(uuid)                                 | true     | none         | The ID of the `User` who received the `Ban`.                                                                                                                                                                                                                                                                                                                                                                        |
| »»» leaderboardId | integer(int64)¦null                          | false    | none         | ID of the `Leaderboard` the `Ban` belongs to.<br /><br>If this value is null, the `Ban` is site-wide.                                                                                                                                                                                                                                                                                                               |
| »»» reason        | string                                       | true     | none         | The reason for the issued `Ban`.<br /><br>Must not be null.                                                                                                                                                                                                                                                                                                                                                         |
| »» bansReceived   | [[Ban](#schemaban)]¦null                     | false    | none         | The `Ban`s the `User` has received.                                                                                                                                                                                                                                                                                                                                                                                 |
| »» modships       | [[Modship](#schemamodship)]¦null             | false    | none         | The `Modship`s associated with the `User`.                                                                                                                                                                                                                                                                                                                                                                          |
| »»» id            | integer(int64)                               | false    | none         | The unique identifier of the `Modship`.<br /><br>Generated on creation.                                                                                                                                                                                                                                                                                                                                             |
| »»» userId        | string(uuid)                                 | true     | none         | The ID of the _Moderator_ (`User`).                                                                                                                                                                                                                                                                                                                                                                                 |
| »»» user          | [User](#schemauser)                          | false    | none         | Represents a user account registered on the website.                                                                                                                                                                                                                                                                                                                                                                |
| »»» leaderboardId | integer(int64)                               | true     | none         | The ID of the `Leaderboard` the `User` is a _Moderator_ for.                                                                                                                                                                                                                                                                                                                                                        |
| »»» leaderboard   | [Leaderboard](#schemaleaderboard)            | false    | none         | Represents a collection of `Category` entities.                                                                                                                                                                                                                                                                                                                                                                     |
| »»»» id           | integer(int64)                               | false    | none         | The unique identifier of the `Leaderboard`.<br /><br>Generated on creation.                                                                                                                                                                                                                                                                                                                                         |
| »»»» name         | string                                       | true     | none         | The display name of the `Leaderboard` to create.                                                                                                                                                                                                                                                                                                                                                                    |
| »»»» slug         | string                                       | true     | none         | The URL-scoped unique identifier of the `Leaderboard`.<br /><br>Must be [2, 80] in length and consist only of alphanumeric characters and hyphens.                                                                                                                                                                                                                                                                  |
| »»»» rules        | string¦null                                  | false    | none         | The general rules for the Leaderboard.                                                                                                                                                                                                                                                                                                                                                                              |
| »» participations | [[Participation](#schemaparticipation)]¦null | false    | none         | The `Participation`s associated with the `User`.                                                                                                                                                                                                                                                                                                                                                                    |
| » runId           | string(uuid)                                 | true     | none         | The ID of the `Run` the `Participation` is created on.                                                                                                                                                                                                                                                                                                                                                              |
| » run             | [Run](#schemarun)                            | true     | none         | Represents an entry on a `Category`.                                                                                                                                                                                                                                                                                                                                                                                |
| »» id             | string(uuid)                                 | false    | none         | The unique identifier of the `Run`.<br /><br>Generated on creation.                                                                                                                                                                                                                                                                                                                                                 |
| »» playedOn       | [LocalDate](#schemalocaldate)                | true     | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» calendar      | [CalendarSystem](#schemacalendarsystem)      | false    | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»»» id           | string¦null                                  | false    | read-only    | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»»» name         | string¦null                                  | false    | read-only    | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»»» minYear      | integer(int32)                               | false    | read-only    | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»»» maxYear      | integer(int32)                               | false    | read-only    | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»»» eras         | [[Era](#schemaera)]¦null                     | false    | read-only    | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»»»» name        | string¦null                                  | false    | read-only    | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» year          | integer(int32)                               | false    | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» month         | integer(int32)                               | false    | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» day           | integer(int32)                               | false    | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» dayOfWeek     | [IsoDayOfWeek](#schemaisodayofweek)(int32)   | false    | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» yearOfEra     | integer(int32)                               | false    | read-only    | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» era           | [Era](#schemaera)                            | false    | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» dayOfYear     | integer(int32)                               | false    | read-only    | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »» submittedAt    | [Instant](#schemainstant)                    | true     | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »» status         | [RunStatus](#schemarunstatus)(int32)         | true     | none         | The status of the `Run`.<br /><br> - 0: Created<br /><br> - 1: Submitted<br /><br> - 2: Pending<br /><br> - 3: Approved<br /><br> - 4: Rejected                                                                                                                                                                                                                                                                     |
| »» judgements     | [[Judgement](#schemajudgement)]¦null         | false    | none         | A collection of `Judgement`s made about the `Run`.                                                                                                                                                                                                                                                                                                                                                                  |
| »»» id            | integer(int64)                               | false    | none         | The unique identifier of the `Judgement`.<br /><br>Generated on creation.                                                                                                                                                                                                                                                                                                                                           |
| »»» createdAt     | [Instant](#schemainstant)                    | true     | none         | none                                                                                                                                                                                                                                                                                                                                                                                                                |
| »»» runId         | string(uuid)                                 | true     | none         | The ID of the `Run` which is being judged.                                                                                                                                                                                                                                                                                                                                                                          |
| »»» run           | [Run](#schemarun)                            | true     | none         | Represents an entry on a `Category`.                                                                                                                                                                                                                                                                                                                                                                                |
| »»» judgeId       | string(uuid)                                 | true     | none         | The ID of the _Moderator_ (`User`) who is making the `Judgement`.                                                                                                                                                                                                                                                                                                                                                   |
| »»» judge         | [User](#schemauser)                          | true     | none         | Represents a user account registered on the website.                                                                                                                                                                                                                                                                                                                                                                |
| »»» approved      | boolean¦null                                 | false    | none         | The `Judgement`'s decision. May be null, true, or false.                                                                                                                                                                                                                                                                                                                                                            |
| »»» note          | string                                       | true     | none         | A comment elaborating on the `Judgement`'s decision. Must have a value when the<br>affected `Run` is not approved (`Approved` is null or false).                                                                                                                                                                                                                                                                    |
| »» participations | [[Participation](#schemaparticipation)]      | true     | none         | A collection of `Participation`s on the `Run`.                                                                                                                                                                                                                                                                                                                                                                      |
| »» categoryId     | integer(int64)                               | true     | none         | The ID of the `Category` for `Run`.                                                                                                                                                                                                                                                                                                                                                                                 |
| »» category       | [Category](#schemacategory)                  | false    | none         | Represents a `Category` tied to a `Leaderboard`.                                                                                                                                                                                                                                                                                                                                                                    |
| »»» id            | integer(int64)                               | false    | none         | The unique identifier of the `Category`.<br /><br>Generated on creation.                                                                                                                                                                                                                                                                                                                                            |
| »»» leaderboardId | integer(int64)                               | true     | none         | The ID of the `Leaderboard` the `Category` is a part of.                                                                                                                                                                                                                                                                                                                                                            |
| »»» name          | string                                       | true     | none         | The display name of the `Category`.                                                                                                                                                                                                                                                                                                                                                                                 |
| »»» slug          | string                                       | true     | none         | The URL-scoped unique identifier of the `Category`.<br /><br>Must be [2, 25] in length and consist only of alphanumeric characters and hyphens.                                                                                                                                                                                                                                                                     |
| »»» rules         | string¦null                                  | false    | none         | The rules of the `Category`.                                                                                                                                                                                                                                                                                                                                                                                        |
| »»» playersMin    | integer(int32)                               | true     | none         | The minimum player count of the `Category`. The default is 1.                                                                                                                                                                                                                                                                                                                                                       |
| »»» playersMax    | integer(int32)                               | true     | none         | The maximum player count of the `Category`. The default is `PlayersMin`.                                                                                                                                                                                                                                                                                                                                            |
| » comment         | string¦null                                  | false    | none         | An optional comment about the `Participation`.                                                                                                                                                                                                                                                                                                                                                                      |
| » vod             | string¦null                                  | false    | none         | An optional link to video proof of the `Run`.                                                                                                                                                                                                                                                                                                                                                                       |

#### Enumerated Values

| Property  | Value |
| --------- | ----- |
| dayOfWeek | 0     |
| dayOfWeek | 1     |
| dayOfWeek | 2     |
| dayOfWeek | 3     |
| dayOfWeek | 4     |
| dayOfWeek | 5     |
| dayOfWeek | 6     |
| dayOfWeek | 7     |
| status    | 0     |
| status    | 1     |
| status    | 2     |
| status    | 3     |
| status    | 4     |

<aside class="success">
This operation does not require authentication
</aside>

## get\__api_Runs_{id}\_category

`GET /api/Runs/{id}/category`

<h3 id="get__api_runs_{id}_category-parameters">Parameters</h3>

| Name | In   | Type         | Required | Description |
| ---- | ---- | ------------ | -------- | ----------- |
| id   | path | string(uuid) | true     | none        |

> Example responses

> 200 Response

```json
{
  "id": 0,
  "leaderboardId": 0,
  "name": "Foo Bar Baz%",
  "slug": "foo-bar-baz",
  "rules": "Video proof is required.",
  "playersMin": 0,
  "playersMax": 0
}
```

<h3 id="get__api_runs_{id}_category-responses">Responses</h3>

| Status | Meaning                                                          | Description  | Schema                                  |
| ------ | ---------------------------------------------------------------- | ------------ | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | Success      | [Category](#schemacategory)             |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request  | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | Unauthorized | [ProblemDetails](#schemaproblemdetails) |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)   | Forbidden    | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | Not Found    | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="leaderboardbackend-users">Users</h1>

## get\__api_Users_{id}

`GET /api/Users/{id}`

_Gets a User by their ID._

<h3 id="get__api_users_{id}-parameters">Parameters</h3>

| Name | In   | Type         | Required | Description                                     |
| ---- | ---- | ------------ | -------- | ----------------------------------------------- |
| id   | path | string(uuid) | true     | The ID of the `User` which should be retrieved. |

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "J'on-Doe",
  "email": "john.doe@example.com",
  "about": "string",
  "admin": true,
  "bansGiven": [
    {
      "id": 0,
      "createdAt": {},
      "deletedAt": {},
      "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
      "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
      "leaderboardId": 0,
      "reason": "string"
    }
  ],
  "bansReceived": [
    {
      "id": 0,
      "createdAt": {},
      "deletedAt": {},
      "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
      "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
      "leaderboardId": 0,
      "reason": "string"
    }
  ],
  "modships": [
    {
      "id": 0,
      "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
      "user": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [],
        "participations": [
          {
            "id": 0,
            "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
            "runner": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "playedOn": {
                "calendar": {
                  "id": "string",
                  "name": "string",
                  "minYear": 0,
                  "maxYear": 0,
                  "eras": [{}]
                },
                "year": 0,
                "month": 0,
                "day": 0,
                "dayOfWeek": 0,
                "yearOfEra": 0,
                "era": {
                  "name": "string"
                },
                "dayOfYear": 0
              },
              "submittedAt": {},
              "status": 0,
              "judgements": [
                {
                  "id": 0,
                  "createdAt": {},
                  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
                  "run": {},
                  "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
                  "judge": {},
                  "approved": true,
                  "note": "The video proof is not of sufficient quality."
                }
              ],
              "participations": [{}],
              "categoryId": 0,
              "category": {
                "id": 0,
                "leaderboardId": 0,
                "name": "Foo Bar Baz%",
                "slug": "foo-bar-baz",
                "rules": "Video proof is required.",
                "playersMin": 0,
                "playersMax": 0
              }
            },
            "comment": "string",
            "vod": "string"
          }
        ]
      },
      "leaderboardId": 0,
      "leaderboard": {
        "id": 0,
        "name": "Foo Bar",
        "slug": "foo-bar",
        "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
      }
    }
  ],
  "participations": [
    {
      "id": 0,
      "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
      "runner": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [
          {
            "id": 0,
            "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
            "user": {},
            "leaderboardId": 0,
            "leaderboard": {
              "id": 0,
              "name": "Foo Bar",
              "slug": "foo-bar",
              "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
            }
          }
        ],
        "participations": []
      },
      "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
      "run": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "playedOn": {
          "calendar": {
            "id": "string",
            "name": "string",
            "minYear": 0,
            "maxYear": 0,
            "eras": [
              {
                "name": "string"
              }
            ]
          },
          "year": 0,
          "month": 0,
          "day": 0,
          "dayOfWeek": 0,
          "yearOfEra": 0,
          "era": {
            "name": "string"
          },
          "dayOfYear": 0
        },
        "submittedAt": {},
        "status": 0,
        "judgements": [
          {
            "id": 0,
            "createdAt": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {},
            "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
            "judge": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "username": "J'on-Doe",
              "email": "john.doe@example.com",
              "about": "string",
              "admin": true,
              "bansGiven": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "bansReceived": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "modships": [
                {
                  "id": 0,
                  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
                  "user": {},
                  "leaderboardId": 0,
                  "leaderboard": {
                    "id": 0,
                    "name": "Foo Bar",
                    "slug": "foo-bar",
                    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
                  }
                }
              ],
              "participations": []
            },
            "approved": true,
            "note": "The video proof is not of sufficient quality."
          }
        ],
        "participations": [{}],
        "categoryId": 0,
        "category": {
          "id": 0,
          "leaderboardId": 0,
          "name": "Foo Bar Baz%",
          "slug": "foo-bar-baz",
          "rules": "Video proof is required.",
          "playersMin": 0,
          "playersMax": 0
        }
      },
      "comment": "string",
      "vod": "string"
    }
  ]
}
```

<h3 id="get__api_users_{id}-responses">Responses</h3>

| Status | Meaning                                                          | Description                                     | Schema                                  |
| ------ | ---------------------------------------------------------------- | ----------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `User` was found and returned successfully. | [User](#schemauser)                     |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | Bad Request                                     | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `User` with the requested ID could be found. | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Users_register

`POST /api/Users/register`

_Registers a new User._

> Body parameter

```json
{
  "username": "J'on-Doe",
  "email": "john.doe@example.com",
  "password": "P4ssword",
  "passwordConfirm": "string"
}
```

<h3 id="post__api_users_register-parameters">Parameters</h3>

| Name | In   | Type                                      | Required | Description                                                    |
| ---- | ---- | ----------------------------------------- | -------- | -------------------------------------------------------------- |
| body | body | [RegisterRequest](#schemaregisterrequest) | false    | The `RegisterRequest` instance from which register the `User`. |

> Example responses

> 201 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "J'on-Doe",
  "email": "john.doe@example.com",
  "about": "string",
  "admin": true,
  "bansGiven": [
    {
      "id": 0,
      "createdAt": {},
      "deletedAt": {},
      "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
      "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
      "leaderboardId": 0,
      "reason": "string"
    }
  ],
  "bansReceived": [
    {
      "id": 0,
      "createdAt": {},
      "deletedAt": {},
      "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
      "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
      "leaderboardId": 0,
      "reason": "string"
    }
  ],
  "modships": [
    {
      "id": 0,
      "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
      "user": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [],
        "participations": [
          {
            "id": 0,
            "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
            "runner": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "playedOn": {
                "calendar": {
                  "id": "string",
                  "name": "string",
                  "minYear": 0,
                  "maxYear": 0,
                  "eras": [{}]
                },
                "year": 0,
                "month": 0,
                "day": 0,
                "dayOfWeek": 0,
                "yearOfEra": 0,
                "era": {
                  "name": "string"
                },
                "dayOfYear": 0
              },
              "submittedAt": {},
              "status": 0,
              "judgements": [
                {
                  "id": 0,
                  "createdAt": {},
                  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
                  "run": {},
                  "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
                  "judge": {},
                  "approved": true,
                  "note": "The video proof is not of sufficient quality."
                }
              ],
              "participations": [{}],
              "categoryId": 0,
              "category": {
                "id": 0,
                "leaderboardId": 0,
                "name": "Foo Bar Baz%",
                "slug": "foo-bar-baz",
                "rules": "Video proof is required.",
                "playersMin": 0,
                "playersMax": 0
              }
            },
            "comment": "string",
            "vod": "string"
          }
        ]
      },
      "leaderboardId": 0,
      "leaderboard": {
        "id": 0,
        "name": "Foo Bar",
        "slug": "foo-bar",
        "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
      }
    }
  ],
  "participations": [
    {
      "id": 0,
      "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
      "runner": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [
          {
            "id": 0,
            "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
            "user": {},
            "leaderboardId": 0,
            "leaderboard": {
              "id": 0,
              "name": "Foo Bar",
              "slug": "foo-bar",
              "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
            }
          }
        ],
        "participations": []
      },
      "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
      "run": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "playedOn": {
          "calendar": {
            "id": "string",
            "name": "string",
            "minYear": 0,
            "maxYear": 0,
            "eras": [
              {
                "name": "string"
              }
            ]
          },
          "year": 0,
          "month": 0,
          "day": 0,
          "dayOfWeek": 0,
          "yearOfEra": 0,
          "era": {
            "name": "string"
          },
          "dayOfYear": 0
        },
        "submittedAt": {},
        "status": 0,
        "judgements": [
          {
            "id": 0,
            "createdAt": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {},
            "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
            "judge": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "username": "J'on-Doe",
              "email": "john.doe@example.com",
              "about": "string",
              "admin": true,
              "bansGiven": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "bansReceived": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "modships": [
                {
                  "id": 0,
                  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
                  "user": {},
                  "leaderboardId": 0,
                  "leaderboard": {
                    "id": 0,
                    "name": "Foo Bar",
                    "slug": "foo-bar",
                    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
                  }
                }
              ],
              "participations": []
            },
            "approved": true,
            "note": "The video proof is not of sufficient quality."
          }
        ],
        "participations": [{}],
        "categoryId": 0,
        "category": {
          "id": 0,
          "leaderboardId": 0,
          "name": "Foo Bar Baz%",
          "slug": "foo-bar-baz",
          "rules": "Video proof is required.",
          "playersMin": 0,
          "playersMax": 0
        }
      },
      "comment": "string",
      "vod": "string"
    }
  ]
}
```

<h3 id="post__api_users_register-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                         | Schema                                  |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------- |
| 201    | [Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)     | The `User` was registered and returned successfully.                | [User](#schemauser)                     |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | The passwords did not match or the request was otherwise malformed. | [ProblemDetails](#schemaproblemdetails) |
| 409    | [Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)    | A `User` with the specified username or email already exists.       | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## post\_\_api_Users_login

`POST /api/Users/login`

_Logs a User in._

> Body parameter

```json
{
  "email": "john.doe@example.com",
  "password": "P4ssword"
}
```

<h3 id="post__api_users_login-parameters">Parameters</h3>

| Name | In   | Type                                | Required | Description                                                  |
| ---- | ---- | ----------------------------------- | -------- | ------------------------------------------------------------ |
| body | body | [LoginRequest](#schemaloginrequest) | false    | The `LoginRequest` instance from which to perform the login. |

> Example responses

> 200 Response

```json
{
  "token": "string"
}
```

<h3 id="post__api_users_login-responses">Responses</h3>

| Status | Meaning                                                          | Description                                                           | Schema                                  |
| ------ | ---------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)          | The `User` was logged in successfully. A `LoginResponse` is returned. | [LoginResponse](#schemaloginresponse)   |
| 400    | [Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1) | The request was malformed.                                            | [ProblemDetails](#schemaproblemdetails) |
| 401    | [Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)  | The password passed was incorrect.                                    | [ProblemDetails](#schemaproblemdetails) |
| 404    | [Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)   | No `User` with the requested details could be found.                  | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

## get\_\_api_Users_me

`GET /api/Users/me`

_Gets the currently logged-in User._

Call this method with the 'Authorization' header. A valid JWT bearer token must be
passed.<br />
Example: `{ 'Authorization': 'Bearer JWT' }`.

> Example responses

> 200 Response

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "J'on-Doe",
  "email": "john.doe@example.com",
  "about": "string",
  "admin": true,
  "bansGiven": [
    {
      "id": 0,
      "createdAt": {},
      "deletedAt": {},
      "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
      "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
      "leaderboardId": 0,
      "reason": "string"
    }
  ],
  "bansReceived": [
    {
      "id": 0,
      "createdAt": {},
      "deletedAt": {},
      "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
      "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
      "leaderboardId": 0,
      "reason": "string"
    }
  ],
  "modships": [
    {
      "id": 0,
      "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
      "user": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [],
        "participations": [
          {
            "id": 0,
            "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
            "runner": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "playedOn": {
                "calendar": {
                  "id": "string",
                  "name": "string",
                  "minYear": 0,
                  "maxYear": 0,
                  "eras": [{}]
                },
                "year": 0,
                "month": 0,
                "day": 0,
                "dayOfWeek": 0,
                "yearOfEra": 0,
                "era": {
                  "name": "string"
                },
                "dayOfYear": 0
              },
              "submittedAt": {},
              "status": 0,
              "judgements": [
                {
                  "id": 0,
                  "createdAt": {},
                  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
                  "run": {},
                  "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
                  "judge": {},
                  "approved": true,
                  "note": "The video proof is not of sufficient quality."
                }
              ],
              "participations": [{}],
              "categoryId": 0,
              "category": {
                "id": 0,
                "leaderboardId": 0,
                "name": "Foo Bar Baz%",
                "slug": "foo-bar-baz",
                "rules": "Video proof is required.",
                "playersMin": 0,
                "playersMax": 0
              }
            },
            "comment": "string",
            "vod": "string"
          }
        ]
      },
      "leaderboardId": 0,
      "leaderboard": {
        "id": 0,
        "name": "Foo Bar",
        "slug": "foo-bar",
        "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
      }
    }
  ],
  "participations": [
    {
      "id": 0,
      "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
      "runner": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [
          {
            "id": 0,
            "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
            "user": {},
            "leaderboardId": 0,
            "leaderboard": {
              "id": 0,
              "name": "Foo Bar",
              "slug": "foo-bar",
              "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
            }
          }
        ],
        "participations": []
      },
      "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
      "run": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "playedOn": {
          "calendar": {
            "id": "string",
            "name": "string",
            "minYear": 0,
            "maxYear": 0,
            "eras": [
              {
                "name": "string"
              }
            ]
          },
          "year": 0,
          "month": 0,
          "day": 0,
          "dayOfWeek": 0,
          "yearOfEra": 0,
          "era": {
            "name": "string"
          },
          "dayOfYear": 0
        },
        "submittedAt": {},
        "status": 0,
        "judgements": [
          {
            "id": 0,
            "createdAt": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {},
            "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
            "judge": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "username": "J'on-Doe",
              "email": "john.doe@example.com",
              "about": "string",
              "admin": true,
              "bansGiven": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "bansReceived": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "modships": [
                {
                  "id": 0,
                  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
                  "user": {},
                  "leaderboardId": 0,
                  "leaderboard": {
                    "id": 0,
                    "name": "Foo Bar",
                    "slug": "foo-bar",
                    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
                  }
                }
              ],
              "participations": []
            },
            "approved": true,
            "note": "The video proof is not of sufficient quality."
          }
        ],
        "participations": [{}],
        "categoryId": 0,
        "category": {
          "id": 0,
          "leaderboardId": 0,
          "name": "Foo Bar Baz%",
          "slug": "foo-bar-baz",
          "rules": "Video proof is required.",
          "playersMin": 0,
          "playersMax": 0
        }
      },
      "comment": "string",
      "vod": "string"
    }
  ]
}
```

<h3 id="get__api_users_me-responses">Responses</h3>

| Status | Meaning                                                        | Description                                      | Schema                                  |
| ------ | -------------------------------------------------------------- | ------------------------------------------------ | --------------------------------------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)        | The `User` was found and returned successfully.. | [User](#schemauser)                     |
| 403    | [Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3) | An invalid JWT was passed in.                    | [ProblemDetails](#schemaproblemdetails) |

<aside class="success">
This operation does not require authentication
</aside>

# Schemas

<h2 id="tocS_Ban">Ban</h2>
<!-- backwards compatibility -->
<a id="schemaban"></a>
<a id="schema_Ban"></a>
<a id="tocSban"></a>
<a id="tocsban"></a>

```json
{
  "id": 0,
  "createdAt": {},
  "deletedAt": {},
  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
  "leaderboardId": 0,
  "reason": "string"
}
```

Represents a site-scoped or `Leaderboard`-scoped `Ban` tied to a `User`.

### Properties

| Name          | Type                      | Required | Restrictions | Description                                                                                           |
| ------------- | ------------------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------- |
| id            | integer(int64)            | false    | none         | The unique identifier of the `Ban`.<br /><br>Generated on creation.                                   |
| createdAt     | [Instant](#schemainstant) | true     | none         | none                                                                                                  |
| deletedAt     | [Instant](#schemainstant) | false    | none         | none                                                                                                  |
| banningUserId | string(uuid)¦null         | false    | none         | The ID of the `User` who issued the `Ban`.<br /><br>Must be a _Moderator_ or _Administrator_.         |
| bannedUserId  | string(uuid)              | true     | none         | The ID of the `User` who received the `Ban`.                                                          |
| leaderboardId | integer(int64)¦null       | false    | none         | ID of the `Leaderboard` the `Ban` belongs to.<br /><br>If this value is null, the `Ban` is site-wide. |
| reason        | string                    | true     | none         | The reason for the issued `Ban`.<br /><br>Must not be null.                                           |

<h2 id="tocS_CalendarSystem">CalendarSystem</h2>
<!-- backwards compatibility -->
<a id="schemacalendarsystem"></a>
<a id="schema_CalendarSystem"></a>
<a id="tocScalendarsystem"></a>
<a id="tocscalendarsystem"></a>

```json
{
  "id": "string",
  "name": "string",
  "minYear": 0,
  "maxYear": 0,
  "eras": [
    {
      "name": "string"
    }
  ]
}
```

### Properties

| Name    | Type                     | Required | Restrictions | Description |
| ------- | ------------------------ | -------- | ------------ | ----------- |
| id      | string¦null              | false    | read-only    | none        |
| name    | string¦null              | false    | read-only    | none        |
| minYear | integer(int32)           | false    | read-only    | none        |
| maxYear | integer(int32)           | false    | read-only    | none        |
| eras    | [[Era](#schemaera)]¦null | false    | read-only    | none        |

<h2 id="tocS_Category">Category</h2>
<!-- backwards compatibility -->
<a id="schemacategory"></a>
<a id="schema_Category"></a>
<a id="tocScategory"></a>
<a id="tocscategory"></a>

```json
{
  "id": 0,
  "leaderboardId": 0,
  "name": "Foo Bar Baz%",
  "slug": "foo-bar-baz",
  "rules": "Video proof is required.",
  "playersMin": 0,
  "playersMax": 0
}
```

Represents a `Category` tied to a `Leaderboard`.

### Properties

| Name          | Type           | Required | Restrictions | Description                                                                                                                                     |
| ------------- | -------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| id            | integer(int64) | false    | none         | The unique identifier of the `Category`.<br /><br>Generated on creation.                                                                        |
| leaderboardId | integer(int64) | true     | none         | The ID of the `Leaderboard` the `Category` is a part of.                                                                                        |
| name          | string         | true     | none         | The display name of the `Category`.                                                                                                             |
| slug          | string         | true     | none         | The URL-scoped unique identifier of the `Category`.<br /><br>Must be [2, 25] in length and consist only of alphanumeric characters and hyphens. |
| rules         | string¦null    | false    | none         | The rules of the `Category`.                                                                                                                    |
| playersMin    | integer(int32) | true     | none         | The minimum player count of the `Category`. The default is 1.                                                                                   |
| playersMax    | integer(int32) | true     | none         | The maximum player count of the `Category`. The default is `PlayersMin`.                                                                        |

<h2 id="tocS_CreateCategoryRequest">CreateCategoryRequest</h2>
<!-- backwards compatibility -->
<a id="schemacreatecategoryrequest"></a>
<a id="schema_CreateCategoryRequest"></a>
<a id="tocScreatecategoryrequest"></a>
<a id="tocscreatecategoryrequest"></a>

```json
{
  "name": "Foo Bar Baz%",
  "slug": "foo-bar-baz",
  "rules": "Video proof is required.",
  "playersMin": 1,
  "playersMax": 1,
  "leaderboardId": 0
}
```

This request object is sent when creating a `Category`.

### Properties

| Name          | Type                | Required | Restrictions | Description                                                                                                                                     |
| ------------- | ------------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| name          | string              | true     | none         | The display name of the `Category`.                                                                                                             |
| slug          | string              | true     | none         | The URL-scoped unique identifier of the `Category`.<br /><br>Must be [2, 25] in length and consist only of alphanumeric characters and hyphens. |
| rules         | string¦null         | false    | none         | The rules of the `Category`.                                                                                                                    |
| playersMin    | integer(int32)¦null | false    | none         | The minimum player count of the `Category`. The default is 1.                                                                                   |
| playersMax    | integer(int32)¦null | false    | none         | The maximum player count of the `Category`. The default is `PlayersMin`.                                                                        |
| leaderboardId | integer(int64)      | true     | none         | The ID of the `Leaderboard` the `Category` is a part of.                                                                                        |

<h2 id="tocS_CreateJudgementRequest">CreateJudgementRequest</h2>
<!-- backwards compatibility -->
<a id="schemacreatejudgementrequest"></a>
<a id="schema_CreateJudgementRequest"></a>
<a id="tocScreatejudgementrequest"></a>
<a id="tocscreatejudgementrequest"></a>

```json
{
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
  "note": "The video proof is not of sufficient quality.",
  "approved": true
}
```

This request object is sent when creating a `Judgement`.

### Properties

| Name     | Type         | Required | Restrictions | Description                                                                                                                                      |
| -------- | ------------ | -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| runId    | string(uuid) | false    | none         | The ID of the `Run` that is being judged.                                                                                                        |
| note     | string¦null  | false    | none         | A comment elaborating on the `Judgement`'s decision. Must have a value when the<br>affected `Run` is not approved (`Approved` is null or false). |
| approved | boolean¦null | false    | none         | The `Judgement`'s decision. May be null, true, or false.                                                                                         |

<h2 id="tocS_CreateLeaderboardBanRequest">CreateLeaderboardBanRequest</h2>
<!-- backwards compatibility -->
<a id="schemacreateleaderboardbanrequest"></a>
<a id="schema_CreateLeaderboardBanRequest"></a>
<a id="tocScreateleaderboardbanrequest"></a>
<a id="tocscreateleaderboardbanrequest"></a>

```json
{
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "reason": "Abusive or hateful conduct.",
  "leaderboardId": 0
}
```

This request object is sent when banning a `User` from a `Leaderboard`.

### Properties

| Name          | Type           | Required | Restrictions | Description                                                  |
| ------------- | -------------- | -------- | ------------ | ------------------------------------------------------------ |
| userId        | string(uuid)   | true     | none         | The ID of the `User` which is banned.                        |
| reason        | string         | true     | none         | The reason for the `User`'s ban.                             |
| leaderboardId | integer(int64) | true     | none         | The ID of the `Leaderboard` from which the `User` is banned. |

<h2 id="tocS_CreateLeaderboardRequest">CreateLeaderboardRequest</h2>
<!-- backwards compatibility -->
<a id="schemacreateleaderboardrequest"></a>
<a id="schema_CreateLeaderboardRequest"></a>
<a id="tocScreateleaderboardrequest"></a>
<a id="tocscreateleaderboardrequest"></a>

```json
{
  "name": "Foo Bar",
  "slug": "foo-bar"
}
```

This request object is sent when creating a `Leaderboard`.

### Properties

| Name | Type        | Required | Restrictions | Description                                                                                                                                        |
| ---- | ----------- | -------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| name | string¦null | false    | none         | The display name of the `Leaderboard` to create.                                                                                                   |
| slug | string¦null | false    | none         | The URL-scoped unique identifier of the `Leaderboard`.<br /><br>Must be [2, 80] in length and consist only of alphanumeric characters and hyphens. |

<h2 id="tocS_CreateModshipRequest">CreateModshipRequest</h2>
<!-- backwards compatibility -->
<a id="schemacreatemodshiprequest"></a>
<a id="schema_CreateModshipRequest"></a>
<a id="tocScreatemodshiprequest"></a>
<a id="tocscreatemodshiprequest"></a>

```json
{
  "leaderboardId": 0,
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b"
}
```

This request object is sent when promoting a `User` to _Moderator_ for a `Leaderboard`.

### Properties

| Name          | Type           | Required | Restrictions | Description                                                             |
| ------------- | -------------- | -------- | ------------ | ----------------------------------------------------------------------- |
| leaderboardId | integer(int64) | true     | none         | The ID of the `Leaderboard` the `User` should become a _Moderator_ for. |
| userId        | string(uuid)   | true     | none         | The ID of the `User` who should be promoted.                            |

<h2 id="tocS_CreateParticipationRequest">CreateParticipationRequest</h2>
<!-- backwards compatibility -->
<a id="schemacreateparticipationrequest"></a>
<a id="schema_CreateParticipationRequest"></a>
<a id="tocScreateparticipationrequest"></a>
<a id="tocscreateparticipationrequest"></a>

```json
{
  "comment": "string",
  "vod": "string",
  "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
  "isSubmitter": true
}
```

This request object is sent when creating a `Participation` for a `User` on a `Run`.

### Properties

| Name        | Type         | Required | Restrictions | Description                                                                 |
| ----------- | ------------ | -------- | ------------ | --------------------------------------------------------------------------- |
| comment     | string¦null  | false    | none         | An optional comment about the `Participation`.                              |
| vod         | string¦null  | false    | none         | An optional link to video proof of the `Run`.                               |
| runnerId    | string(uuid) | true     | none         | The ID of the `User` who is participating.                                  |
| runId       | string(uuid) | true     | none         | The ID of the `Run` the `Participation` is created on.                      |
| isSubmitter | boolean      | true     | none         | Indicates whether the `Participation` is for the `User` who is creating it. |

<h2 id="tocS_CreateRunRequest">CreateRunRequest</h2>
<!-- backwards compatibility -->
<a id="schemacreaterunrequest"></a>
<a id="schema_CreateRunRequest"></a>
<a id="tocScreaterunrequest"></a>
<a id="tocscreaterunrequest"></a>

```json
{
  "playedOn": {
    "calendar": {
      "id": "string",
      "name": "string",
      "minYear": 0,
      "maxYear": 0,
      "eras": [
        {
          "name": "string"
        }
      ]
    },
    "year": 0,
    "month": 0,
    "day": 0,
    "dayOfWeek": 0,
    "yearOfEra": 0,
    "era": {
      "name": "string"
    },
    "dayOfYear": 0
  },
  "submittedAt": {},
  "status": 0,
  "categoryId": 0
}
```

This request object is sent when creating a `Run`.

### Properties

| Name        | Type                          | Required | Restrictions | Description                                                                                                                                     |
| ----------- | ----------------------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| playedOn    | [LocalDate](#schemalocaldate) | true     | none         | none                                                                                                                                            |
| submittedAt | [Instant](#schemainstant)     | true     | none         | none                                                                                                                                            |
| status      | [RunStatus](#schemarunstatus) | true     | none         | The status of the `Run`.<br /><br> - 0: Created<br /><br> - 1: Submitted<br /><br> - 2: Pending<br /><br> - 3: Approved<br /><br> - 4: Rejected |
| categoryId  | integer(int64)                | true     | none         | The ID of the `Category` for the `Run`.                                                                                                         |

<h2 id="tocS_CreateSiteBanRequest">CreateSiteBanRequest</h2>
<!-- backwards compatibility -->
<a id="schemacreatesitebanrequest"></a>
<a id="schema_CreateSiteBanRequest"></a>
<a id="tocScreatesitebanrequest"></a>
<a id="tocscreatesitebanrequest"></a>

```json
{
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "reason": "Abusive or hateful conduct."
}
```

This request object is sent when banning a `User` from the site.

### Properties

| Name   | Type         | Required | Restrictions | Description                           |
| ------ | ------------ | -------- | ------------ | ------------------------------------- |
| userId | string(uuid) | true     | none         | The ID of the `User` which is banned. |
| reason | string       | true     | none         | The reason as to the `User`'s ban.    |

<h2 id="tocS_Era">Era</h2>
<!-- backwards compatibility -->
<a id="schemaera"></a>
<a id="schema_Era"></a>
<a id="tocSera"></a>
<a id="tocsera"></a>

```json
{
  "name": "string"
}
```

### Properties

| Name | Type        | Required | Restrictions | Description |
| ---- | ----------- | -------- | ------------ | ----------- |
| name | string¦null | false    | read-only    | none        |

<h2 id="tocS_Instant">Instant</h2>
<!-- backwards compatibility -->
<a id="schemainstant"></a>
<a id="schema_Instant"></a>
<a id="tocSinstant"></a>
<a id="tocsinstant"></a>

```json
{}
```

### Properties

_None_

<h2 id="tocS_IsoDayOfWeek">IsoDayOfWeek</h2>
<!-- backwards compatibility -->
<a id="schemaisodayofweek"></a>
<a id="schema_IsoDayOfWeek"></a>
<a id="tocSisodayofweek"></a>
<a id="tocsisodayofweek"></a>

```json
0
```

### Properties

| Name        | Type           | Required | Restrictions | Description |
| ----------- | -------------- | -------- | ------------ | ----------- |
| _anonymous_ | integer(int32) | false    | none         | none        |

#### Enumerated Values

| Property    | Value |
| ----------- | ----- |
| _anonymous_ | 0     |
| _anonymous_ | 1     |
| _anonymous_ | 2     |
| _anonymous_ | 3     |
| _anonymous_ | 4     |
| _anonymous_ | 5     |
| _anonymous_ | 6     |
| _anonymous_ | 7     |

<h2 id="tocS_Judgement">Judgement</h2>
<!-- backwards compatibility -->
<a id="schemajudgement"></a>
<a id="schema_Judgement"></a>
<a id="tocSjudgement"></a>
<a id="tocsjudgement"></a>

```json
{
  "id": 0,
  "createdAt": {},
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
  "run": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "playedOn": {
      "calendar": {
        "id": "string",
        "name": "string",
        "minYear": 0,
        "maxYear": 0,
        "eras": [
          {
            "name": "string"
          }
        ]
      },
      "year": 0,
      "month": 0,
      "day": 0,
      "dayOfWeek": 0,
      "yearOfEra": 0,
      "era": {
        "name": "string"
      },
      "dayOfYear": 0
    },
    "submittedAt": {},
    "status": 0,
    "judgements": [
      {
        "id": 0,
        "createdAt": {},
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {},
        "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
        "judge": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "username": "J'on-Doe",
          "email": "john.doe@example.com",
          "about": "string",
          "admin": true,
          "bansGiven": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "bansReceived": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "modships": [
            {
              "id": 0,
              "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
              "user": {},
              "leaderboardId": 0,
              "leaderboard": {
                "id": 0,
                "name": "Foo Bar",
                "slug": "foo-bar",
                "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
              }
            }
          ],
          "participations": [
            {
              "id": 0,
              "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
              "runner": {},
              "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
              "run": {},
              "comment": "string",
              "vod": "string"
            }
          ]
        },
        "approved": true,
        "note": "The video proof is not of sufficient quality."
      }
    ],
    "participations": [
      {
        "id": 0,
        "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
        "runner": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "username": "J'on-Doe",
          "email": "john.doe@example.com",
          "about": "string",
          "admin": true,
          "bansGiven": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "bansReceived": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "modships": [
            {
              "id": 0,
              "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
              "user": {},
              "leaderboardId": 0,
              "leaderboard": {
                "id": 0,
                "name": "Foo Bar",
                "slug": "foo-bar",
                "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
              }
            }
          ],
          "participations": [{}]
        },
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {},
        "comment": "string",
        "vod": "string"
      }
    ],
    "categoryId": 0,
    "category": {
      "id": 0,
      "leaderboardId": 0,
      "name": "Foo Bar Baz%",
      "slug": "foo-bar-baz",
      "rules": "Video proof is required.",
      "playersMin": 0,
      "playersMax": 0
    }
  },
  "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
  "judge": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "J'on-Doe",
    "email": "john.doe@example.com",
    "about": "string",
    "admin": true,
    "bansGiven": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "bansReceived": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "modships": [
      {
        "id": 0,
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "user": {},
        "leaderboardId": 0,
        "leaderboard": {
          "id": 0,
          "name": "Foo Bar",
          "slug": "foo-bar",
          "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
        }
      }
    ],
    "participations": [
      {
        "id": 0,
        "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
        "runner": {},
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "playedOn": {
            "calendar": {
              "id": "string",
              "name": "string",
              "minYear": 0,
              "maxYear": 0,
              "eras": [
                {
                  "name": "string"
                }
              ]
            },
            "year": 0,
            "month": 0,
            "day": 0,
            "dayOfWeek": 0,
            "yearOfEra": 0,
            "era": {
              "name": "string"
            },
            "dayOfYear": 0
          },
          "submittedAt": {},
          "status": 0,
          "judgements": [
            {
              "id": 0,
              "createdAt": {},
              "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
              "run": {},
              "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
              "judge": {},
              "approved": true,
              "note": "The video proof is not of sufficient quality."
            }
          ],
          "participations": [{}],
          "categoryId": 0,
          "category": {
            "id": 0,
            "leaderboardId": 0,
            "name": "Foo Bar Baz%",
            "slug": "foo-bar-baz",
            "rules": "Video proof is required.",
            "playersMin": 0,
            "playersMax": 0
          }
        },
        "comment": "string",
        "vod": "string"
      }
    ]
  },
  "approved": true,
  "note": "The video proof is not of sufficient quality."
}
```

Represents a decision made by a _Moderator_ (`User`) about a `Run`.

### Properties

| Name      | Type                      | Required | Restrictions | Description                                                                                                                                      |
| --------- | ------------------------- | -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| id        | integer(int64)            | false    | none         | The unique identifier of the `Judgement`.<br /><br>Generated on creation.                                                                        |
| createdAt | [Instant](#schemainstant) | true     | none         | none                                                                                                                                             |
| runId     | string(uuid)              | true     | none         | The ID of the `Run` which is being judged.                                                                                                       |
| run       | [Run](#schemarun)         | true     | none         | Represents an entry on a `Category`.                                                                                                             |
| judgeId   | string(uuid)              | true     | none         | The ID of the _Moderator_ (`User`) who is making the `Judgement`.                                                                                |
| judge     | [User](#schemauser)       | true     | none         | Represents a user account registered on the website.                                                                                             |
| approved  | boolean¦null              | false    | none         | The `Judgement`'s decision. May be null, true, or false.                                                                                         |
| note      | string                    | true     | none         | A comment elaborating on the `Judgement`'s decision. Must have a value when the<br>affected `Run` is not approved (`Approved` is null or false). |

<h2 id="tocS_JudgementViewModel">JudgementViewModel</h2>
<!-- backwards compatibility -->
<a id="schemajudgementviewmodel"></a>
<a id="schema_JudgementViewModel"></a>
<a id="tocSjudgementviewmodel"></a>
<a id="tocsjudgementviewmodel"></a>

```json
{
  "id": 0,
  "approved": true,
  "createdAt": "2022-01-01T12:34:56Z / 2022-01-01T12:34:56+01:00",
  "note": "string",
  "modId": "0aeba34e-b992-424e-9c3d-bdb4652ba7ca",
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73"
}
```

Represents a decision made by a _Moderator_ (`User`) about a `Run`.<br />
See: LeaderboardBackend.Models.Entities.Judgement.

### Properties

| Name      | Type           | Required | Restrictions | Description                                                                                                                                      |
| --------- | -------------- | -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| id        | integer(int64) | false    | none         | The unique identifier of the `Judgement`.                                                                                                        |
| approved  | boolean¦null   | false    | none         | The `Judgement`'s decision. May be null, true, or false.<br /><br>`Note` will be non-empty when the decision is null or false.                   |
| createdAt | string¦null    | false    | none         | The time the `Judgement` was made.                                                                                                               |
| note      | string¦null    | false    | none         | A comment elaborating on the `Judgement`'s decision. Will have a value when the<br>affected `Run` is not approved (`Approved` is null or false). |
| modId     | string(uuid)   | false    | none         | The ID of the _Moderator_ (`User`) who made the `Judgement`.                                                                                     |
| runId     | string(uuid)   | false    | none         | The ID of the `Run` which was judged.                                                                                                            |

<h2 id="tocS_Leaderboard">Leaderboard</h2>
<!-- backwards compatibility -->
<a id="schemaleaderboard"></a>
<a id="schema_Leaderboard"></a>
<a id="tocSleaderboard"></a>
<a id="tocsleaderboard"></a>

```json
{
  "id": 0,
  "name": "Foo Bar",
  "slug": "foo-bar",
  "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
}
```

Represents a collection of `Category` entities.

### Properties

| Name  | Type           | Required | Restrictions | Description                                                                                                                                        |
| ----- | -------------- | -------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| id    | integer(int64) | false    | none         | The unique identifier of the `Leaderboard`.<br /><br>Generated on creation.                                                                        |
| name  | string         | true     | none         | The display name of the `Leaderboard` to create.                                                                                                   |
| slug  | string         | true     | none         | The URL-scoped unique identifier of the `Leaderboard`.<br /><br>Must be [2, 80] in length and consist only of alphanumeric characters and hyphens. |
| rules | string¦null    | false    | none         | The general rules for the Leaderboard.                                                                                                             |

<h2 id="tocS_LocalDate">LocalDate</h2>
<!-- backwards compatibility -->
<a id="schemalocaldate"></a>
<a id="schema_LocalDate"></a>
<a id="tocSlocaldate"></a>
<a id="tocslocaldate"></a>

```json
{
  "calendar": {
    "id": "string",
    "name": "string",
    "minYear": 0,
    "maxYear": 0,
    "eras": [
      {
        "name": "string"
      }
    ]
  },
  "year": 0,
  "month": 0,
  "day": 0,
  "dayOfWeek": 0,
  "yearOfEra": 0,
  "era": {
    "name": "string"
  },
  "dayOfYear": 0
}
```

### Properties

| Name      | Type                                    | Required | Restrictions | Description |
| --------- | --------------------------------------- | -------- | ------------ | ----------- |
| calendar  | [CalendarSystem](#schemacalendarsystem) | false    | none         | none        |
| year      | integer(int32)                          | false    | none         | none        |
| month     | integer(int32)                          | false    | none         | none        |
| day       | integer(int32)                          | false    | none         | none        |
| dayOfWeek | [IsoDayOfWeek](#schemaisodayofweek)     | false    | none         | none        |
| yearOfEra | integer(int32)                          | false    | read-only    | none        |
| era       | [Era](#schemaera)                       | false    | none         | none        |
| dayOfYear | integer(int32)                          | false    | read-only    | none        |

<h2 id="tocS_LoginRequest">LoginRequest</h2>
<!-- backwards compatibility -->
<a id="schemaloginrequest"></a>
<a id="schema_LoginRequest"></a>
<a id="tocSloginrequest"></a>
<a id="tocsloginrequest"></a>

```json
{
  "email": "john.doe@example.com",
  "password": "P4ssword"
}
```

This request object is sent when a `User` is attempting to log in.

### Properties

| Name     | Type          | Required | Restrictions | Description                                                                                                                                                                                                                   |
| -------- | ------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| email    | string(email) | true     | none         | The `User`'s email address.                                                                                                                                                                                                   |
| password | string        | true     | none         | The `User`'s password. It:<br><ul><li>supports Unicode;</li><li>must be [8, 80] in length;</li><li>must have at least:</li><ul><li>one uppercase letter;</li><li>one lowercase letter; and</li><li>one number.</li></ul></ul> |

<h2 id="tocS_LoginResponse">LoginResponse</h2>
<!-- backwards compatibility -->
<a id="schemaloginresponse"></a>
<a id="schema_LoginResponse"></a>
<a id="tocSloginresponse"></a>
<a id="tocsloginresponse"></a>

```json
{
  "token": "string"
}
```

This response object is received upon a successful log-in request.

### Properties

| Name  | Type   | Required | Restrictions | Description                                                  |
| ----- | ------ | -------- | ------------ | ------------------------------------------------------------ |
| token | string | true     | none         | A JSON Web Token to authenticate and authorize queries with. |

<h2 id="tocS_Modship">Modship</h2>
<!-- backwards compatibility -->
<a id="schemamodship"></a>
<a id="schema_Modship"></a>
<a id="tocSmodship"></a>
<a id="tocsmodship"></a>

```json
{
  "id": 0,
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "user": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "J'on-Doe",
    "email": "john.doe@example.com",
    "about": "string",
    "admin": true,
    "bansGiven": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "bansReceived": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "modships": [
      {
        "id": 0,
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "user": {},
        "leaderboardId": 0,
        "leaderboard": {
          "id": 0,
          "name": "Foo Bar",
          "slug": "foo-bar",
          "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
        }
      }
    ],
    "participations": [
      {
        "id": 0,
        "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
        "runner": {},
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "playedOn": {
            "calendar": {
              "id": "string",
              "name": "string",
              "minYear": 0,
              "maxYear": 0,
              "eras": [
                {
                  "name": "string"
                }
              ]
            },
            "year": 0,
            "month": 0,
            "day": 0,
            "dayOfWeek": 0,
            "yearOfEra": 0,
            "era": {
              "name": "string"
            },
            "dayOfYear": 0
          },
          "submittedAt": {},
          "status": 0,
          "judgements": [
            {
              "id": 0,
              "createdAt": {},
              "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
              "run": {},
              "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
              "judge": {},
              "approved": true,
              "note": "The video proof is not of sufficient quality."
            }
          ],
          "participations": [{}],
          "categoryId": 0,
          "category": {
            "id": 0,
            "leaderboardId": 0,
            "name": "Foo Bar Baz%",
            "slug": "foo-bar-baz",
            "rules": "Video proof is required.",
            "playersMin": 0,
            "playersMax": 0
          }
        },
        "comment": "string",
        "vod": "string"
      }
    ]
  },
  "leaderboardId": 0,
  "leaderboard": {
    "id": 0,
    "name": "Foo Bar",
    "slug": "foo-bar",
    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
  }
}
```

Represents the _Moderator_ status of a `User`.

### Properties

| Name          | Type                              | Required | Restrictions | Description                                                             |
| ------------- | --------------------------------- | -------- | ------------ | ----------------------------------------------------------------------- |
| id            | integer(int64)                    | false    | none         | The unique identifier of the `Modship`.<br /><br>Generated on creation. |
| userId        | string(uuid)                      | true     | none         | The ID of the _Moderator_ (`User`).                                     |
| user          | [User](#schemauser)               | false    | none         | Represents a user account registered on the website.                    |
| leaderboardId | integer(int64)                    | true     | none         | The ID of the `Leaderboard` the `User` is a _Moderator_ for.            |
| leaderboard   | [Leaderboard](#schemaleaderboard) | false    | none         | Represents a collection of `Category` entities.                         |

<h2 id="tocS_Participation">Participation</h2>
<!-- backwards compatibility -->
<a id="schemaparticipation"></a>
<a id="schema_Participation"></a>
<a id="tocSparticipation"></a>
<a id="tocsparticipation"></a>

```json
{
  "id": 0,
  "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
  "runner": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "username": "J'on-Doe",
    "email": "john.doe@example.com",
    "about": "string",
    "admin": true,
    "bansGiven": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "bansReceived": [
      {
        "id": 0,
        "createdAt": {},
        "deletedAt": {},
        "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
        "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
        "leaderboardId": 0,
        "reason": "string"
      }
    ],
    "modships": [
      {
        "id": 0,
        "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
        "user": {},
        "leaderboardId": 0,
        "leaderboard": {
          "id": 0,
          "name": "Foo Bar",
          "slug": "foo-bar",
          "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
        }
      }
    ],
    "participations": [
      {
        "id": 0,
        "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
        "runner": {},
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "playedOn": {
            "calendar": {
              "id": "string",
              "name": "string",
              "minYear": 0,
              "maxYear": 0,
              "eras": [
                {
                  "name": "string"
                }
              ]
            },
            "year": 0,
            "month": 0,
            "day": 0,
            "dayOfWeek": 0,
            "yearOfEra": 0,
            "era": {
              "name": "string"
            },
            "dayOfYear": 0
          },
          "submittedAt": {},
          "status": 0,
          "judgements": [
            {
              "id": 0,
              "createdAt": {},
              "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
              "run": {},
              "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
              "judge": {},
              "approved": true,
              "note": "The video proof is not of sufficient quality."
            }
          ],
          "participations": [{}],
          "categoryId": 0,
          "category": {
            "id": 0,
            "leaderboardId": 0,
            "name": "Foo Bar Baz%",
            "slug": "foo-bar-baz",
            "rules": "Video proof is required.",
            "playersMin": 0,
            "playersMax": 0
          }
        },
        "comment": "string",
        "vod": "string"
      }
    ]
  },
  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
  "run": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "playedOn": {
      "calendar": {
        "id": "string",
        "name": "string",
        "minYear": 0,
        "maxYear": 0,
        "eras": [
          {
            "name": "string"
          }
        ]
      },
      "year": 0,
      "month": 0,
      "day": 0,
      "dayOfWeek": 0,
      "yearOfEra": 0,
      "era": {
        "name": "string"
      },
      "dayOfYear": 0
    },
    "submittedAt": {},
    "status": 0,
    "judgements": [
      {
        "id": 0,
        "createdAt": {},
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {},
        "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
        "judge": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "username": "J'on-Doe",
          "email": "john.doe@example.com",
          "about": "string",
          "admin": true,
          "bansGiven": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "bansReceived": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "modships": [
            {
              "id": 0,
              "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
              "user": {},
              "leaderboardId": 0,
              "leaderboard": {
                "id": 0,
                "name": "Foo Bar",
                "slug": "foo-bar",
                "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
              }
            }
          ],
          "participations": [
            {
              "id": 0,
              "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
              "runner": {},
              "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
              "run": {},
              "comment": "string",
              "vod": "string"
            }
          ]
        },
        "approved": true,
        "note": "The video proof is not of sufficient quality."
      }
    ],
    "participations": [
      {
        "id": 0,
        "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
        "runner": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "username": "J'on-Doe",
          "email": "john.doe@example.com",
          "about": "string",
          "admin": true,
          "bansGiven": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "bansReceived": [
            {
              "id": 0,
              "createdAt": {},
              "deletedAt": {},
              "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
              "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
              "leaderboardId": 0,
              "reason": "string"
            }
          ],
          "modships": [
            {
              "id": 0,
              "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
              "user": {},
              "leaderboardId": 0,
              "leaderboard": {
                "id": 0,
                "name": "Foo Bar",
                "slug": "foo-bar",
                "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
              }
            }
          ],
          "participations": [{}]
        },
        "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
        "run": {},
        "comment": "string",
        "vod": "string"
      }
    ],
    "categoryId": 0,
    "category": {
      "id": 0,
      "leaderboardId": 0,
      "name": "Foo Bar Baz%",
      "slug": "foo-bar-baz",
      "rules": "Video proof is required.",
      "playersMin": 0,
      "playersMax": 0
    }
  },
  "comment": "string",
  "vod": "string"
}
```

Represents the participation of a `User` on a `Run`.

### Properties

| Name     | Type                | Required | Restrictions | Description                                                                   |
| -------- | ------------------- | -------- | ------------ | ----------------------------------------------------------------------------- |
| id       | integer(int64)      | false    | none         | The unique identifier of the `Participation`.<br /><br>Generated on creation. |
| runnerId | string(uuid)        | true     | none         | The ID of the `User` who is participating.                                    |
| runner   | [User](#schemauser) | true     | none         | Represents a user account registered on the website.                          |
| runId    | string(uuid)        | true     | none         | The ID of the `Run` the `Participation` is created on.                        |
| run      | [Run](#schemarun)   | true     | none         | Represents an entry on a `Category`.                                          |
| comment  | string¦null         | false    | none         | An optional comment about the `Participation`.                                |
| vod      | string¦null         | false    | none         | An optional link to video proof of the `Run`.                                 |

<h2 id="tocS_ProblemDetails">ProblemDetails</h2>
<!-- backwards compatibility -->
<a id="schemaproblemdetails"></a>
<a id="schema_ProblemDetails"></a>
<a id="tocSproblemdetails"></a>
<a id="tocsproblemdetails"></a>

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "property1": null,
  "property2": null
}
```

### Properties

| Name                     | Type                | Required | Restrictions | Description |
| ------------------------ | ------------------- | -------- | ------------ | ----------- |
| **additionalProperties** | any                 | false    | none         | none        |
| type                     | string¦null         | false    | none         | none        |
| title                    | string¦null         | false    | none         | none        |
| status                   | integer(int32)¦null | false    | none         | none        |
| detail                   | string¦null         | false    | none         | none        |
| instance                 | string¦null         | false    | none         | none        |

<h2 id="tocS_RegisterRequest">RegisterRequest</h2>
<!-- backwards compatibility -->
<a id="schemaregisterrequest"></a>
<a id="schema_RegisterRequest"></a>
<a id="tocSregisterrequest"></a>
<a id="tocsregisterrequest"></a>

```json
{
  "username": "J'on-Doe",
  "email": "john.doe@example.com",
  "password": "P4ssword",
  "passwordConfirm": "string"
}
```

This request object is sent when a `User` is attempting to register.

### Properties

| Name            | Type          | Required | Restrictions | Description                                                                                                                                                                                                                                                                                                                                                                                              |
| --------------- | ------------- | -------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| username        | string        | true     | none         | The username of the `User`. It:<br><ul><li>must be [2, 25] in length;</li><li>must be made up of letters sandwiching zero or one of:</li><ul><li>hyphen;</li><li>underscore; or</li><li>apostrophe</li></ul></ul><br>Usernames are saved case-sensitively, but matcehd against case-insensitively.<br>A `User` may not register with the name 'Cool' when another `User` with the name 'cool'<br>exists. |
| email           | string(email) | true     | none         | The `User`'s email address.                                                                                                                                                                                                                                                                                                                                                                              |
| password        | string        | true     | none         | The `User`'s password. It:<br><ul><li>supports Unicode;</li><li>must be [8, 80] in length;</li><li>must have at least:</li><ul><li>one uppercase letter;</li><li>one lowercase letter; and</li><li>one number.</li></ul></ul>                                                                                                                                                                            |
| passwordConfirm | string        | true     | none         | The password confirmation. This value must match `Password`.                                                                                                                                                                                                                                                                                                                                             |

<h2 id="tocS_RemoveModshipRequest">RemoveModshipRequest</h2>
<!-- backwards compatibility -->
<a id="schemaremovemodshiprequest"></a>
<a id="schema_RemoveModshipRequest"></a>
<a id="tocSremovemodshiprequest"></a>
<a id="tocsremovemodshiprequest"></a>

```json
{
  "leaderboardId": 0,
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b"
}
```

This request object is sent when demoting a `User` as a _Moderator_ from a `Leaderboard`.

### Properties

| Name          | Type           | Required | Restrictions | Description                                                    |
| ------------- | -------------- | -------- | ------------ | -------------------------------------------------------------- |
| leaderboardId | integer(int64) | true     | none         | The ID of the `Leaderboard` the `User` should be demoted from. |
| userId        | string(uuid)   | true     | none         | The ID of the `User` who should be demoted.                    |

<h2 id="tocS_Run">Run</h2>
<!-- backwards compatibility -->
<a id="schemarun"></a>
<a id="schema_Run"></a>
<a id="tocSrun"></a>
<a id="tocsrun"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "playedOn": {
    "calendar": {
      "id": "string",
      "name": "string",
      "minYear": 0,
      "maxYear": 0,
      "eras": [
        {
          "name": "string"
        }
      ]
    },
    "year": 0,
    "month": 0,
    "day": 0,
    "dayOfWeek": 0,
    "yearOfEra": 0,
    "era": {
      "name": "string"
    },
    "dayOfYear": 0
  },
  "submittedAt": {},
  "status": 0,
  "judgements": [
    {
      "id": 0,
      "createdAt": {},
      "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
      "run": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "playedOn": {
          "calendar": {
            "id": "string",
            "name": "string",
            "minYear": 0,
            "maxYear": 0,
            "eras": [
              {
                "name": "string"
              }
            ]
          },
          "year": 0,
          "month": 0,
          "day": 0,
          "dayOfWeek": 0,
          "yearOfEra": 0,
          "era": {
            "name": "string"
          },
          "dayOfYear": 0
        },
        "submittedAt": {},
        "status": 0,
        "judgements": [],
        "participations": [
          {
            "id": 0,
            "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
            "runner": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "username": "J'on-Doe",
              "email": "john.doe@example.com",
              "about": "string",
              "admin": true,
              "bansGiven": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "bansReceived": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "modships": [
                {
                  "id": 0,
                  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
                  "user": {},
                  "leaderboardId": 0,
                  "leaderboard": {
                    "id": 0,
                    "name": "Foo Bar",
                    "slug": "foo-bar",
                    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
                  }
                }
              ],
              "participations": [{}]
            },
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {},
            "comment": "string",
            "vod": "string"
          }
        ],
        "categoryId": 0,
        "category": {
          "id": 0,
          "leaderboardId": 0,
          "name": "Foo Bar Baz%",
          "slug": "foo-bar-baz",
          "rules": "Video proof is required.",
          "playersMin": 0,
          "playersMax": 0
        }
      },
      "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
      "judge": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [
          {
            "id": 0,
            "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
            "user": {},
            "leaderboardId": 0,
            "leaderboard": {
              "id": 0,
              "name": "Foo Bar",
              "slug": "foo-bar",
              "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
            }
          }
        ],
        "participations": [
          {
            "id": 0,
            "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
            "runner": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "playedOn": {
                "calendar": {
                  "id": "string",
                  "name": "string",
                  "minYear": 0,
                  "maxYear": 0,
                  "eras": [{}]
                },
                "year": 0,
                "month": 0,
                "day": 0,
                "dayOfWeek": 0,
                "yearOfEra": 0,
                "era": {
                  "name": "string"
                },
                "dayOfYear": 0
              },
              "submittedAt": {},
              "status": 0,
              "judgements": [],
              "participations": [{}],
              "categoryId": 0,
              "category": {
                "id": 0,
                "leaderboardId": 0,
                "name": "Foo Bar Baz%",
                "slug": "foo-bar-baz",
                "rules": "Video proof is required.",
                "playersMin": 0,
                "playersMax": 0
              }
            },
            "comment": "string",
            "vod": "string"
          }
        ]
      },
      "approved": true,
      "note": "The video proof is not of sufficient quality."
    }
  ],
  "participations": [
    {
      "id": 0,
      "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
      "runner": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [
          {
            "id": 0,
            "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
            "user": {},
            "leaderboardId": 0,
            "leaderboard": {
              "id": 0,
              "name": "Foo Bar",
              "slug": "foo-bar",
              "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
            }
          }
        ],
        "participations": [{}]
      },
      "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
      "run": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "playedOn": {
          "calendar": {
            "id": "string",
            "name": "string",
            "minYear": 0,
            "maxYear": 0,
            "eras": [
              {
                "name": "string"
              }
            ]
          },
          "year": 0,
          "month": 0,
          "day": 0,
          "dayOfWeek": 0,
          "yearOfEra": 0,
          "era": {
            "name": "string"
          },
          "dayOfYear": 0
        },
        "submittedAt": {},
        "status": 0,
        "judgements": [
          {
            "id": 0,
            "createdAt": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {},
            "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
            "judge": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "username": "J'on-Doe",
              "email": "john.doe@example.com",
              "about": "string",
              "admin": true,
              "bansGiven": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "bansReceived": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "modships": [
                {
                  "id": 0,
                  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
                  "user": {},
                  "leaderboardId": 0,
                  "leaderboard": {
                    "id": 0,
                    "name": "Foo Bar",
                    "slug": "foo-bar",
                    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
                  }
                }
              ],
              "participations": [{}]
            },
            "approved": true,
            "note": "The video proof is not of sufficient quality."
          }
        ],
        "participations": [],
        "categoryId": 0,
        "category": {
          "id": 0,
          "leaderboardId": 0,
          "name": "Foo Bar Baz%",
          "slug": "foo-bar-baz",
          "rules": "Video proof is required.",
          "playersMin": 0,
          "playersMax": 0
        }
      },
      "comment": "string",
      "vod": "string"
    }
  ],
  "categoryId": 0,
  "category": {
    "id": 0,
    "leaderboardId": 0,
    "name": "Foo Bar Baz%",
    "slug": "foo-bar-baz",
    "rules": "Video proof is required.",
    "playersMin": 0,
    "playersMax": 0
  }
}
```

Represents an entry on a `Category`.

### Properties

| Name           | Type                                    | Required | Restrictions | Description                                                                                                                                     |
| -------------- | --------------------------------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | string(uuid)                            | false    | none         | The unique identifier of the `Run`.<br /><br>Generated on creation.                                                                             |
| playedOn       | [LocalDate](#schemalocaldate)           | true     | none         | none                                                                                                                                            |
| submittedAt    | [Instant](#schemainstant)               | true     | none         | none                                                                                                                                            |
| status         | [RunStatus](#schemarunstatus)           | true     | none         | The status of the `Run`.<br /><br> - 0: Created<br /><br> - 1: Submitted<br /><br> - 2: Pending<br /><br> - 3: Approved<br /><br> - 4: Rejected |
| judgements     | [[Judgement](#schemajudgement)]¦null    | false    | none         | A collection of `Judgement`s made about the `Run`.                                                                                              |
| participations | [[Participation](#schemaparticipation)] | true     | none         | A collection of `Participation`s on the `Run`.                                                                                                  |
| categoryId     | integer(int64)                          | true     | none         | The ID of the `Category` for `Run`.                                                                                                             |
| category       | [Category](#schemacategory)             | false    | none         | Represents a `Category` tied to a `Leaderboard`.                                                                                                |

<h2 id="tocS_RunStatus">RunStatus</h2>
<!-- backwards compatibility -->
<a id="schemarunstatus"></a>
<a id="schema_RunStatus"></a>
<a id="tocSrunstatus"></a>
<a id="tocsrunstatus"></a>

```json
0
```

The status of the `Run`.<br /> - 0: Created<br /> - 1: Submitted<br /> - 2: Pending<br /> - 3: Approved<br /> - 4: Rejected

### Properties

| Name        | Type           | Required | Restrictions | Description                                                                                                                                     |
| ----------- | -------------- | -------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| _anonymous_ | integer(int32) | false    | none         | The status of the `Run`.<br /><br> - 0: Created<br /><br> - 1: Submitted<br /><br> - 2: Pending<br /><br> - 3: Approved<br /><br> - 4: Rejected |

#### Enumerated Values

| Property    | Value |
| ----------- | ----- |
| _anonymous_ | 0     |
| _anonymous_ | 1     |
| _anonymous_ | 2     |
| _anonymous_ | 3     |
| _anonymous_ | 4     |

<h2 id="tocS_UpdateParticipationRequest">UpdateParticipationRequest</h2>
<!-- backwards compatibility -->
<a id="schemaupdateparticipationrequest"></a>
<a id="schema_UpdateParticipationRequest"></a>
<a id="tocSupdateparticipationrequest"></a>
<a id="tocsupdateparticipationrequest"></a>

```json
{
  "comment": "string",
  "vod": "string"
}
```

This request object is sent when updating a `Participation`.

### Properties

| Name    | Type        | Required | Restrictions | Description                          |
| ------- | ----------- | -------- | ------------ | ------------------------------------ |
| comment | string¦null | false    | none         | A comment about the `Participation`. |
| vod     | string      | true     | none         | A link to video proof of the `Run`.  |

<h2 id="tocS_User">User</h2>
<!-- backwards compatibility -->
<a id="schemauser"></a>
<a id="schema_User"></a>
<a id="tocSuser"></a>
<a id="tocsuser"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "username": "J'on-Doe",
  "email": "john.doe@example.com",
  "about": "string",
  "admin": true,
  "bansGiven": [
    {
      "id": 0,
      "createdAt": {},
      "deletedAt": {},
      "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
      "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
      "leaderboardId": 0,
      "reason": "string"
    }
  ],
  "bansReceived": [
    {
      "id": 0,
      "createdAt": {},
      "deletedAt": {},
      "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
      "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
      "leaderboardId": 0,
      "reason": "string"
    }
  ],
  "modships": [
    {
      "id": 0,
      "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
      "user": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [],
        "participations": [
          {
            "id": 0,
            "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
            "runner": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "playedOn": {
                "calendar": {
                  "id": "string",
                  "name": "string",
                  "minYear": 0,
                  "maxYear": 0,
                  "eras": [{}]
                },
                "year": 0,
                "month": 0,
                "day": 0,
                "dayOfWeek": 0,
                "yearOfEra": 0,
                "era": {
                  "name": "string"
                },
                "dayOfYear": 0
              },
              "submittedAt": {},
              "status": 0,
              "judgements": [
                {
                  "id": 0,
                  "createdAt": {},
                  "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
                  "run": {},
                  "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
                  "judge": {},
                  "approved": true,
                  "note": "The video proof is not of sufficient quality."
                }
              ],
              "participations": [{}],
              "categoryId": 0,
              "category": {
                "id": 0,
                "leaderboardId": 0,
                "name": "Foo Bar Baz%",
                "slug": "foo-bar-baz",
                "rules": "Video proof is required.",
                "playersMin": 0,
                "playersMax": 0
              }
            },
            "comment": "string",
            "vod": "string"
          }
        ]
      },
      "leaderboardId": 0,
      "leaderboard": {
        "id": 0,
        "name": "Foo Bar",
        "slug": "foo-bar",
        "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
      }
    }
  ],
  "participations": [
    {
      "id": 0,
      "runnerId": "6041080c-ea72-492a-8d6c-afe87b5b414d",
      "runner": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "username": "J'on-Doe",
        "email": "john.doe@example.com",
        "about": "string",
        "admin": true,
        "bansGiven": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "bansReceived": [
          {
            "id": 0,
            "createdAt": {},
            "deletedAt": {},
            "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
            "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
            "leaderboardId": 0,
            "reason": "string"
          }
        ],
        "modships": [
          {
            "id": 0,
            "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
            "user": {},
            "leaderboardId": 0,
            "leaderboard": {
              "id": 0,
              "name": "Foo Bar",
              "slug": "foo-bar",
              "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
            }
          }
        ],
        "participations": []
      },
      "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
      "run": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "playedOn": {
          "calendar": {
            "id": "string",
            "name": "string",
            "minYear": 0,
            "maxYear": 0,
            "eras": [
              {
                "name": "string"
              }
            ]
          },
          "year": 0,
          "month": 0,
          "day": 0,
          "dayOfWeek": 0,
          "yearOfEra": 0,
          "era": {
            "name": "string"
          },
          "dayOfYear": 0
        },
        "submittedAt": {},
        "status": 0,
        "judgements": [
          {
            "id": 0,
            "createdAt": {},
            "runId": "78c33d18-170c-44d3-a227-b3194f134f73",
            "run": {},
            "judgeId": "c82684f6-664d-40d2-a9f0-11e1f5a1c4e5",
            "judge": {
              "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
              "username": "J'on-Doe",
              "email": "john.doe@example.com",
              "about": "string",
              "admin": true,
              "bansGiven": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "bansReceived": [
                {
                  "id": 0,
                  "createdAt": {},
                  "deletedAt": {},
                  "banningUserId": "104d3069-e80d-47de-b006-5175742bbefc",
                  "bannedUserId": "fed236d1-93e2-41a8-a221-657fea36af39",
                  "leaderboardId": 0,
                  "reason": "string"
                }
              ],
              "modships": [
                {
                  "id": 0,
                  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
                  "user": {},
                  "leaderboardId": 0,
                  "leaderboard": {
                    "id": 0,
                    "name": "Foo Bar",
                    "slug": "foo-bar",
                    "rules": "Timer starts on selecting New Game and ends when the final boss is beaten."
                  }
                }
              ],
              "participations": []
            },
            "approved": true,
            "note": "The video proof is not of sufficient quality."
          }
        ],
        "participations": [{}],
        "categoryId": 0,
        "category": {
          "id": 0,
          "leaderboardId": 0,
          "name": "Foo Bar Baz%",
          "slug": "foo-bar-baz",
          "rules": "Video proof is required.",
          "playersMin": 0,
          "playersMax": 0
        }
      },
      "comment": "string",
      "vod": "string"
    }
  ]
}
```

Represents a user account registered on the website.

### Properties

| Name           | Type                                         | Required | Restrictions | Description                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------- | -------------------------------------------- | -------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id             | string(uuid)                                 | false    | none         | The unique identifier of the `User`.<br /><br>Generated on creation.                                                                                                                                                                                                                                                                                                                                                |
| username       | string                                       | true     | none         | The username of the `User`. It:<br><ul><li>must be [2, 25] in length;</li><li>must be made up of alphanumeric characters around zero or one of:</li><ul><li>hyphen;</li><li>underscore; or</li><li>apostrophe</li></ul></ul><br>Usernames are saved case-sensitively, but matcehd against case-insensitively.<br>A `User` may not register with the name 'Cool' when another `User` with the name 'cool'<br>exists. |
| email          | string                                       | true     | none         | The `User`'s email address.                                                                                                                                                                                                                                                                                                                                                                                         |
| about          | string¦null                                  | false    | none         | The `User`'s personal description, displayed on their profile.                                                                                                                                                                                                                                                                                                                                                      |
| admin          | boolean                                      | true     | none         | The `User`'s administrator status.                                                                                                                                                                                                                                                                                                                                                                                  |
| bansGiven      | [[Ban](#schemaban)]¦null                     | false    | none         | The `Ban`s the `User` has issued.                                                                                                                                                                                                                                                                                                                                                                                   |
| bansReceived   | [[Ban](#schemaban)]¦null                     | false    | none         | The `Ban`s the `User` has received.                                                                                                                                                                                                                                                                                                                                                                                 |
| modships       | [[Modship](#schemamodship)]¦null             | false    | none         | The `Modship`s associated with the `User`.                                                                                                                                                                                                                                                                                                                                                                          |
| participations | [[Participation](#schemaparticipation)]¦null | false    | none         | The `Participation`s associated with the `User`.                                                                                                                                                                                                                                                                                                                                                                    |
