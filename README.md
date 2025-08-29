# Old Mutual Mentorship Platform

A comprehensive online mentoring platform built for Old Mutual, connecting experienced professionals with aspiring learners to foster knowledge sharing and career development.

## Overview

The Old Mutual Mentorship Platform is a sophisticated SaaS application that facilitates meaningful mentoring relationships within the Old Mutual community. The platform enables experienced professionals to share their expertise while helping learners accelerate their career growth through structured mentoring sessions.

## Key Features

### For Mentees (Learners)
- **Discover Mentors**: Search and browse mentor profiles by skills, categories, and expertise
- **Book Sessions**: Schedule mentoring sessions with available mentors
- **Payment Processing**: Secure payment through multiple gateways (PayPal, Stripe, Razorpay, Paystack, Flutterwave, MercadoPago)
- **Video Conferencing**: Integrated Zoom meetings for online sessions
- **Messaging System**: Direct communication with mentors
- **Session Management**: Track bookings, history, and progress

### For Mentors (Professionals)
- **Profile Management**: Create detailed professional profiles with skills, experience, and portfolio
- **Session Creation**: Set up mentoring sessions with pricing and availability
- **Schedule Management**: Manage availability and working hours
- **Payment Processing**: Receive payments and track earnings
- **Booking Management**: Handle session requests and confirmations
- **Video Conferencing**: Conduct online mentoring sessions

### For Administrators
- **User Management**: Oversee mentors and mentees
- **Payment Processing**: Manage transactions and payouts
- **Content Management**: Blogs, FAQs, testimonials, and site content
- **System Configuration**: Platform settings and customization
- **Analytics & Reporting**: Monitor platform usage and performance
- **Category & Skill Management**: Organize mentoring categories and skills

## Technical Stack

- **Backend**: PHP 7.4+ with CodeIgniter 3.x framework
- **Database**: MySQL 5.7+
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap
- **Payment Gateways**: PayPal, Stripe, Razorpay, Paystack, Flutterwave, MercadoPago
- **Video Conferencing**: Zoom API integration
- **Email**: PHPMailer for notifications
- **PDF Generation**: mPDF for reports and invoices
- **AI Integration**: OpenAI API for enhanced features
- **Calendar**: Google Calendar integration
- **SMS**: Twilio integration for notifications

## Installation

### Prerequisites
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- Composer (for dependency management)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   cd mentorship
   ```

2. **Install dependencies**
   ```bash
   composer install
   ```

3. **Configure database**
   - Update `application/config/database.php` with your database credentials
   - Create a new MySQL database

4. **Set up the application**
   - Navigate to `http://your-domain/install/`
   - Follow the installation wizard
   - Create admin account and configure initial settings

5. **Configure environment**
   - Update payment gateway credentials in admin panel
   - Configure email settings
   - Set up Zoom API credentials for video conferencing

## Configuration

### Payment Gateways
Configure payment gateways in Admin Panel > Settings > Payment Settings:
- PayPal
- Stripe
- Razorpay
- Paystack
- Flutterwave
- MercadoPago

### Email Configuration
Set up email settings in Admin Panel > Settings:
- SMTP configuration
- Email templates
- Notification preferences

### Zoom Integration
Configure Zoom API in Admin Panel > Settings:
- Account ID
- Client ID
- Client Secret

## Usage

### For Mentees
1. Register an account
2. Browse available mentors
3. Book mentoring sessions
4. Make payments
5. Attend sessions via Zoom
6. Rate and review mentors

### For Mentors
1. Register as a mentor
2. Complete profile with skills and experience
3. Set up mentoring sessions and pricing
4. Manage bookings and schedule
5. Conduct sessions via Zoom
6. Receive payments

### For Administrators
1. Access admin panel
2. Manage users and content
3. Monitor payments and transactions
4. Configure system settings
5. Generate reports and analytics

## File Structure

```
mentorship/
├── application/
│   ├── controllers/          # Application controllers
│   ├── models/              # Database models
│   ├── views/               # View templates
│   ├── config/              # Configuration files
│   └── libraries/           # Custom libraries
├── assets/                  # Static assets (CSS, JS, images)
├── system/                  # CodeIgniter system files
├── uploads/                 # User uploaded files
├── install/                 # Installation files
├── docs/                    # Documentation
└── vendor/                  # Composer dependencies
```

## Security Features

- CSRF protection
- XSS filtering
- SQL injection prevention
- Secure password hashing
- Session management
- Input validation and sanitization

## Customization

### Branding
The platform is customized for Old Mutual with:
- Corporate branding and colors
- Old Mutual-specific content and messaging
- Custom email templates
- Branded documentation

### Features
- Multi-language support
- Responsive design
- PWA (Progressive Web App) capabilities
- Advanced search and filtering
- Rating and review system

## Support

For technical support and questions:
- Email: mentorship@oldmutual.com
- Documentation: `/docs/` directory
- Admin Panel: Built-in help and documentation

## License

© 2024 Old Mutual Limited. All rights reserved.

## Contributing

This platform is developed specifically for Old Mutual. For internal development and contributions, please follow the established coding standards and review processes.

---

**Old Mutual Mentorship Platform** - Connecting professionals, fostering growth, building futures.

