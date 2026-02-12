# SSL Setup for Node.js on GCP (Single VM, Nginx + Encrypt)

## Architecture:
`Internet → HTTPS (Nginx + Let’s Encrypt) → Node.js on localhost:3000`

## Prereqs: 
- Compute Engine VM (Ubuntu/Debian).
- Node app runs on port 3000 (via PM2 or node).
- {{A domain and can edit DNS}} 👈🏼 via Cumbie
  - mine for this is going to be `devops.barrycumbie.com`
  - yours will be communicated to me via an issue/checkpoint tba. 
- A static external IP to the GCP VM. 
- on GCP VM, Firewall allows:
  - 80/tcp (HTTP) ✅ needed for Let’s Encrypt validation
  - 443/tcp (HTTPS) ✅ final site access

---
<!--
## 1. Assign Static External IP 

In GCP Console:
VPC Network → IP addresses → Reserve Static Address (Regional, External)

Attach it to your VM so the IP never changes.

---

## . Point DNS to Your VM

At your domain registrar / DNS provider:

Create records:

A     yoursubdomain.barrycumbie.com        → <YOUR_VM_STATIC_IP>  
A     www.yoursubdomain.barrycumbie.com   → <YOUR_VM_STATIC_IP>

Wait until:
```bash
ping yoursubdomain.barrycumbie.com
```
resolves to your VM IP.
-->

## 0️⃣ verify DNS before running Certbot

```bash
ping yoursubdomain.barrycumbie.com
```
If not, level up with `dig`

```bash
dig +short yoursubdomain.barrycumbie.com
```

not working? 
```bash
sudo apt install -y dnsutils
```

resolves to your VM IP.

also try this

```bash
curl -I http://yoursubdomain.barrycumbie.com
```

💰 You just need a response. `200`, `301`, `302`, even `404` is fine. Timeout is not. 


## 1️⃣ Install Nginx and Certbot

On the VM:

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

## 2️⃣ edit `reverse-proxy` with server name

```bash
sudo vim /etc/nginx/sites-available/reverse-proxy
```

in `reverse-proxy`

```bash
server {
    listen 80;
    server_name _; # update: note this for the moment, too soon. yoursubdomain.barrycumbie.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        # WebSocket / keep-alive support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Standard proxy headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable the site:

```bash
# sudo ln -s /etc/nginx/sites-available/reverse-proxy /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

At this point: `http://yoursubdomain.barrycumbie.com` should load your Node app.

if not, enable Nginx:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

check: 
Open http://yourExternalIP — you should see the Nginx welcome page, or your APP 


## 3️⃣ Issue SSL Certificate (Let’s Encrypt) + Auto HTTPS Redirect

```bash
sudo certbot --nginx -d yoursubdomain.barrycumbie.com
```

When prompted:
- Enter email
- Agree to terms
- Choose: Redirect HTTP to HTTPS

Certbot will:
- Fetch certificate
- Modify Nginx
- Enable HTTPS on port 443
- Force HTTP → HTTPS

Test:

Open https://yoursubdomain.barrycumbie.com

You should see a valid lock icon.

## 4️⃣ check your `reverse-proxy` file

```bash

server {
    listen 80;
    server_name yoursubdomain.barrycumbie.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name yoursubdomain.barrycumbie.com;

    ssl_certificate     /etc/letsencrypt/live/devops.barrycumbie.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/devops.barrycumbie.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        ...
    }
}

```

## 5️⃣. Enable Auto-Renewal

Check renewal timer:

```bash
sudo systemctl status certbot.timer
```

Test renewal:

```bash
sudo certbot renew --dry-run
```

> 👀 Certificates are valid for 90 days; auto-renew runs regularly and renews before expiration.

<!--
## 4️⃣ Update Node / Express for Proxy Awareness (Important)

In your Node app (Express):

app.set('trust proxy', 1);
If you use cookies / sessions:
app.use(session({
  cookie: {
    secure: true,
    sameSite: 'lax'
  }
}));
This ensures:
req.secure works
HTTPS cookies behave correctly
No redirect loops
9. Optional Hardening (Recommended)
Redirect naked IP access
Add default server block to block IP access if desired.
Only allow local access to Node
Make sure Node listens on:
app.listen(3000, '127.0.0.1');
So it’s not exposed publicly.



3. Open Firewall Ports 80 and 443
In GCP:
VPC Network → Firewall → Create Rule
Name: allow-http-https
Direction: Ingress
Targets: All instances (or your VM tag)
Source IP ranges: 0.0.0.0/0
Protocols:
tcp:80
tcp:443
Node port (3000) should NOT be publicly open.

-->
