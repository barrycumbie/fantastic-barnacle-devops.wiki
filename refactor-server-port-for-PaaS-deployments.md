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