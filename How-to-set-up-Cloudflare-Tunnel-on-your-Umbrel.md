The [Cloudflare Tunnel app](https://apps.umbrel.com/app/cloudflared) allows you setting up a secure tunnel to access your Umbrel apps from the Internet using Cloudflare network. With Tunnel, you do not send traffic to an external IP — instead, this app containing a lightweight tunneling daemon (cloudflared) creates outbound-only connections to Cloudflare's global network.

> In order to use app, you must have a set-up Cloudflare account with added domains.
>
> Only web apps can be exposed. Cloudflare Tunnel only supports HTTP(S) and WebSocket traffic. Other protocols, like in Electrum or Stratum, will not pass through.
>
> ⚠ Apps accessible from the Internet incentivize attackers and bots to hack into them. Only expose harmless apps or those having strong internal access control.

## Create a tunnel on Cloudflare
1. Open the [Cloudflare dashboard](https://dash.cloudflare.com/). On the menu on the left, expand the Network section and go to the Tunnels page:

<img width="200" src="https://github.com/user-attachments/assets/0666c87f-dc46-4dda-b481-55919990e38c" />

---

2. Create a new tunnel by clicking the "Create Tunnel" button: 
- Enter the name of your tunnel (it will only be shown in the Cloudflare dashboard)
- Click the "Create tunnel" button:

<img width=500 src="https://github.com/user-attachments/assets/870a7396-a5c2-497e-9a8b-af4f23f2c8fe" />

## Configure the Umbrel tunnel app
1. From your newly created tunnel summary Cloudflare, copy the running command. It doesn't matter which environment you select at the top – each command contains the same token.

<img width=500 src="https://github.com/user-attachments/assets/861b99f2-ea87-481e-993b-b550a60a0639" />

> ⚠ Handle this command carefully. It includes a sensitive token that allows the connector to run. Anyone with access to this token will be able to run the tunnel.

---

2. Open the Cloudflare Tunnel Umbrel app dashboard and go to Settings. Paste the copied command to the "Connector token" field and click the "Save & Restart" button:
<img width=400 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/6e42971b-ba79-4c4d-8b0e-1c79a4cfa743" />

---

3. Wait for the tunnel to restart. Once it is running, you'll see that there are no routes – we'll add them next.
<img width=700 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/08d6c41c-22c9-4e28-b5d9-22eccf5baca0" />

## Add routes to expose apps

Go to the tunnel configuration page on Cloudflare and enter the Routes tab:

<img width=700 src="https://github.com/user-attachments/assets/8540383c-e5a1-4c16-840b-f12433a53137" />

To add a new route, click the "Add route" button and select the "Published application" option.

<img width=400 alt="image" src="https://github.com/user-attachments/assets/2474d80f-5bd2-405f-accc-3a51342599f1" />

> 💡 You can add [as many routes as you want](https://github.com/Radiokot/umbrel-cloudflared/discussions/2) under the Routes tab. No need to run multiple tunnels for this.

### Simple: route to an unprotected app
If the app you want to expose is not protected by the Umbrel authentication (you don't have to enter the Umbrel password to access it), expose it by adding a route from a desired subdomain directly to the app port. 
For example, to expose the mempool app on port 3006, fill the hostname creation form as in the following example:

<img width=500 src="https://github.com/user-attachments/assets/bdf9b7e9-02d7-4028-b0ca-39c11727a2b2" />

Here, we've specified the subdomain and the domain to access the app from the Internet. In the "Service URL" section, we've entered the URL under which you visit the app in the local network – in this case, it is `http://rp4.local:3006`, but your Umbrel's hostname will be different.

### Advanced: route to a protected app

If the app you want to expose is protected by the Umbrel authentication (you have to enter the Umbrel password to access it), there are two ways do the thing:
- Either disable the Umbrel auth for it by adding the `PROXY_AUTH_ADD: "false"` app proxy env option to the app docker-compose file, and then expose the app as an unprotected one;
- Or make a route directly to the app web interface container by finding out its internal hostname and port, which is to be described below.

> ⚠ Apps accessible from the Internet incentivize attackers and bots to hack into them. If you expose a protected app, make sure it has strong internal access control.

To find out the name of the app web interface container, you have to examine its docker-compose file in the Umbrel apps repository, but unlike the first option with disabling the auth, this one doesn't require SSH access to your Umbrel. 

For example, let's expose the PhotoPrism app, which not only has its own access control, but is also protected by Umbrel.

1. Find the app directory in the [Umbrel apps repository](https://github.com/getumbrel/umbrel-apps?search=1). For PhotoPrism, it is `photoprism`;
2. Under the app directory, open the `docker-compose.yml` file;
3. At the top of the file, take a look at [`app_proxy` configuration](https://github.com/getumbrel/umbrel-apps/blob/f4bd3f09698c3ef82c3ac178fdb173ef632224eb/photoprism/docker-compose.yml#L3-L7). We are looking for the `APP_HOST` and `APP_PORT` options:
<img width=300 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/af44fe28-00fd-4121-b425-5f2780627926" />

If `APP_HOST` or `APP_PORT` option instead of a value has a variable reference, like `${ELECTRS_APP_PORT}`, look for the value in the `exports.sh` file under the app directory.

So, from the docker-compose file, we've found out that the PhotoPrism web interface is directly accessible at `photoprism_web_1:8087`. This address only works within the private Umbrel local network, but the tunnel app is also in it, so the address is reachable.

Fill the Cloudflare route creation form as in the following example:

<img width=500 src="https://github.com/user-attachments/assets/9f060448-fe51-4612-958a-773e859add34" />

Here, we've specified the subdomain and the domain to access the app from the Internet. In the service section, we've entered the internal app hostname and port – in this case it is `http://photoprism_web_1:8087`, but for other apps they will be different.


### Verify your route
1. Open the Cloudflare Tunnel Umbrel app dashboard and check if your newly added routes have appeared:
<img width=700 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/a0bcccaf-1c7f-4825-a226-87ae614ca2cf" />

2. Follow the route public endpoint by clicking it and check if your app is accessible:
<img width=300 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/f112b086-f667-4abd-a3b8-a252550ff7d1" />

