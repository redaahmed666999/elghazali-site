# Deployment Checklist

Complete this checklist to successfully deploy your Quran School Management System to the internet.

## Phase 1: Preparation (Local Testing)

### Backend Testing
- [ ] Backend server runs locally: `npm run dev` in server directory
- [ ] Runs on `http://localhost:5000`
- [ ] Health endpoint works: `http://localhost:5000/api/health`
- [ ] All routes respond correctly
- [ ] No console errors on startup

### Frontend Testing
- [ ] Frontend runs locally: `npm run dev`
- [ ] Runs on `http://localhost:5173`
- [ ] Can login with test credentials
- [ ] Can view all pages without errors
- [ ] API calls to backend work (`http://localhost:5000/api`)
- [ ] No console errors

### Environment Files
- [ ] Frontend `.env` file created with `VITE_API_URL=http://localhost:5000/api`
- [ ] Backend `server/.env` file created with:
  - [ ] `PORT=5000`
  - [ ] `MONGODB_URI` (local or test DB)
  - [ ] `CLIENT_URL=http://localhost:5173`
  - [ ] `FRONTEND_URL=http://localhost:5173`
  - [ ] `NODE_ENV=development`

## Phase 2: GitHub Setup

### Repository Preparation
- [ ] Git initialized in both frontend and server directories
  - OR: Single repository with frontend and server folders
- [ ] `.gitignore` files created:
  - [ ] Root `.gitignore` includes `node_modules/`, `dist/`, `.env`
  - [ ] Server `.gitignore` created (already done)
- [ ] Sensitive data NOT committed
  - [ ] `.env` files not in Git (only `.env.example`)
  - [ ] `node_modules/` not in Git
  - [ ] MongoDB credentials not exposed

### GitHub Repository
- [ ] GitHub account created
- [ ] New repository created (`quran-school` or similar)
- [ ] Repository is public (for easier Vercel connection)
- [ ] Files committed: `git add .`
- [ ] Initial commit made: `git commit -m "Initial setup"`
- [ ] Push to main branch: `git push origin main`
- [ ] Files visible on GitHub.com
- [ ] Verify `.env` files are NOT on GitHub

## Phase 3: MongoDB Setup

