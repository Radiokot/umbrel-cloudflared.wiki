# How to set up Cloudflare Tunnel on your Umbrel

The Cloudflare Tunnel app allows you setting up a secure tunnel to access your Umbrel apps from the Internet using Cloudflare network. With Tunnel, you do not send traffic to an external IP — instead, this app containing a lightweight tunneling daemon (cloudflared) creates outbound-only connections to Cloudflare's global network.

**In order to use Cloudflare Tunnel Umbrel app, you must have a set-up Cloudflare account with added domains.**

## Create a tunnel on Cloudflare
1. Open the [Cloudflare Zero trust dashboard](https://one.dash.cloudflare.com/), expand the Access menu section and go to the Tunnels page
<img width=200 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/65fa59d0-299a-42a1-8c5c-b6c2ce3230bc" />

2. Create a new tunnel by clicking the "Create a tunnel" button: in the creation form, enter the name of your tunnel and click the "Save tunnel" button
<img width=800 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/25bee4fe-39ba-402f-9026-0ca6e0f5f2b3" />

## Configure the Umbrel tunnel app
1. From your newly created tunnel configuration page, copy the connector running command. It doesn't matter which environment you select at the top – each command contains the same token
<img width=800 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/8bba203b-04ea-4a42-b6ad-d4eafd187aa4" />

2. Open the Cloudflare Tunnel Umbrel app dashboard and go to Settings. Paste the copied command to the "Connector token" field and click the "Save & Restart" button
<img width=400 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/6e42971b-ba79-4c4d-8b0e-1c79a4cfa743" />

3. Wait for the tunnel to restart. Once it is running, you'll see that there are no routes – we'll add them next.
<img width=700 src="https://github.com/Radiokot/umbrel-cloudflared/assets/5675681/08d6c41c-22c9-4e28-b5d9-22eccf5baca0" />

## Add the routes
