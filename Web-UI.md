## Web UI
**Note that we're using self-signed certificate so make sure you trust that.**

![CA Warning](https://user-images.githubusercontent.com/23289085/57205773-144b7d00-6feb-11e9-83db-af9fe55a575b.png)

![Web UI](https://user-images.githubusercontent.com/23289085/57205740-da7a7680-6fea-11e9-8420-610f6949e141.png)

#### Local
If you're run Osmedeus on the local machine just access https://127.0.0.1:5000 and fill the credentials from your `config.conf` file. (by default, it's on `core/config.conf`)

****
#### Remote
If you're run Osmedeus server and client separately, you gonna need to change `API_URL` in the configurations sections on the Web UI.

Make sure you're filled `/api/` after the remote url (e.g: `https://whatever_your_ip/api/`).


Check out this wiki for more [details](https://github.com/j3ssie/Osmedeus/wiki/How-does-it-work) about running remote Osmedeus.