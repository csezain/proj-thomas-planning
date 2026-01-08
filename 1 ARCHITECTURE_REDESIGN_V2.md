# VDW Dashboard - White-Label Architecture (Standalone)

## Overview
This architecture is designed as a **white-label template** that can be deployed for individual clients. Each deployment is a standalone instance with its own configuration, branding, and enabled features.

**Key Principle:** One deployment = One client. Simply edit the configuration file, customize branding, and deploy.

---

## Technology Stack

### Frontend (Standalone Next.js App)
- **Next.js 15** (App Router) - React 18+
- **TypeScript** - Type safety
- **Material-UI (MUI) v6** - Component library with theming
- **React Hook Form + Zod** - Form validation
- **Axios** - API client
- **React Query (TanStack Query)** - Server state management
- **Zustand** - Client state management
- **Day.js** - Date manipulation
- **jsPDF** - Client-side PDF generation (if needed)

### Backend (Standalone Express.js API)
- **Node.js + Express.js** - RESTful API
- **TypeScript** - Type safety
- **Prisma ORM** - Database abstraction
- **PostgreSQL** - Database
- **JWT (jsonwebtoken)** - Authentication
- **Bcrypt** - Password hashing
- **Nodemailer** - Email sending
- **Bull + Redis** - Background jobs (optional for email queue)
- **Zod** - Request validation
- **Winston** - Logging
- **Multer** - File uploads
- **AWS SDK / S3** - File storage (optional)

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Browser                            │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│            Next.js Frontend (Port 3000)                      │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  MUI Theme (Client Branding)                         │   │
│  │  - Custom colors, logo, typography                   │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Feature Modules (Conditionally Rendered)            │   │
│  │  - Deliveries, Calendar, Analytics, etc.             │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Configuration Loader (config.json)                  │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                   HTTP/REST API
                            ▼
