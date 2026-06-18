# CHAPTER FOUR

## SYSTEM IMPLEMENTATION AND RESULTS

### 4.1 Introduction

This chapter presents the implementation details of the NetK career guidance system and discusses the results obtained from the development process. The chapter covers the technologies and tools adopted for development, the implementation of key system modules, the user interface design, and the integration of core features including the Ikigai-based career assessment engine, the career path roadmap system, and the dual-portal architecture supporting both job seekers and employers. Additionally, this chapter evaluates the system against the functional requirements outlined in Chapter Three and discusses the outcomes of the implementation.

### 4.2 Development Environment and Tools

The development of the NetK system's frontend application was carried out using a modern web development stack selected for performance, scalability, and developer productivity. Table 4.1 summarises the tools and technologies adopted.

**Table 4.1: Development Tools and Technologies**

| Tool/Technology | Version | Purpose |
|---|---|---|
| Next.js | 14.2.3 | React-based framework for server-side rendering and routing |
| React | 18.x | Component-based user interface library |
| TypeScript | 5.x | Statically-typed superset of JavaScript for type safety |
| Tailwind CSS | 3.4.3 | Utility-first CSS framework for responsive UI styling |
| Axios | 1.7.2 | HTTP client for RESTful API communication |
| Lucide React | 1.9.0 | Icon library for consistent visual elements |
| Node.js | 18+ | JavaScript runtime environment |
| PostCSS | 8.x | CSS processing and transformation tool |
| ESLint | (integrated) | Code quality and linting tool |
| Git | Latest | Version control system |

**Justification for Technology Choices:**

**Next.js 14** was selected as the frontend framework due to its support for the App Router paradigm, which provides file-system-based routing, server-side rendering (SSR), and automatic code splitting. These features are critical for a career guidance platform where search engine optimisation (SEO) of public portfolio pages and fast initial page loads are important for user retention. Next.js also provides built-in middleware support, which was leveraged for route-level authentication protection.

**TypeScript** was adopted to enforce type safety across the codebase, reducing runtime errors and improving code maintainability. Given the complexity of the assessment data structures and API response types, TypeScript's static type checking proved invaluable during development. Approximately 98.4% of the codebase is written in TypeScript.

**Tailwind CSS** was chosen over traditional CSS frameworks such as Bootstrap because of its utility-first approach, which enables rapid UI prototyping without context-switching between HTML and CSS files. Tailwind's configuration system also supports custom design tokens, which were used to maintain a consistent dark-themed visual identity across all pages.

### 4.3 System Architecture Overview

The NetK frontend application follows a client-server architecture where the frontend communicates with a backend REST API via HTTP requests. The application is structured using Next.js 14's App Router convention, which organises pages into route groups based on functional domains.

**Figure 4.1: High-Level System Architecture**

```
+------------------+         HTTPS/REST          +------------------+
|                  |  <--------------------->    |                  |
|   NetK Frontend  |       (JSON Payloads)       |   NetK Backend   |
|   (Next.js 14)   |                             |   (REST API)     |
|                  |                             |                  |
+------------------+                             +------------------+
        |                                                |
        v                                                v
  +------------+                                  +------------+
  |  Browser   |                                  |  Database  |
  |  (Client)  |                                  |  Server    |
  +------------+                                  +------------+
```

The frontend application architecture is organised into the following directory structure:

**Table 4.2: Application Directory Structure**

| Directory | Purpose |
|---|---|
| `app/(auth)/` | Authentication pages: sign-in, sign-up, forgot password, password reset |
| `app/(dashboard)/` | Job seeker portal: dashboard, submissions, portfolio, profile, career paths, roles |
| `app/(company)/` | Employer portal: company overview, roles management, talent search, shortlist, settings |
| `app/assessment/` | Ikigai career assessment workflow |
| `app/onboarding/` | Post-registration profile setup |
| `app/portfolio/[slug]/` | Public portfolio display (dynamic routing) |
| `app/api/auth/` | Server-side API routes for token management (set-tokens, refresh, logout) |
| `hooks/` | Reusable React hooks for shared logic |
| `lib/` | API client configuration and utilities |

