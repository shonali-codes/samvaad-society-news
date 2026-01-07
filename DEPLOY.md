# 🚀 Deploy Samvaad to Railway

## Step-by-Step Guide

### Step 1: Upload to GitHub

1. Go to **https://github.com/new**
2. Repository name: `samvaad-society-news` (or any name)
3. Keep it **Public** (or Private if you prefer)
4. Click **Create repository**
5. Upload all the files from this folder to GitHub:
   - You can drag & drop files directly on the GitHub page
   - Or use GitHub Desktop app
   - Or use git commands

### Step 2: Connect to Railway

1. Go to **https://railway.app**
2. Click **Login** → **Login with GitHub**
3. Authorize Railway to access your GitHub

### Step 3: Create New Project

1. Click **New Project**
2. Select **Deploy from GitHub repo**
3. Find and select your `samvaad-society-news` repository
4. Click **Deploy Now**

### Step 4: Add Environment Variables

While deploying (or after), click on your service and:

1. Go to **Variables** tab
2. Click **Add Variable** and add these:

| Variable | Value |
|----------|-------|
| `JWT_SECRET` | `my-super-secret-key-change-this-123` |
| `NODE_ENV` | `production` |
| `PORT` | `3001` |

> ⚠️ Change `JWT_SECRET` to any random string (make it long and complex)

### Step 5: Wait for Deployment

- Railway will automatically build and deploy
- Takes about 2-3 minutes
- You'll see logs in the **Deployments** tab

### Step 6: Get Your URL

1. Go to **Settings** tab
2. Under **Domains**, click **Generate Domain**
3. You'll get a URL like: `https://samvaad-society-news-production.up.railway.app`

### Step 7: Test It!

1. Open your Railway URL in browser
2. Click **Register Society**
3. Fill in details and create your account
4. 🎉 Done!

---

## Quick Reference

### Your Dashboard
```
https://railway.app/dashboard
```

### View Logs
Click your project → **Deployments** → **View Logs**

### Environment Variables to Set
```
JWT_SECRET=your-random-secret-string-here
NODE_ENV=production
PORT=3001
```

---

## Troubleshooting

### "Build Failed"
- Check the build logs
- Make sure all files are uploaded to GitHub
- Ensure `package.json` is in the root folder

### "Application Error"
- Check if environment variables are set
- View deployment logs for errors

### "Database Error"
- The SQLite database is created automatically
- Make sure `backend/data/` directory can be created

---

## Costs

Railway Free Tier includes:
- $5 free credits/month
- Enough for small society (~100 users)
- No credit card required initially

For more usage, plans start at $5/month.

---

## Share With Your Society

Once deployed, share:
1. Your Railway URL
2. The Registration Code (shown after you create society)

Residents just need to:
1. Open the URL in browser
2. Click "Join Society"
3. Enter the code