┌─────────────────────────────────────────────────────────────┐
│           Express.js Backend (Port 5000)                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Core Routes (Always Active)                         │   │
│  │  - /auth, /submissions, /pdfs, /consent, /emails     │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Optional Routes (Feature-Gated)                     │   │
│  │  - /deliveries, /calendar, /analytics, /whatsapp     │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Middleware                                          │   │
│  │  - Auth JWT, Feature Guard, Error Handler           │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  PostgreSQL Database                         │
│                  (Single Client Data)                        │
└─────────────────────────────────────────────────────────────┘
```

---

## Project Structure

### Frontend Project Structure

```
vdw-dashboard-frontend/
├── public/
│   ├── config.json                   # ⭐ CLIENT CONFIGURATION FILE
│   ├── themes/                       # Theme files (optional)
│   │   └── custom.css
│   └── assets/                       # Client-specific assets
│       ├── logo.png                  # Client logo
│       ├── logo-dark.png             # Dark theme logo (optional)
│       ├── favicon.ico               # Client favicon
│       └── images/                   # Other static images
│
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── (auth)/                   # Authentication routes
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   │
│   │   ├── (dashboard)/              # Protected dashboard routes
│   │   │   ├── layout.tsx            # Dashboard layout with sidebar
│   │   │   ├── page.tsx              # Main dashboard
│   │   │   ├── submissions/          # Core: Form submissions
│   │   │   │   ├── page.tsx
│   │   │   │   └── [id]/
│   │   │   │       └── page.tsx
│   │   │   ├── pdfs/                 # Core: PDF management
│   │   │   │   ├── page.tsx
│   │   │   │   └── [id]/
│   │   │   │       └── page.tsx
│   │   │   ├── consent/              # Core: Consent management
│   │   │   │   └── page.tsx
│   │   │   ├── deliveries/           # [MODULAR] Delivery tracking
│   │   │   │   └── page.tsx
│   │   │   ├── calendar/             # [MODULAR] Calendar view
│   │   │   │   └── page.tsx
│   │   │   ├── analytics/            # [MODULAR] Analytics dashboard
│   │   │   │   └── page.tsx
│   │   │   ├── templates/            # [MODULAR] Template editor
│   │   │   │   ├── page.tsx
│   │   │   │   ├── email/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── whatsapp/
│   │   │   │       └── page.tsx
│   │   │   └── settings/             # User settings
│   │   │       └── page.tsx
│   │   │
│   │   ├── consent/[token]/          # Public consent form
│   │   │   └── page.tsx
│   │   ├── pdf/[id]/                 # Public PDF viewer
│   │   │   └── page.tsx
│   │   │
│   │   ├── layout.tsx                # Root layout
│   │   ├── page.tsx                  # Home/redirect
│   │   └── error.tsx                 # Error boundary
│   │
│   ├── components/
│   │   ├── core/                     # Core components (always loaded)
│   │   │   ├── auth/
│   │   │   │   ├── LoginForm.tsx
│   │   │   │   ├── ProtectedRoute.tsx
│   │   │   │   └── AuthGuard.tsx
│   │   │   ├── layout/
│   │   │   │   ├── AppBar.tsx
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   ├── DashboardLayout.tsx
│   │   │   │   └── MobileDrawer.tsx
│   │   │   ├── submissions/
│   │   │   │   ├── SubmissionTable.tsx
│   │   │   │   ├── SubmissionFilters.tsx
│   │   │   │   ├── SubmissionDetails.tsx
│   │   │   │   ├── SubmissionForm.tsx
│   │   │   │   └── SubmissionActions.tsx
│   │   │   ├── pdfs/
│   │   │   │   ├── PDFGenerator.tsx
│   │   │   │   ├── PDFViewer.tsx
│   │   │   │   ├── PDFTable.tsx
│   │   │   │   └── PDFPreview.tsx
│   │   │   ├── consent/
│   │   │   │   ├── ConsentForm.tsx
│   │   │   │   ├── SignaturePad.tsx
│   │   │   │   ├── ConsentStatus.tsx
│   │   │   │   └── ConsentTimeline.tsx
│   │   │   ├── emails/
│   │   │   │   ├── EmailComposer.tsx
│   │   │   │   ├── EmailPreview.tsx
│   │   │   │   └── EmailLog.tsx
│   │   │   └── common/
│   │   │       ├── DataTable.tsx
│   │   │       ├── FilterPanel.tsx
│   │   │       ├── SearchBar.tsx
│   │   │       ├── ConfirmDialog.tsx
│   │   │       ├── LoadingSpinner.tsx
│   │   │       ├── ErrorBoundary.tsx
│   │   │       ├── EmptyState.tsx
│   │   │       └── PageHeader.tsx
│   │   │
│   │   ├── modules/                  # Optional feature modules
│   │   │   ├── deliveries/
│   │   │   │   ├── DeliveryTable.tsx
│   │   │   │   ├── DeliveryStatusChip.tsx
│   │   │   │   ├── DeliveryEditDialog.tsx
│   │   │   │   └── DeliveryCalendar.tsx
│   │   │   ├── calendar/
│   │   │   │   ├── CalendarView.tsx
│   │   │   │   ├── EventDialog.tsx
│   │   │   │   └── EventList.tsx
│   │   │   ├── analytics/
│   │   │   │   ├── AnalyticsDashboard.tsx
│   │   │   │   ├── StatsCard.tsx
│   │   │   │   ├── Charts.tsx
│   │   │   │   └── MetricsGrid.tsx
│   │   │   ├── templates/
│   │   │   │   ├── TemplateEditor.tsx
│   │   │   │   ├── TemplateList.tsx
│   │   │   │   ├── TemplatePreview.tsx
│   │   │   │   └── VariableInserter.tsx
│   │   │   ├── whatsapp/
│   │   │   │   ├── WhatsAppTemplateEditor.tsx
│   │   │   │   ├── WhatsAppPreview.tsx
│   │   │   │   └── WhatsAppSender.tsx
│   │   │   └── export/
│   │   │       ├── ExportButton.tsx
│   │   │       ├── ExportDialog.tsx
│   │   │       └── ExportPreview.tsx
│   │   │
│   │   └── ui/                       # MUI custom/wrapper components
│   │       ├── Button.tsx
│   │       ├── Card.tsx
│   │       ├── Dialog.tsx
│   │       ├── TextField.tsx
│   │       └── index.ts
│   │
│   ├── lib/
│   │   ├── api-client.ts             # Axios instance with interceptors
│   │   ├── theme.ts                  # MUI theme configuration loader
│   │   ├── features.ts               # Feature flag checker
│   │   ├── routes.ts                 # Route configuration
│   │   └── utils.ts                  # Common utilities
│   │
│   ├── hooks/
│   │   ├── use-config.ts             # Access config.json
│   │   ├── use-features.ts           # Check feature flags
│   │   ├── use-theme.ts              # Theme hook
│   │   ├── use-auth.ts               # Authentication hook
│   │   ├── use-submissions.ts        # React Query: submissions
│   │   ├── use-pdfs.ts               # React Query: PDFs
│   │   ├── use-consent.ts            # React Query: consent
│   │   ├── use-deliveries.ts         # React Query: deliveries
│   │   ├── use-analytics.ts          # React Query: analytics
│   │   └── use-templates.ts          # React Query: templates
│   │
│   ├── store/                        # Zustand stores
│   │   ├── auth.ts                   # Auth state
│   │   ├── config.ts                 # Config state
│   │   ├── features.ts               # Feature flags state
│   │   └── ui.ts                     # UI state (sidebar, theme mode)
│   │
│   ├── services/                     # API service layer
│   │   ├── auth.service.ts
│   │   ├── submission.service.ts
│   │   ├── pdf.service.ts
│   │   ├── consent.service.ts
│   │   ├── email.service.ts
│   │   ├── delivery.service.ts       # Optional module
│   │   ├── calendar.service.ts       # Optional module
│   │   ├── analytics.service.ts      # Optional module
│   │   └── template.service.ts       # Optional module
│   │
│   ├── types/
│   │   ├── config.ts                 # Config.json types
│   │   ├── auth.ts
│   │   ├── submission.ts
│   │   ├── pdf.ts
│   │   ├── consent.ts
│   │   ├── email.ts
│   │   ├── delivery.ts
│   │   ├── template.ts
│   │   └── index.ts
│   │
│   ├── styles/
│   │   ├── theme.ts                  # MUI theme provider setup
│   │   ├── globals.css               # Global CSS
│   │   └── mui-overrides.ts          # MUI component overrides
│   │
│   ├── utils/                        # Utility functions
│   │   ├── date.ts
│   │   ├── format.ts
│   │   ├── validation.ts
│   │   ├── helpers.ts
│   │   └── constants.ts
│   │
│   └── middleware.ts                 # Next.js middleware (auth check)
│
├── .env.local                        # Environment variables
├── .env.example
├── next.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

