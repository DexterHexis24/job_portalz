# Nibras International Academy - Online Learning Platform

## Overview
Nibras International Academy for Training and Consulting is a comprehensive online learning platform offering professional certification and diploma programs across 33 fields. It aims to provide a robust environment for students to enroll in courses and for instructors to manage their educational content, fostering professional development and skill acquisition. The platform supports Certificate, Diploma, and Advanced Diploma programs, totaling over 115 courses.

## Contact Information
- **Email**: info@nibrasacademy.org
- **Phone**: +90-553-467-2880
- **Address**: Beyoglu Mahallesi, Istanbul, Turkiye

## User Preferences
I prefer simple language and clear explanations. I want iterative development with frequent, small updates rather than large, infrequent ones. Please ask for my approval before implementing any major architectural changes or feature removals. Ensure all new features are thoroughly tested.

## System Architecture
The platform is built with a React frontend, an Express.js backend, and a PostgreSQL database utilizing Drizzle ORM.

### UI/UX Decisions
- **Branding**: Nibras International Academy for Training and Consulting, featuring an orange (HSL(25, 95%, 53%)) and chocolate brown (HSL(25, 50%, 25%)) color scheme.
- **Theme**: Professional certification and diploma programs, with support for dark and light modes.
- **Components**: Utilizes Shadcn/ui for a modern, professional look and feel.
- **Internationalization (i18n)**: Complete bilingual support for English and Arabic with RTL layout support. Translation files located in `client/src/lib/i18n/translations.ts`. LanguageContext provides language state, and LanguageToggle component in Navbar allows switching. Language preference is persisted in localStorage.
  - **Translated Pages**: LandingPage, TeachPage, RegisterPage, LoginPage, CoursesPage, ContactPage, InstructorsPage, StudentDashboard, InstructorDashboard, AdminDashboard, InstructorCreateCoursePage, AdminUserManagementPage, CourseDetailPage, StudentCourseViewPage, CourseCurriculumPage, StudentAssignmentsPage, StudentCertificatesPage, StudentQuizTakingPage, StudentQuizResultsPage, CertificateVerificationPage, AdminCertificateGenerationPage, HelpCenterPage, FAQPage, InstructorCourseEnrollmentsPage, InstructorQuizEditPage, InstructorQuestionOptionsPage, InstructorProfilePage, TermsOfServicePage, not-found, MessagesPage, SettingsPage, CategoryManagementPage, AdminCertificatesPage, AdminCourseManagementPage, InstructorQuizManagementPage, InstructorAssignmentManagementPage
  - **Translation Pattern**: Access translations via `const { t, isRTL, language } = useLanguage()` and use `t.section.key` syntax (e.g., `t.courseForm.title`)
  - **Form Validation**: For translated validation messages, create Zod schemas inside components with `useMemo` to access the translation context
  - **Currency Formatting**: Use `Intl.NumberFormat(isRTL ? 'ar-SA' : 'en-US', { style: 'currency', currency: 'USD' })` for localized price display
  - **Error Handling**: Always use translated error messages in toast notifications; never expose raw backend error messages to users

### Technical Implementations
- **Authentication**: Multi-method authentication (email/password, phone OTP, Google OAuth, LinkedIn OAuth) with role-based access control (Student, Instructor, Admin).
- **Course Management**: Comprehensive CRUD operations for courses, modules, and lessons. Includes video uploads, quizzes, and assignments.
- **Enrollment & Progress**: Student enrollment tracking, assessment, and grading.
- **Payment Processing**: Fully integrated Paystack payment gateway with transaction tracking, revenue split (10% platform fee, 90% instructor earnings), and payment verification.
- **Certification**: Automated certificate generation with QR code verification (Certificate prefix: NIA-CERT). Supports both English and Arabic certificates with Amiri font for Arabic text. Features a faded watermark logo in the center of certificates.
- **File Storage**: Server-side storage for videos, documents, and generated certificates.
- **Notification System**: User-configurable notification preferences (email, phone, in-app).
- **Messaging System**: Internal messaging between students, instructors, and admins with unread tracking and combined notification bell.
- **Analytics**: Enrollment trend visualization for instructors and administrators.
- **Admin Features**: Admin dashboard for platform statistics, user management (CRUD for all roles), comprehensive course oversight, and manual certificate generation with course level auto-fill.
- **Instructors Page**: Public instructors listing with demo data fallback when no instructors exist in database.

### Feature Specifications
- **Course Levels**: Certificate ($80), Diploma ($150), Advanced Diploma ($250) - configurable by admin.
- **Admin Pricing Control**: Admin-only page at `/admin/pricing` allows adjusting default prices for each course level. Prices are stored in `course_pricing_settings` table and applied to new courses automatically.
- **Curriculum Builder**: Integrated UI for instructors to manage course structure.
- **Image Upload**: Drag-and-drop image upload system for course thumbnails with validation.
- **Quiz & Assignment Systems**: Backend and instructor UI for managing quizzes and assignments, including auto-grading and submission handling.

### System Design Choices
- **Database Schema**: A comprehensive relational database schema supports users, courses, enrollments, quizzes, assignments, certificates, transactions, and messaging.
- **Project Structure**: Divided into `/client` (React frontend), `/server` (Express backend), and `/shared` (shared types and schemas).

## External Dependencies
- **Database**: PostgreSQL (via Drizzle ORM)
- **Frontend Framework**: React 18
- **UI Components**: Tailwind CSS, Shadcn/ui
- **Routing**: Wouter
- **Data Fetching**: React Query
- **Backend Framework**: Express.js
- **Authentication (Planned)**: Passport.js
- **Payment Gateway**: Paystack (fully integrated with live keys)
- **Live Chat**: Tawk.to (configured with Property ID: `62a0687fb0d10b6f3e764423`, Widget ID: `7666e1cbd104158fdfbd449a2ceca4ed6e1cb15c`)
- **PDF Generation**: `pdfkit` and `qrcode` packages for certificate generation.
- **Charting**: `recharts` for analytics dashboards.
