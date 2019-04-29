### API Config
You gonna need JWT token to reach out the endpoints. But first, we gonna need to define the credentials to verify the authentication process.

#### Setup the config
```
POST /api/config HTTP/1.1
Content-Type: application/json
User-Agent: Osmedeus v1.2
Host: 127.0.0.1:5000
Connection: close

{
    "options": {
        ...
        "WORKSPACES": "/tmp/",
        ...
        "USERNAME": "Osmedeus",
        "PASSWORD": "whatever",
        ...
    }
}
```
Don't worry this request above only can send from localhost and the password gonna auto-generated for you. But if you concern just manually put your config to `core/rest/storages/options.json`. 

----

#### Get the JWT token
```
POST /api/auth HTTP/1.1
Content-Type: application/json
User-Agent: Osmedeus v1.2
Host: 127.0.0.1:5000
Connection: close

{
    "username": "Osmedeus",
    "password": "your_password"
}
```
By default, the configuration file will auto-generated to `core/config.conf` and you will found the password in this file.

If credentials is correct you gonna get an access token. From here append `Authorization: Bearer your_access_token` to request headers to reach all other endpoints.

----

#### All other endpoints

##### Core endpoints

| Endpoint       | Purpose          | Required           |
| :--------:     | :--------:       | :--------:         |
|  `/api/cmd`    | Execute command  | JWT, local only    |
|  `/api/routines`    | Get all command of a module  | JWT, local only    |
|  `/api/activities`    | Get all status of command was executed  | JWT, local only    |

---

##### For UI endpoints
| Endpoint       | Purpose          | Required           |
| :--------:     | :--------:       | :--------:         |
|  `/api/workspace`    | List all workspace  | JWT    |
|  `/api/workspace/<string:workspace>`    | Get workspace details | JWT    |
|  `/api/logs/<string:workspace>`    | Get all command was executed on that workspace | JWT    |
|  `/api/module/<string:workspace>`    | Get report for all modules on specific workspace  | JWT    |
|  `/wscdn/<path:filename>`    | Serve raw content below workspace folder  | None    |

### Security concern
**_Protips_**: you can access the UI or even the API safe by using ssh forwarding using this command (make sure you're enable `GatewayPorts yes` in your `/etc/ssh/sshd_config`)
```
ssh -L 5000:localhost:5000 root@your_remote_server
```

Because this API allows executing command on your server so `@local_only` and `@jwt_required` decorators on core endpoints are really important.

If you wanna run it remote just remove `@local_only` decorators but make sure you know that are you doing.

### Others best practice

Make sure change `JWT_SECRET_KEY` and the CORS origin on `core/app.py` to where you host the UI.

```
#just for testing whitelist your domain if you wanna run this server remotely
cors = CORS(app, resources={r"/*": {"origins": "*"}})

...

# setup jwt secret, make sure you change this!
app.config['JWT_SECRET_KEY'] = '-----BEGIN RSA PRIVATE KEY-----' # go ahead, spider

```



