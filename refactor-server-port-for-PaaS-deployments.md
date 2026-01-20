## TL:DR; 

- on your `Node.js` starting file (prob `app.js` or `server.js`) 
- put this in your declarations up top 

```js
const PORT = process.env.PORT || 3000;
```

- put this as the last line of your main 

```js
app.listen(PORT, () => {
  console.log(`my supa cool app on port ${PORT}`)
})
```

## Why?

- on your `localhost` & paid servers, i.e. gcp, 
  - you have more control and can manage your ports.
- on a `PaaS` like renderDOTcom, you don't. 
  - they assign you a port. 
- this will grab the `environment` port assigned by the `process` (i.e, your `Node.js` process)
  - and launch the server on that port. 

- ✏️ this `console` message is server-side: shows up on your local, PaaS, or gcp terminal
  - not on your browser `console`.