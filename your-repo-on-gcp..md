> here's [lucas' guide](https://github.com/LucasHasting/Friday/wiki/fridayoclock-Infrastructure-%E2%80%90-A-Guide)

## 1️⃣ on `local bash`

> `local bash` ==> your dev box terminal 

- `cd` to dir/ where keys are (mine in a `.ssh/` directory)
- `ls -a #look if it exists`
- if not: 
```bash
mkdir .ssh # start from scratch 
```

- Gen keys
```bash
ssh-keygen -t ed25519
```

- @ prompts: 
  - name it what you want (mine is `solid-key`)
  - no passphrase, just hit enter. 

- things messy? Need to restart? Jump to [nuke & re-gen keys](https://github.com/barrycumbie/fantastic-barnacle-devops/wiki/your-repo-on-gcp.#-nuke--re-gen-keys-on-local-bash) 

## 2️⃣ on g/cloud ☁️ 

- Named: you pick, make it identifiable with your repo: `fantastic-barnancle-devops-machine`
- options I selected
  - `N1`
  - `Shared-core, f1-micro` 
  - Put in SSH public key (copied from `local bash`: `cat solid-key.pub`
  - select: `http` & `https` on firewall
- save it!
- grab the external URL, e.g., http://34.56.120.230/
> [complete g/cloud vm instance config](https://github.com/barrycumbie/solid-guide-subdomain/wiki/G-Cloud-Confi) 

## 3️⃣ back to `local bash`: ssh, init code, & `nginx`

- ssh into your g/cloud ☁️ 
- from your `.ssh/` dir

```bash 
ssh bcumbie@34.56.120.230 # ssh user@<location>
```

  - if that fails, be verbose
```bash
ssh -i solid-key bcumbie@34.56.120.230
```

- now update your virtual OS 
```bash
sudo apt update
```

- now install all the goodies. 
```bash
sudo apt install nodejs npm git nginx
sudo npm install pm2 -g
```

- from here, initialize your code 
```bash
cd ../
```

- gets you out of the virtual prompt & into the directory, try an `ls`
```bash
cd home/bcumbie # use your username 
```

- clone your repo (safe method, get it init. config'd vs. letting your `workflows/main.yml` do all the lifting) 
```bash 
git clone https://github.com/barrycumbie/solid-guide-subdomain.git # your .git repo path
```

- go to the cloned `root/`
```bash
cd solid-guide-subdomain #your repo name
```

- build that `pkg.json` + `node_modules/`
```bash
npm install
```

- fire it up!
```bash
node app.mjs
```

- should see your console: ```...listening on port 3000```

...if you've got your app built that way 

```js
//...imports and config statements 
const PORT = process.env.PORT || 3000;

//...endpoints and all
app.listen(PORT, () => {
  console.log(`Example app listening on port ${PORT}`)
})
```

- at this point, allegedly, you should be able to see your app using: http://34.56.120.230:3000 (using your external IP) 
  - note! not `https:`
  - also, this didn't work for me but maybe have to wait a bit for it to save, load, & propagate. 

- kill that node process `ctrl c`

- start up for realz
```bash
pm2 start app.mjs
```

- check it
```bash
pm2 status
```

  - 👀 
```bash
id │ name               │ mode     │ ↺    │ status    │ cpu      │ memory   │
├────┼────────────────────┼──────────┼──────┼───────────┼──────────┼──────────┤
│ 0  │ app                │ fork     │ 0    │ online    │ 0%       │ 45.5mb   
```

- save it (so it starts auto with VM restarts)

```bash
pm2 save
```

## 3️⃣ still on `ssh` in g/☁️, get `nginx` going

- `nginx` is back in your `root/`: you can `cd..` a few times back up to it.
- `nginx` is located in `etc/nginx/
- however, these commands use the full pathway & aren't dependent on you being in that `dir/` 

- nuke the default config. 
```bash 
sudo unlink /etc/nginx/sites-enabled/default
sudo rm /etc/nginx/sites-enabled/default
```

- create your own config file
```bash 
sudo vim /etc/nginx/sites-available/reverse-proxy
```

- in `vim` edit to look like this
  - replace `yourChosenSubdomain` with whatever you want your actual URL to be, e.g., snackchat, checklist, print, (😎 the cooler name the better!)

```vim 
server {
    listen 80;
    server_name yourchosensubdomain.barrycumbie.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

> this is sidestepping the `http://` and `SSL` for now

- enable your site

```bash 
sudo ln -s /etc/nginx/sites-available/reverse-proxy /etc/nginx/sites-enabled/
```

- a quick check
```bash
sudo nginx -t
```

  - 👀 should see something like: 
```bash
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

- another check
```bash
ls -l /etc/nginx/sites-enabled/
```

  - 👀 
```bash
total 0
lrwxrwxrwx 1 root root 40 Nov 17 02:37 reverse-proxy -> /etc/nginx/sites-available/reverse-proxy
```

- not working? try these.  
```
bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

- reload/start `nginx`
```bash
sudo systemctl reload nginx
sudo systemctl restart nginx
```

## 4️⃣ Payoff! 💰 

- head over to your site, mine is: http://34.56.120.230
  - ⌛ might have to wait a few

## 5️⃣ Now, set up [:octocat: ci/cd](https://github.com/barrycumbie/fantastic-barnacle-devops/wiki/ci-cd-on-GitHub.)


==

## ⭐ nuke & re-gen keys, on `local bash`
> local bash ==> your dev box terminal

- remove all ssh keys: 
- `cd` to the `dir/` where keys are (mine in a `.ssh/` directory)

```bash 
rm -r .ssh # removes entire directory, ⚠️ don't do this if you have other ssh keys you are using`
```

```bash 
 mkdir .ssh # starting over
```

- Re-Gen keys
```bash 
ssh-keygen -t ed25519
```

- @ prompts:
name it what you want (mine is solid-key)
no passphrase, just hit enter.