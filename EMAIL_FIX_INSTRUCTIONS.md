# 🚀 Email Fix Instructions - Ready to Use!

## 📋 What You Need to Do (2 Minutes)

### Step 1: Get Gmail App Password
1. **Click here**: [Google App Passwords](https://myaccount.google.com/apppasswords)
2. Select app: **"Mail"**
3. Select device: **"Other (Custom name)"**
4. Enter: **"Rithx Haxx"**
5. Click **"Generate"**
6. **Copy the 16-character password** (looks like: `abcd efgh ijkl mnop`)

### Step 2: Create .env.local File
1. Create a new file named `.env.local` in your project folder
2. Copy this content into it:

```bash
# Gmail Configuration
EMAIL_USER=ritammondal1942meno@gmail.com
EMAIL_PASS=PASTE-YOUR-16-CHARACTER-PASSWORD-HERE

# NextAuth Configuration
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=a4e050342ce0e3bba95ac0fe4bbf69d52804aabc9e8dd80b4b9afbefa5ed021f
```

3. **Replace** `PASTE-YOUR-16-CHARACTER-PASSWORD-HERE` with your actual app password

### Step 3: Restart Server
1. Stop current server (Ctrl+C)
2. Run: `npm run dev`

### Step 4: Test Email
1. Go to your website
2. Try forgot password with your email
3. Check Gmail for reset code

## ✅ Done! Your email will work perfectly.

## 🔧 Files Created for You:
- `setup-email.js` - Setup helper script
- `EMAIL_CONFIG_TEMPLATE.txt` - Template to copy from
- `EMAIL_FIX_INSTRUCTIONS.md` - These instructions

## 🎯 Quick Test:
After setup, the email should arrive within 10 seconds!
