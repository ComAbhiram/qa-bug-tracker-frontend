# 🚀 Deployment Guide: QA Bugtracking Tool

## Overview
This guide will help you deploy your QA Bugtracking Tool using:
- **Frontend**: Netlify (React app)
- **Backend**: Railway (Node.js API)
- **Database**: PostgreSQL (Railway)

---

## Phase 1: Deploy Backend to Railway

### Step 1: Prepare Railway Account
1. Go to [railway.app](https://railway.app)
2. Sign up with GitHub account
3. Click "New Project"
4. Choose "Deploy from GitHub repo"

### Step 2: Deploy Backend
1. Select your repository
2. Choose the `/backend` folder
3. Railway will auto-detect Node.js
4. Set environment variables in Railway dashboard:

```env
NODE_ENV=production
PORT=3000
JWT_SECRET=your-super-secure-jwt-secret-key-for-production-make-it-long-and-complex
```

### Step 3: Add PostgreSQL Database
1. In Railway project, click "Add Service"
2. Choose "PostgreSQL" 
3. Railway will provide DATABASE_URL automatically
4. Run migrations (see below)

### Step 4: Run Database Migrations
1. In Railway project, go to your backend service
2. Open "Deploy" tab
3. Add these commands in deploy settings:
   - Build Command: `npm install`
   - Start Command: `node src/server.js`

---

## Phase 2: Deploy Frontend to Netlify

### Step 1: Prepare Netlify Account
1. Go to [netlify.com](https://netlify.com)
2. Sign up with GitHub account
3. Click "Add new site" → "Import an existing project"

### Step 2: Configure Build Settings
1. Choose your repository
2. Set build settings:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
   - **Base directory**: `/` (root folder, not backend)

### Step 3: Environment Variables
In Netlify dashboard → Site settings → Environment variables:

```env
VITE_API_BASE_URL=https://your-backend-url.railway.app/api
```

Replace `your-backend-url` with your Railway backend URL.

---

## Phase 3: Database Setup

### Step 1: Run Migrations
SSH into Railway backend or use Railway CLI:

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login to Railway
railway login

# Link to your project
railway link

# Run migrations
railway run node src/config/migrations.js
```

### Step 2: Create Admin User
Run this in Railway console or locally connected to production DB:

```javascript
// Run this script in Railway console
import('pg').then(({ default: pg }) => {
  import('bcrypt').then(({ default: bcrypt }) => {
    const { Pool } = pg;
    const pool = new Pool({ connectionString: process.env.DATABASE_URL });
    
    const createAdmin = async () => {
      const hashedPassword = await bcrypt.hash('admin123', 10);
      await pool.query(`
        INSERT INTO users (id, name, email, password, role, status) 
        VALUES ('admin-001', 'Admin User', 'admin@example.com', $1, 'Admin', 'Active')
        ON CONFLICT (email) DO UPDATE SET password = $1
      `, [hashedPassword]);
      console.log('Admin user created/updated');
      pool.end();
    };
    createAdmin();
  });
});
```

---

## Phase 4: Final Configuration

### Step 1: Update CORS Origins
In Railway backend environment variables, add:

```env
CORS_ORIGINS=https://your-app-name.netlify.app
```

### Step 2: Test Deployment
1. Visit your Netlify URL
2. Login with: `admin@example.com` / `admin123`
3. Test all features:
   - ✅ Project creation
   - ✅ Issue creation with file uploads
   - ✅ Labels management
   - ✅ User management

---

## Troubleshooting

### Common Issues:

1. **CORS Errors**: 
   - Check CORS_ORIGINS in Railway
   - Ensure Netlify URL is correct

2. **Database Connection Issues**:
   - Verify DATABASE_URL in Railway
   - Check PostgreSQL service is running

3. **File Upload Issues**:
   - Railway has file system limitations
   - Consider using AWS S3 or Cloudinary for production

4. **Environment Variables**:
   - Ensure all required env vars are set
   - Check spelling and formatting

### Support Links:
- [Railway Documentation](https://docs.railway.app)
- [Netlify Documentation](https://docs.netlify.com)
- [PostgreSQL on Railway](https://docs.railway.app/databases/postgresql)

---

## Security Checklist

Before going live:
- [ ] Change default admin password
- [ ] Update JWT_SECRET to a strong value
- [ ] Enable HTTPS (automatic on Netlify/Railway)
- [ ] Set proper CORS origins
- [ ] Review database permissions
- [ ] Enable database backups on Railway

---

## Estimated Costs

- **Netlify**: Free tier (100GB bandwidth/month)
- **Railway**: $5/month for hobby plan + $0.000463/GB-hour for database
- **Total**: ~$5-15/month depending on usage

---

Ready to deploy! Follow these steps in order and you'll have a fully functional QA Bugtracking Tool in production! 🎉