### Backend Project Structure

```
vdw-dashboard-backend/
├── src/
│   ├── config/
│   │   ├── index.ts                  # Load all configurations
│   │   ├── database.ts               # Prisma client setup
│   │   ├── redis.ts                  # Redis connection (optional)
│   │   ├── email.ts                  # Email transporter config
│   │   ├── storage.ts                # S3/local storage config
│   │   ├── features.ts               # ⭐ Feature flags loader
│   │   └── logger.ts                 # Winston logger
│   │
│   ├── modules/
│   │   ├── core/                     # Core modules (always active)
│   │   │   ├── auth/
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── auth.routes.ts
│   │   │   │   ├── auth.middleware.ts
│   │   │   │   ├── auth.validation.ts
│   │   │   │   └── auth.types.ts
│   │   │   │
│   │   │   ├── submissions/
│   │   │   │   ├── submission.controller.ts
│   │   │   │   ├── submission.service.ts
│   │   │   │   ├── submission.routes.ts
│   │   │   │   ├── submission.validation.ts
│   │   │   │   └── submission.types.ts
│   │   │   │
│   │   │   ├── pdfs/
│   │   │   │   ├── pdf.controller.ts
│   │   │   │   ├── pdf.service.ts
│   │   │   │   ├── pdf.generator.ts        # PDF generation logic
│   │   │   │   ├── pdf.routes.ts
│   │   │   │   ├── pdf.validation.ts
│   │   │   │   └── pdf.types.ts
│   │   │   │
│   │   │   ├── consent/
│   │   │   │   ├── consent.controller.ts
│   │   │   │   ├── consent.service.ts
│   │   │   │   ├── consent.routes.ts
│   │   │   │   ├── consent.validation.ts
│   │   │   │   └── consent.types.ts
│   │   │   │
│   │   │   ├── emails/
│   │   │   │   ├── email.controller.ts
│   │   │   │   ├── email.service.ts
│   │   │   │   ├── email.queue.ts          # Bull queue for async emails
│   │   │   │   ├── email.routes.ts
│   │   │   │   ├── email.templates.ts      # Email template renderer
│   │   │   │   └── email.types.ts
│   │   │   │
│   │   │   └── users/
│   │   │       ├── user.controller.ts
│   │   │       ├── user.service.ts
│   │   │       ├── user.routes.ts
│   │   │       └── user.types.ts
│   │   │
│   │   └── optional/                 # Optional feature modules
│   │       ├── deliveries/
│   │       │   ├── delivery.controller.ts
│   │       │   ├── delivery.service.ts
│   │       │   ├── delivery.routes.ts
│   │       │   ├── delivery.validation.ts
│   │       │   └── delivery.types.ts
│   │       │
│   │       ├── calendar/
│   │       │   ├── calendar.controller.ts
│   │       │   ├── calendar.service.ts
│   │       │   ├── calendar.routes.ts
│   │       │   └── calendar.types.ts
│   │       │
│   │       ├── analytics/
│   │       │   ├── analytics.controller.ts
│   │       │   ├── analytics.service.ts
│   │       │   ├── analytics.routes.ts
│   │       │   └── analytics.types.ts
│   │       │
│   │       ├── templates/
│   │       │   ├── template.controller.ts
│   │       │   ├── template.service.ts
│   │       │   ├── template.routes.ts
│   │       │   └── template.types.ts
│   │       │
│   │       ├── whatsapp/
│   │       │   ├── whatsapp.controller.ts
│   │       │   ├── whatsapp.service.ts
│   │       │   ├── whatsapp.routes.ts
│   │       │   └── whatsapp.types.ts
│   │       │
│   │       ├── export/
│   │       │   ├── export.controller.ts
│   │       │   ├── export.service.ts
│   │       │   ├── export.routes.ts
│   │       │   └── export.types.ts
│   │       │
│   │       └── distance/
│   │           ├── distance.controller.ts
│   │           ├── distance.service.ts
│   │           ├── distance.routes.ts
│   │           └── distance.types.ts
│   │
│   ├── shared/
│   │   ├── middleware/
│   │   │   ├── auth.middleware.ts      # JWT verification
│   │   │   ├── feature-guard.ts        # ⭐ Check if feature enabled
│   │   │   ├── error-handler.ts        # Global error handler
│   │   │   ├── validation.ts           # Request validation
│   │   │   ├── rate-limiter.ts         # Rate limiting
│   │   │   └── logger.middleware.ts    # Request logging
│   │   │
│   │   ├── utils/
│   │   │   ├── response.ts             # Standard API responses
│   │   │   ├── errors.ts               # Custom error classes
│   │   │   ├── helpers.ts
│   │   │   └── constants.ts
│   │   │
│   │   └── types/
│   │       ├── express.d.ts            # Extended Express types
│   │       └── common.ts
│   │
│   ├── routes/
│   │   └── index.ts                    # ⭐ Main route loader with feature gates
│   │
│   ├── app.ts                          # Express app setup
│   └── server.ts                       # Server entry point
│
├── prisma/
│   ├── schema.prisma                   # Database schema
│   ├── migrations/
│   └── seed.ts                         # Seed initial data
│
├── templates/                          # Email/PDF templates
│   ├── emails/
│   │   ├── offer.html
│   │   ├── revised-offer.html
│   │   └── consent-request.html
│   └── pdfs/
│       └── quotation.html
│
├── uploads/                            # Local file uploads (if not using S3)
│   └── pdfs/
│
├── .env                                # Environment variables
├── .env.example
├── tsconfig.json
├── package.json
└── README.md
```

