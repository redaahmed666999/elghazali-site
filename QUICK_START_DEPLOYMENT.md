# Quick Deployment Steps

Start your Quran School Management System on the internet in 5 phases.

## Phase 1: Prepare Locally (5 minutes)

```bash
# Test Frontend
npm install
npm run dev
# Open http://localhost:5173

# Test Backend (new terminal)
cd server
npm install
npm run dev
# Should show server running on http://localhost:5000
```

✅ Verify both run without errors

## Phase 2: Setup GitHub (5 minutes)

```bash
# Push your code to GitHub
git init
git add .
git commit -m "Initial setup"
git branch -M main
git remote add origin https://github.com/yourusername/quran-school.git
git push -u origin main
```

✅ Verify files on GitHub

## Phase 3: Setup MongoDB (10 minutes)

1. Go to https://www.mongodb.com/cloud/atlas
2. Create account and login
3. Create new project
4. Create M0 (free) cluster
5. Create database user (remember username & password)
6. Whitelist your IP: Add "0.0.0.0/0" for development
7. Get connection string: `mongodb+srv://username:password@cluster.mongodb.net/quran-school?retryWrites=true&w=majority`

✅ Copy connection string to safe location

## Phase 4: Deploy Backend (5 minutes)

1. Go to https://vercel.com and login with GitHub
2. Click "Import Project"
3. Select your repository
4. Set "Root Directory" to `server`
5. Add Environment Variables:
   - `MONGODB_URI`: Your connection string from Phase 3
   - `CLIENT_URL`: `https://your-frontend-url.vercel.app` (you'll get this in Phase 5)
   - `FRONTEND_URL`: `https://your-frontend-url.vercel.app`
   - `NODE_ENV`: `production`
6. Click "Deploy"

⏳ Wait for deployment (usually 2-3 minutes)

✅ Note your backend URL: `https://your-project-name.vercel.app`

Test it: Visit `https://your-project-name.vercel.app/api/health`

## Phase 5: Deploy Frontend (5 minutes)

1. In frontend root folder, create `.env.production`:
   ```
   VITE_API_URL=https://your-backend-url.vercel.app/api
   ```
   (Replace with actual URL from Phase 4)

2. Push to GitHub:
   ```bash
   git add .env.production
   git commit -m "Add production env"
   git push
   ```

3. Go to https://vercel.com and import new project:
   - Select repository (same one, if monorepo)
   - Framework: "Vite"
   - Building Command: `npm run build`
   - Output Directory: `dist`
   - Environment Variable:
     - `VITE_API_URL`: `https://your-backend-url.vercel.app/api`
   - Click "Deploy"

⏳ Wait for deployment (usually 2-3 minutes)

✅ Your app is now live! Visit the provided URL

## Phase 6: Verify It Works

1. Open your deployed frontend URL
2. Login with credentials (from your database)
3. Test main features:
   - View dashboard
   - Create/edit student
   - Search students
   - All pages load
4. Check browser console (F12) - no red errors

## Done! 🎉

Your Quran School Management System is now live on the internet!

### Important URLs
- Frontend: `https://your-frontend-name.vercel.app`
- Backend: `https://your-backend-name.vercel.app`
- Database Dashboard: https://www.mongodb.com/cloud/atlas
- Deployment Dashboard: https://vercel.com

### Next Steps
1. Set up auto-deploy: Any push to GitHub will auto-deploy
2. Monitor the app using Vercel Dashboard
3. Keep backups in MongoDB Atlas settings
4. Update CORS if needed from new frontend URL

### Troubleshooting

**App says "API not responding":**
- Check backend health: `https://your-backend-url.vercel.app/api/health`
- Verify `.env.production` has correct API URL
- Check Vercel logs for backend errors

**Database not saving data:**
- Verify MongoDB connection string
- Check IP whitelist in MongoDB Atlas
- Verify database user permissions

**Login doesn't work:**
- Make sure data exists in MongoDB
- Check backend logs in Vercel
- Verify CORS settings

---

See full guides in:
- `DEPLOYMENT_CHECKLIST.md` - Detailed checklist
- `DEPLOYMENT_README.md` - Complete documentation
- `server/DEPLOYMENT.md` - Backend guide
- `DEPLOYMENT_FRONTEND.md` - Frontend guide
