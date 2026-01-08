# VDW Dashboard - Module Dependencies & Interactions

## Table of Contents
1. [Module Hierarchy Overview](#module-hierarchy-overview)
2. [Dependency Rules](#dependency-rules)
3. [Module Interaction Patterns](#module-interaction-patterns)
4. [Data Flow Diagrams](#data-flow-diagrams)
5. [Dependency Handling Scenarios](#dependency-handling-scenarios)
6. [Module Initialization Order](#module-initialization-order)
7. [Frontend Component Dependencies](#frontend-component-dependencies)
8. [Backend Service Dependencies](#backend-service-dependencies)
9. [Edge Cases & Solutions](#edge-cases--solutions)

---

## Module Hierarchy Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        VDW DASHBOARD SYSTEM                          │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                ┌─────────────────┴─────────────────┐
                │                                   │
                ▼                                   ▼
    ┌───────────────────────┐         ┌───────────────────────┐
    │    CORE MODULES       │         │  OPTIONAL MODULES     │
    │   (Always Active)     │         │  (Feature-Gated)      │
    └───────────────────────┘         └───────────────────────┘
                │                                   │
    ┌───────────┼───────────┬───────────┐         │
    │           │           │           │         │
    ▼           ▼           ▼           ▼         ▼
┌──────┐  ┌──────────┐ ┌──────┐  ┌─────────┐ ┌─────────────────┐
│ Auth │  │Submission│ │ PDFs │  │ Consent │ │ Optional Modules│
└──────┘  └──────────┘ └──────┘  └─────────┘ └─────────────────┘
    │           │          │           │              │
    │           │          │           │              │
    └───────────┴──────────┴───────────┴──────────────┘
                        │
                        ▼
            ┌───────────────────────┐
            │   SHARED UTILITIES    │
            │  - Database (Prisma)  │
            │  - Email Service      │
            │  - File Storage       │
            │  - Logger             │
            │  - Validators         │
            └───────────────────────┘
```

---

## Dependency Rules

### Rule 1: Core Module Independence
**Core modules MUST NOT depend on optional modules**

```
✅ ALLOWED:
Core Module ──→ Shared Utility
Core Module ──→ Core Module

❌ FORBIDDEN:
Core Module ──x──→ Optional Module
```

**Why?** Core modules must always work regardless of which optional modules are enabled.

### Rule 2: Optional Module Dependencies
**Optional modules CAN depend on:**
- Core modules (always available)
- Shared utilities (always available)
- Other optional modules (with fallback handling)

```
✅ ALLOWED:
Optional Module ──→ Core Module
Optional Module ──→ Shared Utility
Optional Module ──?→ Optional Module (with guard)

❌ FORBIDDEN:
Optional Module ──→ Optional Module (without check)
```

### Rule 3: Shared Utility Usage
**All modules can access shared utilities freely**

```
Core Module     ──┐
                  ├──→ Shared Utilities
Optional Module ──┘
```

---

## Module Interaction Patterns

### Pattern 1: Core Module Interaction

```
┌──────────────────────────────────────────────────────────────┐
│                    CORE MODULE CHAIN                          │
└──────────────────────────────────────────────────────────────┘

User Request
     │
     ▼
┌─────────┐
│  Auth   │ ──→ Validates JWT Token
└─────────┘
     │
     ▼
┌──────────────┐
│ Submissions  │ ──→ Creates/Updates submission
└──────────────┘
     │
     ▼
┌──────────────┐
│     PDFs     │ ──→ Generates PDF from submission
└──────────────┘
     │
     ▼
┌──────────────┐
│   Consent    │ ──→ Creates consent request
└──────────────┘
     │
     ▼
┌──────────────┐
│    Email     │ ──→ Sends consent request email
└──────────────┘
     │
     ▼
Response to User
```

### Pattern 2: Optional Module Integration

```
┌──────────────────────────────────────────────────────────────┐
│              OPTIONAL MODULE WITH CORE DEPENDENCY             │
└──────────────────────────────────────────────────────────────┘

User Request (Delivery Tracking)
     │
     ▼
┌─────────┐
│  Auth   │ ──→ [CORE] Validates user
└─────────┘
     │
     ▼
┌────────────────┐
│   Deliveries   │ ──→ [OPTIONAL] Checks if enabled
└────────────────┘
     │
     ├──→ Links to Submission (CORE)
     ├──→ Links to Consent (CORE)
     └──→ Updates delivery status
     │
     ▼
Response to User
```

### Pattern 3: Optional Module Cross-Dependency

```
┌──────────────────────────────────────────────────────────────┐
│         OPTIONAL MODULE DEPENDING ON ANOTHER OPTIONAL         │
└──────────────────────────────────────────────────────────────┘

User Request (Export with Analytics)
     │
     ▼
┌────────────┐
│   Export   │ ──→ [OPTIONAL] Check if enabled
└────────────┘
     │
     ▼
   Check if Analytics enabled?
     │
     ├──→ YES: Include analytics data in export
     │          ┌──────────────┐
     │          │  Analytics   │
     │          └──────────────┘
     │
     └──→ NO: Export without analytics (fallback)
     │
     ▼
   Export completes with available data
```

---

## Data Flow Diagrams

### Flow 1: Complete Submission → PDF → Consent → Delivery

```
┌─────────────────────────────────────────────────────────────────┐
│                    COMPLETE WORKFLOW                             │
└─────────────────────────────────────────────────────────────────┘

Frontend                Backend                   Database
    │                       │                          │
    │ POST /submissions     │                          │
    ├──────────────────────→│                          │
    │                       │ Create Submission        │
    │                       ├─────────────────────────→│
    │                       │                          │
    │                       │ ← Submission ID          │
    │                       │◄─────────────────────────│
    │                       │                          │
    │                       │ Generate PDF             │
    │                       │ (PDFs Module)            │
    │                       ├─────────────────────────→│
    │                       │                          │
    │                       │ Create Consent Token     │
    │                       │ (Consent Module)         │
    │                       ├─────────────────────────→│
    │                       │                          │
    │                       │ IF deliveries enabled:   │
    │                       │   Create Delivery Record │
    │                       ├─────────────────────────→│
    │                       │                          │
    │                       │ Send Email with Link     │
    │                       │ (Email Module)           │
    │                       │                          │
    │ ← Response            │                          │
    │◄──────────────────────│                          │
    │                       │                          │
```

### Flow 2: Consent Submission with Optional Deliveries

```
┌─────────────────────────────────────────────────────────────────┐
│            CONSENT WITH CONDITIONAL DELIVERY                     │
└─────────────────────────────────────────────────────────────────┘

Customer                  Backend                  Decision
   │                         │                         │
   │ GET /consent/:token     │                         │
   ├────────────────────────→│                         │
   │                         │                         │
   │                         │ Validate Token          │
   │                         │ (Consent Module)        │
   │                         │                         │
   │                         │ Load Submission         │
   │                         │                         │
   │                         │ Check: deliveries?      │
   │                         ├────────────────────────→│
   │                         │                         │
   │                         │ ┌─────────────────────┐ │
   │                         │ │ IF enabled:         │ │
   │                         │ │   Show date pickers │ │
   │                         │ │ ELSE:               │ │
   │                         │ │   Hide dates        │ │
   │                         │ └─────────────────────┘ │
   │                         │                         │
   │ ← HTML Form             │                         │
   │◄────────────────────────│                         │
   │                         │                         │
   │ POST /consent/:token    │                         │
   ├────────────────────────→│                         │
   │                         │                         │
   │                         │ Save Consent            │
   │                         │                         │
   │                         │ IF deliveries enabled   │
   │                         │   AND dates provided:   │
   │                         │     Update Delivery     │
   │                         │                         │
   │                         │ Update Submission       │
   │                         │ Status                  │
   │                         │                         │
   │ ← Success Response      │                         │
   │◄────────────────────────│                         │
   │                         │                         │
```

### Flow 3: Analytics Aggregation from Multiple Modules

```
┌─────────────────────────────────────────────────────────────────┐
│              ANALYTICS CROSS-MODULE DATA FETCH                   │
└─────────────────────────────────────────────────────────────────┘

Frontend          Analytics Module       Core Modules
   │                     │                      │
   │ GET /analytics      │                      │
   ├────────────────────→│                      │
   │                     │                      │
   │                     │ Query Submissions    │
   │                     ├─────────────────────→│
   │                     │ ← Submission Stats   │
   │                     │◄─────────────────────│
   │                     │                      │
   │                     │ Query PDFs           │
   │                     ├─────────────────────→│
   │                     │ ← PDF Stats          │
   │                     │◄─────────────────────│
   │                     │                      │
   │                     │ Query Consents       │
   │                     ├─────────────────────→│
   │                     │ ← Consent Stats      │
   │                     │◄─────────────────────│
   │                     │                      │
   │                     │ Check: deliveries?   │
   │                     │   YES: Query         │
   │                     │   NO: Skip           │
   │                     │                      │
   │                     │ Check: calendar?     │
   │                     │   YES: Query         │
   │                     │   NO: Skip           │
   │                     │                      │
   │                     │ Aggregate Data       │
   │                     │                      │
   │ ← Dashboard Stats   │                      │
   │◄────────────────────│                      │
   │                     │                      │
```

---

## Dependency Handling Scenarios

### Scenario 1: Analytics wants Delivery data, but Deliveries is disabled

**Problem:**
```typescript
// ❌ BAD: Direct dependency without check
async function getAnalytics() {
  const submissions = await submissionService.getAll();
  const deliveries = await deliveryService.getAll(); // ERROR if disabled!
  return { submissions, deliveries };
}
```

**Solution:**
```typescript
// ✅ GOOD: Check feature flag before accessing
import { isFeatureEnabled } from '@/config/features';

async function getAnalytics() {
  const submissions = await submissionService.getAll();

  let deliveries = [];
  if (isFeatureEnabled('deliveries')) {
    const deliveryService = await import('@/modules/optional/deliveries/delivery.service');
    deliveries = await deliveryService.getAll();
  }

  return { submissions, deliveries };
}
```

### Scenario 2: Export depends on multiple optional modules

**Problem:** Export module wants to export data from Templates, Analytics, and Deliveries

**Solution: Graceful Degradation**
```typescript
// Backend: export.service.ts
export class ExportService {
  async exportData(options: ExportOptions) {
    const data: any = {
      // Core data (always available)
      submissions: await this.submissionService.getAll(),
      pdfs: await this.pdfService.getAll(),
      consents: await this.consentService.getAll(),
    };

    // Optional: Add deliveries if enabled
    if (config.features.modules.deliveries) {
      data.deliveries = await this.deliveryService.getAll();
    }

    // Optional: Add templates if enabled
    if (config.features.modules.templates) {
      data.emailTemplates = await this.templateService.getAll();
    }

    // Optional: Add analytics if enabled and requested
    if (config.features.modules.analytics && options.includeAnalytics) {
      data.analytics = await this.analyticsService.getStats();
    }

    return this.formatExport(data, options.format);
  }
}
```

### Scenario 3: Calendar wants to show Deliveries on timeline

**Problem:** Calendar module wants to display delivery dates, but deliveries might be disabled

**Solution: Optional Enhancement**
```typescript
// Frontend: CalendarView.tsx
export function CalendarView() {
  const { hasDeliveries } = useFeatures();
  const { data: submissions } = useSubmissions();
  const { data: deliveries } = useDeliveries({ enabled: hasDeliveries });

  const events = useMemo(() => {
    const submissionEvents = submissions.map(s => ({
      title: `Move: ${s.customerName}`,
      date: s.moveDate,
      type: 'submission'
    }));

    // Only add delivery events if module is enabled
    const deliveryEvents = hasDeliveries && deliveries
      ? deliveries.map(d => ({
          title: `Delivery: ${d.type}`,
          date: d.deliveryDate,
          type: 'delivery'
        }))
      : [];

    return [...submissionEvents, ...deliveryEvents];
  }, [submissions, deliveries, hasDeliveries]);

  return <Calendar events={events} />;
}
```

### Scenario 4: Templates module wants WhatsApp templates

**Problem:** Templates UI should show WhatsApp tab only if WhatsApp is enabled

**Solution: Conditional Tab Rendering**
```typescript
// Frontend: templates/page.tsx
export default function TemplatesPage() {
  const { hasWhatsApp } = useFeatures();
  const [activeTab, setActiveTab] = useState('email');

  const tabs = [
    { id: 'email', label: 'Email Templates', component: EmailTemplates },
  ];

  if (hasWhatsApp) {
    tabs.push({
      id: 'whatsapp',
      label: 'WhatsApp Templates',
      component: WhatsAppTemplates
    });
  }

  return (
    <div>
      <Tabs value={activeTab} onChange={setActiveTab}>
        {tabs.map(tab => (
          <Tab key={tab.id} label={tab.label} value={tab.id} />
        ))}
      </Tabs>
      {tabs.find(t => t.id === activeTab)?.component}
    </div>
  );
}
```

---

## Module Initialization Order

### Backend Initialization Sequence

```
┌─────────────────────────────────────────────────────────────────┐
│                 BACKEND STARTUP SEQUENCE                         │
└─────────────────────────────────────────────────────────────────┘

1. Load Environment Variables (.env)
   │
   ▼
2. Initialize Logger (Winston)
   │
   ▼
3. Initialize Database (Prisma)
   │
   ▼
4. Initialize Redis (if enabled)
   │
   ▼
5. Initialize Email Service (Nodemailer)
   │
   ▼
6. Initialize Storage (S3 or Local)
   │
   ▼
7. Load Feature Configuration
   │
   ▼
8. Register Core Middleware
   │  ├─ CORS
   │  ├─ Body Parser
   │  ├─ Auth Middleware
   │  └─ Logger Middleware
   │
   ▼
9. Register Core Routes (always)
   │  ├─ /auth
   │  ├─ /submissions
   │  ├─ /pdfs
   │  ├─ /consent
   │  ├─ /emails
   │  └─ /users
   │
   ▼
10. Register Optional Routes (conditionally)
    │  ├─ IF deliveries: /deliveries
    │  ├─ IF calendar: /calendar
    │  ├─ IF analytics: /analytics
    │  ├─ IF templates: /templates
    │  ├─ IF whatsapp: /whatsapp
    │  ├─ IF export: /export
    │  └─ IF distance: /distance
    │
    ▼
11. Register Error Handler (must be last)
    │
    ▼
12. Start Server (listen on PORT)
```

**Code Implementation:**
```typescript
// src/server.ts
async function bootstrap() {
  // 1-6: Initialize infrastructure
  await initializeDatabase();
  await initializeRedis();
  await initializeEmail();
  await initializeStorage();

  // 7: Load features
  const features = loadFeatures();

  // 8: Create Express app
  const app = express();

  // 9: Core middleware
  app.use(cors());
  app.use(express.json());
  app.use(authMiddleware);
  app.use(loggerMiddleware);

  // 10: Core routes
  app.use('/api/auth', authRoutes);
  app.use('/api/submissions', submissionRoutes);
  app.use('/api/pdfs', pdfRoutes);
  app.use('/api/consent', consentRoutes);
  app.use('/api/emails', emailRoutes);

  // 11: Optional routes
  if (features.modules.deliveries) {
    app.use('/api/deliveries', featureGuard('deliveries'), deliveryRoutes);
  }
  if (features.modules.analytics) {
    app.use('/api/analytics', featureGuard('analytics'), analyticsRoutes);
  }
  // ... other optional routes

  // 12: Error handler (must be last)
  app.use(errorHandler);

  // 13: Start server
  app.listen(PORT, () => {
    logger.info(`Server started on port ${PORT}`);
    logger.info(`Enabled modules: ${Object.keys(features.modules).filter(k => features.modules[k])}`);
  });
}
```

### Frontend Initialization Sequence

```
┌─────────────────────────────────────────────────────────────────┐
│                 FRONTEND STARTUP SEQUENCE                        │
└─────────────────────────────────────────────────────────────────┘

1. Next.js App Loads
   │
   ▼
2. Root Layout Loads
   │  ├─ Fetch config.json
   │  ├─ Initialize MUI Theme
   │  └─ Setup Zustand Stores
   │
   ▼
3. Config Store Initialized
   │  ├─ Branding settings
   │  ├─ Feature flags
   │  └─ Client settings
   │
   ▼
4. React Query Provider Setup
   │
   ▼
5. Auth Check (Middleware)
   │  ├─ Public routes: Allow
   │  └─ Protected routes: Verify JWT
   │
   ▼
6. Dashboard Layout Loads
   │  ├─ Read feature flags
   │  ├─ Build menu items (conditional)
   │  └─ Render sidebar
   │
   ▼
7. Page Component Loads
   │  ├─ Core pages: Always render
   │  └─ Optional pages: Check feature flag
   │
   ▼
8. Data Fetching (React Query)
   │  ├─ Core: submissions, pdfs, consent
   │  └─ Optional: deliveries, analytics (if enabled)
   │
   ▼
9. UI Renders
```

---

## Frontend Component Dependencies

### Component Dependency Graph

```
┌─────────────────────────────────────────────────────────────────┐
│              FRONTEND COMPONENT HIERARCHY                        │
└─────────────────────────────────────────────────────────────────┘

App Layout (Root)
│
├─ Theme Provider [reads config.json]
│  │
│  └─ MUI Theme [dynamic colors from config]
│
├─ Zustand Stores
│  ├─ Auth Store [core]
│  ├─ Config Store [core]
│  └─ UI Store [core]
│
├─ React Query Provider
│  │
│  └─ API Clients
│     ├─ Submission Service [core]
│     ├─ PDF Service [core]
│     ├─ Consent Service [core]
│     ├─ Delivery Service [optional]
│     ├─ Analytics Service [optional]
│     └─ Template Service [optional]
│
└─ Router (Next.js App Router)
   │
   ├─ Public Routes
   │  ├─ /consent/:token [core]
   │  └─ /pdf/:id [core]
   │
   └─ Protected Routes (Dashboard)
      │
      ├─ Dashboard Layout
      │  ├─ AppBar [core]
      │  ├─ Sidebar [core, reads features]
      │  └─ Main Content Area
      │
      ├─ Core Pages (Always Available)
      │  ├─ /submissions
      │  │  └─ SubmissionTable
      │  │     ├─ DataTable [shared]
      │  │     ├─ FilterPanel [shared]
      │  │     └─ SubmissionActions
      │  │
      │  ├─ /pdfs
      │  │  └─ PDFTable
      │  │     ├─ DataTable [shared]
      │  │     └─ PDFViewer
      │  │
      │  └─ /consent
      │     └─ ConsentTable
      │        └─ ConsentStatus
      │
      └─ Optional Pages (Feature-Gated)
         │
         ├─ /deliveries [if enabled]
         │  └─ DeliveryTable
         │     ├─ Links to Submissions ──→ [core dependency]
         │     └─ Links to Consent ──→ [core dependency]
         │
         ├─ /calendar [if enabled]
         │  └─ CalendarView
         │     ├─ Shows Submissions ──→ [core dependency]
         │     └─ Shows Deliveries? ──→ [optional dependency]
         │
         ├─ /analytics [if enabled]
         │  └─ AnalyticsDashboard
         │     ├─ Submission Stats ──→ [core dependency]
         │     ├─ PDF Stats ──→ [core dependency]
         │     ├─ Delivery Stats? ──→ [optional dependency]
         │     └─ Calendar Stats? ──→ [optional dependency]
         │
         └─ /templates [if enabled]
            └─ TemplateEditor
               ├─ Email Templates ──→ [core]
               └─ WhatsApp Templates? ──→ [optional dependency]
```

---

## Backend Service Dependencies

### Service Dependency Graph

```
┌─────────────────────────────────────────────────────────────────┐
│               BACKEND SERVICE DEPENDENCIES                       │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────┐
│  SHARED SERVICES    │
│  (Infrastructure)   │
└─────────────────────┘
   ├─ Database (Prisma)
   ├─ Logger (Winston)
   ├─ Email (Nodemailer)
   ├─ Storage (S3/Local)
   └─ Queue (Bull/Redis)
         ▲ ▲ ▲ ▲
         │ │ │ │
    ┌────┴─┴─┴─┴────┐
    │                │
    ▼                ▼
┌──────────┐   ┌────────────────┐
│   CORE   │   │    OPTIONAL    │
│ SERVICES │   │    SERVICES    │
└──────────┘   └────────────────┘

CORE SERVICES:

AuthService
  ├─ Uses: Database
  ├─ Uses: Logger
  └─ Used by: ALL services (for auth)

SubmissionService
  ├─ Uses: Database
  ├─ Uses: Logger
  ├─ Used by: PDFService
  ├─ Used by: ConsentService
  └─ Used by: DeliveryService [optional]

PDFService
  ├─ Uses: Database
  ├─ Uses: Storage
  ├─ Uses: SubmissionService ──→ [core dependency]
  └─ Used by: ConsentService

ConsentService
  ├─ Uses: Database
  ├─ Uses: EmailService
  ├─ Uses: SubmissionService ──→ [core dependency]
  ├─ Uses: PDFService ──→ [core dependency]
  └─ May update: DeliveryService [if enabled]

EmailService
  ├─ Uses: Email (Nodemailer)
  ├─ Uses: Queue (for async sending)
  ├─ Uses: TemplateService [if enabled]
  └─ Used by: ConsentService, SubmissionService

OPTIONAL SERVICES:

DeliveryService [depends on core]
  ├─ Uses: Database
  ├─ Uses: Logger
  ├─ Reads: SubmissionService ──→ [core dependency]
  └─ Reads: ConsentService ──→ [core dependency]

CalendarService [depends on core + optional]
  ├─ Uses: Database
  ├─ Reads: SubmissionService ──→ [core dependency]
  └─ Reads: DeliveryService? ──→ [optional dependency]

AnalyticsService [depends on all]
  ├─ Uses: Database
  ├─ Reads: SubmissionService ──→ [core dependency]
  ├─ Reads: PDFService ──→ [core dependency]
  ├─ Reads: ConsentService ──→ [core dependency]
  ├─ Reads: DeliveryService? ──→ [optional dependency]
  └─ Reads: CalendarService? ──→ [optional dependency]

TemplateService [standalone optional]
  ├─ Uses: Database
  └─ Used by: EmailService

WhatsAppService [standalone optional]
  ├─ Uses: Database
  ├─ Uses: External WhatsApp API
  └─ May use: TemplateService [if both enabled]

ExportService [depends on all]
  ├─ Uses: Database
  ├─ Reads: ALL core services ──→ [core dependencies]
  └─ Reads: ALL optional services? ──→ [optional dependencies]

DistanceService [standalone optional]
  ├─ Uses: External Maps API
  └─ Used by: SubmissionService (optional enhancement)
```

### Service Interaction Example

```
┌─────────────────────────────────────────────────────────────────┐
│          CREATE SUBMISSION WITH ALL FEATURES FLOW                │
└─────────────────────────────────────────────────────────────────┘

SubmissionController.create()
   │
   ├─→ DistanceService.calculate() [if enabled]
   │   └─→ Calculate distance between addresses
   │
   ├─→ SubmissionService.create()
   │   └─→ Save to Database
   │
   ├─→ PDFService.generate()
   │   ├─→ Read SubmissionService data
   │   └─→ Save PDF to Storage
   │
   ├─→ ConsentService.createRequest()
   │   ├─→ Link to Submission
   │   ├─→ Link to PDF
   │   ├─→ Generate token
   │   └─→ Save to Database
   │
   ├─→ DeliveryService.create() [if enabled]
   │   ├─→ Link to Submission
   │   └─→ Create delivery record
   │
   ├─→ CalendarService.addEvent() [if enabled]
   │   └─→ Add move date to calendar
   │
   └─→ EmailService.sendConsentRequest()
       ├─→ TemplateService.render() [if enabled]
       ├─→ Queue email (Bull)
       └─→ Send via Nodemailer
```

---

## Edge Cases & Solutions

### Edge Case 1: User enables Export, but no optional modules

**Scenario:**
```json
{
  "features": {
    "modules": {
      "export": true,
      "deliveries": false,
      "calendar": false,
      "analytics": false
    }
  }
}
```

**Solution:** Export service gracefully handles missing data
```typescript
async function exportData() {
  const data = {
    // Core data always available
    submissions: await getSubmissions(),
    pdfs: await getPDFs(),
    consents: await getConsents(),

    // Optional data marked as not available
    deliveries: null,
    analytics: null,
    calendar: null
  };

  return formatExport(data);
}
```

### Edge Case 2: Analytics enabled but dependencies disabled

**Scenario:** Analytics is ON, but Deliveries and Calendar are OFF

**Solution:** Analytics shows partial dashboard
```typescript
const AnalyticsDashboard = () => {
  const { hasDeliveries, hasCalendar } = useFeatures();

  return (
    <Grid container>
      {/* Always show core stats */}
      <Grid item xs={12} md={4}>
        <StatsCard title="Total Submissions" />
      </Grid>
      <Grid item xs={12} md={4}>
        <StatsCard title="PDFs Generated" />
      </Grid>
      <Grid item xs={12} md={4}>
        <StatsCard title="Consents Received" />
      </Grid>

      {/* Conditionally show delivery stats */}
      {hasDeliveries && (
        <Grid item xs={12} md={6}>
          <StatsCard title="Active Deliveries" />
        </Grid>
      )}

      {/* Conditionally show calendar stats */}
      {hasCalendar && (
        <Grid item xs={12} md={6}>
          <StatsCard title="Upcoming Events" />
        </Grid>
      )}
    </Grid>
  );
};
```

### Edge Case 3: Module enabled in frontend but disabled in backend

**Scenario:** Developer misconfigures - frontend shows Deliveries menu, but backend returns 403

**Solution: Sync Check + User Feedback**
```typescript
// Frontend: DeliveriesPage.tsx
export default function DeliveriesPage() {
  const { hasDeliveries } = useFeatures();
  const { data, error } = useDeliveries();

  if (!hasDeliveries) {
    return <Alert severity="warning">Deliveries module is not enabled</Alert>;
  }

  if (error?.response?.status === 403) {
    return (
      <Alert severity="error">
        Backend does not have deliveries enabled.
        Please contact administrator.
      </Alert>
    );
  }

  return <DeliveryTable data={data} />;
}
```

### Edge Case 4: Circular dependency between optional modules

**Problem:** Export wants Analytics, Analytics wants Export data

**Solution:** Never allow circular dependencies
```
✅ CORRECT HIERARCHY:

Core Modules (Layer 0)
   ↓
Data Optional Modules (Layer 1)
   ├─ Deliveries
   ├─ Calendar
   └─ Templates
   ↓
Aggregation Optional Modules (Layer 2)
   └─ Analytics (reads Layer 1)
   ↓
Action Optional Modules (Layer 3)
   └─ Export (reads Layer 2)

Export can read Analytics ✅
Analytics CANNOT read Export ❌
```

### Edge Case 5: Module disabled mid-deployment

**Scenario:** Client had Deliveries enabled, now wants it disabled

**Solution: Soft Disable (Keep Data)**
```typescript
// Backend route handler
if (!config.features.modules.deliveries) {
  // Don't delete data, just deny access
  return res.status(403).json({
    error: 'Feature disabled',
    message: 'Deliveries module is currently disabled'
  });
}

// Database: Keep delivery data intact
// If client re-enables later, data is still there
```

---

## Implementation Checklist

### For Each Module Implementation:

#### Core Modules:
- [ ] Must not depend on optional modules
- [ ] Can depend on other core modules
- [ ] Can use shared utilities freely
- [ ] Always loaded and registered

#### Optional Modules:
- [ ] Check feature flag before loading
- [ ] Gracefully handle missing dependencies
- [ ] Provide fallback UI/data when dependency disabled
- [ ] Document dependencies in module README
- [ ] Add feature guard middleware to routes
- [ ] Add feature check to frontend components
- [ ] Test module with dependencies enabled
- [ ] Test module with dependencies disabled

#### Adding New Module:
1. [ ] Determine if Core or Optional
2. [ ] List dependencies (core and optional)
3. [ ] Add to `config.json` feature flags
4. [ ] Create module structure (controller, service, routes)
5. [ ] Add feature guard middleware
6. [ ] Register routes conditionally in `routes/index.ts`
7. [ ] Create frontend components
8. [ ] Add feature check in UI
9. [ ] Update `use-features` hook
10. [ ] Add to sidebar menu conditionally
11. [ ] Test with feature ON
12. [ ] Test with feature OFF
13. [ ] Test with dependencies missing
14. [ ] Document in architecture

---

## Summary

**Key Principles:**
1. **Core modules are independent** - Never depend on optional modules
2. **Optional modules check dependencies** - Always verify before accessing
3. **Graceful degradation** - Show partial data, don't crash
4. **Clear hierarchy** - Avoid circular dependencies
5. **Feature flags everywhere** - Frontend and backend must check
6. **Fallback UI** - Inform users when features are unavailable
7. **Keep data intact** - Disabling a module doesn't delete data

This architecture ensures the VDW Dashboard remains flexible, maintainable, and easy to customize for each client deployment.