The use of Next.js route groups (denoted by parentheses) allows separate layout components for the authentication pages, the job seeker dashboard, and the employer portal without affecting the URL structure. This architectural decision enables each portal to have its own navigation sidebar, header, and styling while sharing common utilities.

### 4.4 Implementation of Core Modules

#### 4.4.1 Authentication Module

The authentication module handles user registration, login, password recovery, and session management. The implementation employs a cookie-based JSON Web Token (JWT) strategy for secure session handling.

**Token Management Strategy:**

The system uses a dual-token approach:

1. **Access Token** - Stored as a browser-readable cookie, attached to every API request via an Axios request interceptor. The access token is short-lived and used for authorising individual API calls.

2. **Refresh Token** - Stored as an HTTP-only cookie accessible only by the Next.js server-side API routes. This prevents client-side JavaScript from accessing the refresh token, mitigating cross-site scripting (XSS) attacks.

The API client (`lib/api.ts`) implements an automatic token refresh mechanism through an Axios response interceptor. When a 401 (Unauthorized) response is received, the interceptor:

1. Prevents concurrent refresh attempts using an `isRefreshing` flag.
2. Sends a POST request to `/api/auth/refresh` to obtain a new access token.
3. Retries the original failed request with the new token.
4. If refresh fails, logs the user out and redirects to the sign-in page.

This mechanism ensures seamless user sessions without requiring manual re-authentication when access tokens expire.

**Route Protection:**

A Next.js middleware function (`middleware.ts`) intercepts all incoming requests and enforces authentication rules:

- **Public paths** (landing page, sign-in, sign-up, forgot password, portfolio pages) are accessible without authentication.
- **Protected paths** (dashboard, assessment, company portal) require a valid `accessToken` cookie. Unauthenticated users are automatically redirected to the sign-in page.
- **Static assets and API routes** are excluded from authentication checks.

**Sign-Up Process Implementation:**

The sign-up page (`app/(auth)/sign-up/page.tsx`) implements client-side form validation with the following rules:

- Email format validation using a regular expression pattern.
- Minimum password length of 8 characters.
- Password confirmation matching.

Upon successful registration, the system:
1. Sends credentials to the `/auth/signup` backend endpoint.
2. Stores the returned tokens via the `/api/auth/set-tokens` route.
3. Redirects the user to the onboarding page.

**Sign-In Process Implementation:**

The sign-in page (`app/(auth)/sign-in/page.tsx`) authenticates users and performs intelligent routing based on profile completeness:

- Users without a region profile are redirected to `/onboarding`.
- Users without an Ikigai assessment are redirected to `/assessment`.
- Users with complete profiles are redirected to `/dashboard`.

This conditional routing ensures users complete all necessary setup steps before accessing the main dashboard, maintaining data integrity for the career recommendation engine.

#### 4.4.2 Onboarding Module

The onboarding module (`app/onboarding/page.tsx`) collects initial user profile information required for personalising the career assessment. The module implements a three-field form:

1. **Region Selection** - A dropdown menu offering eight geographical regions: West Africa, East Africa, Europe, North America, South Asia, Southeast Asia, Latin America, and Middle East. This data contextualises career recommendations based on regional job market conditions.

2. **Experience Level** - A three-option selector (Beginner, Intermediate, Advanced) presented as interactive card buttons. This input calibrates the difficulty and scope of recommended career paths.

3. **Career Interests** - A tag-based input system that allows users to add multiple interest keywords (e.g., "Design", "Technology", "Writing"). The implementation supports:
   - Adding tags via Enter key or comma separator.
   - Removing individual tags by clicking the close button.
   - Automatic tag addition when the input loses focus (onBlur event).
   - Backspace to remove the last tag when the input field is empty.

The page features a split-panel layout with a left sidebar displaying a three-step progress indicator (Profile Setup, Ikigai Assessment, Your Roadmap) and a right panel containing the form. On mobile devices, the sidebar is hidden and a simplified layout is rendered.

Upon submission, the form data is sent via a PATCH request to `/users/me`, and the user is redirected to the assessment page.

