# 📧 EmailJS Gmail Service Setup - Exact Steps

## 🖼️ Based on Your Screen:

### Step 1: Configure Gmail Service
**On the "Config Service" modal you're looking at:**

1. **Service Name:** Keep as "Gmail" or change to "Rithx Haxx Gmail"
2. **Service ID:** Copy this ID (looks like `service_xxxxxx`) - **YOU NEED THIS LATER**
3. **Connect Account:** Click "Connect Account" button
4. **Test Email:** Keep "Send test email to verify configuration" checked ✅

### Step 2: Connect Your Gmail
1. Click "Connect Account" 
2. Google will ask for permission
3. Sign in with: `ritammondal1942meno@gmail.com`
4. Allow EmailJS to send emails
5. Return to EmailJS dashboard

### Step 3: Create Email Template
1. Click "Email Templates" on left sidebar
2. Click "Create New Template"
3. **Template Settings:**
   - Template Name: `Password Reset`
   - Subject: `Password Reset Code - Rithx Haxx`
4. **Email Content:**
```
Hello {{to_name}},

You requested a password reset for your Rithx Haxx account.

Your reset code is: {{reset_code}}

This code will expire in 15 minutes.

If you didn't request this password reset, please ignore this email.

Best regards,
The Rithx Haxx Team
```
5. **Copy Template ID** (looks like `template_xxxxxx`) - **YOU NEED THIS LATER**

### Step 4: Get Public Key
1. Click "Account" on left sidebar
2. Click "API Keys" 
3. **Copy Public Key** (long string) - **YOU NEED THIS LATER**

### Step 5: Update Your Code
Edit `src/lib/emailjs.ts` and replace the placeholders:

```typescript
// Replace these with your actual values:
const EMAILJS_PUBLIC_KEY = 'your-copied-public-key-here'
const EMAILJS_SERVICE_ID = 'your-copied-service-id-here' 
const EMAILJS_TEMPLATE_ID = 'your-copied-template-id-here'
```

## 🎯 What You Need to Copy:
1. **Service ID** (from step 1)
2. **Template ID** (from step 3) 
3. **Public Key** (from step 4)

## 🚀 After Setup:
1. Restart your server: `npm run dev`
2. Test forgot password
3. Email will arrive in your Gmail!

## 📋 Quick Copy-Paste Template:
```typescript
const EMAILJS_PUBLIC_KEY = 'paste-your-public-key-here'
const EMAILJS_SERVICE_ID = 'paste-your-service-id-here'
const EMAILJS_TEMPLATE_ID = 'paste-your-template-id-here'
```

That's it! Your email system will work perfectly! 🎉
