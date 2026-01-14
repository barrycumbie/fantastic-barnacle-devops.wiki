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

## 2️⃣ set up gcp compute engine vm instance

- Named: you pick, make it identifiable with your repo: `fantastic-barnancle-devops-machine`
- options I selected
  - `N1`
  - `Shared-core, f1-micro` 
  - Put in SSH public key (copied from `local bash`: `cat solid-key.pub`
  - select: `http` & `https` on firewall
- save it!
- grab the external URL, e.g., http://34.56.120.230/
> [complete g/cloud vm instance config](https://github.com/barrycumbie/solid-guide-subdomain/wiki/G-Cloud-Confi) 

## step-by-step

1. logged into `https://cloud.google.com/?hl=en` with coupon credit redeemed. 
2. click on `Console` 
3. `Create a VM`
4. Configure as follows: `name = another-instance # your choice, web-friendly naming`, `N1 machine type`, `memory => shared core, f1 micro`
5. create and then re-open and edit ✏️ 
6. ensure: `Allow HTTP traffic` & `Allow HTTPS traffic` both checked
7. add in your `ssh` public key
8. note you external IP
9. back to your local terminal and `ssh` into it: `ssh -i your-key-name username@exteranlIP`
10. now your in! 💥 
11. `sudo apt update`
12. `sudo apt install nodejs npm git nginx`
13. `sudo npm install pm2 -g`
14. clone your repo `git clone https://github.com/repoName.git`
15. `cd` into it
16. `npm i express # or any to init the repo`
17. ... 