# Complete Netlify Deployment Guide

## 🚀 Production Build Success ✅

Your TypeScript build is now error-free and ready for production deployment!

## Step-by-Step Deployment Process

### Phase 1: Backend Deployment (Railway)

#### 1. Sign Up for Railway
- Go to [Railway.app](https://railway.app)
- Sign up with your GitHub account
- Connect your GitHub account for repository access

#### 2. Deploy Backend
```bash
# Navigate to backend directory
cd backend

# Initialize git if not already done
git init
git add .
git commit -m "Initial backend commit"

# Push to GitHub (create a new repository first)
git remote add origin https://github.com/yourusername/qa-tool-backend.git
git branch -M main
git push -u origin main
```

#### 3. Railway Configuration
1. **Create New Project** in Railway dashboard
2. **Connect GitHub Repository** (select your backend repo)
3. **Configure Environment Variables:**
   ```
   NODE_ENV=production
   JWT_SECRET=your-super-secure-jwt-secret-key-here
   DATABASE_URL=postgresql://username:password@hostname:port/database
   FRONTEND_URL=https://your-netlify-app.netlify.app
   ```

#### 4. Database Setup Options

**Option A: Railway PostgreSQL**
1. Add PostgreSQL service in Railway
2. Railway will provide DATABASE_URL automatically
3. Run migrations: `npm run migrate` (if you have migration scripts)

**Option B: External Database (Recommended)**
1. **Supabase** (Free tier available):
   - Sign up at [supabase.com](https://supabase.com)
   - Create new project
   - Go to Settings → Database
   - Copy connection string
   - Update DATABASE_URL in Railway

2. **Neon** (PostgreSQL):
   - Sign up at [neon.tech](https://neon.tech)
   - Create database
   - Use provided connection string

### Phase 2: Frontend Deployment (Netlify)

#### 1. Prepare Frontend
```bash
# Navigate to frontend root
cd "/Users/admin/Desktop/HTML Test tool/ui-ux-comparison-tool"

# Update environment variables for production
# Create .env.production if not exists
echo "VITE_API_URL=https://your-railway-app.railway.app/api" > .env.production
```

#### 2. Build and Deploy
```bash
# Build for production
npm run build

# Test the production build locally (optional)
npm run preview
```

#### 3. Netlify Deployment

**Method A: Drag & Drop (Quickest)**
1. Go to [netlify.com](https://netlify.com)
2. Sign up/log in
3. Drag the `dist` folder to the deploy area
4. Your site is live!

**Method B: Git Integration (Recommended)**
1. Push your code to GitHub
2. In Netlify dashboard: "New site from Git"
3. Connect to GitHub
4. Select your repository
5. Configure build settings:
   ```
   Build command: npm run build
   Publish directory: dist
   ```
6. Deploy!

#### 4. Configure Domain & Environment
1. **Environment Variables** in Netlify:
   - Go to Site settings → Environment variables
   - Add: `VITE_API_URL=https://your-railway-app.railway.app/api`

2. **Custom Domain** (Optional):
   - Site settings → Domain management
   - Add custom domain
   - Configure DNS

### Phase 3: Database Migration

#### Create Tables
Run this SQL in your PostgreSQL database:

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL DEFAULT 'Developer',
  status VARCHAR(50) NOT NULL DEFAULT 'Active',
  avatar TEXT,
  last_active TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Projects table
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  status VARCHAR(50) NOT NULL DEFAULT 'Planning',
  start_date DATE,
  end_date DATE,
  progress INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Project members junction table
CREATE TABLE project_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(50) DEFAULT 'Member',
  added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(project_id, user_id)
);

-- Labels table
CREATE TABLE labels (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  color VARCHAR(7) NOT NULL, -- hex color
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Issue types table
CREATE TABLE issue_types (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  icon VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Issues table
CREATE TABLE issues (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  bug_id VARCHAR(50) NOT NULL,
  module_name VARCHAR(255),
  type VARCHAR(50) NOT NULL,
  severity VARCHAR(50) NOT NULL,
  priority VARCHAR(10) NOT NULL,
  status VARCHAR(50) NOT NULL DEFAULT 'Open',
  assigned_to UUID REFERENCES users(id),
  reported_by UUID REFERENCES users(id),
  title VARCHAR(500) NOT NULL,
  description TEXT,
  due_date DATE,
  time_estimate INTEGER, -- minutes
  time_spent INTEGER DEFAULT 0, -- minutes
  story_points INTEGER,
  epic_id VARCHAR(100),
  sprint_id VARCHAR(100),
  resolution TEXT,
  resolved_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Issue labels junction table
CREATE TABLE issue_labels (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  issue_id UUID REFERENCES issues(id) ON DELETE CASCADE,
  label_id UUID REFERENCES labels(id) ON DELETE CASCADE,
  UNIQUE(issue_id, label_id)
);

-- Attachments table
CREATE TABLE attachments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  issue_id UUID REFERENCES issues(id) ON DELETE CASCADE,
  filename VARCHAR(255) NOT NULL,
  original_name VARCHAR(255) NOT NULL,
  file_path TEXT NOT NULL,
  file_size INTEGER,
  mime_type VARCHAR(100),
  uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Comments table
CREATE TABLE comments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  issue_id UUID REFERENCES issues(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Activities table
CREATE TABLE activities (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  action VARCHAR(255) NOT NULL,
  details TEXT,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert default labels
INSERT INTO labels (name, color) VALUES 
  ('Bug', '#ff4d4f'),
  ('Feature', '#52c41a'),
  ('Enhancement', '#1890ff'),
  ('Critical', '#f5222d'),
  ('Documentation', '#722ed1'),
  ('Testing', '#fa8c16'),
  ('UI/UX', '#eb2f96'),
  ('Backend', '#13c2c2'),
  ('Frontend', '#a0d911');

-- Insert default issue types
INSERT INTO issue_types (name, icon) VALUES 
  ('Bug', 'bug_report'),
  ('Enhancement', 'lightbulb'),
  ('Correction', 'build');

-- Create indexes for better performance
CREATE INDEX idx_issues_project_id ON issues(project_id);
CREATE INDEX idx_issues_assigned_to ON issues(assigned_to);
CREATE INDEX idx_issues_status ON issues(status);
CREATE INDEX idx_project_members_project_id ON project_members(project_id);
CREATE INDEX idx_issue_labels_issue_id ON issue_labels(issue_id);
CREATE INDEX idx_attachments_issue_id ON attachments(issue_id);
CREATE INDEX idx_comments_issue_id ON comments(issue_id);
CREATE INDEX idx_activities_project_id ON activities(project_id);
```

### Phase 4: Create Admin User

Run this in your database to create an admin user:

```sql
INSERT INTO users (name, email, password, role, status) VALUES 
('Admin User', 'admin@yourcompany.com', '$2b$10$example_hashed_password', 'Admin', 'Active');
```

**Note:** Replace with properly hashed password. You can generate one using:
```javascript
const bcrypt = require('bcrypt');
const password = await bcrypt.hash('your-admin-password', 10);
console.log(password);
```

## 🔧 Post-Deployment Configuration

### 1. Update CORS Settings
Ensure your Railway backend allows your Netlify domain in CORS settings.

### 2. SSL Configuration
- Netlify provides SSL automatically
- Railway provides SSL automatically
- Ensure all URLs use HTTPS

### 3. Environment Variables Summary

**Railway (Backend):**
```
NODE_ENV=production
JWT_SECRET=your-jwt-secret
DATABASE_URL=postgresql://...
FRONTEND_URL=https://your-app.netlify.app
```

**Netlify (Frontend):**
```
VITE_API_URL=https://your-backend.railway.app/api
```

### 4. Test Your Deployment

1. **Authentication:** Try logging in
2. **Project Creation:** Create a new project
3. **Issue Management:** Create/edit issues
4. **File Upload:** Test attachment uploads
5. **Admin Functions:** Test admin dashboard

## 🎯 Your Deployment URLs

After deployment, you'll have:
- **Frontend:** `https://your-app-name.netlify.app`
- **Backend:** `https://your-backend.railway.app`
- **Database:** Your chosen PostgreSQL provider

## 🐛 Troubleshooting

### Common Issues:

1. **CORS Errors:**
   - Check FRONTEND_URL in Railway env vars
   - Verify netlify.toml redirects

2. **Database Connection:**
   - Verify DATABASE_URL format
   - Check database firewall settings

3. **Build Failures:**
   - Check environment variables
   - Verify all dependencies are installed

4. **API Errors:**
   - Check Railway logs
   - Verify JWT_SECRET is set

## 📋 Quick Deployment Checklist

- [ ] Backend deployed to Railway
- [ ] Database created and migrated  
- [ ] Environment variables configured
- [ ] Frontend built successfully
- [ ] Frontend deployed to Netlify
- [ ] Domain configured (optional)
- [ ] Admin user created
- [ ] SSL certificates active
- [ ] CORS properly configured
- [ ] All features tested

## 🎉 You're Live!

Your QA Bug Tracking Tool is now deployed and ready for your team to use in production!

## 📞 Need Help?

If you encounter any issues:
1. Check the console logs in both Railway and Netlify
2. Verify all environment variables are correct
3. Test API endpoints directly
4. Check database connectivity

Your production-ready QA tool is now accessible to your entire team! 🚀