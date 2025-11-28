# Deployment Guide

## 🚀 Quick Start: Deploy to GitHub & Vercel

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right → "New repository"
3. Name it `mira-landing` (or any name you prefer)
4. Choose **Public** or **Private**
5. **DO NOT** initialize with README, .gitignore, or license (we already have these)
6. Click "Create repository"

### Step 2: Push to GitHub

Run these commands in your terminal (from the `mira-landing` directory):

```bash
cd /Users/elenahcanovas/mira-landing

# Set the main branch name
git branch -M main

# Add your GitHub repository as remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/mira-landing.git

# Push to GitHub
git push -u origin main
```

**Note:** If you haven't set up GitHub authentication, you may need to:
- Use a Personal Access Token instead of password
- Or set up SSH keys for GitHub

### Step 3: Deploy to Vercel

#### Option A: Via Vercel Dashboard (Easiest)

1. Go to [Vercel](https://vercel.com) and sign in (use GitHub to sign in)
2. Click **"Add New Project"** or **"Import Project"**
3. Select your `mira-landing` repository from the list
4. Vercel will auto-detect it's a static site
5. Click **"Deploy"**
6. Wait ~30 seconds for deployment
7. Your site is live! 🎉

#### Option B: Via Vercel CLI

```bash
# Install Vercel CLI globally
npm i -g vercel

# Navigate to project directory
cd /Users/elenahcanovas/mira-landing

# Deploy
vercel

# Follow the prompts:
# - Set up and deploy? Yes
# - Which scope? (select your account)
# - Link to existing project? No
# - Project name? mira-landing (or press Enter)
# - Directory? ./ (press Enter)
# - Override settings? No
```

### Step 4: Custom Domain (Optional)

After deployment:

1. Go to your project in Vercel dashboard
2. Click **Settings** → **Domains**
3. Add your custom domain
4. Follow DNS configuration instructions

## 🔄 Updating Your Site

After making changes:

```bash
cd /Users/elenahcanovas/mira-landing

# Make your changes to index.html (or other files)

# Commit changes
git add .
git commit -m "Update landing page"

# Push to GitHub
git push

# Vercel will automatically redeploy! ✨
```

## ✅ Verification Checklist

- [ ] Repository created on GitHub
- [ ] Code pushed to GitHub
- [ ] Vercel project created
- [ ] Site deployed successfully
- [ ] Site accessible via Vercel URL
- [ ] All sections display correctly
- [ ] Mobile responsiveness works
- [ ] Animations work smoothly

## 🆘 Troubleshooting

### Issue: Git push fails
- **Solution:** Make sure you've set up GitHub authentication (Personal Access Token or SSH)

### Issue: Vercel deployment fails
- **Solution:** Check that `index.html` is in the root directory
- **Solution:** Verify `vercel.json` syntax is correct

### Issue: Site shows 404
- **Solution:** Check that `vercel.json` has the rewrite rule for all routes

### Issue: Styles not loading
- **Solution:** Tailwind CSS is loaded via CDN, check internet connection
- **Solution:** Verify no Content Security Policy blocking CDN

## 📞 Need Help?

- Vercel Docs: https://vercel.com/docs
- GitHub Docs: https://docs.github.com
- Vercel Support: https://vercel.com/support

