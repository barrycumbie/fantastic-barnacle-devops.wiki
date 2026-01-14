## 1️⃣ on your `local/bash`, copy your private key

```bash
cat solid-key #or whatever your's is named, `devOps-key...myApp-key`
```

- 👀 something like

```bash
-----BEGIN OPENSSH PRIVATE KEY-----
...buncha stuff here
 ...and more stuff
...stuff stuff stuff
-----END OPENSSH PRIVATE KEY-----
```

- ☝🏼 make sure you `copy` ALL that, from `-----BEGIN...` to `...KEY-----`

## 2️⃣  Add your secret key 🔑 to :octocat: 

- On your :octocat:/repo  
- Settings > Secrets & Variables > Actions > New Repository Secret
- paste that private key in 
- name it something & remember that name
  - mine is: `SSH_SOLID_KEY`

## 3️⃣ Add in your :octocat: workflow

- 🆕 file: `.github/workflows/main.yml`
- here's mine [barry's .yml](https://github.com/barrycumbie/solid-guide-subdomain/blob/main/.github/workflows/main.yml)
- what to change:
```diff
# ... 
- PRIVATE_KEY: ${{ secrets.SSH_SOLID_KEY }} # Reference the private key stored in GitHub Secrets
+ PRIVATE_KEY: ${{ secrets.YOUR_GITHUB_REPOSITORY_SECRET_NAME }} # Reference the private key stored in GitHub Secrets

# ...     
-          ssh -o StrictHostKeyChecking=no -i private_key.pem -tt bcumbie@34.56.120.230 <<EOF  
+          ssh -o StrictHostKeyChecking=no -i private_key.pem -tt yourusername@yourexternalip <<EOF  

# ...     
-            cd solid-guide-subdomain #go to repo
+            cd your-repo-directory-name #go to repo
```

- commit it! 

## 4️⃣ test it!

- make a `push` to your repo with some visible app change 
```js
app.get('/', (req, res) => {
  res.send('did it work??????????')
})
```

- monitor the progress in `Actions` tab
- if ✅ , head over to http://34.56.120.230
- 👀 => did it work??????????

## 5️⃣ done'ish

- now, repeat for your ACTUAL team product.
- submit for StandUp 2, `your external url` + `your requested subdomain`
