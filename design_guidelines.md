# Design Guidelines: Online Learning Platform

## Design Approach
**Reference-Based Approach**: Drawing inspiration from industry leaders Udemy, Coursera, and Skillshare, emphasizing trust-building through professional presentation, clear content hierarchy, and intuitive navigation patterns common in successful e-learning platforms.

## Typography System

**Font Families** (via Google Fonts):
- Primary: Inter (headings, UI elements, navigation)
- Secondary: Open Sans (body text, descriptions, course content)

**Hierarchy**:
- Hero Headline: text-5xl md:text-6xl lg:text-7xl, font-bold
- Page Titles: text-4xl md:text-5xl, font-bold
- Section Headings: text-3xl md:text-4xl, font-semibold
- Card Titles: text-xl md:text-2xl, font-semibold
- Body Text: text-base md:text-lg, font-normal
- Metadata/Labels: text-sm, font-medium
- Captions: text-xs, uppercase tracking-wide

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 8, 12, 16, 20 for consistent rhythm (e.g., p-4, mb-8, gap-12, py-20)

**Container Widths**:
- Full-width sections: w-full with max-w-7xl mx-auto px-4 md:px-8
- Content areas: max-w-6xl
- Forms/narrow content: max-w-2xl
- Dashboard grids: max-w-screen-2xl

**Responsive Breakpoints**:
- Mobile-first approach
- Grid columns: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4

## Landing Page Structure

**Hero Section** (80vh):
- Large background image: Diverse students learning online, bright modern setting
- Left-aligned content (40% width on desktop)
- Headline + subheadline + search bar + dual CTAs
- Floating trust indicators: "50,000+ Courses | 1M+ Students | 4.8★ Rating"

**Course Categories Bar** (sticky on scroll):
- Horizontal scrollable category chips
- Icons from Heroicons for each category
- 12-15 categories visible

**Featured Courses Section** (py-20):
- 4-column grid (responsive to 1 column mobile)
- Course cards with: thumbnail image, category badge, title, instructor name with avatar, rating stars, price, student count
- "View All Courses" CTA at bottom

**Instructor Showcase** (py-20):
- 3-column grid of top instructors
- Large circular avatars, name, expertise, course count, student count
- "Become an Instructor" CTA button

**Platform Features** (py-20):
- 3-column grid with large icons (Heroicons)
- "Learn Anywhere" | "Expert Instructors" | "Verified Certificates"
- Each with icon, heading, description

**Statistics Banner** (py-16):
- 4-column horizontal layout
- Large numbers with animated count-up (minimal, subtle)
- Categories, Students, Instructors, Countries

**Testimonials Section** (py-20):
- 3-column grid of student success stories
- Profile image, quote, name, role
- Course they completed badge

**How It Works** (py-20):
- Numbered step cards (1-4)
- Browse → Enroll → Learn → Earn Certificate
- Icon + heading + description for each

**CTA Section** (py-24):
- Centered content with background image (blurred)
- Dual CTAs: "Start Learning Today" | "Teach on Platform"
- Buttons with backdrop-blur-md effect

**Footer** (py-12):
- 4-column layout: About, Popular Categories, Support, Download Apps
- Newsletter signup form
- Social media links (Heroicons)
- Payment method logos
- Copyright + legal links

## Dashboard Layouts

**Instructor Dashboard**:
- Top metrics row: 4 stat cards (revenue, students, courses, avg rating)
- Two-column layout: Main content (70%) + Sidebar (30%)
- Main: Revenue chart, recent enrollments table, pending tasks list
- Sidebar: Quick actions, notifications, announcements
- Use Card components with subtle borders, adequate padding (p-6)

**Student Dashboard**:
- Hero banner: Continue learning with progress bar
- 3-column grid: Enrolled courses, Recommended, Completed
- Progress tracking with circular progress indicators
- Recent activity feed in sidebar

**Course Management Interface**:
- Tabbed navigation: Overview, Curriculum, Pricing, Settings
- Curriculum builder: Drag-drop sections with video upload zones
- Quiz builder: Question cards with type selector (multiple choice, true/false, short answer)
- Preview mode toggle in top-right

## Component Library

**Course Cards**:
- Aspect ratio 16:9 thumbnail
- Hover: subtle scale (scale-105) transition
- Overlay gradient on hover showing "Preview Course"
- Category badge (top-left absolute positioning)
- Bottom section: Title (2 lines max, truncate), Instructor, Rating, Price

**Navigation Bar**:
- Fixed top, backdrop-blur-lg with subtle border-bottom
- Logo left, search center (expandable), user menu + notifications right
- Category mega-menu dropdown on hover
- Mobile: Hamburger menu with slide-in drawer

**Search Bar**:
- Large, rounded input with icon
- Dropdown suggestions with course thumbnails
- Category filter chips below
- "Advanced Search" link

**Progress Indicators**:
- Circular progress for course completion
- Linear progress bars for video playback
- Step indicators for multi-step forms

**Buttons**:
- Primary: Rounded-lg, px-8, py-3, font-semibold
- Secondary: Outlined variant
- Icon buttons: Square aspect, p-3
- Backdrop blur for buttons over images: backdrop-blur-md bg-white/20

**Forms**:
- Floating labels
- Input groups with icons (Heroicons)
- Inline validation messages
- File upload zones with drag-drop

**Modals/Overlays**:
- Centered with backdrop-blur overlay
- Slide-up animation (mobile)
- Max-width constraints based on content
- Close button (top-right)

**Data Tables**:
- Alternating row backgrounds (subtle)
- Fixed header on scroll
- Action dropdown (right column)
- Pagination at bottom

**Charts** (Chart.js):
- Line charts for revenue/engagement trends
- Doughnut charts for category distribution
- Bar charts for comparison metrics
- Minimal grid lines, clear labels

## Images Strategy

**Hero Image**: Wide-angle shot of diverse students using laptops/tablets in bright, modern space - conveys accessibility and engagement

**Course Thumbnails**: High-quality screenshots or graphics representing course content (design, coding, business, etc.)

**Instructor Photos**: Professional headshots with consistent aspect ratio (1:1)

**Category Illustrations**: Custom illustrations or photos representing each learning category

**Testimonial Photos**: Authentic student photos (circular crop)

**Feature Section Icons**: Use Heroicons exclusively - monitor, academic-cap, certificate, chart-bar, etc.

## Accessibility & Polish

- Consistent focus states: ring-2 ring-offset-2
- ARIA labels on all interactive elements
- Keyboard navigation support
- Responsive images with srcset
- Loading states with skeleton screens
- Empty states with helpful CTAs
- Error states with clear messaging

## Theme Switcher
- Toggle in header (sun/moon icons from Heroicons)
- Smooth transition between modes
- Persistent preference (localStorage)
- Affects all components globally

**Animation Philosophy**: Minimal, purposeful motion - subtle hover effects, smooth transitions (transition-all duration-200), avoid distracting animations.