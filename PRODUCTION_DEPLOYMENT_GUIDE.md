# Production Deployment Troubleshooting Guide

## Issue 1: Demo Accounts Not Working in Production

### Problem
Demo login credentials (`admin@example.com`, `student@example.com`, `instructor@example.com` with password `password123`) work in development but fail in production.

### Root Cause
**Production uses a separate PostgreSQL database from development.** The demo accounts are automatically created on server startup via the `ensureDemoAccounts()` function, but this might fail silently in production.

### Solution Applied
Enhanced logging in `server/ensureDemoAccounts.ts` to:
- Show environment (PRODUCTION/DEVELOPMENT) on startup
- Display clear success message with login credentials
- Log critical errors if account creation fails in production

### How to Verify Demo Accounts Were Created

1. **Check Production Logs** after publishing:
   - Look for: `✅ Demo accounts ready! Login with: admin@example.com / password123`
   - If you see this, accounts are created successfully
   - If you see `❌ Failed to ensure demo account`, there's a database connection issue

2. **Test Login**:
   - Try logging in with `admin@example.com` / `password123`
   - Try logging in with `student@example.com` / `password123`
   - Try logging in with `instructor@example.com` / `password123`

### Manual Fix (If Automatic Creation Fails)

If demo accounts still don't work after publishing, you can manually create them:

