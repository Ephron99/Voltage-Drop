# Deployment Checklist

Use this checklist to ensure a smooth deployment to Render and Vercel.

## Pre-Deployment

### Code Preparation
- [ ] Push all code changes to GitHub
- [ ] Verify `backend/package.json` includes `resend` dependency
- [ ] Check that `backend/src/routes/auth.js` has email integration
- [ ] Verify frontend `api.ts` uses `VITE_API_URL` environment variable

### Environment Setup
- [ ] Get Resend API key from [resend.com](https://resend.com)
- [ ] Document all environment variables needed for backend
- [ ] Document all environment variables needed for frontend

### Database Setup
- [ ] Verify Aiven PostgreSQL connection details
- [ ] Run database schema (add OTP columns if needed)
- [ ] Create at least one test user with bcrypt hashed password

---

## Backend Deployment (Render)

### Step 1: Create Service
- [ ] Login to Render.com
- [ ] Click "New → Web Service"
- [ ] Connect GitHub repository
- [ ] Configure basic settings:
  - Name: `voltage-drop-backend`
  - Root Directory: `backend`
  - Build Command: `npm install`
  - Start Command: `npm start`

### Step 2: Add Environment Variables
- [ ] `PORT=4000`
- [ ] `DB_HOST=your-aiven-host.com`
- [ ] `DB_PORT=19822`
- [ ] `DB_USER=avnadmin`
- [ ] `DB_PASSWORD=AVNS_your_password`
- [ ] `DB_NAME=voltage_drop`
- [ ] `JWT_SECRET=your_super_secret_jwt_key_here`
- [ ] `JWT_EXPIRES_IN=7d`
- [ ] `CORS_ORIGIN=https://voltage-drop-iota.vercel.app,http://localhost:5173`
- [ ] `RESEND_API_KEY=re_your_actual_resend_key`
- [ ] `EMAIL_FROM=Voltage-Drop <onboarding@resend.dev>`

### Step 3: Deploy
- [ ] Click "Create Web Service"
- [ ] Wait for deployment to complete (2-5 minutes)
- [ ] Note the backend URL (e.g., `https://voltage-drop-backend.onrender.com`)

### Step 4: Verify Backend
- [ ] Test health endpoint: `curl https://voltage-drop-backend.onrender.com/api/health`
- [ ] Check logs for any errors
- [ ] Verify email is working by sending test login

---

## Frontend Deployment (Vercel)

### Step 1: Configure API URL
- [ ] Update frontend `.env` or create `.env.production`:
  ```env
  VITE_API_URL=https://voltage-drop-backend.onrender.com
  ```

### Step 2: Create Deployment
- [ ] Login to Vercel.com
- [ ] Click "Add New → Project"
- [ ] Import GitHub repository
- [ ] Configure settings:
  - Framework Preset: Vite
  - Build Command: `npm run build`
  - Output Directory: `dist`

### Step 3: Add Environment Variables
- [ ] `VITE_API_URL=https://voltage-drop-backend.onrender.com`

### Step 4: Deploy
- [ ] Click "Deploy"
- [ ] Wait for deployment (1-3 minutes)
- [ ] Note the Vercel URL

### Step 5: Verify Frontend
- [ ] Open the Vercel URL in browser
- [ ] Check console for any errors
- [ ] Test login flow

---

## Post-Deployment

### CORS Configuration
- [ ] Update backend `CORS_ORIGIN` to include Vercel URL
- [ ] Redeploy backend after CORS change

### Functional Testing
- [ ] Login with user credentials
- [ ] Verify OTP email arrives
- [ ] Complete two-step login
- [ ] Test all user roles work correctly
- [ ] Test OTP resend functionality
- [ ] Verify logout works

### Email Testing
- [ ] Send test login from different email addresses
- [ ] Check spam folder if email doesn't arrive
- [ ] Verify Resend dashboard shows successful sends
- [ ] Test resend OTP functionality

### Security Review
- [ ] Confirm no sensitive data in browser console
- [ ] Verify HTTPS is enabled everywhere
- [ ] Check that tokens are stored securely
- [ ] Review any security console warnings

---

## Performance & Monitoring

### Initial Testing
- [ ] Test page load times
- [ ] Verify API response times are acceptable
- [ ] Test concurrent users (if possible)

### Monitoring Setup
- [ ] Set up Render monitoring/alerts (optional)
- [ ] Monitor Resend email quota
- [ ] Set up Resend email notifications

---

## Custom Domain (Optional)

### For Vercel
- [ ] Add custom domain in Vercel settings
- [ ] Update DNS records
- [ ] Verify SSL certificate
- [ ] Update backend `CORS_ORIGIN`

### For Render
- [ ] Add custom domain in Render settings
- [ ] Update DNS records
- [ ] Verify SSL certificate
- [ ] Update frontend `VITE_API_URL`

---

## Rollback Plan

If deployment fails:

1. **Frontend rollback:**
   - Go to Vercel → Project → Deployments
   - Select last successful deployment
   - Click "Promote to Production"

2. **Backend rollback:**
   - Go to Render → Service → Deployments
   - Select last successful deployment
   - Click "Redeploy"

---

## Support Resources

- **Deployment Issues**: Check Render/Vercel documentation
- **Email Issues**: Check Resend dashboard and logs
- **Database Issues**: Contact Aiven support
- **Code Issues**: Review GitHub Actions logs

---

## Next Steps After Deployment

1. Set up monitoring for errors
2. Create user documentation
3. Set up password reset (future enhancement)
4. Add rate limiting for login attempts
5. Set up regular database backups
6. Monitor performance and optimize as needed

---

**Last updated:** 2026-09-28
