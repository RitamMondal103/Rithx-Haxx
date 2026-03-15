# 📧 Gmail Setup Guide for Rithx Haxx

## Quick Setup Steps

### 1️⃣ Enable 2-Factor Authentication
- Go to [Google Account Security](https://myaccount.google.com/security)
- Turn ON "2-Step Verification"
- Complete the setup process

### 2️⃣ Generate App-Specific Password
- Go to [Google App Passwords](https://myaccount.google.com/apppasswords)
- Select app: "Mail"
- Select device: "Other (Custom name)"
- Enter: "Rithx Haxx"
- Click "Generate"
- **Copy the 16-character password** (format: xxxx xxxx xxxx xxxx)

### 3️⃣ Create .env.local File
Create this file in your project root:

```bash
# Gmail Configuration
EMAIL_USER=your-gmail@gmail.com
EMAIL_PASS=your-16-character-app-password

# NextAuth Configuration  
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key-here
```

### 4️⃣ Restart Development Server
```bash
# Stop current server (Ctrl+C)
# Then restart:
npm run dev
```

### 5️⃣ Test Email Functionality
1. Open your website
2. Go to forgot password page
3. Enter your email
4. Check Gmail for reset code

## 🔧 Troubleshooting

**Error: "Failed to send reset email"**
- Verify 2FA is enabled
- Check app password is correct
- Ensure .env.local file exists
- Restart development server

**Error: "Email credentials not configured"**
- Add EMAIL_USER and EMAIL_PASS to .env.local
- Make sure there are no spaces in the password

## 📋 Example .env.local File

```bash
# Replace with your actual Gmail and app password
EMAIL_USER=ritammondal1942meno@gmail.com
EMAIL_PASS=abcd efgh ijkl mnop

# Generate a random secret key
NEXTAUTH_SECRET=your-random-secret-key-here-32-chars
NEXTAUTH_URL=http://localhost:3000
```

## 🎯 Next Steps

1. Complete Gmail setup above
2. Test forgot password functionality
3. Verify email arrives with reset code
4. Test complete password reset flow

Your email system will work perfectly after this setup! 🚀
