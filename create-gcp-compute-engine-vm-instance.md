> creating a "parking spot" for your production `<code>`

# 1️⃣ head over to g/☁️, i.e, gcp

- `cloud.console.google.com`
- depending on what screen you see, nav to create a new `vm instance`

## 🅰️ default big screen

- just click that `compute engine` button 

---

<img width="394" height="302" alt="Screenshot 2026-01-15 at 11 01 13" src="https://github.com/user-attachments/assets/5ed03853-b250-4d35-8765-b1b400bf4863" />

---

## 🅱️ or, top left 🍔 menu

---

<img width="414" height="99" alt="Screenshot 2026-01-15 at 11 04 14" src="https://github.com/user-attachments/assets/e3aa1fed-94c2-4e96-9e35-e88e822a81c9" />

---

- > Note your project name. Mine here is 'fantastic-barnacle-devops'. Yours is probably a default one & that's totes cool 😎 
- and nav to compute engine > vm instances

---

<img width="492" height="369" alt="Screenshot 2026-01-15 at 11 04 02" src="https://github.com/user-attachments/assets/0130dae4-7c38-4ef7-bd18-cb956c3139b5" />

---

## 2️⃣ Click the to enable the `Compute Engine API`

- grab a snack 🍟 , this can take a few minutes 

## 3️⃣ up top, create an instance

---

<img width="414" height="99" alt="Screenshot 2026-01-15 at 11 10 41" src="https://github.com/user-attachments/assets/06250849-3909-4ed0-80ca-d5ce2d1342e7" />

---

## 4️⃣ let's config it

### name. 

- something semantic (that has identifiable meaning)
- probably `yourRepoName` + `-machine`
  - e.g. `fantastic-barnacle-devops-machine`

---

<img width="414" height="99" alt="Screenshot 2026-01-15 at 11 12 04" src="https://github.com/user-attachments/assets/70215ae2-e691-44db-a0ad-48e9b3c3d45b" />

---

- becomes

---


---

### pick the smallest CPU

- this'll work for our purposes & is the cheapest 🤑 
- 👉🏼 `N1` 

--- 

<img width="414" height="99" alt="Screenshot 2026-01-15 at 11 15 12" src="https://github.com/user-attachments/assets/14d44c82-d92a-473a-b5a4-776fa9aaf3f4" />

---

- ✍🏼 at some point in your life, look into these different CPU types and find one you like as it aligns your APPs purpose. Ask Chat!


### on the dropdown, pick your machine type:

---

<img width="718" height="77" alt="Screenshot 2026-01-15 at 11 16 50" src="https://github.com/user-attachments/assets/97efb3f3-886c-4559-b46d-7d11f5a43202" />

---

- again, going small and cheap. 
- 👉🏼 `Shared-core` 👉🏼 `f1-micro`

---

<img width="718" height="209" alt="Screenshot 2026-01-15 at 11 16 29" src="https://github.com/user-attachments/assets/bf6281f1-b299-47ee-b820-e38f2786a0a6" />

---

### over on the `Network` left side menu

- 👉🏼 select both `Allow HTTP traffic` & `Allow HTTPS traffic` under `Firewall` 

---

<img width="424" height="151" alt="Screenshot 2026-01-15 at 11 20 11" src="https://github.com/user-attachments/assets/2f260ba3-34e9-403e-8ec6-62d4914c0651" />

---

### optional: if you know your subdomain, put it in now (or later)


- ✏️ Your `subdomain` is a lowercase name of your app. 
  - once you 🤝 hand it off to me (via an assigned issue) 
  - I'll add it into my `dns` registry on my 💵 paid domain: https://barrycumbie.com
  - so, you'd enter, for example: `subdomain` + `barrycumbie.com` => `subdomain.barrycumbie.com`
  - ☝🏼 of course, you'd replace `subdomain` with what word you pick: `superapp`, `spaghetti`, `unabuildingfinder`
- expand this menu 

---

<img width="424" height="151" alt="Screenshot 2026-01-15 at 11 21 03" src="https://github.com/user-attachments/assets/4e869844-2f8c-4860-8acb-ea282acfaaf1" />

---

- then down at the bottom

---

<img width="733" height="450" alt="Screenshot 2026-01-15 at 11 18 43" src="https://github.com/user-attachments/assets/652c1005-d751-44d5-a5dd-c15b288ac7b2" />

---

- here's what mine looks like

---

<img width="424" height="151" alt="Screenshot 2026-01-15 at 11 22 05" src="https://github.com/user-attachments/assets/3df2c917-02a7-469a-a043-a77625a48a60" />

---

### add in our `ssh public key` for remote access

--- 

<img width="771" height="248" alt="Screenshot 2026-01-15 at 11 29 31" src="https://github.com/user-attachments/assets/33e9a67e-2621-4f5c-bf22-61e82de9926a" />

---

- we'll need to pause and head over to our local devbox `terminal`
- [gen ssh key](https://github.com/barrycumbie/fantastic-barnacle-devops/wiki/setting-up-gcp)

## 5️⃣ Create it. 

- That's it! (for now)

---

<img width="424" height="151" alt="Screenshot 2026-01-15 at 11 25 47" src="https://github.com/user-attachments/assets/d0a9e0f5-f1f9-4413-ad3a-ecae91f7ab22" />

---



# 💰 What we did

- utilized our $50 gcp credits
- created a new virtual machine up in the cloud
- configured it: name, picked a small & cheap cpu/machine type, enabled firewalls (`http/s`), put in our `subdomain`, added in our `ssh public key`  
- next we need to [get our repo on our new vm instance!](https://github.com/barrycumbie/fantastic-barnacle-devops/wiki/your-repo-on-gcp)
