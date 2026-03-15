# 🚀 EmailJS Setup Guide - Step by Step

## What is EmailJS?
EmailJS lets you send emails directly from your website without server-side email configuration. No Gmail passwords needed!

## 📋 Setup Steps (5 Minutes):

### Step 1: Create EmailJS Account
1. Go to [EmailJS.com](https://www.emailjs.com/)
2. Click "Sign Up" 
3. Create free account

### Step 2: Create Email Service
1. After login, click "Email Services" → "Add New Service"
2. Choose "Gmail" (or your preferred email provider)
3. Connect your Gmail account
4. **Copy Service ID** (looks like: `service_xxxxxx`)

### Step 3: Create Email Template
1. Click "Email Templates" → "Create New Template"
2. Template Name: `Password Reset`
3. Subject: `Password Reset Code - Rithx Haxx`
4. Content:
```
Hello {{to_name}},

You requested a password reset for your Rithx Haxx account.

Your reset code is: {{reset_code}}

This code will expire in 15 minutes.

If you didn't request this password reset, please ignore this email.

Best regards,
The Rithx Haxx Team
```
5. **Copy Template ID** (looks like: `template_xxxxxx`)

### Step 4: Get Public Key
1. Click "Account" → "API Keys"
2. **Copy Public Key** (looks like: `xxxxxxxxxxxxxxxxxxxxxx`)

### Step 5: Update Configuration
Replace the placeholders in `src/lib/emailjs.ts`:

```typescript
const EMAILJS_PUBLIC_KEY = 'your-copied-public-key-here'
const EMAILJS_SERVICE_ID = 'your-copied-service-id-here' 
const EMAILJS_TEMPLATE_ID = 'your-copied-template-id-here'
```

## 🎯 After Setup:
- No Gmail app passwords needed
- Works from any environment
- Better email deliverability
- Easy to maintain

## 🧪 Test:
1. Restart your development server
2. Try forgot password functionality
3. Check if email arrives in your inbox

That's it! Your email system will work perfectly without Gmail setup! 🚀
