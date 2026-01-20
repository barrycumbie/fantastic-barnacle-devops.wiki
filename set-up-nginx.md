## Start NGINX service, and enable to start on boot.

```bash
sudo systemctl start nginx
sudo systemctl enable nginx

Delete and unlink default NGINX config file.

```bash
sudo unlink /etc/nginx/sites-enabled/default
sudo rm /etc/nginx/sites-enabled/default


Add the config file to NGINX.

Open the following file in a text editor like vim.

```bash
sudo vim /etc/nginx/sites-available/reverse-proxy
```

Add the following file, modifying anything in <>.

```bash
server {
    listen 443;
    server_name <domain name>;

    location / {
        proxy_pass http://127.0.0.1:<port used>;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
Add the following symbolic link.

```bash
sudo ln -s /etc/nginx/sites-available/reverse-proxy /etc/nginx/sites-enabled/
```
