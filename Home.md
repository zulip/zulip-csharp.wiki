Welcome to the zulip-csharp wiki!

All the end points that need to get implemented: [urls.py](https://github.com/zulip/zulip/blob/master/zproject/urls.py)

Endpoints are defined in their respective path, ie.
Line 116

```python
url(r'^users$', rest_dispatch,
    {'GET': 'zerver.views.users.get_members_backend',
     'POST': 'zerver.views.users.create_user_backend'}),
```

then go to https://github.com/zulip/zulip/blob/master/zerver/views/users.py

search for `def get_members_backend` and `def create_user_backend`

```python
def get_members_backend(request: HttpRequest, user_profile: UserProfile,
                        client_gravatar: bool=REQ(validator=check_bool, default=False)) -> HttpResponse:
```

This will tell you whether you need any Search parameters for a get request or whether a post request requires additional inputs. In the above case `client_gravatar` is optional. This get request doesn't require parameters.

```python
@require_realm_admin
@has_request_variables
def create_user_backend(request: HttpRequest, user_profile: UserProfile,
                        email: Text=REQ(), password: Text=REQ(), full_name_raw: Text=REQ("full_name"),
                        short_name: Text=REQ()) -> HttpResponse:
```

Here you see that this will only work if a realm admin logs in. Required inputs are all those with `REG()`. In .NET this can be done with `KeyValuePair`. See [here](https://github.com/zulip/zulip-csharp/blob/6c0be12491ec54b17b6e55d0c490ad88d37b0c73/ZulipAPI/Users/Users.cs#L21) how this was implemented.