---

## Configuration System

### Frontend Configuration File

**Location:** `vdw-dashboard-frontend/public/config.json`

**⭐ This is the single file you edit for each client deployment**

```json
{
  "client": {
    "name": "VDW Verhuizingen",
    "slug": "vdw",
    "contactEmail": "info@vdw.nl",
    "contactPhone": "+31 6 12345678",
    "website": "https://www.vdw.nl"
  },
  "branding": {
    "logo": "/assets/logo.png",
    "logoDark": "/assets/logo-dark.png",
    "favicon": "/assets/favicon.ico",
    "appName": "VDW Dashboard",
    "colors": {
      "primary": "#1976d2",
      "secondary": "#dc004e",
      "success": "#2e7d32",
      "error": "#d32f2f",
      "warning": "#ed6c02",
      "info": "#0288d1",
      "background": "#ffffff",
      "paper": "#f5f5f5"
    },
    "typography": {
      "fontFamily": "Roboto, Arial, sans-serif",
      "fontSize": 14
    },
    "mode": "light"
  },
  "features": {
    "core": {
      "auth": true,
      "submissions": true,
      "pdfs": true,
      "consent": true,
      "emails": true
    },
    "modules": {
      "deliveries": true,
      "calendar": true,
      "analytics": true,
      "templates": true,
      "whatsapp": false,
      "export": true,
      "distance": true,
      "activityLog": false,
      "multiLanguage": true
    }
  },
  "settings": {
    "locale": "nl-NL",
    "timezone": "Europe/Amsterdam",
    "currency": "EUR",
    "dateFormat": "DD-MM-YYYY",
    "timeFormat": "HH:mm",
    "pagination": {
      "defaultPageSize": 10,
      "pageSizeOptions": [10, 25, 50, 100]
    },
    "languages": {
      "default": "nl",
      "available": ["nl", "en", "de"]
    }
  },
  "customization": {
    "dashboard": {
      "welcomeMessage": "Welkom bij VDW Dashboard",
      "showAnalytics": true,
      "defaultView": "submissions"
    },
    "forms": {
      "requiredFields": ["customerName", "email", "phone", "moveDate", "fromAddress", "toAddress"],
      "customFields": [
        {
          "name": "floor_level",
          "type": "number",
          "label": "Verdieping",
          "required": false
        },
        {
          "name": "elevator_available",
          "type": "boolean",
          "label": "Lift aanwezig?",
          "required": false
        }
      ]
    },
    "pdf": {
      "template": "default",
      "showLogo": true,
      "footerText": "VDW Verhuizingen - Uw verhuispartner",
      "includeTermsAndConditions": true
    },
    "email": {
      "fromName": "VDW Verhuizingen",
      "replyTo": "info@vdw.nl",
      "ccAdmin": false
    }
  }
}
```

### Backend Configuration (Environment Variables)

**Location:** `vdw-dashboard-backend/.env`

