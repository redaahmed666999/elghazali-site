# Frontend Deployment Guide

## Prerequisites

- GitHub account
- Vercel account
- Node.js installed locally
- Backend API URL (from backend deployment)

## Step 1: Update Environment Configuration

### Create `.env` file in project root:

```bash
# .env file
VITE_API_URL=http://localhost:5000/api  # For local development
```

The application will automatically use the API URL from environment variables.

### Create `.env.production` file for production builds:

```bash
# .env.production file
VITE_API_URL=https://your-backend.vercel.app/api
```

Replace `your-backend.vercel.app` with your actual backend URL from Vercel.

## Step 2: Prepare Repository

### Ensure `.gitignore` includes:

```
node_modules/
dist/
.env
.env.*.local
.DS_Store
*.log
```

### Verify `package.json` has correct build script:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext .jsx --report-unused-disable-directives --max-warnings 0"
  }
}
```

## Step 3: Push to GitHub

1. Initialize git (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial frontend setup"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```

2. Verify files are on GitHub

## Step 4: Deploy to Netlify

### Option A: Using Netlify Dashboard

1. Go to [Netlify](https://www.netlify.com)
2. Click "Add new site" > "Import an existing project"
3. Select GitHub and authorize access if needed
4. Choose your repository
5. Set build settings:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
6. Add environment variable:
   - Key: `VITE_API_URL`
   - Value: `https://your-backend-url.com/api`
7. Click "Deploy site"
8. Wait for the deployment to finish
9. Your frontend will be available at the Netlify URL shown in the dashboard

### Option B: Using Netlify CLI

1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Login to Netlify:
   ```bash
   netlify login
   ```

3. Deploy:
   ```bash
   netlify init
   netlify deploy --prod
   ```

4. During setup, choose the repository and set:
   - Build command: `npm run build`
   - Publish directory: `dist`

5. Add the environment variable in the Netlify dashboard:
   - `VITE_API_URL`: `https://your-backend-url.com/api`

## Step 5: Deploy to Vercel

### Option A: Using Vercel Dashboard

1. Go to [Vercel Dashboard](https://vercel.com)
2. Click "Import Project"
3. Select "Import Git Repository"
4. Connect your GitHub account if needed
5. Select your repository
6. Configure project settings:
   - **Framework**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
   - **Install Command**: `npm ci`
7. Add Environment Variables:
   - Click "Add Environment Variable"
   - Name: `VITE_API_URL`
   - Value: `https://your-backend.vercel.app/api`
   - Select: "Production", "Preview", "Development"
   - Click "Add"
8. Click "Deploy"
9. Wait for deployment to complete
10. Your app will be available at: `https://your-project-name.vercel.app`

### Option B: Using Vercel CLI

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Login to Vercel:
   ```bash
   vercel login
   ```

3. Deploy:
   ```bash
   vercel
   ```

4. Follow prompts:
   - Confirm you want to deploy
   - Set project name
   - Select scope
   - For "Use existing project?", choose "N" for first deployment
   - Configuration will be auto-detected

5. Set production environment variables:
   ```bash
   vercel env add VITE_API_URL production
   # Enter value: https://your-backend.vercel.app/api
   ```

6. Redeploy to production:
   ```bash
   vercel --prod
   ```

## Step 5: Verify Deployment

1. Visit your Vercel deployment URL
2. Login with test credentials (saved in database)
3. Verify all pages load correctly
4. Test navigation and features
5. Open browser console to check for errors
6. Verify API calls are going to your backend:
   - Open DevTools > Network tab
   - Perform an action (login, create student, etc.)
   - Verify requests go to `https://your-backend.vercel.app/api/...`

## Step 6: Enable Auto-Deployments

1. Go to [Vercel Dashboard](https://vercel.com)
2. Select your project
3. Go to Settings > Git
4. Ensure "Deploy on push" is enabled
5. Now every push to main branch will automatically deploy

## Continuous Deployment

After initial setup, any push to GitHub will automatically:
1. Trigger Vercel build
2. Build the React app with `npm run build`
3. Deploy to production if build succeeds
4. Generate deployment preview for pull requests

## Troubleshooting

### Build Fails with "Module not found"

Solution:
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
npm run build
```

### API Calls Return 404 or Connection Refused

Check:
1. Backend is deployed and running
2. `VITE_API_URL` environment variable is correct
3. Backend CORS settings allow your frontend domain
4. Visit `https://your-backend.vercel.app/api/health` to verify backend is up

### "Cannot find module" errors

Solution:
- Delete node_modules: `rm -rf node_modules`
- Clear npm cache: `npm cache clean --force`
- Reinstall: `npm install`
- Rebuild: `npm run build`

### Environment Variables Not Working

1. Go to Vercel Dashboard > Project Settings > Environment Variables
2. Verify variables are set for correct environments (Production, Preview, Development)
3. Trigger a new deployment:
   - Push a commit to main
   - Or use "Redeploy" button in Vercel Dashboard

### Login Always Fails

Check:
1. Backend is running and connected to MongoDB
2. User credentials exist in database
3. API response format matches frontend expectations
4. Browser console shows actual error message

## Performance Optimization

### Enable Gzip Compression

Create `vercel.json` (already created) with compression settings.

### Add Cache Headers

Vercel automatically caches static assets from `dist` directory.

### Monitor Performance

1. Go to Vercel Dashboard > Analytics
2. View page load times and performance metrics
3. Identify slow pages

## Rollback Deployment

If deployment causes issues:

1. Go to Vercel Dashboard
2. Select project
3. Go to Deployments
4. Find previous stable deployment
5. Click the menu (•••) on that deployment
6. Select "Promote to Production"

## Monitoring

### View Logs

1. Vercel Dashboard > Project > Deployments
2. Click on any deployment
3. View build logs or runtime logs

### Check API Integration

Test the health endpoint:
```bash
curl https://your-backend.vercel.app/api/health
```

Should return:
```json
{"status":"OK","timestamp":"2024-01-20T10:30:00.000Z"}
```

## Common Environment Variables

| Variable | Local Value | Production Value |
|----------|------------|-----------------|
| VITE_API_URL | http://localhost:5000/api | https://your-backend.vercel.app/api |

## Next Steps After Deployment

1. Test all features on production
2. Share deployment URL with team
3. Monitor Vercel analytics
4. Monitor MongoDB Atlas metrics
5. Set up error tracking (optional: Sentry)
6. Enable automatic deployments on code push
