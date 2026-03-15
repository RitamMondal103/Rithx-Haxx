# 🚀 Quick Deploy Rithx Haxx to Public

## Option 1: Vercel (Easiest - 5 Minutes)

### Step 1: Go to Vercel
- Visit [vercel.com](https://vercel.com)
- Click "Sign Up" or "Login"
- Use GitHub/GitLab/Email

### Step 2: Create New Project
- Click "New Project" 
- Click "Browse" and upload `rithx-haxx-deploy.zip`
- Or connect your GitHub repository

### Step 3: Configure Environment Variables
Add these in Vercel dashboard:
```
NEXTAUTH_URL=https://your-project-name.vercel.app
NEXTAUTH_SECRET=generate-secure-secret-here
EMAIL_USER=your-gmail@gmail.com
EMAIL_PASS=your-app-password
```

### Step 4: Deploy
- Click "Deploy"
- Wait 2-3 minutes
- Your site will be live at `your-project-name.vercel.app`

## Option 2: Netlify (Alternative)

### Step 1: Go to Netlify
- Visit [netlify.com](https://netlify.com)
- Sign up/login

### Step 2: Deploy
- Drag and drop `rithx-haxx-deploy.zip` to deploy area
- Wait for deployment

## After Deployment

### Set Up Admin User
1. Visit your deployed site
2. Go to: `your-domain.com/api/setup-admin`
3. Or run this locally first:
```bash
set ADMIN_EMAIL=admin@yourdomain.com
set ADMIN_PASSWORD=securepassword
set ADMIN_NAME=Your Name
npm run setup
```

### Test Your Site
- [ ] Admin login works
- [ ] User registration works  
- [ ] Project upload works
- [ ] Search functionality works
- [ ] Email sending works

## Default Credentials
- Email: admin@rithxhaxx.com  
- Password: admin123

## 🎉 Your Website is Now Public!

Share your hackathon projects with the world! 🌍
