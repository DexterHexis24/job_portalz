# Dexter Hexis Academy - Online Learning Platform
## Project Structure

This is a full-stack JavaScript application built with React + Express, ready for deployment on a Linux web server.

```
learnhub/
├── client/                          # Frontend React Application
│   ├── public/                      # Static assets
│   ├── src/
│   │   ├── components/              # Reusable React components
│   │   │   ├── examples/            # Component examples for preview
│   │   │   ├── ui/                  # Shadcn UI components
│   │   │   ├── CategoryBar.tsx      # Course category navigation
│   │   │   ├── CourseCard.tsx       # Course display card
│   │   │   ├── FeatureCard.tsx      # Platform feature showcase
│   │   │   ├── Footer.tsx           # Site footer with links
│   │   │   ├── Hero.tsx             # Landing page hero section
│   │   │   ├── InstructorCard.tsx   # Instructor profile card
│   │   │   ├── Navbar.tsx           # Main navigation bar
│   │   │   ├── StatCard.tsx         # Statistics display
│   │   │   ├── StepCard.tsx         # How-it-works steps
│   │   │   ├── TestimonialCard.tsx  # Student testimonials
│   │   │   ├── ThemeProvider.tsx    # Dark/Light mode context
│   │   │   └── ThemeToggle.tsx      # Theme switcher button
│   │   ├── pages/
│   │   │   ├── LandingPage.tsx      # Main landing page
│   │   │   └── not-found.tsx        # 404 page
│   │   ├── lib/
│   │   │   └── queryClient.ts       # React Query setup
│   │   ├── App.tsx                  # Main app component & routing
│   │   ├── main.tsx                 # React entry point
│   │   └── index.css                # Global styles & theme variables
│   └── index.html                   # HTML template
│
├── server/                          # Backend Express Application
│   ├── routes.ts                    # API route handlers
│   ├── storage.ts                   # Data storage interface
│   ├── index.ts                     # Express server setup
│   └── vite.ts                      # Vite dev server integration
│
├── shared/                          # Shared types & schemas
│   └── schema.ts                    # Database schema (Drizzle ORM)
│
├── attached_assets/                 # Generated & uploaded assets
│   └── generated_images/            # AI-generated course images
│
├── db/                              # Database files (SQLite/local)
│
├── node_modules/                    # NPM dependencies
│
├── package.json                     # Project dependencies & scripts
├── tsconfig.json                    # TypeScript configuration
├── tailwind.config.ts               # Tailwind CSS configuration
├── vite.config.ts                   # Vite build configuration
├── drizzle.config.ts                # Database ORM configuration
├── design_guidelines.md             # UI/UX design specifications
└── replit.md                        # Project documentation

## Technology Stack

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first styling
- **Shadcn/ui** - Component library
- **Wouter** - Lightweight routing
- **React Query** - Server state management
- **Lucide React** - Icon library

### Backend (To be implemented)
- **Express.js** - Web framework
- **PostgreSQL** - Database (via Neon)
- **Drizzle ORM** - Type-safe database queries
- **Passport.js** - Authentication (email, phone, OAuth)
- **JWT** - Session management
- **Multer** - File uploads

### Infrastructure
- **Vite** - Build tool & dev server
- **Node.js 20** - Runtime environment
- **Linux** - Deployment platform

## Running the Application

### Development
```bash
npm run dev
```
Starts both frontend (Vite) and backend (Express) on port 5000

### Production Build
```bash
npm run build
```
Creates optimized production bundle in `dist/`

### Database Migrations
```bash
npm run db:push
```
Syncs database schema with Drizzle definitions

## Features Implemented (Frontend Prototype)

✅ **Landing Page**
- Responsive hero section with search
- Course category navigation
- Featured courses showcase
- Top instructors section
- Platform features highlights
- Statistics banner
- Student testimonials
- How-it-works steps
- Newsletter signup
- Comprehensive footer
- Dark/Light theme toggle

## Features Planned (Backend Implementation)

🔲 **Authentication System**
- Email/password registration & login
- Phone number + OTP verification
- Google OAuth integration
- LinkedIn OAuth integration
- Session management with JWT

🔲 **User Roles & Permissions**
- Student accounts
- Instructor accounts
- Admin accounts
- Role-based access control

🔲 **Instructor Features**
- Profile setup & onboarding
- Qualification verification
- Document uploads
- Course creation & management
- Video upload & hosting
- Quiz & assignment builder
- Student enrollment tracking
- Performance analytics
- Revenue dashboard
- Payout management

🔲 **Student Features**
- Course browsing & search
- Course enrollment
- Video playback
- Progress tracking
- Quiz taking
- Assignment submission
- Certificate viewing/download
- Dashboard with enrolled courses

🔲 **Course Management**
- CRUD operations for courses
- Curriculum builder
- Video management
- Quiz creation
- Publish/unpublish controls
- Pricing management

🔲 **Assessment System**
- Quiz builder (multiple choice, true/false, short answer)
- Assignment creation
- Automated grading
- Manual grading interface
- Feedback system

🔲 **Payment & Earnings**
- Course purchase flow
- Payment gateway integration
- Revenue tracking
- Commission calculation
- Payout scheduling
- Transaction history

🔲 **Certificates**
- Template customization
- Auto-issuance on completion
- Manual certificate issuance
- PDF generation
- Certificate verification

🔲 **Communication**
- In-app messaging
- Announcements system
- Email notifications
- Push notifications

🔲 **Analytics & Reports**
- Instructor dashboards
- Revenue charts
- Student engagement metrics
- Course completion rates
- Platform-wide statistics

## Deployment on Linux Server

### Prerequisites
- Node.js 20+ installed
- PostgreSQL database
- Nginx (recommended for reverse proxy)
- PM2 or similar process manager
- SSL certificate for HTTPS

### Deployment Steps
1. Clone repository to server
2. Install dependencies: `npm install`
3. Set environment variables (DATABASE_URL, SESSION_SECRET, etc.)
4. Build frontend: `npm run build`
5. Run database migrations: `npm run db:push`
6. Start application with PM2: `pm2 start npm --name "learnhub" -- start`
7. Configure Nginx reverse proxy
8. Set up SSL with Let's Encrypt

### Environment Variables Required
```
DATABASE_URL=postgresql://...
SESSION_SECRET=your-secret-key
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-secret
LINKEDIN_CLIENT_ID=your-linkedin-client-id
LINKEDIN_CLIENT_SECRET=your-linkedin-secret
```

## File Upload Storage
For production deployment, consider:
- Local file system (basic)
- AWS S3 (scalable)
- Cloudinary (media optimization)
- Replit Object Storage (if hosted on Replit)

## Database Schema
Defined in `shared/schema.ts` using Drizzle ORM:
- users (students, instructors, admins)
- courses
- enrollments
- videos
- quizzes
- assignments
- certificates
- messages
- transactions

## API Structure (Planned)
```
/api/auth/*          - Authentication endpoints
/api/users/*         - User management
/api/courses/*       - Course CRUD
/api/enrollments/*   - Enrollment management
/api/quizzes/*       - Quiz operations
/api/assignments/*   - Assignment handling
/api/certificates/*  - Certificate generation
/api/messages/*      - Messaging system
/api/analytics/*     - Analytics data
/api/payments/*      - Payment processing
```

---

**Status:** Frontend prototype complete ✅
**Next Steps:** Backend implementation pending user approval
