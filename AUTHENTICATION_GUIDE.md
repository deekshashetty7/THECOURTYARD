# TCY Platform - Professional Authentication Guide

## Overview
The TCY platform features two separate authentication portals: **User Portal** and **Admin Portal**. Each has distinct login flows, features, and access levels.


## 🎯 Professional Usage Scenarios

### Scenario 1: New Platform User
1. Navigate to homepage
2. Click "Login" button
3. Click "Create New Account"
4. Register with email/password
5. Verify email (check inbox)
6. Return to login
7. Enter credentials
8. Access booking portal

**Time to first booking:** ~5 minutes

---

### Scenario 2: Returning User
1. Navigate to homepage
2. Click "Login" button
3. Enter email & password
4. One-click access to bookings
5. Make new booking

---

### Scenario 3: Admin Managing Bookings
1. Navigate to `/admin/login`
2. Enter admin credentials
3. Go to Admin Dashboard
4. Click "Bookings" → View all reservations
5. Filter by date/court/user
6. Create/modify/cancel as needed

---

### Scenario 4: Admin Updating Gallery
1. Go to Admin Settings
2. Click "Open gallery manager"
3. Upload court images (JPG/PNG)
4. Add captions (optional)
5. Save changes
6. Images appear on homepage carousel (3.5s auto-rotate)

---

### Scenario 5: Forgotten Password Recovery

#### User Flow:
```
Login Page (can't remember password)
    ↓
Click "Forgot Password?"
    ↓
Enter registered email
    ↓
Check email for reset link
    ↓
Click reset link → New password form
    ↓
Enter new password + confirm
    ↓
Login with updated password
    ↓
Full access restored
```

#### Admin Flow:
Same as above, just use `/admin/forgot-password`

---

## 🚀 Quick Links

| Action | URL |
|--------|-----|
| Homepage | `/` |
| User Login | `/user/login` |
| User Registration | `/user/register` |
| Admin Login | `/admin/login` |
| User Home | `/user/home` |
| User Profile | `/user/profile` |
| Admin Dashboard | `/admin/dashboard` |
| Admin Settings | `/admin/settings` |
| Gallery Manager | `/admin/settings/gallery` |
| Forgot Password (User) | `/user/forgot-password` |
| Forgot Password (Admin) | `/admin/forgot-password` |


