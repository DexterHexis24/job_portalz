# Production Deployment Setup Guide

## Issues Identified

After deploying to production, the following issues occurred:
1. ✗ Login not working
2. ✗ Course search not working  
3. ✗ Tawk.to chat widget not active
4. ✓ Home page working

## Root Causes

### 1. Missing Environment Variables
Your production environment is missing critical configuration that tells the server which domains are allowed to make requests.

### 2. CORS Configuration
The server blocks requests from unknown origins in production for security. Without proper environment variables, all API calls fail.

## Required Fixes

### Step 1: Set Production Environment Variable

You need to tell your server what your production domain is. In the Replit Secrets panel (production environment), add:

**Variable Name:** `REPLIT_DEV_DOMAIN`  
**Value:** Your production domain (the URL where your app is published)

For example, if your published URL is `https://dexter-hexis-academy.yourname.repl.co`, enter:
```
yourname.dexter-hexis-academy.repl.co
```
(without the `https://` part)

OR set `FRONTEND_URL` to the full URL:
```
https://dexter-hexis-academy.yourname.repl.co
```

### Step 2: Verify Database Connection

Make sure your production database is connected and has the demo accounts seeded. The app automatically creates demo accounts on startup.

### Step 3: Session Secret

The `SESSION_SECRET` is already set (I can see it in your secrets), so this should be working.

## How to Apply These Fixes

1. **Open your Replit project**
2. **Click on "Tools" or "Secrets" in the left sidebar**
3. **Switch to "Production" environment** (not Development)
4. **Add the environment variable** as described above
5. **Restart your production deployment**

## Testing After Fixes

After setting the environment variable and restarting:

1. ✓ Login should work with demo accounts:
   - Admin: `admin@example.com` / `password123`
   - Student: `student@example.com` / `password123`
   - Instructor: `instructor@example.com` / `password123`

2. ✓ Course search should work properly

3. ✓ Tawk.to should activate (it's already in the HTML)

## Why This Happened

In development, the server allows requests from `localhost`. In production, for security, it ONLY allows requests from domains you explicitly whitelist. Without setting the environment variable, your frontend can't talk to your backend.

## Next Steps

1. Set the `REPLIT_DEV_DOMAIN` environment variable in production
2. Restart your production deployment
3. Test login, search, and all features
4. If issues persist, check the production logs for specific error messages
