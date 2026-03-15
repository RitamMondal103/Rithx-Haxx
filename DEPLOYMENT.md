# Deploy Rithx Haxx to Production

## Quick Deploy Options

### 1. Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy to Vercel
vercel

# For production deployment
vercel --prod
```

### 2. Netlify
```bash
# Install Netlify CLI
npm i -g netlify-cli

# Build and deploy
netlify deploy --prod --dir=.next
```

## Environment Variables Required

Set these in your hosting platform:

```bash
# NextAuth Configuration
NEXTAUTH_URL=https://your-domain.com
NEXTAUTH_SECRET=your-secure-secret-key-here

# Gmail Configuration (for password reset)
EMAIL_USER=your-gmail@gmail.com
EMAIL_PASS=your-app-specific-password

# Database (if using external database)
DATABASE_URL=your-production-database-url
```

## Database Setup

### Option 1: SQLite (Default)
- The app uses SQLite by default
- Database file: `prisma/dev.db`
- For production, consider PostgreSQL

### Option 2: PostgreSQL (Recommended for Production)
```bash
# Install PostgreSQL adapter
npm install pg

# Update DATABASE_URL in production
DATABASE_URL=postgresql://user:password@host:port/database
```

## Admin Setup

After deployment, create admin user:
```bash
# Set admin credentials
set ADMIN_EMAIL=admin@yourdomain.com
set ADMIN_PASSWORD=securepassword
set ADMIN_NAME=Your Name

# Run setup script
npm run setup
```

## Custom Domain

### Vercel
1. Go to Vercel dashboard
2. Select your project
3. Go to Settings → Domains
4. Add your custom domain

### Netlify
1. Go to Netlify dashboard
2. Site settings → Domain management
3. Add custom domain

## Security Notes

- Change default admin credentials
- Use strong NEXTAUTH_SECRET
- Configure HTTPS
- Set up email for password resets
- Regular database backups

## Post-Deployment Checklist

- [ ] Test admin login
- [ ] Test user registration
- [ ] Test project upload
- [ ] Test search functionality
- [ ] Verify email sending
- [ ] Check responsive design
- [ ] Test on mobile devices
