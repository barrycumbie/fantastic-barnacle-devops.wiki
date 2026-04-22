# NodeMailer with Google App Password 

## 📋 Prerequisites

- Gmail account
- Node/express app initialized 

## Google App Password Setup

### Step 1: Turn on 2-Step Verification

Go to:
👉 **Google Account → Security**

- Enable 2-Step Verification
- Required before App Passwords show up

### Step 2: Generate App Password

Go here:
👉 **https://myaccount.google.com/apppasswords**

<img width="832" height="212" alt="app" src="https://github.com/user-attachments/assets/2661c5a9-6eb7-46b4-816d-dac255fa4617" />

You'll get something like:
```
abcd efgh ijkl mnop
```
👉 **That's your "app key" (use it as the password)**

🚨 **Save it someplace safe, you won't get to see it again**

### Install Required Packages

```bash
npm install nodemailer dotenv
```

### In your `.env`

Add your credentials to `.env`:
```bash
EMAIL_PASS=abcd efgh ijkl mnop
```
🔒 **Never commit this file to git!**

### Create Your Mail Script

📝 This example is using common js modules in your `package.json`

Ensure CommonJS is set:
```json
{
  "type": "commonjs"
}
```


Create `mail.js`:
```javascript
require('dotenv').config();
const nodemailer = require('nodemailer');

const transporter = nodemailer.createTransport({
  service: 'gmail',
  auth: {
    user: 'your-email@gmail.com', //change to match your gmail! 
    pass: process.env.EMAIL_PASS
  }
});

async function sendEmail() {
  try {
    await transporter.sendMail({
      from: '"Your App" <your-email@gmail.com>',
      to: 'test@example.com',
      subject: 'Test Email',
      text: 'It works!'
    });
    console.log('Email sent successfully!');
  } catch (error) {
    console.error('Error sending email:', error);
  }
}

sendEmail();
```


### Run it!

```bash
node mail.js
```

## 🚨 Common Errors & Solutions

### Error: "Cannot use import statement outside a module"
**Problem:** Mixing ES6 imports with CommonJS
**Solution:** Use `require()` syntax and set `"type": "commonjs"` in package.json

### Error: "Cannot find module './config/env'"
**Problem:** Missing or incorrect environment setup
**Solution:** Use `require('dotenv').config()` and create `.env` file

### Error: "createTransporter is not a function"
**Problem:** Method name typo
**Solution:** Use `createTransport` (not `createTransporter`)

### Error: "Invalid login"
**Problem:** Using regular Gmail password instead of App Password
**Solution:** Use the 16-character App Password from Google

## ⚠️ Important Security Notes

- ❌ **Never** use your regular Gmail password
- ❌ **Never** commit `.env` files to version control
- ❌ "Less secure apps" option no longer works (Google removed it)
- ✅ App passwords work great on all servers (GCP, Render, Heroku, etc.)
- ✅ Always use environment variables for credentials



**Success!** 🎉 

Now you are ready to use this type of funciton with your endpoints to generate user email/notifications! 