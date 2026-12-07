# Site-to-Site VPN from an On-Premises Network to Azure

You will connect an on-premises network (a home lab, an office or a branch site) to an Azure VNet with a site-to-site IPsec tunnel: the site's router or firewall on one end, an Azure VPN gateway on the other. Then you reach a private Linux VM in Azure from a device on the local LAN (`192.168.1.0/24`), and back again. No VPN client runs on that device: the router carries the tunnel for the whole network.

Any router or firewall that supports route-based IPsec with IKEv2 will work, such as UniFi, pfSense, OPNsense, Fortinet, MikroTik or Ubiquiti EdgeRouter. This lab was tested with a **UniFi** gateway, and Step 5 includes its exact settings as a worked example.

## At a glance

![Lab network: on-premises LAN, router, IPsec tunnel, Azure VNet](images/diagram.svg)

Your endpoint sends Azure-bound traffic to the site's router, its default gateway. The router encrypts it into the tunnel, over the internet, to the Azure VPN gateway, which decrypts it and delivers it to the VM.

## Before you start

**Cost: a few cents an hour.** The Basic VPN gateway is about $0.04 an hour ([2026 pricing guide](https://sedai.io/blog/microsoft-azure-pricing-guide)), and the B1s VM about $0.01. The gateway can't be stopped, only deleted, so set a $5 budget alert and run Step 8 the same day.

**Why the Basic SKU, and its catch.** A route-based Basic gateway supports site-to-site with IKEv2 ([Microsoft: VPN Gateway FAQ](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-vpn-faq)), so it's the cheapest gateway that does this lab. It has two limits:

- It can only be created from the Azure CLI or PowerShell, not the portal. Step 2 uses Cloud Shell.
- It doesn't support a custom IPsec/IKE policy ([Microsoft: crypto requirements](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-compliance-crypto)). You're stuck with Azure's default proposals, whose IKE phase uses DH group 2 (1024-bit), which is weak by today's standards. That's fine for a lab and a good point for your write-up: production would use VpnGw1AZ with a custom policy such as DH group 14 or ECP256.

You need:

- A router or firewall at your site that supports site-to-site IPsec with IKEv2, and admin access to it.
- An endpoint on the local LAN to test from. Disconnect any other VPN on it (a privacy VPN, a work VPN) while testing, or it will route `10.2.0.0/16` into the wrong tunnel.

**IP plan.** The Azure ranges must not overlap your local network. If your LAN isn't `192.168.1.0/24`, use your own range wherever this lab shows it.

| Range | Used for |
| --- | --- |
| `192.168.1.0/24` | Local LAN behind your router |
| `10.2.0.0/16` | Azure virtual network |
| `10.2.0.0/24` | `workload-subnet`, where the Azure VM lives |
| `10.2.255.0/27` | `GatewaySubnet` |

**Your public IP.** Run `curl ifconfig.me` on your endpoint and write it down; Steps 3 and 5 need it.

**Behind CGNAT?** Some ISPs share one public IP across many customers, which is called CGNAT. It's common on home and mobile broadband. If your router's WAN shows an address in `100.64.0.0`–`100.127.255.255`, you're behind it. The lab still works because your router starts the tunnel; just use the `curl ifconfig.me` IP wherever the lab asks for your public IP.

**Pre-shared key.** Generate one now and keep it in your password manager; Steps 4 and 5 both need it. On macOS or Linux: `openssl rand -hex 32`. Treat it like a password, and never commit it to GitHub.

## Part A – Build the Azure side

### Step 1 – Create the network and VM

1. Resource group: `lab-s2s-rg`, in the region closest to you.
2. Virtual network `lab-s2s-vnet`, address space `10.2.0.0/16`:
   - `workload-subnet`: `10.2.0.0/24`
   - Subnet purpose **Virtual Network Gateway** (name `GatewaySubnet`): `10.2.255.0/27`
3. VM `lab-s2s-vm`: Ubuntu Server 24.04 LTS, Standard_B1s, **Password** authentication with username `azureuser`, **Public IP: None**, NIC network security group **Basic**, public inbound ports **None**. Note its private IP (usually `10.2.0.4`).
4. On the VM's **Networking → Network settings**, add two inbound port rules that admit only the local LAN:

| Name | Source IP ranges | Protocol | Destination port | Action | Priority |
| --- | --- | --- | --- | --- | --- |
| `allow-ssh-from-onprem` | `192.168.1.0/24` | TCP | `22` | Allow | `100` |
| `allow-ping-from-onprem` | `192.168.1.0/24` | ICMPv4 | `*` | Allow | `110` |

![NSG inbound rules admitting only SSH and ping from the local LAN](images/07-vm-nsg-rules.webp)

### Step 2 – Create the Basic VPN gateway in Cloud Shell

1. Click the **Cloud Shell** icon (`>_`) in the portal's top bar, choose **Bash**, then **No storage account required**, select your subscription and click **Apply**.
2. Run these two commands:

```bash
az network public-ip create -g lab-s2s-rg -n lab-s2s-gw-pip \
  --sku Standard --allocation-method Static

az network vnet-gateway create -g lab-s2s-rg -n lab-s2s-gw \
  --vnet lab-s2s-vnet --public-ip-addresses lab-s2s-gw-pip \
  --gateway-type Vpn --vpn-type RouteBased --sku Basic --no-wait
```

3. The gateway takes 30–45 minutes and bills from now. Do Step 3 while you wait. To check progress, run this on one line; it prints `Succeeded` when done:

```bash
az network vnet-gateway show -g lab-s2s-rg -n lab-s2s-gw --query provisioningState -o tsv
```

4. When it succeeds, get the gateway's public IP and **write it down** for Step 5:

```bash
az network public-ip show -g lab-s2s-rg -n lab-s2s-gw-pip --query ipAddress -o tsv
```

![The Basic, route-based VPN gateway once provisioned (subscription ID and public IP redacted)](images/02-vpn-gateway.webp)

### Step 3 – Create the local network gateway

The local network gateway is Azure's record of your on-premises site: where its VPN device is, and which networks sit behind it. It doesn't carry traffic itself, but Azure acts on it: its address space becomes a route in the VNet.

1. Search **Local network gateways** and click **+ Create**.
2. Resource group `lab-s2s-rg`, same region, name `lab-home-lng`.
3. Endpoint: **IP address**, set to your public IP (`curl ifconfig.me`).
4. Address space: `192.168.1.0/24`.
5. Click **Review + create** → **Create**.

If your public IP changes, update it here and in your router's local identifier (Step 5).

### Step 4 – Create the connection

Wait until the gateway shows `Succeeded`, then create the connection from the gateway, not from the local network gateway.

1. Open `lab-s2s-gw` → **Connections** → **+ Add**.
2. Fill in:

| Field | Value |
| --- | --- |
| Name | `lab-home-conn` |
| Connection type | **Site-to-site (IPsec)** |
| Local network gateway | `lab-home-lng` |
| Shared key (PSK) | The key you generated in Before you start |
| IKE protocol | **IKEv2** |
| IPsec/IKE policy | **Default** (Basic can't change it) |
| Use policy-based traffic selectors | **Disable** |
| Connection mode | **ResponderOnly** |

3. Click **Create**. Its status shows **Not connected** until your router starts the tunnel in Step 5.

ResponderOnly tells Azure to wait for your router to start the tunnel, rather than trying to reach in to your site, which a NAT router or your ISP's CGNAT would block.

With Part A done, the resource group holds the VNet, VM, gateway, local network gateway and connection:

![Resources in lab-s2s-rg](images/01-resource-group.webp)

## Part B – Configure your on-premises router

### Step 5 – Create the site-to-site VPN

Every router names these fields differently, but they all need the same values. Set the crypto manually: some routers default to IKEv1, which the Basic gateway rejects.

| Setting | Value |
| --- | --- |
| VPN type | IPsec, **route-based** |
| Remote gateway / peer | The Azure gateway IP from Step 2 |
| Local interface | Your WAN |
| Pre-shared key | The same key as the Azure connection (paste, don't type) |
| Remote networks | `10.2.0.0/16` |
| Local networks | `192.168.1.0/24` |
| IKE version | **IKEv2** |
| Phase 1 (IKE) | AES-256, SHA256, DH group 2, lifetime `28800` |
| Phase 2 (ESP) | AES-256 (or AES-256-GCM), SHA256, lifetime `27000` |
| PFS | **Off** |
| Local identifier | Your public IP from `curl ifconfig.me` (essential behind CGNAT) |
| Remote identifier | The Azure gateway IP |
| NAT traversal / DPD | On (usually the default) |

**The local identifier matters.** Behind CGNAT, your router's WAN has a `100.x.x.x` address. If it introduces itself by that address, it doesn't match the IP in `lab-home-lng`, and Azure rejects it with `AUTHENTICATION_FAILED`.

After saving, the tunnel may stay down until traffic needs it: from your endpoint, run `ping 10.2.0.4` and leave it running for a minute. In Azure, `lab-home-conn` changes to **Connected**.

#### Worked example: UniFi

In the UniFi Network app, go to **Settings → VPN → Site-to-Site VPN → Create New**, and switch **Advanced** to **Manual** (on Auto, UniFi defaults to IKEv1).

| UniFi field | Value |
| --- | --- |
| VPN Type | **IPsec** |
| Name | `Azure` |
| Pre-Shared Key | Your key |
| Local IP | **WAN1** (leave it on the interface, even if it shows a `100.x` address) |
| Remote IP / Hostname | The Azure gateway IP |
| VPN Method | **Route Based** |
| Tunnel IP | Unticked (only needed for BGP) |
| Remote Networks | **Static**, `10.2.0.0/16`, then click **Add** |
| Key Exchange Version | **IKEv2** |
| IKE Encryption / Hash / DH Group / Lifetime | **AES-256** / **SHA256** / **2** / `28800` |
| ESP Encryption / Hash / Lifetime | **AES-256** / **SHA256** / `27000` |
| Perfect Forward Secrecy | **Off** |
| Local Authentication ID | **Auto**, or untick and enter your public IP if you're behind CGNAT |
| Remote Authentication ID | **Auto** (fills in the Azure gateway IP) |
| MTU / MSS | **Auto** |

![UniFi site-to-site settings (WAN and Azure IPs redacted)](images/03-unifi-s2s-settings.png)

Click **Create**. The `Azure` entry shows **Offline** until traffic triggers the tunnel.

![UniFi shows the Azure tunnel Online once traffic flows](images/04-unifi-tunnel-online.webp)

## Step 6 – Test it

| # | Where | Test | Expected result |
| --- | --- | --- | --- |
| 1 | Endpoint | `ping 10.2.0.4` | Replies with `ttl=63`: exactly one routing hop, because the internet hops are hidden inside the tunnel |
| 2 | Endpoint | `ssh azureuser@10.2.0.4` | Password prompt, then a shell on the VM |
| 3 | Azure VM (over that SSH) | `echo $SSH_CONNECTION` | First value is your endpoint's real `192.168.1.x` address: no NAT across the tunnel |
| 4 | Azure VM | `ping -c 4 <endpoint's 192.168.1.x IP>` | Replies, unless the endpoint's firewall drops pings (for example macOS stealth mode). That's the host, not the tunnel |
| 5 | Azure portal | `lab-s2s-vm` → **Networking** → NIC → **Effective routes** | `192.168.1.0/24`, next hop **Virtual network gateway** |
| 6 | Azure portal | `lab-home-conn` → **Overview** | Status **Connected**, data in and out increasing |
| 7 | On-prem router | Its VPN status page | Tunnel up / connected |

Tests 1–3 from the endpoint: ping with `ttl=63`, SSH over the tunnel, and the VM seeing the endpoint's real `192.168.1.x` address:

![Ping, SSH and $SSH_CONNECTION from the LAN](images/06-ping-ssh-from-lan.webp)

Test 6, the connection in Azure:

![lab-home-conn shows Connected](images/05-azure-connection-connected.webp)

Screenshot tests 3, 5 and 6 for your write-up. Test 3 is the key one: the VM sees your endpoint's real LAN address, because the whole network is joined through the router, not one device through a VPN client.

**Least privilege.** While the tunnel is up, the Azure VM's network can reach every device on `192.168.1.0/24`, not just your test endpoint. For anything longer-lived than a lab, restrict VPN traffic with a firewall rule on your router to specific hosts, or put the tunnel on a separate VLAN.

## Step 7 – Give the VM internet (optional)

The VM has no internet: it has no public IP, and new VNets use private subnets. Your SSH comes in over the tunnel, but the VM can't reach out. To fix that the proper way, attach a NAT gateway (about $0.045/hour):

```bash
az network public-ip create -g lab-s2s-rg -n lab-nat-pip --sku Standard --allocation-method Static
az network nat gateway create -g lab-s2s-rg -n lab-natgw --public-ip-addresses lab-nat-pip --idle-timeout 4
az network vnet subnet update -g lab-s2s-rg --vnet-name lab-s2s-vnet -n workload-subnet --nat-gateway lab-natgw
```

Then on the VM, `curl ifconfig.me` returns `lab-nat-pip`'s address: inbound through the VPN, outbound through NAT, two separate paths.

## Step 8 – Clean up (do this the same day)

1. On your router, delete or disable the site-to-site VPN.
2. In Azure, delete resource group `lab-s2s-rg`. The gateway takes 15+ minutes to delete.
3. If you enabled SSH on your router for troubleshooting, turn it off again.
4. Next day, check **Cost Management** to confirm charges have stopped.

## Troubleshooting

Your router's IPsec log tells you why the tunnel isn't coming up. Most routers use strongSwan underneath, so the messages below look the same everywhere. On UniFi, enable SSH (**Settings → Control Plane → Console → SSH**), connect with `ssh root@192.168.1.1`, and run `swanctl --log` while you `ping 10.2.0.4` from another terminal.

| Symptom or log message | Likely cause | Fix |
| --- | --- | --- |
| Tunnel shows down / Offline | No traffic yet, or the Azure connection doesn't exist | Check `lab-home-conn` exists, then `ping 10.2.0.4` to trigger the tunnel |
| `sending IKE_SA_INIT` repeating, no reply | Packets aren't reaching Azure, or replies aren't getting back | Check the Azure gateway IP. Behind CGNAT, your ISP may block IPsec: ask for a public IP |
| `AUTHENTICATION_FAILED` | Pre-shared keys differ, or the identity doesn't match | Re-paste the key on both sides; set the local identifier and `lab-home-lng`'s IP to your `curl ifconfig.me` IP |
| `NO_PROPOSAL_CHOSEN` | Crypto mismatch, often the router left on IKEv1 or auto | IKEv2, AES-256, SHA256, DH 2, PFS off |
| `TS_UNACCEPTABLE` | Networks don't match | `lab-home-lng` address space `192.168.1.0/24`; router remote network `10.2.0.0/16` |
| Connected, but `ping 10.2.0.4` times out | Another VPN on the endpoint, or NSG source wrong | Disconnect other VPNs; check Step 1's NSG rules use `192.168.1.0/24` |
| `--query: expected one argument` in Cloud Shell | The command wrapped onto two lines when pasted | Paste it as a single line |
| Worked yesterday, not today | Your public IP changed | Update `lab-home-lng` and the router's local identifier |
| SSH connects, then freezes on large output | Packets too big for the tunnel | Set the router's tunnel MSS to `1350` |

## Detection (optional)

Do this before Step 8. Both ends log the tunnel, and a SOC would watch for unexpected drops or a peer IP that changes.

**On-prem router:** its IPsec log shows every negotiation. On strongSwan-based routers such as UniFi, `swanctl --list-sas` shows the live security associations, with byte counters that rise as you ping.

**Azure:** create a Log Analytics workspace in `lab-s2s-rg`. On `lab-s2s-gw` → **Diagnostic settings** → **+ Add**, tick **TunnelDiagnosticLog** and **IKEDiagnosticLog**, and send them to the workspace. Disconnect and reconnect the tunnel from your router, wait 10–15 minutes, then run:

```kql
AzureDiagnostics
| where Category == "TunnelDiagnosticLog"
| order by TimeGenerated desc
| take 20
```

Each connect and disconnect appears as its own event. Column names vary, so check what this returns before building an alert on, say, tunnel-disconnected events.

## What you learned

| Sec+ concept | Where you saw it |
| --- | --- |
| Site-to-site VPN | A whole on-premises network joined; no VPN client on the endpoint (Steps 4–6) |
| IPsec Phase 1 (IKE) and Phase 2 (ESP) | The router's two crypto sections (Step 5) |
| Pre-shared key authentication | One shared secret on both sides, weaker than certificates (Steps 4–5) |
| Diffie-Hellman groups and key strength | DH group 2 forced by the Basic SKU; production uses group 14 or ECP (Before you start) |
| Perfect forward secrecy | Off here to match Azure's defaults; enable it with a custom policy in production (Step 5) |
| NAT traversal and CGNAT | The router initiates, Azure is ResponderOnly, identity set to the real public IP (Steps 4–5) |
| Confidentiality in transit | Traffic crosses the internet only inside the encrypted tunnel (Step 6) |
| Least privilege | NSG admits only the local LAN, and only SSH and ping (Steps 1 and 6) |
| Reduced attack surface | The VM has no public IP; it's reachable only through the tunnel (Step 1) |

## Sources

- [Microsoft: VPN Gateway FAQ](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-vpn-faq): IKE versions per SKU
- [Microsoft: cryptographic requirements](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-compliance-crypto): custom policy not on Basic; DH group 2 default
- [Microsoft: VPN devices and default IPsec/IKE parameters](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpn-devices)
- [Microsoft: create a Basic SKU gateway](https://learn.microsoft.com/azure/vpn-gateway/create-gateway-basic-sku-powershell): CLI/PowerShell only, Standard static public IP
- [Microsoft: default outbound access](https://learn.microsoft.com/azure/virtual-network/ip-services/default-outbound-access): private subnets by default
- [Sedai: Azure pricing guide 2026](https://sedai.io/blog/microsoft-azure-pricing-guide): Basic gateway price