#### 4.4.3 Ikigai Career Assessment Module

The Ikigai assessment module (`app/assessment/page.tsx`) is the central feature of the NetK system. It implements a multi-section questionnaire based on the four pillars of the Ikigai framework:

1. **What You Love** (Passion) - Questions about intrinsic motivations and interests.
2. **What You're Good At** (Strengths) - Questions about natural and developed technical abilities.
3. **What the World Needs** (Mission) - Questions about valuable, in-demand capabilities.
4. **What You Can Be Paid For** (Vocation) - Questions about viable career paths with market demand.

**Assessment Flow:**

The assessment questions are dynamically fetched from the backend API (`/assessment/questions`), allowing the question bank to be updated without frontend code changes. The API returns questions organised into sections, each with an identifier (`love`, `strengths`, `worldNeeds`, `paidSkills`), a label, a description, and a list of questions.

Each question is answered on a 5-point Likert scale:

| Value | Label |
|---|---|
| 1 | Strongly Disagree |
| 2 | Disagree |
| 3 | Neutral |
| 4 | Agree |
| 5 | Strongly Agree |

**Navigation and Validation:**

The assessment implements section-by-section navigation with the following behaviour:

- Users must answer all questions in the current section before proceeding to the next.
- A progress bar visually indicates the current section relative to the total number of sections.
- Users can navigate backwards to review and modify previous answers.
- The page scrolls smoothly to the top when navigating between sections.
- An animation (`animate-slide-in`) provides visual feedback during section transitions.

**Submission:**

Upon completing all sections, the assessment data is structured into a payload mapping each section ID to an array of question-answer pairs, then submitted via a POST request to `/assessment/submit`. The backend processes the responses through an AI-powered recommendation engine that generates the top three career path recommendations with confidence scores.

After successful submission, the user is redirected to the dashboard where their AI-generated career recommendations are displayed.

**Pre-Assessment Guards:**

The assessment page implements prerequisite checks before rendering:

1. Verifies the user is authenticated (redirects to `/sign-in` if not).
2. Checks if the user has completed onboarding (redirects to `/onboarding` if region data is missing).
3. Checks if the user has already completed an assessment (redirects to `/dashboard` if an Ikigai profile exists).

These guards prevent duplicate assessments and ensure the proper user journey sequence.

#### 4.4.4 Job Seeker Dashboard Module

The dashboard module (`app/(dashboard)/`) provides the primary interface for authenticated job seekers. It is enclosed within a layout component that renders a persistent sidebar navigation and a top header bar.

**Dashboard Layout:**

The layout (`app/(dashboard)/layout.tsx`) implements a responsive sidebar with six navigation items:

- Dashboard (home overview)
- My Submissions (task response tracking)
- Portfolio (verified work showcase)
- Profile (user settings)
- Career Paths (path exploration)
- Browse Roles (job listings)

The sidebar includes a sign-out button that calls the `/api/auth/logout` endpoint and redirects to the sign-in page. On mobile devices, the sidebar is hidden, and only the header bar is displayed.

**Dashboard Home Page:**

The main dashboard page (`app/(dashboard)/dashboard/page.tsx`) loads three data sources concurrently using `Promise.all`:

1. **Portfolio Statistics** (`/portfolio/me/stats`) - Displays total artifacts and submission counts.
2. **Active Path** (`/paths/me/active`) - Shows the user's currently selected career path.
3. **Latest Assessment** (`/assessment/latest`) - Retrieves AI-generated career recommendations.

The page renders:

- **Statistics Cards** - Three metric cards showing Active Path name, Tasks Completed count, and Submissions count, each with an associated icon from the Lucide library.
- **Action Cards** - Two call-to-action cards: "Find a Path" (links to career path exploration) and "Your Portfolio" (links to portfolio management).
- **AI Career Recommendations** - A grid of up to three recommendation cards, each displaying the path name, confidence percentage match, reasoning text, and a link to view the full roadmap.

**Submissions Tracking:**

The submissions page (`app/(dashboard)/dashboard/submissions/page.tsx`) displays all task submissions made by the user. Each submission shows:

