The Cloudflare Tunnel app allows you setting up a secure tunnel to access your Umbrel apps from the Internet using Cloudflare network. With Tunnel, you do not send traffic to an external IP — instead, this app containing a lightweight tunneling daemon (cloudflared) creates outbound-only connections to Cloudflare's global network.

> In order to use app, you must have a set-up Cloudflare account with added domains.

> ⚠ Apps accessible from the Internet incentivize attackers and bots to hack into them. Only expose harmless apps or those having strong internal access control.

## Create a tunnel on Cloudflare
1. Open the [Cloudflare Zero trust dashboard](https://one.dash.cloudflare.com/), expand the Access menu section and go to the Tunnels page:
<img width=200 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/65fa59d0-299a-42a1-8c5c-b6c2ce3230bc" />

---

2. Create a new tunnel by clicking the "Create a tunnel" button: in the creation form, enter the name of your tunnel and click the "Save tunnel" button:
<img width=800 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/25bee4fe-39ba-402f-9026-0ca6e0f5f2b3" />


## Configure the Umbrel tunnel app
1. From your newly created tunnel configuration page on Cloudflare, copy the connector running command. It doesn't matter which environment you select at the top – each command contains the same token.
<img width=800 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/8bba203b-04ea-4a42-b6ad-d4eafd187aa4" />

> ⚠ **Store your token carefully.** This command includes a sensitive token that allows the connector to run. Anyone with access to this token will be able to run the tunnel.

---

2. Open the Cloudflare Tunnel Umbrel app dashboard and go to Settings. Paste the copied command to the "Connector token" field and click the "Save & Restart" button:
<img width=400 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/6e42971b-ba79-4c4d-8b0e-1c79a4cfa743" />

---

3. Wait for the tunnel to restart. Once it is running, you'll see that there are no routes – we'll add them next.
<img width=700 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/08d6c41c-22c9-4e28-b5d9-22eccf5baca0" />

## Add routes to expose apps

Go to the tunnel configuration page on Cloudflare and enter the "Public Hostname" tab:

<img width=850 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/5e4a3b0d-fd5e-4638-9392-9acb29a19bb4" />

To add a new route, click the "Add a public hostname" button and follow one of the instructions below.

### Simple: route to an unprotected app
If the app you want to expose is not protected by the Umbrel authentication (you don't have to enter the Umbrel password to access it), expose it by adding a rote from a desired subdomain directly to the app port. 
For example, to expose the mempool app on port 3006, fill the hostname creation form as in the following example:
<img width=850 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/edb8f862-a274-4d13-8231-7946c50beb8a" />

Here, we've specified the subdomain and the domain to access the app from the Internet. In the service section, we've selected `HTTP` type and entered the URL under which you visit the app in the local network – in this case it is `rp4.local:3006`, but your Umbrel's hostname will be different.

### Advanced: route to a protected app

If the app you want to expose 

### Verify your route
1. Open the Cloudflare Tunnel Umbrel app dashboard and check if your newly added rote have appeared:
<img width=700 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/a0bcccaf-1c7f-4825-a226-87ae614ca2cf" />

2. Follow the route public endpoint by clicking it and check if your app is accessible:
<img width=300 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/f112b086-f667-4abd-a3b8-a252550ff7d1" />

