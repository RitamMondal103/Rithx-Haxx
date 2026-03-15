# Rithx Haxx - Hackathon Project Showcase

A personalized website for showcasing hackathon projects, built by Ritam Mondal.

## Features

- **Admin-only Uploads**: Only the admin (Ritam) can upload new hackathon projects
- **User Registration**: Users can sign up with email to save/bookmark their favorite projects
- **Project Showcase**: Beautiful grid layout displaying all hackathon projects
- **Search & Filter**: Find projects by title, description, hackathon name, or tags
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Dark Theme**: Modern dark UI with cyan accent colors

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Database**: SQLite with Prisma ORM
- **Authentication**: NextAuth.js with credentials provider
- **UI Components**: Radix UI primitives + Lucide icons

## Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up Database

```bash
# Generate Prisma client
npm run db:generate

# Run migrations
npm run db:migrate
```

### 3. Create Admin User

```bash
# Create admin user with default credentials
# Email: admin@rithxhaxx.com
# Password: admin123
npm run setup

# Or set custom credentials:
set ADMIN_EMAIL=your@email.com
set ADMIN_PASSWORD=yourpassword
set ADMIN_NAME=Your Name
npm run setup
```

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Default Admin Credentials

- **Email**: admin@rithxhaxx.com
- **Password**: admin123

## Project Structure

```
├── src/
│   ├── app/                 # Next.js app router
│   │   ├── api/            # API routes
│   │   ├── auth/           # Authentication pages
│   │   ├── admin/          # Admin-only pages
│   │   └── page.tsx        # Home page
│   ├── components/          # React components
│   ├── lib/                # Utilities & database
│   └── ...
├── prisma/
│   └── schema.prisma       # Database schema
└── scripts/
    └── create-admin.js     # Admin setup script
```

## Usage

### For Admin (Ritam)

1. Sign in with admin credentials
2. Click "Add Project" button in the navbar
3. Fill in project details (title, description, hackathon, tags, etc.)
4. Upload project image URL, demo link, and repository link
5. Submit to add project to showcase

### For Visitors

1. Browse all hackathon projects on the home page
2. Use search bar to find specific projects
3. Filter by tags to see related projects
4. Click on demo/repo links to explore projects
5. Sign up to save favorite projects

## Customization

To change the admin user or site name, modify:
- `scripts/create-admin.js` - Admin credentials
- `src/app/layout.tsx` - Site metadata
- `src/components/footer.tsx` - Footer credit

## License

All rights reserved. Built with ❤️ by Ritam Mondal.
