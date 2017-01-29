This page intends to describe the process of registering a user through the `Api`

### Register user
Registers a new user.
> <kbd>POST api/v1/account/register</kbd>

Parameters

|Name| Type | Description |
|---|:---:|---|
| `username` | string | The username of the user that wants to register. |
| `password` | string | User's password. |
| `confirmpassword` | string | User's confirmation password. |

Example
```javascript
{
  "username": "username",
  "password": "password",
  "confirmpassword": "password",
}
```