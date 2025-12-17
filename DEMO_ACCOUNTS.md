# Dexter Hexis Academy Demo Accounts

This document contains login credentials for testing different user roles in the Dexter Hexis Academy platform.

**🔑 All demo accounts use the same password: `password123`**

## Demo Accounts

### Student Account
- **Email**: student@example.com
- **Password**: password123
- **Access**: Student dashboard, course browsing, certificate viewing
- **Dashboard**: `/student/dashboard`

### Instructor Account
- **Email**: instructor@example.com
- **Password**: password123
- **Access**: Instructor dashboard, course creation/management, student enrollments, certificate issuance
- **Dashboard**: `/instructor/dashboard`

### Admin Account
- **Email**: admin@example.com
- **Password**: password123
- **Access**: Full platform administration including user management, course management, instructor approvals, and system statistics
- **Dashboard**: `/admin/dashboard`

## How to Use

1. Navigate to the login page at `/login`
2. Enter the email and password for the role you want to test
3. Click "Sign In"
4. You'll be automatically redirected to the appropriate dashboard based on your role

## Features to Test

### As Student
- Browse 115+ courses across 33 professional fields
- View course details with pricing (Certificate $80, Diploma $150, Advanced Diploma $250)
- Access enrolled courses and track progress
- View and download earned certificates at `/my-certificates`

### As Instructor
- Create and manage courses with modules and lessons
- View student enrollments and completion status
- Issue certificates for completed enrollments
- Track course performance and analytics

### As Admin
- View platform statistics (users, courses, enrollments, revenue)
- Manage all users (instructors, students, admins)
- Approve/reject instructor applications
- Manage all courses across the platform
- Access comprehensive admin controls

## Automatic Demo Account Management

The application includes an **automatic demo account initialization system** that runs on every server startup:

### What It Does
- ✅ Creates missing demo accounts with proper bcrypt password hashing
- ✅ Fixes improperly hashed passwords (rehashes if length < 60 or not bcrypt format)
- ✅ Ensures all demo accounts are verified and onboarding is complete
- ✅ Creates approved instructor profile for instructor account

### Technical Details
- **Function**: `ensureDemoAccounts()` in `server/ensureDemoAccounts.ts`
- **Runs**: On server startup, before Express starts listening
- **Idempotent**: Safe to run multiple times, won't duplicate accounts
- **Password Security**: bcrypt with 10 salt rounds (60-character hashes starting with $2b$)

### Logs to Watch For
When the server starts, you'll see:
```
10:42:17 PM [express] Checking demo accounts...
10:42:18 PM [express] Demo accounts ready!
10:42:18 PM [express] serving on port 5000
```

## Troubleshooting Login Issues

If you encounter "Login failed" errors:

1. **Check server logs** - Look for "Checking demo accounts..." and "Demo accounts ready!" messages
2. **Restart the server** - The demo account routine runs automatically on startup
3. **Verify password hashes** - Run this SQL query to check:
   ```sql
   SELECT email, role, LENGTH(password) as password_length, LEFT(password, 4) as password_prefix 
   FROM users 
   WHERE email IN ('student@example.com', 'instructor@example.com', 'admin@example.com');
   ```
   Expected: `password_length = 60`, `password_prefix = $2b$`

## Notes

- All accounts use bcrypt-hashed passwords for maximum security
- Passwords are automatically rehashed on server startup if corrupted
- Role-based redirects are automatically handled after login
- Each role has access to different features based on permissions
- Demo accounts are recreated/fixed automatically - no manual maintenance needed
