# Step-by-Step Deployment Guide 🚀

## Part 1: GitHub Setup (Do This First)

### Step 1: Create GitHub Repositories

#### 1.1 Create Frontend Repository
1. Go to [GitHub.com](https://github.com)
2. Click the green "New" button (top left)
3. Repository name: `qa-tool-frontend`
4. Description: `QA Bug Tracking Tool - Frontend (React + TypeScript)`
5. Make it **Public** (free hosting requires public repos)
6. ✅ Check "Add a README file"
7. Click "Create repository"
8. **Copy the repository URL** (example: `https://github.com/yourusername/qa-tool-frontend.git`)

#### 1.2 Create Backend Repository  
1. Click "New" again
2. Repository name: `qa-tool-backend`
3. Description: `QA Bug Tracking Tool - Backend (Node.js + PostgreSQL)`
4. Make it **Public**
5. ✅ Check "Add a README file"
6. Click "Create repository"
7. **Copy the repository URL** (example: `https://github.com/yourusername/qa-tool-backend.git`)

### Step 2: Upload Frontend to GitHub

#### 2.1 Initialize Git in Frontend
```bash
# Navigate to your frontend folder
cd "/Users/admin/Desktop/HTML Test tool/ui-ux-comparison-tool"

# Initialize git (if not already done)
git init

# Add all files
git add .

# Make first commit
git commit -m "Initial commit: QA Bug Tracking Tool Frontend"

# Connect to your GitHub repository (replace with YOUR username)
git remote add origin https://github.com/YOURUSERNAME/qa-tool-frontend.git

# Push to GitHub
git branch -M main
git push -u origin main
```

#### 2.2 Verify Frontend Upload
1. Go to your GitHub repository: `https://github.com/YOURUSERNAME/qa-tool-frontend`
2. You should see all your files: `src/`, `package.json`, etc.
3. ✅ Frontend is now on GitHub!

### Step 3: Upload Backend to GitHub

#### 3.1 Initialize Git in Backend
```bash
# Navigate to your backend folder
cd "/Users/admin/Desktop/HTML Test tool/ui-ux-comparison-tool/backend"

# Initialize git
git init

# Add all files
git add .

# Make first commit
git commit -m "Initial commit: QA Bug Tracking Tool Backend"

# Connect to your GitHub repository (replace with YOUR username)
git remote add origin https://github.com/YOURUSERNAME/qa-tool-backend.git

# Push to GitHub
git branch -M main
git push -u origin main
```

#### 3.2 Verify Backend Upload
1. Go to your GitHub repository: `https://github.com/YOURUSERNAME/qa-tool-backend`
2. You should see: `src/`, `package.json`, etc.
3. ✅ Backend is now on GitHub!

---

## Part 2: Database Setup (Choose One Option)

### Option A: Supabase (Recommended - Free Tier)

#### Step 1: Sign Up for Supabase
1. Go to [supabase.com](https://supabase.com)
2. Click "Start your project"
3. Sign up with GitHub account
4. Click "New Project"

#### Step 2: Create Database
1. **Organization**: Choose or create one
2. **Project Name**: `qa-bug-tracker`
3. **Database Password**: Create a strong password (save this!)
4. **Region**: Choose closest to you
5. Click "Create new project"
6. ⏰ Wait 2-3 minutes for setup

#### Step 3: Get Connection Details
1. In your Supabase dashboard, go to "Settings" (left sidebar)
2. Click "Database"
3. Scroll down to "Connection info"
4. **Copy the "Connection string"** - it looks like:
   ```
   postgresql://postgres:[YOUR-PASSWORD]@db.xxxxxxxxxxxxx.supabase.co:5432/postgres
   ```
5. **Save this connection string** - you'll need it for Railway!

#### Step 4: Run Database Migration
1. In Supabase dashboard, click "SQL Editor" (left sidebar)
2. Click "New query"
3. Copy and paste this SQL code:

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
  color VARCHAR(7) NOT NULL,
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
  time_estimate INTEGER,
  time_spent INTEGER DEFAULT 0,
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

-- Create indexes
CREATE INDEX idx_issues_project_id ON issues(project_id);
CREATE INDEX idx_issues_assigned_to ON issues(assigned_to);
CREATE INDEX idx_issues_status ON issues(status);
CREATE INDEX idx_project_members_project_id ON project_members(project_id);
CREATE INDEX idx_issue_labels_issue_id ON issue_labels(issue_id);
CREATE INDEX idx_attachments_issue_id ON attachments(issue_id);
CREATE INDEX idx_comments_issue_id ON comments(issue_id);
CREATE INDEX idx_activities_project_id ON activities(project_id);
```

4. Click "RUN" button
5. You should see "Success. No rows returned" 
6. ✅ Database tables created!

#### Step 5: Create Admin User
1. Create a new query in Supabase SQL Editor
2. Paste this code (replace password hash):

```sql
-- Insert admin user (password: admin123)
INSERT INTO users (name, email, password, role, status) VALUES 
('Admin User', 'admin@yourcompany.com', '$2b$10$K7L/123...REPLACE_WITH_HASH', 'Admin', 'Active');
```

**To generate password hash:**
```bash
# Run this in your terminal to generate hash for 'admin123'
cd "/Users/admin/Desktop/HTML Test tool/ui-ux-comparison-tool/backend"
node -e "const bcrypt = require('bcrypt'); bcrypt.hash('admin123', 10).then(hash => console.log('Password hash:', hash));"
```

3. Replace `$2b$10$K7L/123...REPLACE_WITH_HASH` with the generated hash
4. Click "RUN"
5. ✅ Admin user created!

---

## Part 3: Backend Deployment (Railway)

### Step 1: Sign Up for Railway
1. Go to [railway.app](https://railway.app)
2. Click "Login"
3. Choose "Login with GitHub"
4. Authorize Railway to access your GitHub

### Step 2: Deploy Backend
1. In Railway dashboard, click "New Project"
2. Select "Deploy from GitHub repo"
3. Choose your backend repository: `yourusername/qa-tool-backend`
4. Click "Deploy Now"
5. ⏰ Wait for initial deployment (2-3 minutes)

### Step 3: Configure Environment Variables
1. In Railway project, click "Variables" tab
2. Click "New Variable" and add these **one by one**:

```
NODE_ENV=production
```

```
JWT_SECRET=your-super-secure-jwt-secret-here-make-it-long-and-random
```

```
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@db.xxxxxxxxxxxxx.supabase.co:5432/postgres
```
(Use the connection string from Supabase Step 3)

```
PORT=5000
```

3. Railway will automatically redeploy after adding variables
4. ⏰ Wait for redeployment (1-2 minutes)

### Step 4: Get Backend URL
1. In Railway project, click "Settings" tab
2. Scroll to "Domains" section
3. You'll see a URL like: `https://qa-tool-backend-production-xxxx.up.railway.app`
4. **Copy this URL** - this is your backend API URL!
5. Test it by visiting: `YOUR_BACKEND_URL/health`
6. You should see: `{"status": "OK", "timestamp": "..."}`

---

## Part 4: Frontend Deployment (Netlify)

### Step 1: Prepare Frontend Environment
```bash
# Navigate to frontend
cd "/Users/admin/Desktop/HTML Test tool/ui-ux-comparison-tool"

# Create production environment file
echo "VITE_API_URL=YOUR_RAILWAY_BACKEND_URL/api" > .env.production
```

**Replace `YOUR_RAILWAY_BACKEND_URL`** with the URL from Railway Step 4!

Example:
```bash
echo "VITE_API_URL=https://qa-tool-backend-production-xxxx.up.railway.app/api" > .env.production
```

### Step 2: Update and Push Changes
```bash
# Add the new environment file
git add .env.production

# Commit the changes
git commit -m "Add production environment variables"

# Push to GitHub
git push origin main
```

### Step 3: Sign Up for Netlify
1. Go to [netlify.com](https://netlify.com)
2. Click "Sign up"
3. Choose "GitHub" 
4. Authorize Netlify

### Step 4: Deploy Frontend
1. In Netlify dashboard, click "New site from Git"
2. Click "GitHub" 
3. Find and select your frontend repository: `yourusername/qa-tool-frontend`
4. Configure build settings:
   - **Branch to deploy**: `main`
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
5. Click "Deploy site"
6. ⏰ Wait for build and deployment (3-5 minutes)

### Step 5: Configure Environment Variables in Netlify
1. Go to "Site settings" 
2. Click "Environment variables" in sidebar
3. Click "Add variable"
4. **Key**: `VITE_API_URL`
5. **Value**: `YOUR_RAILWAY_BACKEND_URL/api` (from Railway Step 4)
6. Click "Create variable"
7. Go back to "Deploys" tab
8. Click "Trigger deploy" → "Deploy site"
9. ⏰ Wait for redeployment (2-3 minutes)

### Step 6: Get Your Live Website URL
1. In Netlify site dashboard, you'll see your site URL
2. It looks like: `https://amazing-name-123456.netlify.app`
3. **This is your live QA tool!** 🎉

---

## Part 5: Final Configuration

### Step 1: Update Backend CORS
1. Go back to Railway project
2. Click "Variables" tab
3. Add new variable:

```
FRONTEND_URL=YOUR_NETLIFY_URL
```

Replace with your Netlify URL from Step 6 above.

4. Railway will redeploy automatically

### Step 2: Test Everything
1. Visit your Netlify URL
2. Try logging in with:
   - **Email**: `admin@yourcompany.com`
   - **Password**: `admin123`
3. Test creating a project
4. Test creating an issue
5. Test file uploads

---

## 🎯 Your Live URLs

After completing all steps:

- **🌐 Website**: `https://your-site-name.netlify.app`
- **🔧 Backend API**: `https://your-backend.railway.app`
- **💾 Database**: Supabase dashboard

---

## 🐛 Troubleshooting

### Problem: "Network Error" when logging in
**Solution**: Check that FRONTEND_URL in Railway matches your Netlify URL exactly

### Problem: "Cannot POST /api/auth/login"
**Solution**: Check that VITE_API_URL in Netlify includes `/api` at the end

### Problem: Database connection errors
**Solution**: Verify DATABASE_URL in Railway matches your Supabase connection string

### Problem: Build fails on Netlify
**Solution**: Check that `npm run build` works locally first

---

## 📋 Quick Checklist

- [ ] ✅ Frontend repository created on GitHub
- [ ] ✅ Backend repository created on GitHub  
- [ ] ✅ Frontend code uploaded to GitHub
- [ ] ✅ Backend code uploaded to GitHub
- [ ] ✅ Supabase account created
- [ ] ✅ Database tables created in Supabase
- [ ] ✅ Admin user created in database
- [ ] ✅ Railway account created
- [ ] ✅ Backend deployed to Railway
- [ ] ✅ Environment variables set in Railway
- [ ] ✅ Backend URL obtained and tested
- [ ] ✅ Netlify account created
- [ ] ✅ Frontend deployed to Netlify
- [ ] ✅ Environment variables set in Netlify
- [ ] ✅ CORS configured in Railway
- [ ] ✅ Login tested on live site
- [ ] ✅ All features tested

## 🎉 Congratulations!

Your QA Bug Tracking Tool is now live and accessible to your team! 🚀

**Share your Netlify URL with your team and start tracking bugs!**