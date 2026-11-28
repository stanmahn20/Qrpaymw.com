# Deploying QRPAYMW to qrpaymw.com

Follow in order. Total time: about two hours the first time. You need a server, the domain, and your PayChangu dashboard.

## 1. Get a server and point the domain at it

* A small Ubuntu 24.04 server is enough for the pilot (1 CPU, 1 GB RAM, 20 GB disk). Choose a provider with a data centre close to Malawi or in Africa/Europe, with automatic backups available.
* In your domain's DNS settings, add an **A record** for `qrpaymw.com` pointing to the server's IP address (and, if you like, `www`). Wait until `ping qrpaymw.com` shows that IP.
* On the server, as a normal user with sudo:

```bash
sudo ufw allow 22 && sudo ufw allow 80 && sudo ufw allow 443 && sudo ufw --force enable
```

## 2. Install Node 22 and Caddy (Caddy gives you free automatic HTTPS)

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs unzip

sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy
```

Edit `/etc/caddy/Caddyfile` so it contains only:

```
qrpaymw.com {
    reverse_proxy 127.0.0.1:8080
}
```

then `sudo systemctl reload caddy`.

## 3. Install the app

```bash
sudo useradd --system --create-home --home-dir /opt/qrpaymw --shell /usr/sbin/nologin qrpaymw
sudo unzip qrpaymw-platform.zip -d /tmp/q && sudo cp -r /tmp/q/qrpaymw/. /opt/qrpaymw/
sudo mkdir -p /opt/qrpaymw/data /opt/qrpaymw/backups
sudo cp /opt/qrpaymw/.env.example /opt/qrpaymw/.env
sudo chown -R qrpaymw:qrpaymw /opt/qrpaymw && sudo chmod 600 /opt/qrpaymw/.env
```

Edit `/opt/qrpaymw/.env` (`sudo nano /opt/qrpaymw/.env`). Set:

| Setting | Value |
|---|---|
| `NODE_ENV` | `production` |
| `BASE_URL` | `https://qrpaymw.com` |
| `TRUST_PROXY` | `1` |
| `SESSION_SECRET` | a fresh random value (command below) |
| `ENCRYPTION_KEY` | a **different** fresh random value |
| `PAYCHANGU_MODE` | `live` (this is correct for test keys too: the key decides test or live) |
| `PAYCHANGU_SECRET_KEY` | your **test** secret key from the PayChangu dashboard (step 4) |
| `PAYCHANGU_WEBHOOK_SECRET` | a long random string you invent, also entered in PayChangu (step 4) |
| `PAYCHANGU_CONNECT_APPS` | your Connect apps (see section 4) |
| `PAYCHANGU_CONNECT_MODE` | `test` while testing, `live` after |
| `PAYCHANGU_ALLOW_PLATFORM_COLLECTION` | `false` once restaurants connect through Connect. `true` only for a first test before any restaurant is connected (see the note below). |
| `BOOTSTRAP_ADMIN_EMAIL` / `BOOTSTRAP_ADMIN_PASSWORD` | your admin sign-in (password 12+ characters). Remove both lines after the first start. |

Generate a random secret: `node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"`. **Back up `ENCRYPTION_KEY` somewhere safe**: without it stored PayChangu tokens cannot be read.

> **Who receives the money?** With `PAYCHANGU_ALLOW_PLATFORM_COLLECTION=true`, payments are collected with *your* PayChangu keys, so the money lands in *your* PayChangu account and you would pass it on to the restaurant. That is fine for testing with test money. Before any real money, decide with your lawyer whether you may collect and pass on restaurants' money, or whether each restaurant must connect its own account (PayChangu Connect, see README). Our code supports both.

Create the service. Save as `/etc/systemd/system/qrpaymw.service`:

```
[Unit]
Description=QRPAYMW
After=network.target

[Service]
User=qrpaymw
WorkingDirectory=/opt/qrpaymw
EnvironmentFile=/opt/qrpaymw/.env
ExecStart=/usr/bin/node --disable-warning=ExperimentalWarning src/server.js
Restart=always
RestartSec=3
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now qrpaymw
curl https://qrpaymw.com/healthz      # should print {"ok":true}
journalctl -u qrpaymw -n 30            # shows "listening"
```

If the server refuses to start, the message says exactly which setting is wrong. Now remove `BOOTSTRAP_ADMIN_*` from `.env` and run `sudo systemctl restart qrpaymw`.

## 4. Set up PayChangu (test mode first)

**Never paste secret keys into chat or email.** Put them only in `/opt/qrpaymw/.env`. If a key is ever shared by accident, regenerate it in the PayChangu dashboard straight away.

