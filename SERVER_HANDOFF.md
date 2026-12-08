# Handing the Fairview server to the customer

This is the runbook for physically moving the already-running Fairview server
from Jonik's network to the customer's own location. The machine is fully set
up and is serving the live site today. Nothing about the app, the accounts or
the domain changes. The only thing that changes is which network the box is
plugged into, and with it, its local IP address.

For setting up a brand-new machine from scratch, see
[CLIENT_MACHINE_SETUP.md](CLIENT_MACHINE_SETUP.md) instead.

| | |
| --- | --- |
| Machine name | `fairviewcommunitycenter` |
| Login user | `fairview` (has `sudo`) |
| OS | Ubuntu 26.04 LTS |
| Current address | `192.168.4.67` on Jonik's network, which **will change** |
| Network ports | Wired `enp2s0f0`; USB Wi-Fi `wlx002e2d301cd5` (2.4 GHz only) |

## Why a new IP address doesn't break the site

The public site never uses the box's local IP. Two outbound connections do
all the work, and both work from any network with internet access:

- **The Cloudflare Tunnel** (`cloudflared-fairview` service) dials *out* to
  Cloudflare. Visitors to `fairviewcommunitycenter.com` reach the box through
  it, so there is no port forwarding, static IP or router change to make.
- **The GitHub Actions runner** dials *out* to GitHub and waits for deploys,
  so code updates keep arriving automatically.

The local IP only matters for someone logging in over SSH **from the same
network**.

## Who does what

| | Does what |
| --- | --- |
| **Jonik** | Prepares the box before it leaves (Part 1), and updates his own SSH settings afterward (Part 4). |
| **Customer / their IT** | Plugs it in at the venue (Part 2), finds its new address, and reserves that address in the router (Part 3). |

---

## Part 1 — Before the box leaves (Jonik)

Do these in order. Step 1.6 disconnects the box from Jonik's Wi-Fi, so it
comes last.

### 1.1 Turn on DHCP for the wired port

Right now the Ethernet port is **not** set to ask for an IP address. Plugged
into the customer's network as-is, it would get no address and the site would
stay down. Edit the network config:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Make the `ethernets` section read:

```yaml
  ethernets:
    enp2s0f0:
      match:
        macaddress: 74:27:ea:bd:7a:43
      set-name: enp2s0f0
      dhcp4: true
      optional: true
```

`optional: true` keeps boot from stalling for two minutes if the cable is
ever unplugged. Check the file parses with `sudo netplan generate`, which should
print nothing. Leave the `wifis` section alone for now: removing it is step 1.6.

### 1.2 Change the login password

The current `fairview` password was shared during setup, so replace it:

```bash
passwd
```

Give the new password to the customer privately (in person or by phone, not
email or chat). Write it down for yourself too if you'll keep supporting the
box.

### 1.3 Decide on remote access for Jonik

Once the box is on the customer's network, Jonik's computer can't reach it
over SSH any more. Code updates still deploy on their own through the runner.
Pick one:

- **No remote shell (simplest).** Updates still deploy automatically. Anything
  else needs someone on site, or Jonik at the venue. Jonik's SSH key can stay
  in `~/.ssh/authorized_keys` for on-site visits, or be removed if the customer
  prefers (see Part 4).
- **SSH through the Cloudflare Tunnel.** Add a hostname such as
  `ssh.fairviewcommunitycenter.com` → `ssh://localhost:22` to the
  `fairview-event-center` tunnel, behind a Cloudflare Access policy for
  Jonik's email only. This matches how `demori-remote` already works in
  Jonik's SSH config. Set it up **before** the move, while it can still be
  tested from the LAN.

Agree with the customer which one they want. Remote access is their call.

### 1.4 Take a backup of the data

The bookings, inquiries and site content live in `/var/www/fairview/data`.
It isn't in git, so copy it off before the box travels:

```bash
# From Jonik's PC
ssh fairview 'tar czf - -C /var/www/fairview data' > fairview-data-$(date +%F).tar.gz
```

### 1.5 Tell the customer when the site will be down

The site is **down from shutdown until the box is plugged in again** at the
venue. Visitors see a Cloudflare error page (1033) during that time. Pick a
time when nobody is likely to be booking, and agree it with the customer.

> **Keeping the site up during the move (optional).** The old server
> (jonikhomesrv) still has a stopped copy of Fairview that can cover the gap.
> Only use it for a long gap (more than a day), because bookings made on it
> have to be copied back afterward. Run these commands on the old box:
>
> 1. Copy current data onto the old box, then run
>    `pm2 start fairviewApi && sudo systemctl start cloudflared-fairview`.
> 2. Shut the new box down (step 1.6).
> 3. Once the new box is back up at the venue, run
>    `pm2 stop fairviewApi && pm2 save && sudo systemctl stop cloudflared-fairview`,
>    then copy `/var/www/fairview/data` from the old box back to the new one
>    and run `pm2 restart fairviewApi` there.
>
> Never leave **both** connectors running together for more than a few
> minutes. Cloudflare splits visitors between them, and bookings end up on
> two different boxes.

### 1.6 Remove Jonik's home Wi-Fi, then shut down

The box has Jonik's home Wi-Fi name and password saved. Delete them before it
leaves. Doing this **ends the SSH session**, so do it at the box's own
keyboard and screen, or as the last thing over SSH:

```bash
sudo nano /etc/netplan/00-installer-config.yaml   # delete the whole "wifis:" section
sudo netplan generate                             # must print nothing
sudo shutdown -h now
```

Don't run `netplan apply` here. The change takes effect when the box next
starts up, at the venue.

