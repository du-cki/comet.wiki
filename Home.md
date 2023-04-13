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
User=faaz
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