```bash
# Application
NODE_ENV=production
PORT=5000
API_URL=http://localhost:5000
FRONTEND_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/vdw_dashboard

# JWT Authentication
JWT_SECRET=your-super-secret-jwt-key-change-this
JWT_EXPIRES_IN=24h

# Redis (Optional - for background jobs)
REDIS_URL=redis://localhost:6379

# Email Configuration
EMAIL_PROVIDER=smtp
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password

# Email Settings
EMAIL_FROM=no-reply@vdw.nl
EMAIL_FROM_NAME=VDW Verhuizingen

# File Storage (S3 or Local)
STORAGE_TYPE=local  # 'local' or 's3'

# AWS S3 (if STORAGE_TYPE=s3)
AWS_REGION=eu-central-1
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
S3_BUCKET_NAME=vdw-dashboard-files
S3_PUBLIC_URL=https://your-bucket.s3.amazonaws.com

# Local Storage (if STORAGE_TYPE=local)
UPLOAD_DIR=./uploads

# WhatsApp (Optional - if whatsapp module enabled)
WHATSAPP_API_KEY=your-whatsapp-api-key
WHATSAPP_PHONE_NUMBER=+31612345678

# Distance Calculator API (Optional)
DISTANCE_API_KEY=your-google-maps-api-key
DISTANCE_API_PROVIDER=google  # 'google' or 'mapbox'

# Feature Flags (Optional - override defaults)
ENABLE_DELIVERIES=true
ENABLE_CALENDAR=true
ENABLE_ANALYTICS=true
ENABLE_WHATSAPP=false

# Security
BCRYPT_ROUNDS=10
RATE_LIMIT_WINDOW_MS=900000  # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info  # 'error', 'warn', 'info', 'debug'
```

---

## Feature Module System

### Feature Configuration Loader (Frontend)

**Location:** `src/lib/features.ts`

```typescript
import config from '@/../../public/config.json';

export interface FeatureConfig {
  core: {
    auth: boolean;
    submissions: boolean;
    pdfs: boolean;
    consent: boolean;
    emails: boolean;
  };
  modules: {
    deliveries: boolean;
    calendar: boolean;
    analytics: boolean;
    templates: boolean;
    whatsapp: boolean;
    export: boolean;
    distance: boolean;
    activityLog: boolean;
    multiLanguage: boolean;
  };
}

export const features: FeatureConfig = config.features;

export const isFeatureEnabled = (featureName: keyof FeatureConfig['modules']): boolean => {
  return features.modules[featureName] === true;
};

// Helper to filter routes based on enabled features
export const getEnabledRoutes = () => {
  const routes = [
    { path: '/submissions', label: 'Submissions', feature: 'core' },
    { path: '/pdfs', label: 'PDFs', feature: 'core' },
    { path: '/consent', label: 'Consent', feature: 'core' },
  ];

  // Add optional module routes
  if (isFeatureEnabled('deliveries')) {
    routes.push({ path: '/deliveries', label: 'Deliveries', feature: 'deliveries' });
  }
  if (isFeatureEnabled('calendar')) {
    routes.push({ path: '/calendar', label: 'Calendar', feature: 'calendar' });
  }
  if (isFeatureEnabled('analytics')) {
    routes.push({ path: '/analytics', label: 'Analytics', feature: 'analytics' });
  }
  if (isFeatureEnabled('templates')) {
    routes.push({ path: '/templates', label: 'Templates', feature: 'templates' });
  }

  return routes;
};
```

### useFeatures Hook (Frontend)

**Location:** `src/hooks/use-features.ts`

```typescript
import { isFeatureEnabled, FeatureConfig } from '@/lib/features';

export const useFeatures = () => {
  return {
    isEnabled: isFeatureEnabled,
    hasDeliveries: isFeatureEnabled('deliveries'),
    hasCalendar: isFeatureEnabled('calendar'),
    hasAnalytics: isFeatureEnabled('analytics'),
    hasTemplates: isFeatureEnabled('templates'),
    hasWhatsApp: isFeatureEnabled('whatsapp'),
    hasExport: isFeatureEnabled('export'),
    hasDistance: isFeatureEnabled('distance'),
    hasActivityLog: isFeatureEnabled('activityLog'),
    hasMultiLanguage: isFeatureEnabled('multiLanguage'),
  };
};
```

### Conditional Component Rendering

**Example:** `src/app/(dashboard)/layout.tsx`

```typescript
'use client';

import { Sidebar } from '@/components/core/layout/Sidebar';
import { AppBar } from '@/components/core/layout/AppBar';
import { useFeatures } from '@/hooks/use-features';

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  const features = useFeatures();

  const menuItems = [
    { label: 'Dashboard', path: '/', icon: 'DashboardIcon' },
    { label: 'Submissions', path: '/submissions', icon: 'ListIcon' },
    { label: 'PDFs', path: '/pdfs', icon: 'PictureAsPdfIcon' },
    { label: 'Consent', path: '/consent', icon: 'AssignmentIcon' },
  ];

  // Conditionally add menu items based on enabled features
  if (features.hasDeliveries) {
    menuItems.push({ label: 'Deliveries', path: '/deliveries', icon: 'LocalShippingIcon' });
  }
  if (features.hasCalendar) {
    menuItems.push({ label: 'Calendar', path: '/calendar', icon: 'CalendarTodayIcon' });
  }
  if (features.hasAnalytics) {
    menuItems.push({ label: 'Analytics', path: '/analytics', icon: 'BarChartIcon' });
  }
  if (features.hasTemplates) {
    menuItems.push({ label: 'Templates', path: '/templates', icon: 'EmailIcon' });
  }

  return (
    <div className="dashboard-layout">
      <AppBar />
      <Sidebar menuItems={menuItems} />
      <main>{children}</main>
    </div>
  );
}
```

