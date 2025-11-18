# 🚀 Quick Deployment Checklist

## Before You Start
- [ ] GitHub repository with your code
- [ ] Railway account (railway.app)
- [ ] Netlify account (netlify.com)

## Backend Deployment (Railway)
- [ ] 1. Create new Railway project
- [ ] 2. Connect GitHub repository
- [ ] 3. Deploy from `/backend` folder
- [ ] 4. Add PostgreSQL database service
- [ ] 5. Set environment variables:
  - [ ] `NODE_ENV=production`
  - [ ] `JWT_SECRET=your-secure-secret`
  - [ ] `CORS_ORIGINS=https://your-app.netlify.app`
- [ ] 6. Run database migrations
- [ ] 7. Create admin user
- [ ] 8. Test API endpoints

## Frontend Deployment (Netlify)
- [ ] 1. Create new Netlify site
- [ ] 2. Connect GitHub repository (root folder)
- [ ] 3. Set build settings:
  - [ ] Build command: `npm run build`
  - [ ] Publish directory: `dist`
- [ ] 4. Set environment variable:
  - [ ] `VITE_API_BASE_URL=https://your-backend.railway.app/api`
- [ ] 5. Deploy and test

## Final Testing
- [ ] Login with admin credentials
- [ ] Create a test project
- [ ] Create a test issue with file upload
- [ ] Test all major features
- [ ] Check browser console for errors

## Post-Deployment
- [ ] Change default admin password
- [ ] Set up database backups
- [ ] Monitor application performance
- [ ] Set up custom domain (optional)

---

**Need help?** Check the full DEPLOYMENT_GUIDE.md for detailed instructions!