1. **Connect to Production Database** (via Replit's Database tab)
2. **Run these SQL commands**:

```sql
-- Check if users exist
SELECT email, role FROM users WHERE email LIKE '%example.com';

-- If no demo users exist, you'll need to create them manually through the app's registration
-- Or contact Replit support to access production database for seeding
```

### Why This Happens
- Development database (local) is separate from production database (hosted)
- Database is not automatically copied when deploying
- The `ensureDemoAccounts()` function should create accounts on first production startup
- If it fails, it's usually due to database connection issues or permissions

---

## Issue 2: Tawk.to Live Chat Not Working in Production

### Problem
Tawk.to live chat widget appears in development but doesn't show up in production.

### Root Cause
The widget is correctly configured in `client/index.html` but may be blocked by:
1. Content Security Policy (CSP) headers
2. Script loading order in production build
3. Tawk.to service availability

### Current Configuration
```html
<!-- In client/index.html -->
<script type="text/javascript">
  var Tawk_API=Tawk_API||{}, Tawk_LoadStart=new Date();
  (function(){
    var s1=document.createElement("script"),s0=document.getElementsByTagName("script")[0];
    s1.async=true;
    s1.src='https://embed.tawk.to/62a0687fb0d10b6f3e764423/7666e1cbd104158fdfbd449a2ceca4ed6e1cb15c';
    s1.charset='UTF-8';
    s1.setAttribute('crossorigin','*');
    s0.parentNode.insertBefore(s1,s0);
  })();
</script>
```

### Troubleshooting Steps

#### Step 1: Check Browser Console in Production
1. Open your published app
2. Open browser DevTools (F12)
3. Check Console tab for errors:
   - ❌ `Refused to load script from 'https://embed.tawk.to'` → CSP issue
   - ❌ `Failed to load resource` → Network/firewall issue
   - ✅ No errors → Widget might be hidden or loading slowly

#### Step 2: Check if Widget is Loading
Run this in browser console on your production site:
```javascript
console.log('Tawk_API:', typeof Tawk_API);
console.log('Widget loaded:', Tawk_API !== undefined);
```

If `Tawk_API` is defined but widget doesn't show:
- Widget might be hidden behind other elements
- Check z-index: Widget should have high z-index to appear on top
- Try: `Tawk_API.maximize()` in console to force widget open

#### Step 3: Content Security Policy Fix
If CSP is blocking the widget, you may need to add CSP headers.

**Replit automatically handles CSP**, but if the widget is blocked:
1. Contact Replit support to whitelist `embed.tawk.to`
2. Or use Replit's security settings to allow external scripts

#### Step 4: Alternative - Verify Tawk.to Dashboard
1. Log in to your Tawk.to dashboard
2. Go to Administration > Property ID
3. Verify your Property ID: `62a0687fb0d10b6f3e764423`
4. Verify your Widget ID: `7666e1cbd104158fdfbd449a2ceca4ed6e1cb15c`
5. Check if widget is set to "Always show" (not hidden)

### Quick Fix to Test
Add this to check if Tawk.to is accessible:
```html
<!-- Add to client/index.html temporarily to debug -->
<script>
console.log('Attempting to load Tawk.to...');
window.addEventListener('load', function() {
  setTimeout(function() {
    if (typeof Tawk_API === 'undefined') {
      console.error('❌ Tawk.to failed to load');
    } else {
      console.log('✅ Tawk.to loaded successfully');
    }
  }, 3000);
});
</script>
```

### Known Issues
1. **Ad Blockers**: Some browser extensions block Tawk.to
2. **Corporate Networks**: Some networks block live chat widgets
3. **Slow Loading**: Widget can take 2-5 seconds to appear after page load
4. **Hidden Widget**: Widget might load but be minimized (small bubble in corner)

### Expected Behavior
When working correctly:
- Small chat bubble appears in bottom-right corner
- Bubble is clickable to open chat window
- Widget loads within 2-5 seconds of page load
- Widget appears on all pages

---

## General Production Deployment Checklist

### Before Publishing
- [ ] All environment variables configured in Replit
- [ ] Database provisioned (PostgreSQL)
- [ ] Session secret configured
- [ ] File uploads directory writable

### After Publishing
- [ ] Check deployment logs for errors
- [ ] Verify demo accounts created (look for success message in logs)
- [ ] Test login with all three demo accounts
- [ ] Check browser console for JavaScript errors
- [ ] Verify Tawk.to widget appears
- [ ] Test critical features (enrollment, certificates, etc.)

### Environment Variables Needed
```
DATABASE_URL=<auto-configured by Replit>
SESSION_SECRET=<auto-configured by Replit>
NODE_ENV=production (auto-set in production)
```

### Common Production Issues

1. **Database Connection Errors**
   - Check DATABASE_URL is set
   - Verify database is provisioned
   - Check logs for "Failed to ensure demo account"

2. **CORS Errors**
   - Replit automatically configures CORS
   - Custom domains need DNS verification first

3. **File Upload Issues**
   - Server uploads directory must exist
   - Check file permissions
   - Replit provides persistent storage

4. **Session Issues**
   - SESSION_SECRET must be set
   - Sessions persist in database
   - Clear browser cookies if having issues

---

## Getting Help

### Check Logs
1. **In Replit**: Deployments tab → Select deployment → Logs
2. Look for startup messages about demo accounts
3. Check for any error messages

### Test in Different Browsers
- Sometimes extensions/settings block features
- Try incognito/private mode
- Test on mobile device

### Contact Support
If issues persist:
1. **Replit Support**: For deployment/hosting issues
2. **Tawk.to Support**: For chat widget issues
3. **GitHub Issues**: For code-related problems

---

## Success Indicators

### Demo Accounts Working ✅
- Can log in with `admin@example.com / password123`
- Can log in with `student@example.com / password123`
- Can log in with `instructor@example.com / password123`
- All three roles work correctly

### Tawk.to Working ✅
- Chat bubble visible in bottom-right
- Bubble clickable and opens chat window
- No console errors about Tawk.to
- Widget appears on all pages

### Database Working ✅
- Can register new accounts
- Can create courses (as instructor)
- Can enroll in courses (as student)
- Data persists between sessions

---

## Quick Debugging Commands

Run these in production browser console:

```javascript
// Check if demo accounts endpoint works
fetch('/api/auth/me').then(r => r.json()).then(console.log);

// Check Tawk.to status
console.log('Tawk loaded:', typeof Tawk_API !== 'undefined');

// Force show Tawk widget
if (typeof Tawk_API !== 'undefined') Tawk_API.maximize();

// Check environment
fetch('/api/health').then(r => r.text()).then(console.log);
```
