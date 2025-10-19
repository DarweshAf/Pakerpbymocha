# PakERP Deployment Guide - اردو میں

## Step 1: GitHub Repository بنانا

1. **GitHub.com** پر جائیں اور account بنائیں (اگر نہیں ہے)
2. **"New repository"** پر click کریں
3. Repository name دیں جیسے `pakerp-system`
4. **"Create repository"** پر click کریں

## Step 2: Code کو GitHub پر Upload کرنا

### Method 1: GitHub Website استعمال کر کے
1. **"uploading an existing file"** پر click کریں
2. تمام project files select کریں اور drag & drop کریں
3. Commit message لکھیں: "Initial PakERP system upload"
4. **"Commit changes"** پر click کریں

### Method 2: Command Line استعمال کر کے (Advanced)
```bash
git init
git add .
git commit -m "Initial PakERP system"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

## Step 3: Cloudflare Account Setup

1. **Cloudflare.com** پر جائیں
2. Free account بنائیں
3. Email verify کریں

## Step 4: Cloudflare Workers Setup

1. Cloudflare dashboard میں **"Workers & Pages"** پر click کریں
2. **"Create Application"** → **"Workers"** → **"Create Worker"**
3. Worker name دیں جیسے `pakerp-app`
4. **"Deploy"** پر click کریں

## Step 5: Database (D1) Setup

1. Cloudflare dashboard میں **"D1"** section میں جائیں
2. **"Create Database"** پر click کریں
3. Database name دیں: `pakerp-database`
4. **"Create"** پر click کریں
5. Database ID copy کریں (یہ بعد میں کام آئے گا)

## Step 6: GitHub سے Cloudflare Connect کرنا

1. Workers & Pages میں **"Create Application"** → **"Pages"** → **"Connect to Git"**
2. GitHub repository select کریں
3. Build settings:
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
4. **"Save and Deploy"** پر click کریں

## Step 7: Environment Variables Setup

1. Pages project میں **"Settings"** → **"Environment Variables"**
2. یہ variables add کریں:

```
MOCHA_USERS_SERVICE_API_KEY = [Leave empty - system will prompt]
MOCHA_USERS_SERVICE_API_URL = [Leave empty - system will prompt]
```

3. **"Save"** پر click کریں

## Step 8: Database Bindings

1. **"Settings"** → **"Functions"** میں جائیں
2. **"D1 database bindings"** section میں:
   - Variable name: `DB`
   - D1 database: اپنا database select کریں
3. **"Save"** پر click کریں

## Step 9: R2 Storage Setup (Optional)

1. **"R2 Object Storage"** میں جائیں
2. **"Create bucket"** کریں
3. Bucket name same رکھیں جو wrangler.json میں ہے
4. Pages settings میں R2 binding add کریں

## Step 10: Database Schema Initialize کرنا

1. **"D1"** dashboard میں اپنا database open کریں
2. **"Console"** tab میں جائیں
3. یہ SQL commands run کریں:

```sql
-- تمام tables بنانے کے لیے یہ commands ایک ایک کر کے run کریں
CREATE TABLE accounts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  code TEXT NOT NULL,
  name TEXT NOT NULL,
  account_type TEXT NOT NULL,
  parent_id INTEGER,
  is_active BOOLEAN DEFAULT 1,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- مزید tables کے لیے README.md دیکھیں
```

## Step 11: Test کرنا

1. Pages dashboard میں **"Visit site"** پر click کریں
2. App load ہونا چاہیے
3. Google OAuth سے login test کریں
4. ہر page check کریں کہ properly load ہو رہا ہے

## Step 12: Custom Domain (Optional)

1. **"Custom domains"** section میں جائیں
2. اپنا domain add کریں
3. DNS settings اپنے domain provider میں update کریں

## Troubleshooting

### اگر App Load نہیں ہو رہا:
1. Build logs check کریں
2. Functions logs دیکھیں
3. Database binding verify کریں

### اگر Authentication کام نہیں کر رہا:
1. Environment variables check کریں
2. OAuth URLs correct کریں

### اگر Database Errors آ رہی ہیں:
1. D1 binding confirm کریں
2. Tables properly created ہیں یا نہیں check کریں

## Support

کوئی problem ہو تو:
1. Cloudflare logs check کریں
2. Browser console errors دیکھیں
3. Documentation دوبارہ read کریں

**Congratulations! 🎉 آپ کا PakERP system successfully deploy ہو گیا ہے!**
