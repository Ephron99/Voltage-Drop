# Deployment Guide

This guide covers deploying the Voltage-Drop application to **Render** (backend) and **Vercel** (frontend).

---

## Prerequisites

- [x] Resend API key (get at [resend.com](https://resend.com))
- [x] PostgreSQL database (already configured in your .env for Aiven)
- [x] GitHub repository with your code

---

## Part 1: Deploy Backend to Render

### Step 1: Prepare Your Repository

1. Ensure your backend code is pushed to GitHub
2. Verify `backend/package.json` is in the repository root or create a `render.yaml` file

### Step 2: Create Render Account

1. Go to [render.com](https://render.com)
2. Sign up with your GitHub account

### Step 3: Create New Web Service

1. In Render dashboard, click **New** → **Web Service**
2. Connect your GitHub repository

### Step 4: Configure Service

#### Basic Settings
| Setting | Value |
|---------|-------|
| **Name** | `voltage-drop-backend` |
| **Region** | Choose closest to your users (e.g., Oregon, Frankfurt) |
| **Branch** | `main` (or your default branch) |
| **Root Directory** | `backend` |
| **Runtime** | `Node` |
| **Build Command** | `npm install` |
| **Start Command** | `npm start` |

#### Environment Variables
Click **Advanced** → **Environment Variables**, then add:

```
PORT=4000
DB_HOST=your-aiven-host.com
DB_PORT=19822
DB_USER=avnadmin
DB_PASSWORD=AVNS_your_password
DB_NAME=voltage_drop
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRES_IN=7d
CORS_ORIGIN=https://voltage-drop-iota.vercel.app
RESEND_API_KEY=re_your_actual_resend_key
EMAIL_FROM=Voltage-Drop <onboarding@resend.dev>
```

### Step 5: Deploy

1. Click **Create Web Service**
2. Wait for deployment (2-5 minutes)
3. Note your backend URL (e.g., `https://voltage-drop-backend.onrender.com`)

### Step 6: Update CORS

Update your `.env` file and `CORS_ORIGIN` to include your Render URL:
```
CORS_ORIGIN=http://localhost:5173,https://voltage-drop-backend.onrender.com
```

**Push this change to GitHub and redeploy.**

---

## Part 2: Deploy Frontend to Vercel

### Step 1: Prepare Frontend

1. Ensure `package.json` is in the repository root
2. Update `src/services/api.ts` to use your Render backend URL

### Step 2: Create Vercel Account

1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub

### Step 3: Import Project

1. Click **Add New** → **Project**
2. Import your GitHub repository

### Step 4: Configure Build Settings

| Setting | Value |
|---------|-------|
| **Framework Preset** | Vite |
| **Build Command** | `npm run build` |
| **Output Directory** | `dist` |

### Step 5: Environment Variables

Add these environment variables:

```
VITE_API_URL=https://voltage-drop-backend.onrender.com
```

### Step 6: Deploy

1. Click **Deploy**
2. Wait for deployment
3. Note your Vercel URL (e.g., `https://voltage-drop-iota.vercel.app`)

---

## Part 3: Final Configuration

### Update Backend CORS

Add your Vercel URL to `CORS_ORIGIN` in Render dashboard:

```
CORS_ORIGIN=https://voltage-drop-iota.vercel.app,http://localhost:5173
```

Redeploy backend.

### Update Frontend API URL

In your frontend code (`src/services/api.ts`), ensure it points to the Render backend:

```typescript
const API_URL = import.meta.env.VITE_API_URL || 'https://voltage-drop-backend.onrender.com';
```

---

## Part 4: Database Migration

### On First Deploy

1. Connect to your Aiven PostgreSQL database
2. Run the schema:
   ```bash
   # Option 1: Via Aiven console
   # Upload and run backend/src/db/schema.sql
   
   # Option 2: Via command line
   mysql -h your-host -P 19822 -u avnadmin -p voltage_drop < backend/src/db/schema.sql
   ```

### Add Test Users

Create at least one user with a hashed password:

```sql
-- Generate password hash for 'password123' using bcrypt with salt rounds 10
-- You can use online bcrypt generator or run this Node.js script
-- Then insert:
INSERT INTO users (id, email, password_hash, full_name, role, branch, hub_id)
VALUES ('your-uuid-here', 'twagirimanaephron1@gmail.com', '$2b$10$YOUR_HASHED_PASSWORD', 'Branch Manager', 'branch_manager', '1', NULL);
```

---

## Part 5: Verify Deployment

### Test Backend

```bash
curl https://voltage-drop-backend.onrender.com/api/health
```

Expected: `{"status":"ok","timestamp":"..."}`

### Test Login Flow

1. Open your Vercel URL
2. Try logging in with user credentials
3. Check your email for the OTP code
4. Complete login

---

## Part 6: Post-Deployment Checks

### Security
- [x] Check API keys are not exposed in frontend
- [x] Verify HTTPS is enabled on both platforms
- [x] Test different user roles

### Monitoring
- [x] Check Render logs for errors
- [x] Monitor Resend email delivery
- [x] Set up alerting if needed

### Performance
- [x] Test page load times
- [x] Monitor database connection pool

---

## Troubleshooting

### Backend Won't Start

Check Render logs for:
- Database connection errors
- Missing environment variables
- Port conflicts

### Emails Not Sending

1. Check Resend dashboard for email logs
2. Verify `RESEND_API_KEY` is set
3. Check email domain settings
4. Verify recipient email exists

### CORS Errors

1. Verify Vercel URL is in `CORS_ORIGIN`
2. Ensure credentials are enabled in backend CORS
3. Check browser console for error details

### Frontend Can't Connect to Backend

1. Verify `VITE_API_URL` is set correctly
2. Check if backend is running (test health endpoint)
3. Verify HTTPS/HTTP consistency

---

## Custom Domain (Optional)

### For Vercel
1. Go to Project Settings → Domains
2. Add your custom domain
3. Update DNS records as instructed
4. Update `CORS_ORIGIN` in Render

### For Render
1. Go to Service Settings → Custom Domain
2. Follow instructions to add DNS records
3. Update `CORS_ORIGIN` and `VITE_API_URL`

---

## Maintenance

### Updating Code

1. Push changes to GitHub
2. Both platforms will auto-deploy
3. Monitor deployments in dashboards

### Database Backups

- Enable automatic backups in Aiven dashboard
- Schedule regular manual exports

### Environment Variable Updates

- Update in Render/Vercel dashboard
- Redeploy service to apply changes

---

## Support

- **Render Support**: https://render.com/docs
- **Vercel Support**: https://vercel.com/docs
- **Resend Support**: https://resend.com/docs
- **Aiven Documentation**: https://help.aiven.com