---

## Part 2 — At the venue (customer)

### What the location needs

- **A wired Ethernet connection** to the venue's router or network switch.
  The box *is* the website, and its USB Wi-Fi adapter is a slow, 2.4 GHz-only
  one. If Wi-Fi really is the only option, see Troubleshooting below.
- **Always-on power.** A battery backup (UPS) is worth it if power blips are
  common. If the box is off, the site is down.
- **Normal outbound internet.** Most home and small-business routers allow
  this by default. If your network has a strict firewall, ask your IT to
  allow these **outbound** connections. Nothing inbound needs opening.
  - TCP and UDP port **7844**, used by the Cloudflare Tunnel
  - TCP port **443** (HTTPS), used for GitHub updates and general use

### Plugging it in

1. Connect the Ethernet cable and the power cable.
2. Press the power button. It needs no keyboard or screen.
3. Wait about **3 minutes**.
4. On any phone or computer, open **https://fairviewcommunitycenter.com**. If
   the site loads, the move worked.

---

## Part 3 — Find the new address and reserve it (customer / IT)

The site works without this step. It's needed so that whoever looks after the
box can find it on the network later.

**Finding the address**, any one of these:

- Your router's admin page, under "connected devices" or "DHCP clients". Look
  for **`fairviewcommunitycenter`**, or the wired MAC address
  `74:27:ea:bd:7a:43`.
- From a Mac, Linux or (usually) Windows computer on the same network:
  `ping fairviewcommunitycenter.local`
- At the box itself, with a keyboard and screen: log in, then run
  `hostname -I`. The first address shown is the one you want.

**Reserving it.** In the router, create a **DHCP reservation** (sometimes
called a "static lease" or "fixed IP") for MAC `74:27:ea:bd:7a:43`. The box
then keeps the same address after every reboot. Write the address down and
send it to Jonik.

---

## Part 4 — After the move (Jonik)

- **Check the site from outside** once the customer says it's plugged in:

  ```bash
  curl -s -o /dev/null -w '%{http_code}\n' https://fairviewcommunitycenter.com/
  curl -s -o /dev/null -w '%{http_code}\n' https://fairviewcommunitycenter.com/api/products
  ```

  Both should print `200`.
- **Prove deploys still work:** GitHub → Actions → **Deploy production** →
  *Run workflow*. It should go green. Under Settings → Actions → Runners,
  `fairviewcommunitycenter-fairview` should show **Idle**.
- **Update your SSH config** if you'll ever log in on site or over a VPN.
  Change `HostName` under `Host fairview` in `~/.ssh/config` to the new
  address (or to `ssh.fairviewcommunitycenter.com` if you set that up in
  step 1.3).
- **If the customer wants no access for Jonik:** on the box, remove the line
  ending in `fairview-deploy` from `/home/fairview/.ssh/authorized_keys`.
- **Retire Fairview on the old server** once the new box has been stable for a
  week or two. On jonikhomesrv: `pm2 delete fairviewApi && pm2 save`; remove
  `/etc/nginx/sites-enabled/fairview` and `/etc/systemd/system/cloudflared-fairview.service`,
  then reload nginx and run `systemctl daemon-reload`; optionally delete
  `/var/www/fairview`. Leave everything belonging to demori and MarketBot
  alone.

## Go-live checklist

- [ ] Ethernet DHCP turned on (1.1)
- [ ] Login password changed and given to the customer privately (1.2)
- [ ] Remote-access decision made with the customer (1.3)
- [ ] Data backed up (1.4)
- [ ] Downtime time agreed with the customer (1.5)
- [ ] Jonik's home Wi-Fi removed before shutdown (1.6)
- [ ] Box wired and powered at the venue; site loads over HTTPS (Part 2)
- [ ] New IP address found, reserved in the router, and sent to Jonik (Part 3)
- [ ] Manual "Deploy production" run is green; runner shows Idle (Part 4)
- [ ] A test inquiry or booking arrives as expected
- [ ] Box rebooted once at the venue and the site came back on its own

## Troubleshooting

All the commands below run **on the box**, at its keyboard or over SSH.

- **The site shows Cloudflare "Error 1033" or "Tunnel not found".** The tunnel
  isn't connected. Check in this order:
  1. Does the box have an address? Run `hostname -I`. No `192.168…` or
     `10.…` address means no network: check the cable, and check that step 1.1
     was done (`cat /etc/netplan/*.yaml` should show `dhcp4: true` under
     `enp2s0f0`).
  2. Does it have internet? Run `curl -sI https://github.com | head -1`.
  3. Is the tunnel running? Run `systemctl status cloudflared-fairview` and
     `journalctl -u cloudflared-fairview -n 30`. Repeated connection
     timeouts there usually mean a firewall is blocking outbound port 7844.
- **The site shows a 502 error.** The tunnel is fine, but the app isn't
  running. Run `pm2 status` and `pm2 logs fairviewApi --lines 40 --nostream`.
- **Wi-Fi is the only option at the venue.** Add the venue's network to
  `/etc/netplan/00-installer-config.yaml`:

  ```yaml
    wifis:
      wlx002e2d301cd5:
        dhcp4: true
        access-points:
          "Venue-WiFi-Name":
            password: "the-wifi-password"
  ```

  Then run `sudo netplan apply`. Expect slower page loads, and some dropouts
  on a busy 2.4 GHz network. A cable is still the better fix.
- **A deploy ran on the wrong machine.** Only one runner,
  `fairviewcommunitycenter-fairview`, should be registered under Settings →
  Actions → Runners. Remove any other.
