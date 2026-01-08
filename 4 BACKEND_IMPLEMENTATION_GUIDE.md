# VDW Dashboard - Backend Implementation Guide

## Table of Contents
1. [Project Structure](#project-structure)
2. [Configuration System](#configuration-system)
3. [Feature Flag System](#feature-flag-system)
4. [Module Architecture](#module-architecture)
5. [Middleware Implementation](#middleware-implementation)
6. [Service Layer Pattern](#service-layer-pattern)
7. [Route Registration](#route-registration)
8. [Database Schema & Migrations](#database-schema--migrations)
9. [Helper Functions & Utilities](#helper-functions--utilities)
10. [Error Handling](#error-handling)
11. [Email & Storage](#email--storage)
12. [Background Jobs](#background-jobs)
13. [Server Initialization](#server-initialization)

---

## Project Structure

```
vdw-dashboard-backend/
├── src/
│   ├── config/
│   │   ├── index.ts                   # Main config loader
│   │   ├── database.ts                # Prisma client
│   │   ├── redis.ts                   # Redis connection
│   │   ├── email.ts                   # Email transporter
│   │   ├── storage.ts                 # S3/local storage
│   │   ├── features.ts                # ⭐ Feature flags loader
│   │   └── logger.ts                  # Winston logger
│   │
│   ├── modules/
│   │   ├── core/                      # Core modules (always active)
│   │   │   ├── auth/
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── auth.routes.ts
│   │   │   │   ├── auth.middleware.ts
│   │   │   │   ├── auth.validation.ts
│   │   │   │   └── auth.types.ts
│   │   │   ├── submissions/
│   │   │   ├── pdfs/
│   │   │   ├── consent/
│   │   │   ├── emails/
│   │   │   └── users/
│   │   │
│   │   └── optional/                  # Optional modules (feature-gated)
│   │       ├── deliveries/
│   │       ├── calendar/
│   │       ├── analytics/
│   │       ├── templates/
│   │       ├── whatsapp/
│   │       ├── export/
│   │       └── distance/
│   │
│   ├── shared/
│   │   ├── middleware/
│   │   │   ├── auth.middleware.ts     # JWT verification
│   │   │   ├── feature-guard.ts       # ⭐ Feature checking
│   │   │   ├── error-handler.ts       # Global error handler
│   │   │   ├── validation.ts          # Request validation
│   │   │   ├── rate-limiter.ts        # Rate limiting
│   │   │   └── logger.middleware.ts   # Request logging
│   │   │
│   │   ├── utils/
│   │   │   ├── response.ts            # Standard responses
│   │   │   ├── errors.ts              # Custom errors
│   │   │   ├── helpers.ts
│   │   │   └── constants.ts
│   │   │
│   │   └── types/
│   │       ├── express.d.ts           # Express type extensions
│   │       └── common.ts
│   │
│   ├── routes/
│   │   └── index.ts                   # ⭐ Main route loader
│   │
│   ├── app.ts                         # Express app setup
│   └── server.ts                      # Server entry point
│
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
│
├── templates/                         # Email/PDF templates
│   ├── emails/
│   └── pdfs/
│
├── uploads/                           # Local file storage
│
├── .env
├── .env.example
├── tsconfig.json
└── package.json
```

---

## Configuration System

### Environment Variables

**Location:** `.env`

```bash
# ============================================
# APPLICATION
# ============================================
NODE_ENV=production
PORT=5000
API_URL=http://localhost:5000
FRONTEND_URL=http://localhost:3000

# ============================================
# DATABASE
# ============================================
DATABASE_URL=postgresql://user:password@localhost:5432/vdw_dashboard

# ============================================
# JWT AUTHENTICATION
# ============================================
JWT_SECRET=your-super-secret-jwt-key-change-this
JWT_EXPIRES_IN=24h
JWT_REFRESH_EXPIRES_IN=7d

# ============================================
# REDIS (Optional - for background jobs)
# ============================================
REDIS_ENABLED=true
REDIS_URL=redis://localhost:6379

# ============================================
# EMAIL CONFIGURATION
# ============================================
EMAIL_PROVIDER=smtp
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
EMAIL_FROM=no-reply@vdw.nl
EMAIL_FROM_NAME=VDW Verhuizingen

# ============================================
# FILE STORAGE
# ============================================
STORAGE_TYPE=local  # 'local' or 's3'

# AWS S3 (if STORAGE_TYPE=s3)
AWS_REGION=eu-central-1
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
S3_BUCKET_NAME=vdw-dashboard-files
S3_PUBLIC_URL=https://your-bucket.s3.amazonaws.com

# Local Storage (if STORAGE_TYPE=local)
UPLOAD_DIR=./uploads

# ============================================
# FEATURE FLAGS (Override defaults)
# ============================================
ENABLE_DELIVERIES=true
ENABLE_CALENDAR=true
ENABLE_ANALYTICS=true
ENABLE_TEMPLATES=true
ENABLE_WHATSAPP=false
ENABLE_EXPORT=true
ENABLE_DISTANCE=true
ENABLE_ACTIVITY_LOG=false
ENABLE_MULTI_LANGUAGE=true

# ============================================
# WHATSAPP (Optional)
# ============================================
WHATSAPP_API_KEY=your-whatsapp-api-key
WHATSAPP_PHONE_NUMBER=+31612345678
WHATSAPP_API_URL=https://api.whatsapp.com

# ============================================
# DISTANCE CALCULATOR (Optional)
# ============================================
DISTANCE_API_KEY=your-google-maps-api-key
DISTANCE_API_PROVIDER=google  # 'google' or 'mapbox'

# ============================================
# SECURITY
# ============================================
BCRYPT_ROUNDS=10
RATE_LIMIT_WINDOW_MS=900000  # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100
CORS_ORIGIN=http://localhost:3000

# ============================================
# LOGGING
# ============================================
LOG_LEVEL=info  # 'error', 'warn', 'info', 'debug'
LOG_FILE=./logs/app.log
```

### Main Config Loader

**Location:** `src/config/index.ts`

```typescript
import dotenv from 'dotenv';
import path from 'path';

dotenv.config();

interface Config {
  env: string;
  port: number;
  apiUrl: string;
  frontendUrl: string;

  database: {
    url: string;
  };

  jwt: {
    secret: string;
    expiresIn: string;
    refreshExpiresIn: string;
  };

  redis: {
    enabled: boolean;
    url: string;
  };

  email: {
    provider: string;
    smtp: {
      host: string;
      port: number;
      secure: boolean;
      auth: {
        user: string;
        pass: string;
      };
    };
    from: string;
    fromName: string;
  };

  storage: {
    type: 'local' | 's3';
    local?: {
      uploadDir: string;
    };
    s3?: {
      region: string;
      accessKeyId: string;
      secretAccessKey: string;
      bucketName: string;
      publicUrl: string;
    };
  };

  features: {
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
  };

  whatsapp?: {
    apiKey: string;
    phoneNumber: string;
    apiUrl: string;
  };

  distance?: {
    apiKey: string;
    provider: 'google' | 'mapbox';
  };

  security: {
    bcryptRounds: number;
    rateLimit: {
      windowMs: number;
      maxRequests: number;
    };
    corsOrigin: string;
  };

  logging: {
    level: string;
    file: string;
  };
}

const config: Config = {
  env: process.env.NODE_ENV || 'development',
  port: parseInt(process.env.PORT || '5000', 10),
  apiUrl: process.env.API_URL || 'http://localhost:5000',
  frontendUrl: process.env.FRONTEND_URL || 'http://localhost:3000',

  database: {
    url: process.env.DATABASE_URL!,
  },

  jwt: {
    secret: process.env.JWT_SECRET!,
    expiresIn: process.env.JWT_EXPIRES_IN || '24h',
    refreshExpiresIn: process.env.JWT_REFRESH_EXPIRES_IN || '7d',
  },

  redis: {
    enabled: process.env.REDIS_ENABLED === 'true',
    url: process.env.REDIS_URL || 'redis://localhost:6379',
  },

  email: {
    provider: process.env.EMAIL_PROVIDER || 'smtp',
    smtp: {
      host: process.env.SMTP_HOST!,
      port: parseInt(process.env.SMTP_PORT || '587', 10),
      secure: process.env.SMTP_SECURE === 'true',
      auth: {
        user: process.env.SMTP_USER!,
        pass: process.env.SMTP_PASS!,
      },
    },
    from: process.env.EMAIL_FROM!,
    fromName: process.env.EMAIL_FROM_NAME || 'VDW Dashboard',
  },

  storage: {
    type: (process.env.STORAGE_TYPE as 'local' | 's3') || 'local',
    local:
      process.env.STORAGE_TYPE === 'local'
        ? {
            uploadDir: process.env.UPLOAD_DIR || './uploads',
          }
        : undefined,
    s3:
      process.env.STORAGE_TYPE === 's3'
        ? {
            region: process.env.AWS_REGION!,
            accessKeyId: process.env.AWS_ACCESS_KEY_ID!,
            secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY!,
            bucketName: process.env.S3_BUCKET_NAME!,
            publicUrl: process.env.S3_PUBLIC_URL!,
          }
        : undefined,
  },

  features: {
    modules: {
      deliveries: process.env.ENABLE_DELIVERIES === 'true',
      calendar: process.env.ENABLE_CALENDAR === 'true',
      analytics: process.env.ENABLE_ANALYTICS === 'true',
      templates: process.env.ENABLE_TEMPLATES === 'true',
      whatsapp: process.env.ENABLE_WHATSAPP === 'true',
      export: process.env.ENABLE_EXPORT === 'true',
      distance: process.env.ENABLE_DISTANCE === 'true',
      activityLog: process.env.ENABLE_ACTIVITY_LOG === 'true',
      multiLanguage: process.env.ENABLE_MULTI_LANGUAGE === 'true',
    },
  },

  whatsapp:
    process.env.ENABLE_WHATSAPP === 'true'
      ? {
          apiKey: process.env.WHATSAPP_API_KEY!,
          phoneNumber: process.env.WHATSAPP_PHONE_NUMBER!,
          apiUrl: process.env.WHATSAPP_API_URL || 'https://api.whatsapp.com',
        }
      : undefined,

  distance:
    process.env.ENABLE_DISTANCE === 'true'
      ? {
          apiKey: process.env.DISTANCE_API_KEY!,
          provider: (process.env.DISTANCE_API_PROVIDER as 'google' | 'mapbox') || 'google',
        }
      : undefined,

  security: {
    bcryptRounds: parseInt(process.env.BCRYPT_ROUNDS || '10', 10),
    rateLimit: {
      windowMs: parseInt(process.env.RATE_LIMIT_WINDOW_MS || '900000', 10),
      maxRequests: parseInt(process.env.RATE_LIMIT_MAX_REQUESTS || '100', 10),
    },
    corsOrigin: process.env.CORS_ORIGIN || 'http://localhost:3000',
  },

  logging: {
    level: process.env.LOG_LEVEL || 'info',
    file: process.env.LOG_FILE || './logs/app.log',
  },
};

// Validate required config
function validateConfig() {
  const required = [
    'DATABASE_URL',
    'JWT_SECRET',
    'SMTP_HOST',
    'SMTP_USER',
    'SMTP_PASS',
    'EMAIL_FROM',
  ];

  const missing = required.filter((key) => !process.env[key]);

  if (missing.length > 0) {
    throw new Error(`Missing required environment variables: ${missing.join(', ')}`);
  }
}

validateConfig();

export default config;
```

---

## Feature Flag System

### Feature Dependencies Definition

**Location:** `src/config/features.ts`

```typescript
import config from './index';
import { logger } from './logger';

export type ModuleName =
  | 'deliveries'
  | 'calendar'
  | 'analytics'
  | 'templates'
  | 'whatsapp'
  | 'export'
  | 'distance'
  | 'activityLog'
  | 'multiLanguage';

export interface FeatureDependency {
  required: ModuleName[];
  optional: ModuleName[];
}

export type FeatureDependencies = Record<ModuleName, FeatureDependency>;

/**
 * Define module dependencies
 * If a module is enabled, its required dependencies must also be enabled
 */
export const MODULE_DEPENDENCIES: FeatureDependencies = {
  deliveries: {
    required: [],
    optional: [],
  },
  calendar: {
    required: [],
    optional: ['deliveries'],
  },
  analytics: {
    required: [],
    optional: ['deliveries', 'calendar', 'templates'],
  },
  templates: {
    required: [],
    optional: [],
  },
  whatsapp: {
    required: ['templates'],
    optional: [],
  },
  export: {
    required: [],
    optional: ['deliveries', 'calendar', 'analytics', 'templates', 'whatsapp'],
  },
  distance: {
    required: [],
    optional: [],
  },
  activityLog: {
    required: [],
    optional: [],
  },
  multiLanguage: {
    required: [],
    optional: [],
  },
};

export class FeatureManager {
  private static instance: FeatureManager;
  private enabledModules: Set<ModuleName>;
  private validationErrors: string[] = [];

  private constructor() {
    this.enabledModules = new Set();
    this.loadFeatures();
  }

  static getInstance(): FeatureManager {
    if (!FeatureManager.instance) {
      FeatureManager.instance = new FeatureManager();
    }
    return FeatureManager.instance;
  }

  /**
   * Load features from config and validate dependencies
   */
  private loadFeatures() {
    const modules = config.features.modules;

    // First pass: collect enabled modules
    Object.entries(modules).forEach(([name, enabled]) => {
      if (enabled) {
        this.enabledModules.add(name as ModuleName);
      }
    });

    // Second pass: validate dependencies
    this.validateDependencies();

    // Log feature status
    this.logFeatureStatus();
  }

  /**
   * Validate that required dependencies are met
   */
  private validateDependencies() {
    const errors: string[] = [];

    this.enabledModules.forEach((moduleName) => {
      const deps = MODULE_DEPENDENCIES[moduleName];
      if (!deps) return;

      // Check required dependencies
      deps.required.forEach((requiredModule) => {
        if (!this.enabledModules.has(requiredModule)) {
          errors.push(
            `Module "${moduleName}" requires "${requiredModule}" to be enabled`
          );
        }
      });
    });

    if (errors.length > 0) {
      this.validationErrors = errors;
      logger.error('Feature dependency validation failed:', errors);
      throw new Error(
        `Feature dependency validation failed:\n${errors.join('\n')}`
      );
    }
  }

  /**
   * Log feature status on startup
   */
  private logFeatureStatus() {
    const enabled = Array.from(this.enabledModules);
    const allModules = Object.keys(MODULE_DEPENDENCIES) as ModuleName[];
    const disabled = allModules.filter((m) => !this.enabledModules.has(m));

    logger.info('Feature Status:');
    logger.info(`  Enabled modules: ${enabled.join(', ') || 'none'}`);
    logger.info(`  Disabled modules: ${disabled.join(', ') || 'none'}`);

    // Log optional dependencies status
    this.enabledModules.forEach((moduleName) => {
      const deps = MODULE_DEPENDENCIES[moduleName];
      if (deps.optional.length > 0) {
        const missing = deps.optional.filter((dep) => !this.enabledModules.has(dep));
        if (missing.length > 0) {
          logger.warn(
            `Module "${moduleName}" has disabled optional dependencies: ${missing.join(', ')}`
          );
        }
      }
    });
  }

  /**
   * Check if a module is enabled
   */
  isEnabled(moduleName: ModuleName): boolean {
    return this.enabledModules.has(moduleName);
  }

  /**
   * Get all enabled modules
   */
  getEnabledModules(): ModuleName[] {
    return Array.from(this.enabledModules);
  }

  /**
   * Get module dependencies
   */
  getDependencies(moduleName: ModuleName): FeatureDependency {
    return MODULE_DEPENDENCIES[moduleName] || { required: [], optional: [] };
  }

  /**
   * Check if module has all dependencies met
   */
  hasAllDependencies(moduleName: ModuleName): boolean {
    const deps = MODULE_DEPENDENCIES[moduleName];
    if (!deps) return true;

    return deps.required.every((dep) => this.enabledModules.has(dep));
  }

  /**
   * Get missing dependencies for a module
   */
  getMissingDependencies(moduleName: ModuleName): {
    required: ModuleName[];
    optional: ModuleName[];
  } {
    const deps = MODULE_DEPENDENCIES[moduleName];
    if (!deps) return { required: [], optional: [] };

    return {
      required: deps.required.filter((dep) => !this.enabledModules.has(dep)),
      optional: deps.optional.filter((dep) => !this.enabledModules.has(dep)),
    };
  }

  /**
   * Get validation errors
   */
  getValidationErrors(): string[] {
    return this.validationErrors;
  }
}

// Export singleton instance
export const featureManager = FeatureManager.getInstance();

/**
 * Helper: Check if module is enabled
 */
export const isFeatureEnabled = (moduleName: ModuleName): boolean => {
  return featureManager.isEnabled(moduleName);
};

/**
 * Helper: Get enabled modules
 */
export const getEnabledModules = (): ModuleName[] => {
  return featureManager.getEnabledModules();
};
```

---

## Module Architecture

### Base Module Structure

Each module follows this structure:

```
module-name/
├── module-name.controller.ts    # HTTP request handlers
├── module-name.service.ts       # Business logic
├── module-name.routes.ts        # Route definitions
├── module-name.validation.ts    # Request validation schemas
├── module-name.types.ts         # TypeScript types
└── module-name.test.ts          # Unit tests
```

### Base Service Class

**Location:** `src/shared/base/base.service.ts`

```typescript
import { PrismaClient } from '@prisma/client';
import { prisma } from '@/config/database';
import { logger } from '@/config/logger';

export abstract class BaseService {
  protected prisma: PrismaClient;
  protected logger: typeof logger;

  constructor() {
    this.prisma = prisma;
    this.logger = logger;
  }

  /**
   * Handle service errors
   */
  protected handleError(error: any, context: string): never {
    this.logger.error(`Error in ${context}:`, error);
    throw error;
  }

  /**
   * Log service action
   */
  protected logAction(action: string, data?: any) {
    this.logger.info(`[${this.constructor.name}] ${action}`, data);
  }
}
```

### Example Core Service

**Location:** `src/modules/core/submissions/submission.service.ts`

```typescript
import { BaseService } from '@/shared/base/base.service';
import {
  CreateSubmissionDto,
  UpdateSubmissionDto,
  SubmissionFilters,
} from './submission.types';
import { Submission } from '@prisma/client';

export class SubmissionService extends BaseService {
  async getAll(filters: SubmissionFilters): Promise<Submission[]> {
    try {
      this.logAction('getAll', { filters });

      const where: any = {};

      if (filters.status) {
        where.status = filters.status;
      }

      if (filters.dateFrom || filters.dateTo) {
        where.moveDate = {};
        if (filters.dateFrom) where.moveDate.gte = new Date(filters.dateFrom);
        if (filters.dateTo) where.moveDate.lte = new Date(filters.dateTo);
      }

      if (filters.search) {
        where.OR = [
          { customerName: { contains: filters.search, mode: 'insensitive' } },
          { email: { contains: filters.search, mode: 'insensitive' } },
          { phone: { contains: filters.search, mode: 'insensitive' } },
        ];
      }

      return await this.prisma.formSubmission.findMany({
        where,
        orderBy: { createdAt: 'desc' },
        take: filters.limit || 50,
        skip: filters.offset || 0,
        include: {
          pdfs: true,
          consent: true,
        },
      });
    } catch (error) {
      this.handleError(error, 'getAll');
    }
  }

  async getById(id: string): Promise<Submission | null> {
    try {
      this.logAction('getById', { id });

      return await this.prisma.formSubmission.findUnique({
        where: { id },
        include: {
          pdfs: true,
          consent: true,
          emailLogs: true,
        },
      });
    } catch (error) {
      this.handleError(error, 'getById');
    }
  }

  async create(data: CreateSubmissionDto): Promise<Submission> {
    try {
      this.logAction('create', { data });

      return await this.prisma.formSubmission.create({
        data: {
          ...data,
          status: 'NEW',
        },
      });
    } catch (error) {
      this.handleError(error, 'create');
    }
  }

  async update(id: string, data: UpdateSubmissionDto): Promise<Submission> {
    try {
      this.logAction('update', { id, data });

      return await this.prisma.formSubmission.update({
        where: { id },
        data,
      });
    } catch (error) {
      this.handleError(error, 'update');
    }
  }

  async delete(id: string): Promise<void> {
    try {
      this.logAction('delete', { id });

      await this.prisma.formSubmission.delete({
        where: { id },
      });
    } catch (error) {
      this.handleError(error, 'delete');
    }
  }
}

export const submissionService = new SubmissionService();
```

### Example Optional Module Service

**Location:** `src/modules/optional/deliveries/delivery.service.ts`

```typescript
import { BaseService } from '@/shared/base/base.service';
import { isFeatureEnabled } from '@/config/features';
import { FeatureNotEnabledException } from '@/shared/utils/errors';
import { CreateDeliveryDto, UpdateDeliveryDto } from './delivery.types';
import { ConsentResponse } from '@prisma/client';

export class DeliveryService extends BaseService {
  private checkFeature() {
    if (!isFeatureEnabled('deliveries')) {
      throw new FeatureNotEnabledException('deliveries');
    }
  }

  async getAll(filters?: any) {
    this.checkFeature();

    try {
      this.logAction('getAll', { filters });

      return await this.prisma.consentResponse.findMany({
        where: {
          boxDeliveryDate: { not: null },
        },
        include: {
          submission: true,
        },
        orderBy: { boxDeliveryDate: 'asc' },
      });
    } catch (error) {
      this.handleError(error, 'getAll');
    }
  }

  async getById(id: string) {
    this.checkFeature();

    try {
      this.logAction('getById', { id });

      return await this.prisma.consentResponse.findUnique({
        where: { id },
        include: {
          submission: true,
          pdf: true,
        },
      });
    } catch (error) {
      this.handleError(error, 'getById');
    }
  }

  async updateDeliveryDates(
    consentId: string,
    data: { boxDeliveryDate?: Date; boxPickupDate?: Date }
  ): Promise<ConsentResponse> {
    this.checkFeature();

    try {
      this.logAction('updateDeliveryDates', { consentId, data });

      return await this.prisma.consentResponse.update({
        where: { id: consentId },
        data: {
          boxDeliveryDate: data.boxDeliveryDate,
          boxPickupDate: data.boxPickupDate,
          deliveryStatus: 'SCHEDULED',
        },
      });
    } catch (error) {
      this.handleError(error, 'updateDeliveryDates');
    }
  }

  async updateStatus(consentId: string, status: string): Promise<ConsentResponse> {
    this.checkFeature();

    try {
      this.logAction('updateStatus', { consentId, status });

      return await this.prisma.consentResponse.update({
        where: { id: consentId },
        data: { deliveryStatus: status },
      });
    } catch (error) {
      this.handleError(error, 'updateStatus');
    }
  }
}

export const deliveryService = new DeliveryService();
```

### Cross-Module Service with Optional Dependencies

**Location:** `src/modules/optional/analytics/analytics.service.ts`

```typescript
import { BaseService } from '@/shared/base/base.service';
import { isFeatureEnabled, featureManager } from '@/config/features';
import { FeatureNotEnabledException } from '@/shared/utils/errors';
import { submissionService } from '@/modules/core/submissions/submission.service';
import { pdfService } from '@/modules/core/pdfs/pdf.service';
import { consentService } from '@/modules/core/consent/consent.service';

export class AnalyticsService extends BaseService {
  private checkFeature() {
    if (!isFeatureEnabled('analytics')) {
      throw new FeatureNotEnabledException('analytics');
    }
  }

  async getDashboardStats() {
    this.checkFeature();

    try {
      this.logAction('getDashboardStats');

      const stats: any = {
        // Core stats (always available)
        submissions: await this.getSubmissionStats(),
        pdfs: await this.getPDFStats(),
        consents: await this.getConsentStats(),
      };

      // Optional: Add delivery stats if module is enabled
      if (isFeatureEnabled('deliveries')) {
        stats.deliveries = await this.getDeliveryStats();
      }

      // Optional: Add calendar stats if module is enabled
      if (isFeatureEnabled('calendar')) {
        stats.upcomingEvents = await this.getUpcomingEventsCount();
      }

      // Optional: Add template stats if module is enabled
      if (isFeatureEnabled('templates')) {
        stats.templates = await this.getTemplateStats();
      }

      return stats;
    } catch (error) {
      this.handleError(error, 'getDashboardStats');
    }
  }

  private async getSubmissionStats() {
    const [total, thisMonth, pending] = await Promise.all([
      this.prisma.formSubmission.count(),
      this.prisma.formSubmission.count({
        where: {
          createdAt: {
            gte: new Date(new Date().setDate(1)),
          },
        },
      }),
      this.prisma.formSubmission.count({
        where: { status: 'NEW' },
      }),
    ]);

    return { total, thisMonth, pending };
  }

  private async getPDFStats() {
    const [total, thisMonth, sent] = await Promise.all([
      this.prisma.generatedPDF.count(),
      this.prisma.generatedPDF.count({
        where: {
          createdAt: {
            gte: new Date(new Date().setDate(1)),
          },
        },
      }),
      this.prisma.generatedPDF.count({
        where: { status: 'SENT' },
      }),
    ]);

    return { total, thisMonth, sent };
  }

  private async getConsentStats() {
    const [total, accepted, rejected, pending] = await Promise.all([
      this.prisma.consentResponse.count(),
      this.prisma.consentResponse.count({
        where: { accepted: true },
      }),
      this.prisma.consentResponse.count({
        where: { accepted: false },
      }),
      this.prisma.consentResponse.count({
        where: { accepted: null },
      }),
    ]);

    return { total, accepted, rejected, pending };
  }

  private async getDeliveryStats() {
    const [scheduled, inProgress, completed] = await Promise.all([
      this.prisma.consentResponse.count({
        where: { deliveryStatus: 'SCHEDULED' },
      }),
      this.prisma.consentResponse.count({
        where: { deliveryStatus: 'IN_PROGRESS' },
      }),
      this.prisma.consentResponse.count({
        where: { deliveryStatus: 'COMPLETED' },
      }),
    ]);

    return { scheduled, inProgress, completed };
  }

  private async getUpcomingEventsCount() {
    const count = await this.prisma.formSubmission.count({
      where: {
        moveDate: {
          gte: new Date(),
          lte: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000), // Next 30 days
        },
      },
    });

    return count;
  }

  private async getTemplateStats() {
    const [emailTemplates, whatsappTemplates] = await Promise.all([
      this.prisma.emailTemplate.count(),
      isFeatureEnabled('whatsapp')
        ? this.prisma.whatsAppTemplate.count()
        : Promise.resolve(0),
    ]);

    return { emailTemplates, whatsappTemplates };
  }

  /**
   * Get available features for analytics
   */
  async getAvailableFeatures() {
    return {
      core: true,
      deliveries: isFeatureEnabled('deliveries'),
      calendar: isFeatureEnabled('calendar'),
      templates: isFeatureEnabled('templates'),
      whatsapp: isFeatureEnabled('whatsapp'),
    };
  }
}

export const analyticsService = new AnalyticsService();
```

---

## Middleware Implementation

### Feature Guard Middleware

**Location:** `src/shared/middleware/feature-guard.ts`

```typescript
import { Request, Response, NextFunction } from 'express';
import { isFeatureEnabled, ModuleName } from '@/config/features';
import { FeatureNotEnabledException } from '@/shared/utils/errors';

/**
 * Middleware to check if a feature is enabled
 */
export const featureGuard = (featureName: ModuleName) => {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!isFeatureEnabled(featureName)) {
      return next(new FeatureNotEnabledException(featureName));
    }
    next();
  };
};

/**
 * Middleware to attach feature status to request
 */
export const attachFeatureStatus = (req: Request, res: Response, next: NextFunction) => {
  req.features = {
    deliveries: isFeatureEnabled('deliveries'),
    calendar: isFeatureEnabled('calendar'),
    analytics: isFeatureEnabled('analytics'),
    templates: isFeatureEnabled('templates'),
    whatsapp: isFeatureEnabled('whatsapp'),
    export: isFeatureEnabled('export'),
    distance: isFeatureEnabled('distance'),
    activityLog: isFeatureEnabled('activityLog'),
    multiLanguage: isFeatureEnabled('multiLanguage'),
  };
  next();
};

/**
 * Conditional feature middleware
 * Runs middleware only if feature is enabled, otherwise skips
 */
export const conditionalFeature = (
  featureName: ModuleName,
  middleware: (req: Request, res: Response, next: NextFunction) => void
) => {
  return (req: Request, res: Response, next: NextFunction) => {
    if (isFeatureEnabled(featureName)) {
      return middleware(req, res, next);
    }
    next();
  };
};
```

### Auth Middleware

**Location:** `src/shared/middleware/auth.middleware.ts`

```typescript
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import config from '@/config';
import { UnauthorizedException } from '@/shared/utils/errors';

export interface AuthPayload {
  userId: string;
  email: string;
  role: string;
}

/**
 * Verify JWT token and attach user to request
 */
export const authenticate = (req: Request, res: Response, next: NextFunction) => {
  try {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      throw new UnauthorizedException('No token provided');
    }

    const token = authHeader.substring(7);

    const decoded = jwt.verify(token, config.jwt.secret) as AuthPayload;

    req.user = decoded;
    next();
  } catch (error) {
    if (error instanceof jwt.JsonWebTokenError) {
      return next(new UnauthorizedException('Invalid token'));
    }
    if (error instanceof jwt.TokenExpiredError) {
      return next(new UnauthorizedException('Token expired'));
    }
    next(error);
  }
};

/**
 * Optional authentication (doesn't fail if no token)
 */
export const optionalAuth = (req: Request, res: Response, next: NextFunction) => {
  try {
    const authHeader = req.headers.authorization;

    if (authHeader && authHeader.startsWith('Bearer ')) {
      const token = authHeader.substring(7);
      const decoded = jwt.verify(token, config.jwt.secret) as AuthPayload;
      req.user = decoded;
    }

    next();
  } catch (error) {
    // Ignore auth errors for optional auth
    next();
  }
};

/**
 * Check if user has required role
 */
export const requireRole = (...roles: string[]) => {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!req.user) {
      return next(new UnauthorizedException('Authentication required'));
    }

    if (!roles.includes(req.user.role)) {
      return next(new UnauthorizedException('Insufficient permissions'));
    }

    next();
  };
};
```

### Error Handler Middleware

**Location:** `src/shared/middleware/error-handler.ts`

```typescript
import { Request, Response, NextFunction } from 'express';
import { logger } from '@/config/logger';
import {
  AppError,
  FeatureNotEnabledException,
  ValidationException,
  UnauthorizedException,
  NotFoundException,
} from '@/shared/utils/errors';

export const errorHandler = (
  error: Error,
  req: Request,
  res: Response,
  next: NextFunction
) => {
  logger.error('Error:', {
    name: error.name,
    message: error.message,
    stack: error.stack,
    path: req.path,
    method: req.method,
  });

  // Handle known application errors
  if (error instanceof FeatureNotEnabledException) {
    return res.status(403).json({
      success: false,
      error: 'Feature Not Available',
      message: error.message,
      feature: error.featureName,
    });
  }

  if (error instanceof ValidationException) {
    return res.status(400).json({
      success: false,
      error: 'Validation Error',
      message: error.message,
      errors: error.errors,
    });
  }

  if (error instanceof UnauthorizedException) {
    return res.status(401).json({
      success: false,
      error: 'Unauthorized',
      message: error.message,
    });
  }

  if (error instanceof NotFoundException) {
    return res.status(404).json({
      success: false,
      error: 'Not Found',
      message: error.message,
    });
  }

  if (error instanceof AppError) {
    return res.status(error.statusCode).json({
      success: false,
      error: error.name,
      message: error.message,
    });
  }

  // Handle unknown errors
  return res.status(500).json({
    success: false,
    error: 'Internal Server Error',
    message: process.env.NODE_ENV === 'development' ? error.message : 'Something went wrong',
  });
};
```

---

## Route Registration

### Main Route Loader

**Location:** `src/routes/index.ts`

```typescript
import { Router } from 'express';
import { isFeatureEnabled } from '@/config/features';
import { featureGuard } from '@/shared/middleware/feature-guard';
import { authenticate } from '@/shared/middleware/auth.middleware';
import { logger } from '@/config/logger';

// Core routes (always available)
import authRoutes from '@/modules/core/auth/auth.routes';
import submissionRoutes from '@/modules/core/submissions/submission.routes';
import pdfRoutes from '@/modules/core/pdfs/pdf.routes';
import consentRoutes from '@/modules/core/consent/consent.routes';
import emailRoutes from '@/modules/core/emails/email.routes';
import userRoutes from '@/modules/core/users/user.routes';

// Optional module routes
import deliveryRoutes from '@/modules/optional/deliveries/delivery.routes';
import calendarRoutes from '@/modules/optional/calendar/calendar.routes';
import analyticsRoutes from '@/modules/optional/analytics/analytics.routes';
import templateRoutes from '@/modules/optional/templates/template.routes';
import whatsappRoutes from '@/modules/optional/whatsapp/whatsapp.routes';
import exportRoutes from '@/modules/optional/export/export.routes';
import distanceRoutes from '@/modules/optional/distance/distance.routes';

const router = Router();

/**
 * Register core routes (always active)
 */
function registerCoreRoutes() {
  router.use('/auth', authRoutes);
  router.use('/submissions', authenticate, submissionRoutes);
  router.use('/pdfs', authenticate, pdfRoutes);
  router.use('/consent', consentRoutes); // Public + protected routes
  router.use('/emails', authenticate, emailRoutes);
  router.use('/users', authenticate, userRoutes);

  logger.info('Core routes registered');
}

/**
 * Register optional module routes (conditionally)
 */
function registerOptionalRoutes() {
  const registeredModules: string[] = [];

  if (isFeatureEnabled('deliveries')) {
    router.use('/deliveries', authenticate, featureGuard('deliveries'), deliveryRoutes);
    registeredModules.push('deliveries');
  }

  if (isFeatureEnabled('calendar')) {
    router.use('/calendar', authenticate, featureGuard('calendar'), calendarRoutes);
    registeredModules.push('calendar');
  }

  if (isFeatureEnabled('analytics')) {
    router.use('/analytics', authenticate, featureGuard('analytics'), analyticsRoutes);
    registeredModules.push('analytics');
  }

  if (isFeatureEnabled('templates')) {
    router.use('/templates', authenticate, featureGuard('templates'), templateRoutes);
    registeredModules.push('templates');
  }

  if (isFeatureEnabled('whatsapp')) {
    router.use('/whatsapp', authenticate, featureGuard('whatsapp'), whatsappRoutes);
    registeredModules.push('whatsapp');
  }

  if (isFeatureEnabled('export')) {
    router.use('/export', authenticate, featureGuard('export'), exportRoutes);
    registeredModules.push('export');
  }

  if (isFeatureEnabled('distance')) {
    router.use('/distance', authenticate, featureGuard('distance'), distanceRoutes);
    registeredModules.push('distance');
  }

  if (registeredModules.length > 0) {
    logger.info(`Optional modules registered: ${registeredModules.join(', ')}`);
  } else {
    logger.info('No optional modules enabled');
  }
}

/**
 * Health check route
 */
router.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    timestamp: new Date().toISOString(),
    features: {
      deliveries: isFeatureEnabled('deliveries'),
      calendar: isFeatureEnabled('calendar'),
      analytics: isFeatureEnabled('analytics'),
      templates: isFeatureEnabled('templates'),
      whatsapp: isFeatureEnabled('whatsapp'),
      export: isFeatureEnabled('export'),
      distance: isFeatureEnabled('distance'),
    },
  });
});

// Register all routes
registerCoreRoutes();
registerOptionalRoutes();

export default router;
```

---

## Helper Functions & Utilities

### Custom Error Classes

**Location:** `src/shared/utils/errors.ts`

```typescript
export class AppError extends Error {
  constructor(
    public message: string,
    public statusCode: number = 500,
    public isOperational: boolean = true
  ) {
    super(message);
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }
}

export class FeatureNotEnabledException extends AppError {
  constructor(public featureName: string) {
    super(`Feature "${featureName}" is not enabled for this deployment`, 403);
  }
}

export class ValidationException extends AppError {
  constructor(
    public message: string,
    public errors?: any[]
  ) {
    super(message, 400);
  }
}

export class UnauthorizedException extends AppError {
  constructor(message: string = 'Unauthorized') {
    super(message, 401);
  }
}

export class NotFoundException extends AppError {
  constructor(message: string = 'Resource not found') {
    super(message, 404);
  }
}

export class ConflictException extends AppError {
  constructor(message: string = 'Resource already exists') {
    super(message, 409);
  }
}
```

### Response Helpers

**Location:** `src/shared/utils/response.ts`

```typescript
import { Response } from 'express';

export class ApiResponse {
  static success(res: Response, data: any, message?: string, statusCode = 200) {
    return res.status(statusCode).json({
      success: true,
      message,
      data,
    });
  }

  static created(res: Response, data: any, message = 'Resource created') {
    return this.success(res, data, message, 201);
  }

  static noContent(res: Response) {
    return res.status(204).send();
  }

  static error(res: Response, message: string, statusCode = 500, errors?: any) {
    return res.status(statusCode).json({
      success: false,
      error: message,
      errors,
    });
  }

  static badRequest(res: Response, message: string, errors?: any) {
    return this.error(res, message, 400, errors);
  }

  static unauthorized(res: Response, message = 'Unauthorized') {
    return this.error(res, message, 401);
  }

  static forbidden(res: Response, message = 'Forbidden') {
    return this.error(res, message, 403);
  }

  static notFound(res: Response, message = 'Resource not found') {
    return this.error(res, message, 404);
  }
}
```

---

## Server Initialization

### App Setup

**Location:** `src/app.ts`

```typescript
import express, { Application } from 'express';
import cors from 'cors';
import helmet from 'helmet';
import compression from 'compression';
import config from './config';
import routes from './routes';
import { errorHandler } from './shared/middleware/error-handler';
import { loggerMiddleware } from './shared/middleware/logger.middleware';
import { rateLimiter } from './shared/middleware/rate-limiter';
import { attachFeatureStatus } from './shared/middleware/feature-guard';

export function createApp(): Application {
  const app = express();

  // Security middleware
  app.use(helmet());
  app.use(
    cors({
      origin: config.security.corsOrigin,
      credentials: true,
    })
  );

  // Body parsing
  app.use(express.json({ limit: '10mb' }));
  app.use(express.urlencoded({ extended: true, limit: '10mb' }));

  // Compression
  app.use(compression());

  // Request logging
  app.use(loggerMiddleware);

  // Rate limiting
  app.use(rateLimiter);

  // Attach feature status to all requests
  app.use(attachFeatureStatus);

  // API routes
  app.use('/api', routes);

  // Error handler (must be last)
  app.use(errorHandler);

  return app;
}
```

### Server Entry Point

**Location:** `src/server.ts`

```typescript
import { createApp } from './app';
import config from './config';
import { logger } from './config/logger';
import { prisma } from './config/database';
import { initializeRedis } from './config/redis';
import { getEnabledModules } from './config/features';

async function bootstrap() {
  try {
    // Initialize database
    logger.info('Connecting to database...');
    await prisma.$connect();
    logger.info('Database connected');

    // Initialize Redis (if enabled)
    if (config.redis.enabled) {
      logger.info('Connecting to Redis...');
      await initializeRedis();
      logger.info('Redis connected');
    }

    // Create Express app
    const app = createApp();

    // Start server
    const server = app.listen(config.port, () => {
      logger.info(`Server started on port ${config.port}`);
      logger.info(`Environment: ${config.env}`);
      logger.info(`API URL: ${config.apiUrl}`);

      const enabledModules = getEnabledModules();
      if (enabledModules.length > 0) {
        logger.info(`Enabled optional modules: ${enabledModules.join(', ')}`);
      } else {
        logger.info('No optional modules enabled (core-only mode)');
      }
    });

    // Graceful shutdown
    process.on('SIGTERM', async () => {
      logger.info('SIGTERM received, shutting down gracefully');
      server.close(async () => {
        await prisma.$disconnect();
        logger.info('Server closed');
        process.exit(0);
      });
    });
  } catch (error) {
    logger.error('Failed to start server:', error);
    process.exit(1);
  }
}

bootstrap();
```

---

## Extended Type Definitions

**Location:** `src/shared/types/express.d.ts`

```typescript
import { ModuleName } from '@/config/features';

declare global {
  namespace Express {
    interface Request {
      user?: {
        userId: string;
        email: string;
        role: string;
      };
      features?: Record<ModuleName, boolean>;
    }
  }
}
```

---

## Summary

This backend implementation guide provides:

1. **Complete project structure** for Express.js with TypeScript
2. **Configuration system** with environment variables and validation
3. **Feature flag system** with dependency checking and validation
4. **Module architecture** separating core and optional modules
5. **Middleware stack** for auth, feature guards, and error handling
6. **Service layer pattern** with base classes and dependency injection
7. **Dynamic route registration** based on enabled features
8. **Helper functions** for errors and responses
9. **Complete initialization** sequence with graceful shutdown
10. **Type-safe implementations** throughout

The architecture ensures:
- **Core modules** never depend on optional modules
- **Optional modules** check dependencies at runtime
- **Feature flags** are validated on startup
- **Clear separation** between always-available and conditional features
- **Production-ready** error handling and logging
