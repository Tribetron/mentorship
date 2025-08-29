# Old Mutual Mentorship Platform - Branding Update Guide

This guide provides step-by-step instructions to rebrand the mentorship platform for Old Mutual.

## Overview

The platform has been customized for Old Mutual with updated branding, content, and messaging. This guide covers all the changes made and how to complete the branding process.

## Changes Made

### 1. File Updates Completed

The following files have been updated with Old Mutual branding:

#### Documentation Files
- `docs/index.html` - Updated title and main heading
- `README.md` - Complete Old Mutual branding and documentation

#### Installation Files
- `install/index.php` - Updated installer title
- `install/folder-permissions.php` - Updated installer title
- `install/database.php` - Updated installer title
- `install/create-admin.php` - Updated installer title
- `install/admin.php` - Updated installer title

#### Update Files
- `updates/v1.1/index.php` - Updated update installer title
- `updates/v1.1/database.php` - Updated update installer title

#### PWA Manifest
- `assets/pwa/manifest.php` - Updated app name and description

### 2. Database Settings to Update

To complete the branding, update the following settings in the admin panel:

#### Navigate to: Admin Panel > Settings > General Settings

Update these fields:

| Setting | Value |
|---------|-------|
| **Application Name** | `Old Mutual Mentorship` |
| **Application Title** | `Old Mutual Mentorship Platform - Connect, Learn, Grow` |
| **Application Title (Mentor)** | `Old Mutual Mentorship Platform - Share Your Expertise` |
| **Description** | `Old Mutual's comprehensive mentorship platform connecting experienced professionals with aspiring learners. Build meaningful relationships, share knowledge, and accelerate career growth through our trusted mentoring community.` |
| **Keywords** | `Old Mutual, mentorship, mentoring, career development, professional growth, learning, coaching, guidance, South Africa, financial services, insurance, investment` |
| **Footer About** | `Old Mutual Mentorship Platform is dedicated to fostering professional growth and knowledge sharing within our community. We connect experienced mentors with eager learners to create meaningful learning experiences.` |
| **Copyright** | `© 2024 Old Mutual Limited. All rights reserved.` |
| **Admin Email** | `mentorship@oldmutual.com` |

### 3. Additional Branding Elements

#### Logo and Favicon
- Upload Old Mutual logo to replace the current logo
- Update favicon with Old Mutual branding
- Set appropriate brand colors in the color scheme settings

#### Email Templates
Update email templates in Admin Panel > Settings > Email Settings:
- Welcome emails
- Session confirmation emails
- Payment receipts
- Notification emails

#### Content Updates
Consider updating:
- Homepage content and messaging
- About pages
- FAQ content
- Blog posts and testimonials
- Terms and conditions
- Privacy policy

## Manual Database Update (Alternative)

If you prefer to update the database directly, you can run this SQL query:

```sql
UPDATE settings SET 
    site_name = 'Old Mutual Mentorship',
    site_title = 'Old Mutual Mentorship Platform - Connect, Learn, Grow',
    site_title_mentor = 'Old Mutual Mentorship Platform - Share Your Expertise',
    description = 'Old Mutual''s comprehensive mentorship platform connecting experienced professionals with aspiring learners. Build meaningful relationships, share knowledge, and accelerate career growth through our trusted mentoring community.',
    keywords = 'Old Mutual, mentorship, mentoring, career development, professional growth, learning, coaching, guidance, South Africa, financial services, insurance, investment',
    footer_about = 'Old Mutual Mentorship Platform is dedicated to fostering professional growth and knowledge sharing within our community. We connect experienced mentors with eager learners to create meaningful learning experiences.',
    copyright = '© 2024 Old Mutual Limited. All rights reserved.',
    admin_email = 'mentorship@oldmutual.com'
WHERE id = 1;
```

## Brand Guidelines

### Old Mutual Brand Colors
- Primary Blue: #003DA5
- Secondary Blue: #0052CC
- Accent Orange: #FF6B35
- Neutral Gray: #4A4A4A

### Typography
- Primary Font: Arial, sans-serif
- Secondary Font: Georgia, serif

### Logo Usage
- Minimum size: 120px width
- Clear space: Equal to the height of the logo
- Background: White or light backgrounds preferred

## Testing Checklist

After completing the branding updates, test the following:

- [ ] Homepage displays Old Mutual branding
- [ ] All page titles show "Old Mutual Mentorship"
- [ ] Email notifications use Old Mutual branding
- [ ] Admin panel reflects Old Mutual branding
- [ ] Mobile responsiveness with new branding
- [ ] PWA app name shows "Old Mutual Mentorship"
- [ ] Documentation reflects Old Mutual branding
- [ ] Payment receipts include Old Mutual branding

## Support

For technical support with branding updates:
- Email: mentorship@oldmutual.com
- Check the documentation in `/docs/` directory
- Review admin panel help sections

## Notes

- Clear browser cache after making changes
- Test on multiple devices and browsers
- Ensure all email templates are updated
- Verify payment gateway branding if applicable
- Update any custom CSS for brand colors

---

**Old Mutual Mentorship Platform** - Connecting professionals, fostering growth, building futures.