- The task title (resolved from task IDs via individual API calls).
- Submission date.
- Review status with colour-coded badges: Submitted (grey), Under Review (yellow with spinning icon), Accepted (green with checkmark), Rejected (red with X icon).
- Reviewer notes (when available).

#### 4.4.5 Career Paths Module

The career paths module consists of two pages:

**Path Listing Page** (`app/(dashboard)/paths/page.tsx`):

Fetches all available career paths from `/paths` and renders them as interactive cards in a responsive grid (1 column on mobile, 2 on tablet, 3 on desktop). Each card displays:

- Path name and description (truncated to 3 lines).
- Associated tags (up to 3, with overflow count indicator).
- A "Roadmap Available" label.
- Hover animations including card elevation, border colour change, and a sliding arrow icon.

**Path Details Page** (`app/(dashboard)/paths/[slug]/page.tsx`):

Uses Next.js dynamic routing to display detailed information about a specific career path. The page:

1. Fetches path details and checks if it is the user's active path.
2. Displays the path name, description, and tags.
3. Renders a **roadmap** showing all stages as interactive list items, each with:
   - A numbered circle indicator (filled with primary colour if completed).
   - Stage title and first learning outcome.
   - Navigation link to the stage's task details.
4. Shows either a "Start This Path" enrollment button or an "Active Path" indicator with progress (e.g., "2 / 5 stages completed").

Path enrollment is handled via a POST request to `/paths/select`, which associates the selected path with the user's profile.

#### 4.4.6 Public Portfolio Module

The public portfolio module (`app/portfolio/[slug]/page.tsx`) generates shareable profile pages accessible without authentication. Each portfolio page displays:

- User avatar (generated from initials).
- Full name, region, and active career path.
- Bio text (with a default message if not set).
- A list of verified submissions, each showing task ID, submission content, external repository link (if available), and a "Verified by NetK Mentors" badge.

This module serves as the proof-of-work showcase that differentiates NetK from traditional career platforms. Employers can view candidate portfolios to assess competency based on actual work artifacts rather than self-reported skills.

#### 4.4.7 Employer Portal Module

The employer portal (`app/(company)/`) provides a separate interface for companies to discover and recruit verified talent. The portal has its own layout with a distinct sidebar navigation labelled "Employer".

**Company Dashboard Page** (`app/(company)/company/page.tsx`):

The page handles two states:

1. **No Company Profile** - Renders a registration form collecting company name, website, industry, size, and description. Upon submission, a POST request to `/companies` creates the company profile.

2. **Existing Company Profile** - Displays:
   - Company name, industry, and size.
   - Statistics cards for Open Roles count and Candidates Shortlisted count.
   - Action cards for "Post a Role" and "Find Your Next Hire" with links to role management and talent search pages.

The employer portal also includes dedicated pages for:

- **Role Management** (`/company/roles`) - Creating and managing job postings.
- **Talent Search** (`/company/talent`) - Searching candidates by verified artifacts and skills.
- **Shortlisted Candidates** (`/company/shortlist`) - Managing a list of potential hires.
- **Company Settings** (`/company/settings`) - Updating company profile information.

### 4.5 User Interface Design and Implementation

#### 4.5.1 Design System

The NetK interface implements a cohesive dark-themed design system with the following characteristics:

**Typography:**

Three Google Fonts are loaded and assigned to CSS custom properties:

| Font | CSS Variable | Usage |
|---|---|---|
| Syne | `--font-heading` | Headings, brand elements, emphasis text |
| Outfit | `--font-sans` | Body text, form labels, descriptions |
| Space Grotesk | `--font-mono` | Monospace elements, technical labels |

**Colour Scheme:**

