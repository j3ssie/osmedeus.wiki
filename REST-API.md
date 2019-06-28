### Beautify Postman dashboard

Full API Endpoint will be updated [here](https://documenter.getpostman.com/view/7482578/S1a626XR?version=latest).

![Postman Dashboard](https://user-images.githubusercontent.com/23289085/60317344-d0e10f80-9998-11e9-9976-77116ca6e76a.png)


**_Note that **duckduckgo.com** is an example target, replace it depending on your target._**


#### API Config
You gonna need JWT token to reach out the endpoints. But first, we gonna need to define the credentials to verify the authentication process.
So check out the login [API](https://documenter.getpostman.com/view/7482578/S1a626XR?version=latest#60fee8fe-4830-4ab5-86af-909b7964305b) first 


*** 

### Security concern
**_Protips_**: you can access the UI or even the API safe by using ssh forwarding using this command (make sure you're enable `GatewayPorts yes` in your `/etc/ssh/sshd_config`)
```
ssh -L 5000:localhost:5000 root@your_remote_server
```

Because this API allows executing command on your server so `@local_only` and `@jwt_required` decorators on core endpoints are really important.

If you wanna run it remote just remove `@local_only` decorators or run the server with `--remote` options but make sure you know that are you doing.

### Others best practice

Make sure change `JWT_SECRET_KEY` and the CORS origin on `core/app.py` to where you host the UI.

```
#just for testing whitelist your domain if you wanna run this server remotely
cors = CORS(app, resources={r"/*": {"origins": "*"}})

...

# setup jwt secret, make sure you change this!
app.config['JWT_SECRET_KEY'] = '-----BEGIN RSA PRIVATE KEY-----' # go ahead, spider

```

You need to create your own cert.
Go to `Osmedeus/core/certs/` then delete cert.pem and key.pem in this folder and create your own cert by this command below.

```
openssl req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365
```




