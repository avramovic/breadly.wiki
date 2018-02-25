Breadly uses JWT (json web token) to accomplish authentication. Once you get your token, you must add it to the authorization header, like this: `Authorization: Bearer <your-token-here>` or as query parameter: `?token=<your-token-here>`

Here are the endpoints you can use:

## Register

`POST /api/auth/register`

| Field | Required |
|-------|---------:|
| email | yes |
| password | yes |

E-mail and password are required, but you can post any fields you want to create with the user (they must match column names in your `users` table).

## Login

`POST /api/auth/login`

| Field | Required |
|-------|---------:|
| email | yes |
| password | yes |

Just post email and password and you will get JWT token.

## Get profile

`GET /api/auth/profile`

> NOTE: Authorization is required for this endpoint.

## Update profile

`POST /api/auth/profile`

> NOTE: Authorization is required for this endpoint.