### Feature Guard Middleware (Backend)

**Location:** `src/shared/middleware/feature-guard.ts`

```typescript
import { Request, Response, NextFunction } from 'express';
import { config } from '../../config';

export const featureGuard = (featureName: string) => {
  return (req: Request, res: Response, next: NextFunction) => {
    const isEnabled = config.features.modules[featureName];

    if (!isEnabled) {
      return res.status(403).json({
        success: false,
        error: `Feature '${featureName}' is not enabled for this deployment`,
      });
    }

    next();
  };
};
```

### Route Registration with Feature Guards (Backend)

**Location:** `src/routes/index.ts`

```typescript
import { Router } from 'express';
import { config } from '../config';
import { featureGuard } from '../shared/middleware/feature-guard';

// Core routes (always enabled)
import authRoutes from '../modules/core/auth/auth.routes';
import submissionRoutes from '../modules/core/submissions/submission.routes';
import pdfRoutes from '../modules/core/pdfs/pdf.routes';
import consentRoutes from '../modules/core/consent/consent.routes';
import emailRoutes from '../modules/core/emails/email.routes';
import userRoutes from '../modules/core/users/user.routes';

// Optional module routes
import deliveryRoutes from '../modules/optional/deliveries/delivery.routes';
import calendarRoutes from '../modules/optional/calendar/calendar.routes';
import analyticsRoutes from '../modules/optional/analytics/analytics.routes';
import templateRoutes from '../modules/optional/templates/template.routes';
import whatsappRoutes from '../modules/optional/whatsapp/whatsapp.routes';
import exportRoutes from '../modules/optional/export/export.routes';
import distanceRoutes from '../modules/optional/distance/distance.routes';

const router = Router();

// Core routes (no feature guard)
router.use('/auth', authRoutes);
router.use('/submissions', submissionRoutes);
router.use('/pdfs', pdfRoutes);
router.use('/consent', consentRoutes);
router.use('/emails', emailRoutes);
router.use('/users', userRoutes);

// Optional module routes (with feature guards)
if (config.features.modules.deliveries) {
  router.use('/deliveries', featureGuard('deliveries'), deliveryRoutes);
}
if (config.features.modules.calendar) {
  router.use('/calendar', featureGuard('calendar'), calendarRoutes);
}
if (config.features.modules.analytics) {
  router.use('/analytics', featureGuard('analytics'), analyticsRoutes);
}
if (config.features.modules.templates) {
  router.use('/templates', featureGuard('templates'), templateRoutes);
}
if (config.features.modules.whatsapp) {
  router.use('/whatsapp', featureGuard('whatsapp'), whatsappRoutes);
}
if (config.features.modules.export) {
  router.use('/export', featureGuard('export'), exportRoutes);
}
if (config.features.modules.distance) {
  router.use('/distance', featureGuard('distance'), distanceRoutes);
}

export default router;
```

---

## MUI Theming System

### Theme Configuration (Dynamic)

**Location:** `src/styles/theme.ts`

```typescript
import { createTheme, ThemeOptions } from '@mui/material/styles';
import config from '@/../../public/config.json';

// Load colors from config.json
const brandingColors = config.branding.colors;

export const getTheme = (mode: 'light' | 'dark' = 'light') => {
  const themeOptions: ThemeOptions = {
    palette: {
      mode,
      primary: {
        main: brandingColors.primary,
      },
      secondary: {
        main: brandingColors.secondary,
      },
      success: {
        main: brandingColors.success,
      },
      error: {
        main: brandingColors.error,
      },
      warning: {
        main: brandingColors.warning,
      },
      info: {
        main: brandingColors.info,
      },
      background: {
        default: mode === 'light' ? brandingColors.background : '#121212',
        paper: mode === 'light' ? brandingColors.paper : '#1e1e1e',
      },
    },
    typography: {
      fontFamily: config.branding.typography.fontFamily,
      fontSize: config.branding.typography.fontSize,
      h1: {
        fontWeight: 600,
      },
      h2: {
        fontWeight: 600,
      },
      h3: {
        fontWeight: 600,
      },
      h4: {
        fontWeight: 600,
      },
      h5: {
        fontWeight: 600,
      },
      h6: {
        fontWeight: 600,
      },
    },
    shape: {
      borderRadius: 8,
    },
    components: {
      MuiButton: {
        styleOverrides: {
          root: {
            textTransform: 'none',
            fontWeight: 500,
          },
        },
      },
      MuiCard: {
        styleOverrides: {
          root: {
            boxShadow: '0 2px 8px rgba(0,0,0,0.1)',
          },
        },
      },
    },
  };

  return createTheme(themeOptions);
};
```

