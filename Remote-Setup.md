### Setup Flask API server on remote server.
Allow Web UI access from remote but do not allow run command directly on it.

```
python3 core/app.py -b 0.0.0.0 -p 5000
```
or 

Because this API allows executing command on your server so by default it only allows execute command from localhost so if you specify `--remote` It's will remove local protection on that API.
```
python3 core/app.py -b 0.0.0.0 -p 5000 --remote
```

---
### Web UI connect

![Remote URL](https://user-images.githubusercontent.com/23289085/57206871-51b40880-6ff3-11e9-817f-fbefa1d94a3d.png)
Connect your UI to API Server.

---

### Running Osmedeus
**_Protips_**: `--auth="username:password"` using this option for custom credentials. 

#### Access the remote server and do screen or tmux then run 

```
./osmedeus.py -t example.com --client
```
or 
```
./osmedeus.py -t example.com --client --remote https://yourserver.com:5000
```


#### Running via Web UI.
![Execute](https://user-images.githubusercontent.com/23289085/57206948-ecace280-6ff3-11e9-9416-ceac6b0a0aa9.png)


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

#### Create your own certificate.
Navigate to `core/certs` delete cert.pem and key.pem in this folder and create your own cert by this command below.

```
openssl req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365
```
