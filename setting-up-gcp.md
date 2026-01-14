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