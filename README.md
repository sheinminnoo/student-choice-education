# Student Choice Education

[Live Website](https://studentchoiceeducation.co.uk/) · [Features](#features) · [Architecture](#architecture) · [Getting Started](#getting-started)

A full-stack education consultancy platform that helps international students explore universities, discover scholarships, check their eligibility and access educational support services.

Developed independently for Student Choice Education, covering frontend development, backend integration, application workflows and production deployment.

## Overview

Student Choice Education connects prospective students with educational opportunities and consultancy services.

The platform combines a responsive public website with server-side form processing, structured enquiry management through Google Sheets and automated email notifications.

| | |
| --- | --- |
| **Project type** | Commercial client project |
| **Role** | Full-Stack Developer |
| **Development** | Independent |
| **Framework** | Next.js 16 |
| **Language** | TypeScript |
| **Deployment** | DigitalOcean and GoDaddy |
| **Website** | [studentchoiceeducation.co.uk](https://studentchoiceeducation.co.uk/) |

## Features

### University and Course Discovery

- University listings and individual university profiles
- Dynamic university detail pages
- Scholarship and funding information
- Online courses and IELTS training information
- Educational resources for international students

### Student Services

- University admission consultations
- Student accommodation enquiries
- Airport pickup requests
- Student ambassador applications
- Eligibility checks and general enquiries

### Enquiry Management

- Server-side form processing
- Schema-based input validation using Zod
- Google Sheets integration for submission records
- Automatic spreadsheet tab creation and formatting
- Email notifications for students and administrators
- Newsletter subscription management

### User Experience

- Responsive layouts across desktop, tablet and mobile
- Reusable React components
- Interactive navigation and animations
- Loading indicators and toast notifications
- Cookie consent interface

## Technology Stack

| Category | Technologies |
| --- | --- |
| Framework | Next.js 16, React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| Animation | Framer Motion |
| Backend | Next.js Server Actions, Route Handlers |
| Validation | Zod |
| Data Integration | Google Sheets API, Google APIs |
| Email | Nodemailer, EJS |
| Icons | Lucide React, React Icons |
| Analytics | Vercel Analytics, Speed Insights |
| Code Quality | ESLint |
| Infrastructure | DigitalOcean, GoDaddy |
| Version Control | Git, GitHub |

## Architecture

The application uses the Next.js App Router to combine page rendering, reusable frontend components and server-side application logic within a single codebase.

```mermaid
flowchart TD
    A[Student] --> B[Next.js Application]
    B --> C[University and Course Discovery]
    B --> D[Forms and Applications]
    D --> E[Server Actions]
    D --> F[Route Handlers]
    E --> G[Zod Validation]
    G --> H[Google Sheets API]
    F --> H
    G --> I[Nodemailer]
    F -->|Ambassador applications| I
    H --> J[Submission Records]
    I --> K[Student and Admin Emails]
```

### Submission Workflows

The application handles different submission types through dedicated server-side workflows.

| Workflow | Processing | Spreadsheet Tab |
| --- | --- | --- |
| Contact enquiries | Server Action | `Contact_Leads` |
| Eligibility checks | Server Action | `Eligibility_Checks` |
| Ambassador applications | Route Handler | `Ambassadors` |
| Newsletter subscriptions | Route Handler | `Subscribers` |

Contact and eligibility submissions use Zod schemas to validate incoming data before records are written to Google Sheets.

Email notifications are generated using EJS templates and delivered through Nodemailer for supported submission types.

## Technical Decisions

### Next.js App Router

Using Next.js for both frontend rendering and server-side processing reduces the need to maintain a separate backend service for the current application requirements.

Server Actions handle contact and eligibility submissions, while Route Handlers provide dedicated endpoints for ambassador applications and newsletter subscriptions.

### Google Sheets as an Operational Data Store

Google Sheets provides consultancy staff with a familiar interface for reviewing and managing enquiries without requiring a separate administration dashboard.

The application creates and formats spreadsheet tabs when required, reducing manual configuration.

This approach keeps operational complexity low, although a relational database would provide stronger support for complex queries, concurrent updates and larger datasets as the platform grows.

### Server-Side Validation

Zod schemas validate contact and eligibility submissions before further processing. This helps maintain consistent data formats and prevents invalid submissions from entering these workflows.

### Email Templating

EJS templates separate email presentation from application logic. This allows student confirmations and administrator notifications to be maintained independently.

### Reusable Components

Shared components provide consistent layouts, navigation, forms and visual elements across the application while reducing duplicated implementation.

## Getting Started

### Prerequisites

- Node.js 22 LTS or another compatible supported version
- npm
- Google Cloud project with Google Sheets API enabled
- Google service account credentials
- Gmail account configured with an application password

### 1. Clone the repository

```bash
git clone https://github.com/sheinminnoo/student-choice-education.git
cd student-choice-education
```

### 2. Install dependencies

```bash
npm ci
```

### 3. Configure environment variables

Create a `.env.local` file in the project root.

```env
# Google Sheets
GOOGLE_CLIENT_EMAIL=
GOOGLE_PRIVATE_KEY=
GOOGLE_SHEET_ID=

# Email
GMAIL_USER=
GMAIL_APP_PASSWORD=
```

| Variable | Description |
| --- | --- |
| `GOOGLE_CLIENT_EMAIL` | Google service account email |
| `GOOGLE_PRIVATE_KEY` | Google service account private key |
| `GOOGLE_SHEET_ID` | Target spreadsheet identifier |
| `GMAIL_USER` | Email account used for sending notifications |
| `GMAIL_APP_PASSWORD` | Gmail application password |

Share the development spreadsheet with the service account and grant the permissions required to create tabs and write submission records.

Use separate development credentials and a test spreadsheet when running the application locally.

> Do not commit environment files, private keys, application passwords or student information to version control.

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Generate a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |

## Production Build

Run the lint checks and generate the production build.

```bash
npm run lint
npm run build
```

Start the production server.

```bash
npm run start
```

## Deployment

The production website was deployed using DigitalOcean and GoDaddy.

| Service | Responsibility |
| --- | --- |
| DigitalOcean | Application hosting |
| GoDaddy | Domain management |
| Google Sheets | Enquiry and application records |
| Nodemailer | Email delivery |

**Production website:** [https://studentchoiceeducation.co.uk](https://studentchoiceeducation.co.uk/)

## Development Responsibilities

As the sole developer, I was responsible for the complete development and deployment of the application.

- Application architecture and project structure
- Responsive frontend development
- Reusable component implementation
- Dynamic routing and content presentation
- Server-side form processing
- Input validation and error handling
- Google Sheets API integration
- Automated email notifications and templates
- Production deployment and domain configuration

## Potential Improvements

The following improvements could support future growth and maintainability.

- Automated unit and integration testing
- End-to-end testing for critical submission workflows
- Continuous integration using GitHub Actions
- Dedicated administration dashboard
- Database-backed enquiry management
- Email delivery monitoring and retry handling
- Accessibility and performance audits

## Author

**Shein Minn Oo (Kurt)**

Software Developer · United Kingdom

[GitHub](https://github.com/sheinminnoo) · [LinkedIn](https://www.linkedin.com/in/sheinminnoo/)

## Licence and Usage

This application was developed as a commercial project for Student Choice Education.

The source code is provided for portfolio and reference purposes. It is not distributed under an open-source licence.

Reuse, modification or redistribution requires permission from the relevant rights holders.

Company branding, logos, content and third-party materials remain the property of their respective owners.