The application uses CSS custom properties (referenced via Tailwind's `hsl()` theming) for a dark-mode-first design. Key semantic colours include:

- `primary` - Used for brand accents, active states, and call-to-action elements.
- `background` - Dark base colour for page backgrounds.
- `card` - Slightly elevated surface colour for content panels.
- `foreground` - Light text colour for primary content.
- `muted-foreground` - Subdued text colour for secondary information.
- `border` - Subtle divider colour for cards and sections.
- `destructive` - Red accent for errors and warning states.

**Component Patterns:**

The UI employs consistent patterns across all pages:

- **Cards** - Rounded corners (`rounded-xl` to `rounded-[2.5rem]`), border styling, and hover state transitions.
- **Buttons** - Scale animations on hover (`hover:scale-[1.02]`), disabled states with reduced opacity, and loading text indicators.
- **Form Inputs** - Consistent styling with focus ring effects (`focus:shadow-[0_0_0_3px]`) and placeholder colours.
- **Loading States** - Spinning border animation for loading indicators across all pages.
- **Fade-in Animations** - Pages use a `fade-in` CSS class for smooth entry transitions.

#### 4.5.2 Responsive Design

The application implements responsive design using Tailwind CSS breakpoint utilities:

- **Mobile** (default) - Single-column layouts, hidden sidebars, simplified navigation.
- **Tablet** (`md:` prefix, 768px+) - Two-column grids, visible sidebars, split-panel layouts.
- **Desktop** (`lg:` prefix, 1024px+) - Three-column grids for path cards and recommendations.

The dashboard and company portal layouts use a persistent sidebar on medium screens and above, while the assessment and onboarding pages use a split-panel design with a decorative left panel visible only on larger screens.

#### 4.5.3 Landing Page

The landing page (`app/page.tsx`) serves as the public-facing entry point and implements several sections:

1. **Navigation Bar** - Fixed-position header with backdrop blur effect, brand logo, section links, language indicator, and "Get Started" call-to-action button.

2. **Hero Section** - Full-viewport section with bold heading typography ("Moving Careers Forward"), descriptive paragraph, dual action buttons, and animated scroll indicator.

3. **Problem Statement** - Two-column layout presenting four pain points (no credible proof, directionless portfolio, career uncertainty, weak visibility) with a visual "Chaos Cycle" illustration.

4. **Ikigai Framework** - Interactive visualisation of the four overlapping Ikigai circles (Love, Skills, Needs, Paid) with descriptive cards.

5. **Execution Pipeline** - Six-step numbered grid describing the user journey from assessment to hiring visibility.

6. **Feature Showcase** - Bento grid layout highlighting proof-of-work tasks, auto-built portfolios, structured roadmaps, and hiring visibility features.

7. **Call-to-Action** - Final section with "Start Your Assessment" button and "Takes ~5 minutes" label.

### 4.6 API Integration

The entire frontend communicates with the backend through a centralised Axios API client configured in `lib/api.ts`. Table 4.3 documents the key API endpoints consumed by the frontend.

**Table 4.3: API Endpoints Consumed by the Frontend**

| Endpoint | Method | Module | Purpose |
|---|---|---|---|
| `/auth/login` | POST | Authentication | User login with email and password |
| `/auth/signup` | POST | Authentication | New user registration |
| `/api/auth/set-tokens` | POST | Authentication | Store tokens in HTTP-only cookies |
| `/api/auth/refresh` | POST | Authentication | Refresh expired access token |
| `/api/auth/logout` | POST | Authentication | Clear session tokens |
| `/users/me` | GET | Profile | Fetch current user profile |
| `/users/me` | PATCH | Onboarding | Update user profile (region, experience, interests) |
| `/assessment/questions` | GET | Assessment | Fetch Ikigai assessment questions |
| `/assessment/submit` | POST | Assessment | Submit assessment responses |
| `/assessment/latest` | GET | Dashboard | Retrieve latest AI career recommendations |
| `/paths` | GET | Career Paths | List all available career paths |
| `/paths/:slug` | GET | Career Paths | Get detailed path with stages |
| `/paths/select` | POST | Career Paths | Enroll user in a career path |
| `/paths/me/active` | GET | Career Paths | Get user's active path and progress |
| `/portfolio/me/stats` | GET | Dashboard | Fetch portfolio statistics |
| `/portfolio/:slug` | GET | Public Portfolio | Retrieve public portfolio data |
| `/submissions/me` | GET | Submissions | List user's task submissions |
| `/tasks/:id` | GET | Submissions | Get task details by ID |
| `/companies` | POST | Employer | Create company profile |
| `/companies/me` | GET | Employer | Fetch company profile |
| `/hiring/roles` | GET | Employer | List company's posted roles |
| `/hiring/shortlist` | GET | Employer | List shortlisted candidates |

### 4.7 Security Implementation

The system implements several security measures to protect user data and prevent common web vulnerabilities:

1. **HTTP-Only Cookies for Refresh Tokens** - The refresh token is stored in an HTTP-only cookie, making it inaccessible to client-side JavaScript and protecting against XSS-based token theft.

2. **Automatic Token Refresh** - The Axios response interceptor transparently handles token expiration, preventing session hijacking through expired tokens while maintaining user experience.

3. **Concurrency Control** - The `isRefreshing` flag in the API client prevents race conditions where multiple concurrent 401 responses could trigger simultaneous refresh attempts.

4. **Route-Level Protection** - The Next.js middleware enforces authentication at the routing level before any page component renders, preventing unauthorised access to protected resources.

5. **Client-Side Validation** - All forms implement client-side validation (email format, password length, required fields) to prevent invalid data from reaching the backend API.

6. **Auth Endpoint Exclusion** - The token refresh interceptor explicitly excludes authentication endpoints (`/auth/login`, `/auth/signup`) from refresh attempts, preventing infinite redirect loops during failed login attempts.

### 4.8 Results and Evaluation

#### 4.8.1 Functional Requirements Evaluation

The implemented system was evaluated against the functional requirements specified during the design phase. Table 4.4 presents the evaluation results.

**Table 4.4: Functional Requirements Evaluation**

| Requirement | Description | Status |
|---|---|---|
| FR-01 | Users can register with email and password | Implemented |
| FR-02 | Users can log in and receive authenticated sessions | Implemented |
| FR-03 | Users can reset forgotten passwords via token-based email link | Implemented |
| FR-04 | New users complete an onboarding profile (region, experience, interests) | Implemented |
| FR-05 | Users complete a 20-question Ikigai assessment across four dimensions | Implemented |
| FR-06 | System generates AI-powered career recommendations with confidence scores | Implemented |
| FR-07 | Users can browse and explore available career paths | Implemented |
| FR-08 | Users can enroll in a career path and track progress through stages | Implemented |
| FR-09 | Users can submit proof-of-work task responses | Implemented |
| FR-10 | Users can track submission status (submitted, under review, accepted, rejected) | Implemented |
| FR-11 | Users have auto-generated public portfolios from accepted submissions | Implemented |
| FR-12 | Employers can create company profiles | Implemented |
| FR-13 | Employers can post and manage hiring roles | Implemented |
| FR-14 | Employers can search and shortlist candidates by verified skills | Implemented |
| FR-15 | Session tokens refresh automatically without user intervention | Implemented |

All fifteen functional requirements were successfully implemented in the system.

#### 4.8.2 User Interface Results

The implemented user interface achieves the following design goals:

1. **Consistency** - All pages follow the same design system with uniform typography, colour palette, spacing, and component patterns. The dark theme is applied consistently across both portals.

2. **Responsiveness** - The application renders correctly across mobile, tablet, and desktop viewports. Navigation elements adapt appropriately, with sidebars collapsing on smaller screens.

3. **User Feedback** - All interactive elements provide visual feedback through loading spinners, button state changes, error messages in coloured alert boxes, and success notifications.

4. **Progressive Disclosure** - The user journey implements a linear progression (sign-up, onboarding, assessment, dashboard) with guards that prevent users from skipping steps, ensuring data completeness for the recommendation engine.

5. **Accessibility** - Form inputs include labels, buttons include descriptive text, and interactive elements have hover and focus states.

#### 4.8.3 Performance Considerations

The following performance optimisations were implemented:

1. **Concurrent Data Loading** - The dashboard page uses `Promise.all` to fetch statistics, active path, and recommendations simultaneously rather than sequentially, reducing total page load time.

2. **Font Optimisation** - Google Fonts are loaded using Next.js's built-in font optimisation with `display: 'swap'`, preventing invisible text during font loading (FOIT).

3. **Code Splitting** - Next.js automatically splits code by route, ensuring users only download JavaScript relevant to the current page.

4. **Conditional Rendering** - Components render loading skeletons while data is being fetched, preventing layout shift and providing immediate visual feedback.

#### 4.8.4 Key System Screens

The following describes the key screens implemented in the system:

1. **Landing Page** - Features a hero section with "Moving Careers Forward" heading, Ikigai framework visualisation with four overlapping circles, a six-step execution pipeline grid, and a bento grid feature showcase.

2. **Sign-In Page** - Centred card layout with email/password fields, error display, "Forgot Password" link, and sign-up navigation.

3. **Sign-Up Page** - Similar card layout with email, password, and confirm password fields, plus client-side validation error messages.

4. **Onboarding Page** - Split-panel design with step indicator on the left and a three-field form (region dropdown, experience level cards, career interests tag input) on the right.

5. **Ikigai Assessment Page** - Split-panel with progress sidebar showing current step. Right panel displays section title, description, numbered questions with 5-point Likert scale buttons, and navigation controls (Back/Next/Submit).

6. **Dashboard Home** - Three statistics cards at the top, two action cards in the middle, and AI recommendation cards (showing path name, match percentage, reasoning) at the bottom.

7. **Career Paths Listing** - Responsive card grid showing all available paths with descriptions, tags, and hover animations.

8. **Path Details** - Path description with enrollment button, followed by a stage-by-stage roadmap with completion indicators.

9. **Submissions Page** - List view of all task submissions with colour-coded status badges and reviewer notes.

10. **Public Portfolio** - Full-page profile display with initials avatar, user details, and a list of verified submission cards.

11. **Employer Dashboard** - Company overview with role and shortlist statistics, plus action cards for role posting and talent search.

#### 4.8.5 Challenges Encountered and Solutions

During the implementation phase, several challenges were encountered:

**Challenge 1: Token Refresh Race Condition**

When multiple API requests failed simultaneously due to an expired token, multiple refresh attempts were triggered concurrently, causing errors. This was resolved by implementing an `isRefreshing` mutex flag in the Axios interceptor that ensures only one refresh request is active at any time. Subsequent requests wait for the refresh to complete before retrying.

**Challenge 2: Conditional User Routing**

Users at different stages of profile completion needed to be directed to the appropriate page (onboarding, assessment, or dashboard). This was solved by implementing a profile completeness check after authentication that inspects the `region` and `ikigaiProfile` fields of the user object and routes accordingly.

**Challenge 3: Assessment Data Integrity**

Ensuring users complete all questions before submitting the assessment required section-level validation. The implementation checks that every question in the current section has an answer before enabling navigation to the next section, with error messages displayed for incomplete sections.

**Challenge 4: Dynamic Question Loading**

The Ikigai assessment questions are fetched from the backend rather than hardcoded, enabling the question bank to be updated independently. This required careful state management to handle the loading state, section navigation, and answer tracking across dynamically generated question sets.

### 4.9 Summary

This chapter detailed the implementation of the NetK career guidance system's frontend application. The system was built using Next.js 14 with TypeScript and Tailwind CSS, following a modular architecture organised around route groups for authentication, the job seeker dashboard, the employer portal, and public-facing pages.

Key implemented features include a secure cookie-based authentication system with automatic token refresh, a three-step onboarding flow, a 20-question Ikigai career assessment with section-by-section navigation, AI-powered career path recommendations, a stage-based roadmap progression system, a proof-of-work task submission and review pipeline, auto-generated public portfolios, and a complete employer portal for talent discovery.

All fifteen functional requirements were successfully implemented and verified. The user interface achieves consistency, responsiveness, and accessibility across all device sizes. The system architecture demonstrates clean separation of concerns through route groups, centralised API communication, and middleware-based route protection.

The next chapter will discuss the system testing procedures, user acceptance testing results, and final conclusions of the research.