### Theme Provider Setup

**Location:** `src/app/layout.tsx`

```typescript
'use client';

import { ThemeProvider } from '@mui/material/styles';
import CssBaseline from '@mui/material/CssBaseline';
import { getTheme } from '@/styles/theme';
import { useState, useEffect } from 'react';
import config from '@/../../public/config.json';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState(getTheme(config.branding.mode || 'light'));

  return (
    <html lang={config.settings.locale || 'en'}>
      <head>
        <link rel="icon" href={config.branding.favicon} />
        <title>{config.branding.appName}</title>
      </head>
      <body>
        <ThemeProvider theme={theme}>
          <CssBaseline />
          {children}
        </ThemeProvider>
      </body>
    </html>
  );
}
```

---

## Database Schema (Simplified)

**Location:** `vdw-dashboard-backend/prisma/schema.prisma`

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

// ===========================================
// USERS & AUTHENTICATION
// ===========================================

model User {
  id            String   @id @default(cuid())
  email         String   @unique
  passwordHash  String
  role          String   @default("USER") // USER, ADMIN
  firstName     String?
  lastName      String?
  isActive      Boolean  @default(true)

  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  @@map("users")
}

// ===========================================
// FORM SUBMISSIONS
// ===========================================

model FormSubmission {
  id              String   @id @default(cuid())

  // Customer Info
  customerName    String
  email           String
  phone           String

  // Move Details
  moveType        String   // "Residential", "Commercial"
  serviceType     String   // "Full Service", "Self Pack"
  moveDate        DateTime?
  fromAddress     String
  toAddress       String
  distance        Float?

  // Custom Fields (flexible JSON for client-specific fields)
  customFields    Json     @default("{}")

  // Status
  status          String   @default("NEW") // NEW, QUOTED, ACCEPTED, REJECTED, COMPLETED

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  pdfs            GeneratedPDF[]
  consent         ConsentResponse?
  emailLogs       EmailLog[]

  @@map("form_submissions")
}

// ===========================================
// GENERATED PDFs
// ===========================================

model GeneratedPDF {
  id              String   @id @default(cuid())
  submissionId    String

  offerNumber     String   @unique
  offerDate       DateTime @default(now())

  // Pricing
  subtotal        Float
  vat             Float
  total           Float

  // PDF Details
  pdfUrl          String   // File path or S3 URL
  htmlContent     String   @db.Text

  // Status
  status          String   @default("DRAFT") // DRAFT, SENT, ACCEPTED, REJECTED

  // Timestamps
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  submission      FormSubmission @relation(fields: [submissionId], references: [id], onDelete: Cascade)
  consent         ConsentResponse?

  @@map("generated_pdfs")
}

// ===========================================
// CONSENT RESPONSES
// ===========================================

model ConsentResponse {
  id              String   @id @default(cuid())
  submissionId    String   @unique
  pdfId           String?  @unique

  token           String   @unique

  // Consent Details
  accepted        Boolean?
  rejectionReason String?  @db.Text
  signature       String?  @db.Text // Base64 signature

  // Delivery Details (optional - if deliveries module enabled)
  boxDeliveryDate DateTime?
  boxPickupDate   DateTime?
  deliveryStatus  String   @default("PENDING")

  // Tracking
  ipAddress       String?
  userAgent       String?

  // Timestamps
  respondedAt     DateTime?
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  // Relations
  submission      FormSubmission @relation(fields: [submissionId], references: [id], onDelete: Cascade)
  pdf             GeneratedPDF?  @relation(fields: [pdfId], references: [id], onDelete: SetNull)

  @@map("consent_responses")
}

// ===========================================
// EMAIL SYSTEM
// ===========================================

model EmailTemplate {
  id              String   @id @default(cuid())

  name            String   // "offer_email", "revised_offer", etc.
  language        String   @default("nl") // nl, en, de, fr, es
  subject         String
  htmlContent     String   @db.Text
  textContent     String?  @db.Text

  // Template Variables
  variables       Json     @default("[]")

  isDefault       Boolean  @default(false)

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([name, language])
  @@map("email_templates")
}

model EmailLog {
  id              String   @id @default(cuid())
  submissionId    String?

  to              String
  from            String
  subject         String

  status          String   // SENT, DELIVERED, OPENED, CLICKED, BOUNCED, FAILED

  // Tracking
  sentAt          DateTime @default(now())
  deliveredAt     DateTime?
  openedAt        DateTime?
  clickedAt       DateTime?

  // Error handling
  error           String?  @db.Text

  submission      FormSubmission? @relation(fields: [submissionId], references: [id], onDelete: SetNull)

  @@map("email_logs")
}

// ===========================================
// WHATSAPP TEMPLATES (Optional Module)
// ===========================================

