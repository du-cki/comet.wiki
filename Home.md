### Configuring the Node

a [default configuration](https://github.com/du-cki/comet/blob/master/comet-config.toml) with the file name `comet-config.toml` will be provided in this template when you first clone the project. Fill in the config values where necessary, leave it be if you don't want to change it.

It is also necessary to put this file in the same CWD as your node so it can read from it.


### Setup

The setup has been divided into two parts (and further sub-divided for your convenience), setting up the [`server`](#server)
and setting up the `client`. At any point do you feel confused, Please refer back to this guide. Open an
[`issue`](/issues)/[`discussion`](/discussions) thread if you're still confused.


<details>
<br>
This guide has been further sub-divided into two parts, running the node and exposing the node.

<summary>Part 1</summary>

### Server Setup

<details>
<summary>systemd</summary>
<br/>

- Start by Compiling the project with

```sh
SQLX_OFFLINE=true cargo build --release
```

- After it compiles, create a [systemd configuration file](https://www.freedesktop.org/software/systemd/man/systemd-system.conf.html) at `/etc/systemd/system/` with this format:

```service
# /etc/systemd/system/comet.service
[Unit]
Description=comet
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/path/to/comet
ExecStart=/path/to/cargo run # you can get the location of `cargo` by `pwd cargo`
User=ubuntu # change this to your user.
Restart=always
TimeoutStopSec=10

[Install]
WantedBy=multi-user.target
```

- Assuming you've named the file `comet.service`, you can start the service with:

```sh
(sudo) systemctl start comet
# You can also "enable" the service so it runs on startup, run:
# (sudo) systemctl enable comet
```

- If you wish to get rid of an comet instance, run these commands:

```sh
(sudo) systemctl stop comet
(sudo) systemctl disable comet
(sudo) rm /etc/systemd/system/comet.service
```

</details>

### Exposing The Node

<details>
<summary>🌟 CloudFlare Tunnel</summary>

<sup>(This is especially convenient if you don't have an public IP to expose too.)</sup> <br>

This guide assumes you have a [`cloudflare`](https://www.cloudflare.com/) account and the [`cloudflared`](https://github.com/cloudflare/cloudflared#installing-cloudflared) CLI installed & logged in.  

- Create a tunnel with:
```sh
cloudflared tunnel create ${NAME} 
```

- Create a `config.yaml` file in the [`.cloudflared` directory](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/tunnel-useful-terms/#default-cloudflared-directory) with this format:

```yaml
url: http://localhost:3000
tunnel: ${TUNNEL_UUID}
credentials-file: ${HOME}/.cloudflared/${TUNNEL_UUID}.json # or wherever the credential file was generated to
```

- Then, Assign a [CNAME record](https://en.wikipedia.org/wiki/CNAME_record) that'll be used for your tunnel with

```sh
cloudflared tunnel route dns ${TUNNEL_UUID} ${HOSTNAME} # HOSTNAME could be comet.example.com
```

- You'll then be able to run the tunnel with:

```sh
cloudflared tunnel run
# If for some reason you get an Ingress error when you're visiting a route,
# Try running `cloudflared tunnel --config /path/your-config-file.yaml run` instead.
```

- To run the program forever, take a look at [this guide](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/tunnel-guide/local/as-a-service/).
</details>

<sup>\*_more guides coming whenever i feel like it_</sup>
</details>


---


<details>
<summary>Part 2</summary>
<br>
There are a few different ways to get an client up and ready. <br>

<sup> (Note: These configs are assuming you have default routes setup. If you have changed some routes, change it in the config also to reflect changes.) </sup>
  <br>
  
<details>
<summary>ShareX</summary>
Here's a basic config for [ShareX](https://getsharex.com/), put this in a file with the extension `sxcu` and switch up the values with `$[...]` in it.
  
```json
{
    "Name": "comet-node",
    "Version": "14.0.0", 
    "DestinationType": "ImageUploader, FileUploader",
    "RequestMethod": "POST",
    "RequestURL": "$[BASE_URL]/upload", 
    "Body": "MultipartFormData",
    "FileFormName": "file",
    "Headers": {
      "Authorization": "$[AUTH_KEY]"
    },
    "URL": "$[BASE_URL]{json:file_url}",
    "DeletionURL": "$[BASE_URL]/delete/{json:deletionUrl}",
    "ErrorMessage": "{json:message}"
}
```
</details>

<details>
<summary>iOS Shortcuts</summary>
<br>

You can get [this](https://www.icloud.com/shortcuts/6402f17417a14a9d9b6b147ec8ffd362) Apple [Shortcuts](https://en.wikipedia.org/wiki/Shortcuts_(app)) to easily upload on iOS devices. 

After getting the extension and setting it up (you will be prompted with a few questions about your node), you can simply upload a file like this:

 - Step 1: Click on the <img src="https://github.com/du-cki/comet/blob/master/.github/assets/share.png?raw=true" width="25" height="22"> (share) icon
<img src="https://github.com/du-cki/comet/blob/master/.github/assets/image_1.png?raw=true" width=25% height=25%>

 - Step 2: Scroll down and click on the "Upload to Comet ✨" Option,
<img src="https://github.com/du-cki/comet/blob/master/.github/assets/image_2.png?raw=true" width=25% height=25%>
<br>
<sup>*it may be at the very bottom (or not there at all), you can click the "Edit Actions" button to bring up all the actions, then find the shortcut, and add it.</sup> <br>
 - Step 3: Profit. The direct URL will be automatically copied.
</details>

<details>
<summary>HTTP API</summary>

These are the HTTP routes by default of comet. The routes marked with "🔒" are authenticated routes. 
<br>

__**Authentication**__ <br>

You can authenticate yourself by passing the password (set in the config file) into the `Authorization` key of the header.
<br>

__**Routes**__ <br>

<details>
<summary>[POST] /upload 🔒</summary>
<br>

The endpoint to upload a file. 
<br>

**Example request**:

```sh
curl -X POST \
  -H "Authorization: ${PASSWORD}" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@/path/to/file" \
  http://localhost:3000
```

**Example Response**:

```jsonc
HTTP/1.1 200 OK
Content-Type: application/json

{
  "file": "xyz",
  "file_url": "/media/xyz.jpeg",
  "file_size": "812323"
}
```

</details>
<details>
<summary>[DELETE] /delete/:media_id [🔒]</summary>
<br>

The endpoint to delete a previously uploaded file.
<br>

**Parameters**: <br>
    - `media_id` - the UID of the file to delete.

<br>

**Example request**:

```sh
curl -X DELETE \
  -H "Authorization: ${PASSWORD}" \
  http://localhost:3000/delete/xyz # note: file must not have an file extension.
```

**Example Response**:

```jsonc
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message": "Removed.",
}
```

</details>
<details>
<summary>[GET] /media/:media_id </summary>
<br>

The endpoint to get uploaded files.
<br>


**Parameters**: <br>
    - `media_id` - the UID of the file to retrieve.

<br>

**Example request**:

```sh
curl -X GET \
  http://localhost:3000/media/xyz.jpeg
```

**Example Response**:

```jsonc
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Length: [length of image file in bytes]

[Binary image data]
```

<br>
</details>
</details>
</details>
</details>