### MongoDB Atlas Account
- [ ] Account created at [mongodb.com](https://www.mongodb.com)
- [ ] Email verified
- [ ] Organization created

### Cluster Creation
- [ ] New project created in MongoDB Atlas
- [ ] M0 (free) cluster created
- [ ] Region selected (closest to your location)
- [ ] Cluster creation completed (may take 3-5 minutes)

### Database User
- [ ] Database user created in "Database Access"
- [ ] Username noted: `_________________`
- [ ] Password noted: `_________________` (securely)
- [ ] User has "readWriteAnyDatabase" privilege

### Network Access
- [ ] IP address whitelisted in "Network Access"
- [ ] For development: "0.0.0.0/0" (allow all) - NOT RECOMMENDED FOR PRODUCTION
- [ ] For production: Specific IP addresses whitelisted

### Connection String
- [ ] Connection string copied from "Cluster" > "Connect"
- [ ] Format: `mongodb+srv://username:password@cluster.mongodb.net/database?retryWrites=true&w=majority`
- [ ] Username and password replaced in string
- [ ] Connection string tested locally (optional)
- [ ] Connection string saved securely: `_________________________________________`

## Phase 4: Vercel - Backend Deployment

### Vercel Account Setup
- [ ] Vercel account created at [vercel.com](https://vercel.com)
- [ ] GitHub account connected to Vercel
- [ ] Repository visible to Vercel

### Project Import
- [ ] Vercel Dashboard opened
- [ ] "Add New Project" selected
- [ ] GitHub repository selected
- [ ] Project name entered
- [ ] Root directory set to "server" (if monorepo)

### Build Configuration
- [ ] Framework: "Node.js" selected
- [ ] Build Command: left empty or "npm install"
- [ ] Output Directory: left empty
- [ ] Install Command: "npm ci"
- [ ] Start Command: "node index.js"

### Environment Variables - Backend
In Vercel project settings, added:
- [ ] `MONGODB_URI`: MongoDB connection string
- [ ] `CLIENT_URL`: `https://your-frontend-domain.vercel.app`
- [ ] `FRONTEND_URL`: `https://your-frontend-domain.vercel.app`
- [ ] `NODE_ENV`: `production`
- [ ] Important: Set for all environments (Production, Preview, Development)

### Backend Deployment
- [ ] "Deploy" button clicked
- [ ] Build completes successfully
- [ ] No errors in build logs
- [ ] Deployment completes successfully
- [ ] Backend URL noted: `https://________________________.vercel.app`
- [ ] Health endpoint accessible: `https://________________________.vercel.app/api/health`
- [ ] Returns: `{"status":"OK","timestamp":"..."}`

## Phase 5: Vercel - Frontend Deployment

### Frontend Configuration
In frontend root directory:
- [ ] `vercel.json` created (already done)
- [ ] `.env.production` created
- [ ] `.env.production` contains: `VITE_API_URL=https://[backend-url].vercel.app/api`

### Frontend Deployment
- [ ] New Vercel project for frontend created
- [ ] Repository selected (main/frontend)
- [ ] Framework: "Vite" selected
- [ ] Build Command: `npm run build`
- [ ] Output Directory: `dist`
- [ ] Install Command: `npm ci`

### Environment Variables - Frontend
- [ ] `VITE_API_URL`: `https://[your-backend-url].vercel.app/api`
- [ ] Set for all environments

### Frontend Deployment
- [ ] "Deploy" button clicked
- [ ] Build completes successfully
- [ ] No errors in build logs
- [ ] Deployment completes successfully
- [ ] Frontend URL noted: `https://________________________.vercel.app`

## Phase 6: Post-Deployment Verification

### Backend Verification
- [ ] Health endpoint works: `https://[backend].vercel.app/api/health`
- [ ] Returns correct JSON with status "OK"
- [ ] Can access user endpoints
- [ ] Can access student endpoints
- [ ] No 502 or 504 errors

### Frontend Verification
- [ ] Frontend URL loads in browser
- [ ] No blank page or errors
- [ ] Can login with test credentials
- [ ] Dashboard loads (check network tab for API calls)
- [ ] API calls go to correct backend URL
- [ ] Can view all pages
- [ ] Student management works
- [ ] Search functionality works
- [ ] Filters work correctly

### Data Persistence
- [ ] Create new student on production
- [ ] Refresh page - student still exists
- [ ] Data persists in MongoDB (check MongoDB Atlas)
- [ ] Logout and login again - data is still there

### Error Checking
- [ ] Browser console: No errors
- [ ] Network tab: No 404 or 500 errors
- [ ] Vercel logs: No error messages
- [ ] MongoDB Atlas: Connection shows in metrics

## Phase 7: Continuous Integration

### GitHub Integration
- [ ] Vercel connected to GitHub repository
- [ ] Auto-deploy enabled on push to main
- [ ] Test: Make small code change
- [ ] Push to GitHub
- [ ] Verify Vercel triggers deployment
- [ ] Verify deployment completes successfully
- [ ] Verify changes live on production

### Deployment Settings
- [ ] Production deployments: Only from main branch
- [ ] Preview deployments: Enabled for pull requests
- [ ] Auto-failback: Enabled

## Phase 8: Monitoring

### Vercel Monitoring
- [ ] Vercel Dashboard accessed regularly
- [ ] Deployments tab reviewed for status
- [ ] Analytics viewed for performance
- [ ] Error logs checked for issues

### MongoDB Monitoring
- [ ] MongoDB Atlas dashboard accessed
- [ ] Network Activity reviewed
- [ ] Database statistics viewed
- [ ] No connection issues noted

### Custom Monitoring (Optional)
- [ ] Sentry account created (for error tracking)
- [ ] Sentry integrated into frontend and backend
- [ ] Error notifications configured

## Phase 9: Security

### Production Security
- [ ] No test credentials left in production
- [ ] Production database has different users than development
- [ ] CORS policy is restrictive (not 0.0.0.0)
- [ ] HTTPS enforced on frontend
- [ ] Database backups configured in MongoDB Atlas

### Access Control
- [ ] MongoDB Atlas IP whitelist reviewed
- [ ] Only necessary IPs whitelisted
- [ ] Vercel project has appropriate permissions
- [ ] GitHub repository access controlled

## Phase 10: Documentation

### Readme Files
- [ ] DEPLOYMENT_README.md reviewed
- [ ] DEPLOYMENT.md (backend) reviewed
- [ ] DEPLOYMENT_FRONTEND.md reviewed
- [ ] Installation instructions documented
- [ ] Troubleshooting section complete

### Team Communication
- [ ] Team notified of deployment
- [ ] Production URL shared: `https://________________________.vercel.app`
- [ ] Credentials shared securely (not in chat/email)
- [ ] Documentation shared with team

## Post-Deployment Tasks

### Backup & Recovery
- [ ] MongoDB Atlas automated backups enabled
- [ ] Backup retention policy set (at least 7 days)
- [ ] Backup restoration procedure tested
- [ ] Emergency procedures documented

### Performance Optimization
- [ ] Check Vercel Analytics for slow pages
- [ ] Optimize images in public folder (future iteration)
- [ ] Enable CDN caching (Vercel default)
- [ ] Monitor database query performance

### Future Improvements
- [ ] List features for next version
- [ ] Plan code refactoring
- [ ] Schedule security updates
- [ ] Plan load testing before scale

## Troubleshooting Summary

### If Deployment Fails
1. [ ] Check Vercel build logs for errors
2. [ ] Verify environment variables are set in Vercel
3. [ ] Verify MongoDB connection string is correct
4. [ ] Check GitHub repository has all files
5. [ ] Verify `.env` files are NOT in Git

### If Frontend Can't Connect to Backend
1. [ ] Verify backend URL in `VITE_API_URL`
2. [ ] Verify backend health endpoint responds
3. [ ] Check backend CORS allows frontend domain
4. [ ] Check browser Network tab for actual error
5. [ ] Verify MongoDB connection in backend logs

### If Data Not Persisting
1. [ ] Verify MongoDB connection string is correct
2. [ ] Verify database user has write permissions
3. [ ] Check MongoDB Atlas network whitelist
4. [ ] Monitor MongoDB Atlas for connection issues
5. [ ] Review backend logs for errors

## Final Checklist

- [ ] All phases completed
- [ ] Production URL working and verified
- [ ] Team trained on using system
- [ ] Backups configured
- [ ] Monitoring configured
- [ ] Documentation complete
- [ ] Go-live approved

---

**Deployment Date**: _______________
**Deployed By**: _______________
**Deployment Notes**: _______________