model WhatsAppTemplate {
  id              String   @id @default(cuid())

  name            String
  language        String   @default("nl")
  content         String   @db.Text

  variables       Json     @default("[]")

  isDefault       Boolean  @default(false)

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([name, language])
  @@map("whatsapp_templates")
}
```

---

## Deployment Workflow

### For Each New Client Deployment

#### Step 1: Clone Repository
```bash
# Clone frontend
git clone https://github.com/your-org/vdw-dashboard-frontend.git client-name-frontend
cd client-name-frontend

# Clone backend
git clone https://github.com/your-org/vdw-dashboard-backend.git client-name-backend
cd client-name-backend
```

#### Step 2: Configure Frontend

**Edit:** `public/config.json`

```json
{
  "client": {
    "name": "Client Name Moving Company",
    "slug": "client-slug",
    ...
  },
  "branding": {
    "logo": "/assets/logo.png",
    "colors": {
      "primary": "#FF5733",  // Change to client's brand color
      ...
    }
  },
  "features": {
    "modules": {
      "deliveries": true,      // Enable/disable as needed
      "calendar": false,
      "whatsapp": true,
      ...
    }
  }
}
```

**Replace Assets:**
- Add client logo to `public/assets/logo.png`
- Add favicon to `public/assets/favicon.ico`

**Update `.env.local`:**
```bash
NEXT_PUBLIC_API_URL=https://api.client-domain.com
```

#### Step 3: Configure Backend

**Update `.env`:**
```bash
DATABASE_URL=postgresql://user:pass@host:5432/client_db
JWT_SECRET=generate-new-secret-for-this-client
EMAIL_FROM=no-reply@client-domain.com
SMTP_USER=client-email@gmail.com
SMTP_PASS=client-password

# Enable/disable features
ENABLE_DELIVERIES=true
ENABLE_WHATSAPP=true
ENABLE_CALENDAR=false
```

#### Step 4: Database Setup
```bash
cd client-name-backend

# Run migrations
npx prisma migrate deploy

# Seed initial data (admin user, etc.)
npx prisma db seed
```

#### Step 5: Build & Deploy

**Frontend:**
```bash
cd client-name-frontend

# Install dependencies
npm install

# Build
npm run build

# Deploy to Vercel/Netlify/AWS
vercel deploy --prod
# or
npm run deploy
```

**Backend:**
```bash
cd client-name-backend

# Install dependencies
npm install

# Build
npm run build

# Deploy to VPS/Heroku/AWS
pm2 start dist/server.js --name client-backend
# or
npm run deploy
```

#### Step 6: Configure Domain
- Point `app.client-domain.com` → Frontend deployment
- Point `api.client-domain.com` → Backend deployment

---

## Folder Structure Summary

```
Client Deployment/
├── vdw-dashboard-frontend/          # Next.js Frontend (standalone)
│   ├── public/
│   │   ├── config.json              # ⭐ EDIT THIS FOR EACH CLIENT
│   │   └── assets/                  # ⭐ REPLACE LOGO & FAVICON
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   ├── lib/
│   │   ├── hooks/
│   │   ├── styles/
│   │   └── types/
│   ├── .env.local                   # ⭐ EDIT API URL
│   └── package.json
│
└── vdw-dashboard-backend/           # Express.js Backend (standalone)
    ├── src/
    │   ├── config/
    │   ├── modules/
    │   │   ├── core/
    │   │   └── optional/
    │   ├── shared/
    │   ├── routes/
    │   └── server.ts
    ├── prisma/
    │   └── schema.prisma
    ├── .env                         # ⭐ EDIT FOR EACH CLIENT
    └── package.json
```

---

## Key Features of This Architecture

✅ **Standalone Projects** - Frontend and backend are completely separate
✅ **Single Config File** - Edit `public/config.json` for branding & features
✅ **MUI Theming** - Dynamic theme from config.json
✅ **Feature Flags** - Enable/disable modules easily
✅ **One Client Per Deployment** - Simple, isolated deployments
✅ **Easy Customization** - Change logo, colors, features in minutes
✅ **Type-Safe** - Full TypeScript across both projects
✅ **Modular Code** - Features are isolated but always in codebase
✅ **No Complex Multi-Tenancy** - Simpler database schema
✅ **Quick Deployment** - Clone, configure, deploy

---

## Deployment Checklist

**For Each New Client:**

- [ ] Clone frontend & backend repositories
- [ ] Edit `public/config.json` (branding, features, settings)
- [ ] Replace logo and favicon in `public/assets/`
- [ ] Update frontend `.env.local` (API URL)
- [ ] Update backend `.env` (database, email, secrets)
- [ ] Run database migrations
- [ ] Seed initial admin user
- [ ] Build frontend (`npm run build`)
- [ ] Build backend (`npm run build`)
- [ ] Deploy frontend to hosting
- [ ] Deploy backend to server
- [ ] Configure DNS (app & api subdomains)
- [ ] Test all enabled features
- [ ] Handover to client

---

**Questions or ready to start implementation?**