1. In the PayChangu dashboard, switch to **test mode** and copy the **test secret key** into `PAYCHANGU_SECRET_KEY`.
2. In the dashboard's webhook settings, set the URL to `https://qrpaymw.com/api/webhooks/paychangu` and the secret to the same value as `PAYCHANGU_WEBHOOK_SECRET`. (Restaurants connected through Connect get their own webhook URL and secret automatically.)
3. **Create your Connect apps.** In PayChangu: Settings, Developer, Connect, New App. Create **one app per commission plan** (for example "Standard" with a 3.5% Connect fee and "Partner" with 2.5%). On every app, register the redirect URI exactly as `https://qrpaymw.com/connect/callback`. Copy each app's client ID.
4. Put them in `.env` (keep the single quotes), with each `fee_bps` equal to that app's fee in basis points (350 = 3.5%):

```
PAYCHANGU_CONNECT_APPS='[{"id":"standard","label":"Standard plan","client_id":"CLIENT-ID-1","fee_bps":350},{"id":"partner","label":"Partner plan","client_id":"CLIENT-ID-2","fee_bps":250}]'
PAYCHANGU_CONNECT_MODE=test
```

5. `sudo systemctl restart qrpaymw`.

## 5. Create the first restaurant

1. The owner applies at `https://qrpaymw.com/apply` (or you do it for them).
2. Sign in at `https://qrpaymw.com/admin`. Open **Restaurants → Pending**, approve it, then open it and press **Go live**. Set the commission under the restaurant's detail page.
3. **Connect their PayChangu account.** In `/admin`, open the restaurant, press **Start PayChangu connection**, choose their commission plan, and approve on PayChangu's page (the owner logs in there; do this in the same browser, together with the owner). You land back on the restaurant page showing the plan and "Check passed". The owner can also do it themselves from `/staff` under Settings, but the plan is the one you choose here.
4. The owner signs in at `https://qrpaymw.com/staff` and adds **tables**, the **menu** and staff. Under **Tables & QR**, press **Print all QR cards**.

## 6. Test properly before any real money

Using test mode, from a real phone, scan a table's QR code and:

* [ ] Connect a test restaurant through Connect and check that its commission shows as fixed by the plan.
* [ ] In PayChangu, revoke the restaurant's access. Within the hour (or by pressing "Run check now") `/admin` should show the connection as lost.
* [ ] Time yourself from scanning to "Zikomo!". The receipt shows your scan-to-paid time. The goal is 30 seconds or less.
* [ ] Pay the whole bill. Check the guest sees "Zikomo!", the table turns green on `/staff`, and in `/admin → Payments` the payment shows **Successful** with the webhook payload.
* [ ] Split equally between 2 phones. The last payer should owe exactly what is left.
* [ ] Pay by items on two phones. The second phone should see the first phone's items as held.
* [ ] Cancel on the PayChangu page. The bill must stay unchanged and the guest can try again.
* [ ] Close the browser right after paying. Re-scan: the bill must show as paid.
* [ ] Add an item as a waiter while a guest is mid-payment. Only what was paid is credited.
* [ ] Regenerate a table's QR. The old code must say it is no longer active.
* [ ] Pause the restaurant in `/admin`. Guests must see "not available right now".
* [ ] Open the page on a cheap Android phone on a weak signal and time it.

## 7. Backups (do this before the pilot)

As the `qrpaymw` user, add an hourly job (`sudo -u qrpaymw crontab -e`):

```
0 * * * * cd /opt/qrpaymw && DB_PATH=/opt/qrpaymw/data/qrpaymw.db /usr/bin/node --disable-warning=ExperimentalWarning scripts/backup.js /opt/qrpaymw/backups
```

Copy `/opt/qrpaymw/backups` off the server daily (for example to another machine or cloud storage), and **practise a restore once**: stop the service, copy a backup over `data/qrpaymw.db`, start it.

## 8. Going live (real money)

Only when section 6 passes and PayChangu has approved your account:

1. Put the **live** secret key (and the live webhook secret, if PayChangu gives you a separate one) into `.env`, and set the webhook in the PayChangu **live** settings to the same URL.
2. `sudo systemctl restart qrpaymw`.
3. Make one **small real payment** (a few hundred kwacha) yourself and confirm it settles where you expect.
4. Start the pilot with one restaurant, with you present for the first lunch or dinner service.

## 9. Updating the app later

Upload the new files over `/opt/qrpaymw` (keep `.env` and `data/`), then `sudo systemctl restart qrpaymw`. Run `npm test` on your own computer first.

## 10. If something goes wrong

* **Payments stuck pending:** `/admin → Dashboard` shows them in red. Open one under Payments and press **Re-verify with PayChangu**.
* **Webhooks not arriving:** check the URL in the PayChangu dashboard and `journalctl -u qrpaymw`. The app also re-checks pending payments every 30 seconds by itself.
* **Locked out of admin:** on the server run `cd /opt/qrpaymw && sudo -u qrpaymw DB_PATH=/opt/qrpaymw/data/qrpaymw.db node --disable-warning=ExperimentalWarning scripts/reset-admin.js you@example.com 'a-long-new-password'`. It creates the admin or resets the password and reactivates the account, and signs out any old sessions.
