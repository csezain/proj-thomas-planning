# VDW Dashboard - Frontend Implementation Guide

## Table of Contents
1. [Project Structure](#project-structure)
2. [Configuration System](#configuration-system)
3. [Feature Management](#feature-management)
4. [Type Definitions](#type-definitions)
5. [Helper Functions](#helper-functions)
6. [Hooks Implementation](#hooks-implementation)
7. [Service Layer](#service-layer)
8. [State Management](#state-management)
9. [Routing & Navigation](#routing--navigation)
10. [Component Patterns](#component-patterns)
11. [Theme System](#theme-system)
12. [Error Handling](#error-handling)

---

## Project Structure

```
vdw-dashboard-frontend/
├── public/
│   ├── config.json                    # ⭐ Client configuration
│   └── assets/
│       ├── logo.png
│       ├── logo-dark.png
│       └── favicon.ico
│
├── src/
│   ├── app/                           # Next.js 15 App Router
│   │   ├── layout.tsx                 # Root layout with providers
│   │   ├── page.tsx                   # Homepage/redirect
│   │   ├── (auth)/                    # Auth route group
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── (dashboard)/               # Protected dashboard routes
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx
│   │   │   ├── submissions/
│   │   │   ├── pdfs/
│   │   │   ├── consent/
│   │   │   ├── deliveries/            # [OPTIONAL]
│   │   │   ├── calendar/              # [OPTIONAL]
│   │   │   ├── analytics/             # [OPTIONAL]
│   │   │   ├── templates/             # [OPTIONAL]
│   │   │   └── settings/
│   │   ├── consent/[token]/           # Public consent form
│   │   └── pdf/[id]/                  # Public PDF viewer
│   │
│   ├── components/
│   │   ├── core/                      # Core components
│   │   ├── modules/                   # Optional module components
│   │   └── ui/                        # MUI wrappers
│   │
│   ├── lib/
│   │   ├── api-client.ts              # Axios instance
│   │   ├── config-loader.ts           # Config validation & loading
│   │   ├── feature-manager.ts         # Feature flag system
│   │   ├── route-builder.ts           # Dynamic route generation
│   │   └── utils.ts
│   │
│   ├── hooks/
│   │   ├── use-config.ts
│   │   ├── use-features.ts
│   │   ├── use-auth.ts
│   │   └── [module-specific].ts
│   │
│   ├── services/
│   │   ├── api/
│   │   │   ├── core/                  # Core API services
│   │   │   └── modules/               # Optional module services
│   │   └── local/                     # Local services (storage, etc.)
│   │
│   ├── store/                         # Zustand stores
│   │   ├── auth.ts
│   │   ├── config.ts
│   │   ├── features.ts
│   │   └── ui.ts
│   │
│   ├── types/
│   │   ├── config.ts                  # Config types
│   │   ├── features.ts                # Feature flag types
│   │   ├── api.ts                     # API response types
│   │   └── [domain-models].ts
│   │
│   ├── styles/
│   │   ├── theme.ts
│   │   ├── globals.css
│   │   └── mui-overrides.ts
│   │
│   ├── utils/
│   │   ├── validators.ts
│   │   ├── formatters.ts
│   │   ├── date.ts
│   │   └── constants.ts
│   │
│   └── middleware.ts                  # Next.js auth middleware
│
├── .env.local
├── next.config.ts
├── tsconfig.json
└── package.json
```

---

## Configuration System

### Config File Structure

**Location:** `public/config.json`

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
      "customFields": []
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

### Config Loader Implementation

**Location:** `src/lib/config-loader.ts`

```typescript
import { z } from 'zod';
import { AppConfig, FeatureDependencies } from '@/types/config';

// Zod schema for config validation
const ConfigSchema = z.object({
  client: z.object({
    name: z.string().min(1),
    slug: z.string().min(1),
    contactEmail: z.string().email(),
    contactPhone: z.string().optional(),
    website: z.string().url().optional(),
  }),
  branding: z.object({
    logo: z.string(),
    logoDark: z.string().optional(),
    favicon: z.string(),
    appName: z.string(),
    colors: z.object({
      primary: z.string(),
      secondary: z.string(),
      success: z.string(),
      error: z.string(),
      warning: z.string(),
      info: z.string(),
      background: z.string(),
      paper: z.string(),
    }),
    typography: z.object({
      fontFamily: z.string(),
      fontSize: z.number(),
    }),
    mode: z.enum(['light', 'dark']),
  }),
  features: z.object({
    core: z.record(z.boolean()),
    modules: z.record(z.boolean()),
  }),
  settings: z.object({
    locale: z.string(),
    timezone: z.string(),
    currency: z.string(),
    dateFormat: z.string(),
    timeFormat: z.string(),
    pagination: z.object({
      defaultPageSize: z.number(),
      pageSizeOptions: z.array(z.number()),
    }),
    languages: z.object({
      default: z.string(),
      available: z.array(z.string()),
    }),
  }),
  customization: z.object({
    dashboard: z.object({
      welcomeMessage: z.string(),
      showAnalytics: z.boolean(),
      defaultView: z.string(),
    }),
    forms: z.any(),
    pdf: z.any(),
    email: z.any(),
  }),
});

/**
 * Define module dependencies
 * If a module is enabled, its dependencies must also be enabled
 */
export const MODULE_DEPENDENCIES: FeatureDependencies = {
  // Calendar can show deliveries if available
  calendar: {
    optional: ['deliveries'],
    required: [],
  },
  // Analytics aggregates data from multiple modules
  analytics: {
    optional: ['deliveries', 'calendar', 'templates'],
    required: [],
  },
  // Export can export data from all modules
  export: {
    optional: ['deliveries', 'calendar', 'analytics', 'templates', 'whatsapp'],
    required: [],
  },
  // WhatsApp templates require template module
  whatsapp: {
    optional: [],
    required: ['templates'],
  },
  // Distance calculator is standalone
  distance: {
    optional: [],
    required: [],
  },
  // Templates is standalone
  templates: {
    optional: [],
    required: [],
  },
  // Deliveries is standalone
  deliveries: {
    optional: [],
    required: [],
  },
  // Activity log is standalone
  activityLog: {
    optional: [],
    required: [],
  },
  // Multi-language is standalone
  multiLanguage: {
    optional: [],
    required: [],
  },
};

/**
 * Validate config and check feature dependencies
 */
export class ConfigLoader {
  private static instance: ConfigLoader;
  private config: AppConfig | null = null;
  private validationErrors: string[] = [];

  private constructor() {}

  static getInstance(): ConfigLoader {
    if (!ConfigLoader.instance) {
      ConfigLoader.instance = new ConfigLoader();
    }
    return ConfigLoader.instance;
  }

  /**
   * Load and validate config.json
   */
  async loadConfig(): Promise<AppConfig> {
    if (this.config) {
      return this.config;
    }

    try {
      const response = await fetch('/config.json');
      if (!response.ok) {
        throw new Error('Failed to load config.json');
      }

      const rawConfig = await response.json();

      // Validate schema
      const validatedConfig = ConfigSchema.parse(rawConfig);

      // Validate feature dependencies
      this.validateFeatureDependencies(validatedConfig.features.modules);

      this.config = validatedConfig as AppConfig;
      return this.config;
    } catch (error) {
      if (error instanceof z.ZodError) {
        this.validationErrors = error.errors.map(
          (err) => `${err.path.join('.')}: ${err.message}`
        );
        console.error('Config validation errors:', this.validationErrors);
      }
      throw new Error('Invalid configuration file');
    }
  }

  /**
   * Validate that required dependencies are enabled
   */
  private validateFeatureDependencies(modules: Record<string, boolean>): void {
    const errors: string[] = [];

    Object.entries(modules).forEach(([moduleName, isEnabled]) => {
      if (!isEnabled) return;

      const deps = MODULE_DEPENDENCIES[moduleName];
      if (!deps) return;

      // Check required dependencies
      deps.required.forEach((requiredModule) => {
        if (!modules[requiredModule]) {
          errors.push(
            `Module "${moduleName}" requires "${requiredModule}" to be enabled`
          );
        }
      });
    });

    if (errors.length > 0) {
      console.error('Feature dependency errors:', errors);
      throw new Error(
        `Feature dependency validation failed:\n${errors.join('\n')}`
      );
    }
  }

  /**
   * Get config (must be loaded first)
   */
  getConfig(): AppConfig {
    if (!this.config) {
      throw new Error('Config not loaded. Call loadConfig() first.');
    }
    return this.config;
  }

  /**
   * Get validation errors
   */
  getValidationErrors(): string[] {
    return this.validationErrors;
  }

  /**
   * Check if module has unfulfilled optional dependencies
   */
  getMissingOptionalDependencies(moduleName: string): string[] {
    if (!this.config) return [];

    const deps = MODULE_DEPENDENCIES[moduleName];
    if (!deps || deps.optional.length === 0) return [];

    const modules = this.config.features.modules;
    return deps.optional.filter((optDep) => !modules[optDep]);
  }
}

// Export singleton instance
export const configLoader = ConfigLoader.getInstance();

/**
 * Helper: Load config at app initialization
 */
export async function initializeConfig(): Promise<AppConfig> {
  return await configLoader.loadConfig();
}
```

---

## Feature Management

### Feature Manager

**Location:** `src/lib/feature-manager.ts`

```typescript
import { configLoader, MODULE_DEPENDENCIES } from './config-loader';
import { ModuleName, FeatureCheckResult } from '@/types/features';

export class FeatureManager {
  private static instance: FeatureManager;

  private constructor() {}

  static getInstance(): FeatureManager {
    if (!FeatureManager.instance) {
      FeatureManager.instance = new FeatureManager();
    }
    return FeatureManager.instance;
  }

  /**
   * Check if a module is enabled
   */
  isModuleEnabled(moduleName: ModuleName): boolean {
    try {
      const config = configLoader.getConfig();
      return config.features.modules[moduleName] === true;
    } catch {
      return false;
    }
  }

  /**
   * Check if a core feature is enabled
   */
  isCoreFeatureEnabled(featureName: string): boolean {
    try {
      const config = configLoader.getConfig();
      return config.features.core[featureName] === true;
    } catch {
      return false;
    }
  }

  /**
   * Get all enabled modules
   */
  getEnabledModules(): ModuleName[] {
    try {
      const config = configLoader.getConfig();
      return Object.entries(config.features.modules)
        .filter(([_, enabled]) => enabled)
        .map(([name, _]) => name as ModuleName);
    } catch {
      return [];
    }
  }

  /**
   * Check module with dependency validation
   */
  checkModuleWithDependencies(moduleName: ModuleName): FeatureCheckResult {
    const isEnabled = this.isModuleEnabled(moduleName);

    if (!isEnabled) {
      return {
        enabled: false,
        available: false,
        reason: `Module "${moduleName}" is disabled`,
      };
    }

    // Check required dependencies
    const deps = MODULE_DEPENDENCIES[moduleName];
    if (deps && deps.required.length > 0) {
      const missingRequired = deps.required.filter(
        (dep) => !this.isModuleEnabled(dep as ModuleName)
      );

      if (missingRequired.length > 0) {
        return {
          enabled: true,
          available: false,
          reason: `Missing required dependencies: ${missingRequired.join(', ')}`,
          missingDependencies: missingRequired,
        };
      }
    }

    // Check optional dependencies
    const missingOptional = configLoader.getMissingOptionalDependencies(moduleName);

    return {
      enabled: true,
      available: true,
      missingOptionalDependencies: missingOptional,
    };
  }

  /**
   * Get module dependencies
   */
  getModuleDependencies(moduleName: ModuleName) {
    return MODULE_DEPENDENCIES[moduleName] || { required: [], optional: [] };
  }

  /**
   * Check if any optional module is enabled
   */
  hasAnyOptionalModule(): boolean {
    return this.getEnabledModules().length > 0;
  }
}

// Export singleton
export const featureManager = FeatureManager.getInstance();

/**
 * Helper functions for easy access
 */
export const isFeatureEnabled = (moduleName: ModuleName): boolean => {
  return featureManager.isModuleEnabled(moduleName);
};

export const getEnabledFeatures = (): ModuleName[] => {
  return featureManager.getEnabledModules();
};

export const checkFeature = (moduleName: ModuleName): FeatureCheckResult => {
  return featureManager.checkModuleWithDependencies(moduleName);
};
```

---

## Type Definitions

### Config Types

**Location:** `src/types/config.ts`

```typescript
export interface AppConfig {
  client: ClientConfig;
  branding: BrandingConfig;
  features: FeaturesConfig;
  settings: SettingsConfig;
  customization: CustomizationConfig;
}

export interface ClientConfig {
  name: string;
  slug: string;
  contactEmail: string;
  contactPhone?: string;
  website?: string;
}

export interface BrandingConfig {
  logo: string;
  logoDark?: string;
  favicon: string;
  appName: string;
  colors: ColorConfig;
  typography: TypographyConfig;
  mode: 'light' | 'dark';
}

export interface ColorConfig {
  primary: string;
  secondary: string;
  success: string;
  error: string;
  warning: string;
  info: string;
  background: string;
  paper: string;
}

export interface TypographyConfig {
  fontFamily: string;
  fontSize: number;
}

export interface FeaturesConfig {
  core: Record<string, boolean>;
  modules: ModulesConfig;
}

export interface ModulesConfig {
  deliveries: boolean;
  calendar: boolean;
  analytics: boolean;
  templates: boolean;
  whatsapp: boolean;
  export: boolean;
  distance: boolean;
  activityLog: boolean;
  multiLanguage: boolean;
  [key: string]: boolean;
}

export interface SettingsConfig {
  locale: string;
  timezone: string;
  currency: string;
  dateFormat: string;
  timeFormat: string;
  pagination: PaginationConfig;
  languages: LanguagesConfig;
}

export interface PaginationConfig {
  defaultPageSize: number;
  pageSizeOptions: number[];
}

export interface LanguagesConfig {
  default: string;
  available: string[];
}

export interface CustomizationConfig {
  dashboard: DashboardCustomization;
  forms: any;
  pdf: any;
  email: any;
}

export interface DashboardCustomization {
  welcomeMessage: string;
  showAnalytics: boolean;
  defaultView: string;
}

// Feature dependency types
export interface FeatureDependency {
  required: string[];
  optional: string[];
}

export type FeatureDependencies = Record<string, FeatureDependency>;
```

### Feature Types

**Location:** `src/types/features.ts`

```typescript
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

export interface FeatureCheckResult {
  enabled: boolean;
  available: boolean;
  reason?: string;
  missingDependencies?: string[];
  missingOptionalDependencies?: string[];
}

export interface FeatureInfo {
  name: ModuleName;
  label: string;
  description: string;
  enabled: boolean;
  dependencies: {
    required: ModuleName[];
    optional: ModuleName[];
  };
}
```

---

## Helper Functions

### Feature Helpers

**Location:** `src/utils/feature-helpers.ts`

```typescript
import { featureManager } from '@/lib/feature-manager';
import { ModuleName } from '@/types/features';

/**
 * Check if module is fully available (enabled + dependencies met)
 */
export function isModuleAvailable(moduleName: ModuleName): boolean {
  const check = featureManager.checkModuleWithDependencies(moduleName);
  return check.available;
}

/**
 * Get feature-filtered menu items
 */
export function getAvailableMenuItems() {
  const baseItems = [
    { path: '/dashboard', label: 'Dashboard', icon: 'DashboardIcon' },
    { path: '/submissions', label: 'Submissions', icon: 'ListIcon' },
    { path: '/pdfs', label: 'PDFs', icon: 'PictureAsPdfIcon' },
    { path: '/consent', label: 'Consent', icon: 'AssignmentIcon' },
  ];

  const optionalItems = [
    {
      path: '/deliveries',
      label: 'Deliveries',
      icon: 'LocalShippingIcon',
      feature: 'deliveries' as ModuleName,
    },
    {
      path: '/calendar',
      label: 'Calendar',
      icon: 'CalendarTodayIcon',
      feature: 'calendar' as ModuleName,
    },
    {
      path: '/analytics',
      label: 'Analytics',
      icon: 'BarChartIcon',
      feature: 'analytics' as ModuleName,
    },
    {
      path: '/templates',
      label: 'Templates',
      icon: 'EmailIcon',
      feature: 'templates' as ModuleName,
    },
    {
      path: '/export',
      label: 'Export',
      icon: 'DownloadIcon',
      feature: 'export' as ModuleName,
    },
  ];

  const availableOptional = optionalItems.filter((item) =>
    featureManager.isModuleEnabled(item.feature)
  );

  return [...baseItems, ...availableOptional];
}

/**
 * Check if route is accessible
 */
export function isRouteAccessible(path: string): boolean {
  const routeModuleMap: Record<string, ModuleName> = {
    '/deliveries': 'deliveries',
    '/calendar': 'calendar',
    '/analytics': 'analytics',
    '/templates': 'templates',
    '/export': 'export',
  };

  const moduleName = routeModuleMap[path];
  if (!moduleName) {
    // Core route, always accessible
    return true;
  }

  return isModuleAvailable(moduleName);
}

/**
 * Get missing dependencies message
 */
export function getMissingDependenciesMessage(moduleName: ModuleName): string | null {
  const check = featureManager.checkModuleWithDependencies(moduleName);

  if (!check.enabled) {
    return `The ${moduleName} module is not enabled.`;
  }

  if (!check.available && check.missingDependencies) {
    return `The ${moduleName} module requires: ${check.missingDependencies.join(', ')}`;
  }

  return null;
}

/**
 * Filter data based on available modules
 */
export function filterModuleData<T extends Record<string, any>>(
  data: T,
  moduleKeys: Partial<Record<keyof T, ModuleName>>
): Partial<T> {
  const filtered: Partial<T> = { ...data };

  Object.entries(moduleKeys).forEach(([key, moduleName]) => {
    if (!featureManager.isModuleEnabled(moduleName as ModuleName)) {
      delete filtered[key as keyof T];
    }
  });

  return filtered;
}
```

---

## Hooks Implementation

### useConfig Hook

**Location:** `src/hooks/use-config.ts`

```typescript
import { useEffect, useState } from 'react';
import { configLoader } from '@/lib/config-loader';
import { AppConfig } from '@/types/config';

export function useConfig() {
  const [config, setConfig] = useState<AppConfig | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    async function loadConfig() {
      try {
        const loadedConfig = await configLoader.loadConfig();
        setConfig(loadedConfig);
      } catch (err) {
        setError(err as Error);
      } finally {
        setLoading(false);
      }
    }

    loadConfig();
  }, []);

  return {
    config,
    loading,
    error,
    branding: config?.branding,
    settings: config?.settings,
    client: config?.client,
  };
}
```

### useFeatures Hook

**Location:** `src/hooks/use-features.ts`

```typescript
import { useMemo } from 'react';
import { featureManager } from '@/lib/feature-manager';
import { ModuleName, FeatureCheckResult } from '@/types/features';
import { useConfig } from './use-config';

export function useFeatures() {
  const { config, loading } = useConfig();

  const features = useMemo(() => {
    if (!config) return null;

    return {
      // Core features
      hasAuth: config.features.core.auth,
      hasSubmissions: config.features.core.submissions,
      hasPdfs: config.features.core.pdfs,
      hasConsent: config.features.core.consent,
      hasEmails: config.features.core.emails,

      // Optional modules
      hasDeliveries: featureManager.isModuleEnabled('deliveries'),
      hasCalendar: featureManager.isModuleEnabled('calendar'),
      hasAnalytics: featureManager.isModuleEnabled('analytics'),
      hasTemplates: featureManager.isModuleEnabled('templates'),
      hasWhatsApp: featureManager.isModuleEnabled('whatsapp'),
      hasExport: featureManager.isModuleEnabled('export'),
      hasDistance: featureManager.isModuleEnabled('distance'),
      hasActivityLog: featureManager.isModuleEnabled('activityLog'),
      hasMultiLanguage: featureManager.isModuleEnabled('multiLanguage'),
    };
  }, [config]);

  const isEnabled = (moduleName: ModuleName): boolean => {
    return featureManager.isModuleEnabled(moduleName);
  };

  const checkModule = (moduleName: ModuleName): FeatureCheckResult => {
    return featureManager.checkModuleWithDependencies(moduleName);
  };

  const getEnabledModules = (): ModuleName[] => {
    return featureManager.getEnabledModules();
  };

  return {
    ...features,
    isEnabled,
    checkModule,
    getEnabledModules,
    loading,
  };
}
```

### useFeatureGuard Hook

**Location:** `src/hooks/use-feature-guard.ts`

```typescript
import { useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { featureManager } from '@/lib/feature-manager';
import { ModuleName } from '@/types/features';

/**
 * Guard hook to protect routes based on feature flags
 */
export function useFeatureGuard(moduleName: ModuleName, redirectTo = '/dashboard') {
  const router = useRouter();

  useEffect(() => {
    const check = featureManager.checkModuleWithDependencies(moduleName);

    if (!check.available) {
      console.warn(
        `Access denied to ${moduleName}: ${check.reason || 'Module not available'}`
      );
      router.push(redirectTo);
    }
  }, [moduleName, redirectTo, router]);

  const check = featureManager.checkModuleWithDependencies(moduleName);
  return {
    isAvailable: check.available,
    isEnabled: check.enabled,
    reason: check.reason,
    missingDependencies: check.missingDependencies,
  };
}
```

---

## Service Layer

### API Client Setup

**Location:** `src/lib/api-client.ts`

```typescript
import axios, { AxiosInstance, AxiosError, InternalAxiosRequestConfig } from 'axios';
import { authStore } from '@/store/auth';

// Create axios instance
export const apiClient: AxiosInstance = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:5000/api',
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor - Add auth token
apiClient.interceptors.request.use(
  (config: InternalAxiosRequestConfig) => {
    const token = authStore.getState().token;
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error: AxiosError) => {
    return Promise.reject(error);
  }
);

// Response interceptor - Handle errors
apiClient.interceptors.response.use(
  (response) => response,
  (error: AxiosError) => {
    if (error.response?.status === 401) {
      // Token expired or invalid
      authStore.getState().logout();
      window.location.href = '/login';
    }

    if (error.response?.status === 403) {
      // Feature not enabled
      console.error('Feature not available:', error.response.data);
    }

    return Promise.reject(error);
  }
);

export default apiClient;
```

### Base Service Class

**Location:** `src/services/api/base.service.ts`

```typescript
import { apiClient } from '@/lib/api-client';
import { AxiosRequestConfig } from 'axios';

export abstract class BaseService {
  protected baseUrl: string;

  constructor(baseUrl: string) {
    this.baseUrl = baseUrl;
  }

  protected async get<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await apiClient.get<T>(`${this.baseUrl}${url}`, config);
    return response.data;
  }

  protected async post<T>(
    url: string,
    data?: any,
    config?: AxiosRequestConfig
  ): Promise<T> {
    const response = await apiClient.post<T>(`${this.baseUrl}${url}`, data, config);
    return response.data;
  }

  protected async put<T>(
    url: string,
    data?: any,
    config?: AxiosRequestConfig
  ): Promise<T> {
    const response = await apiClient.put<T>(`${this.baseUrl}${url}`, data, config);
    return response.data;
  }

  protected async patch<T>(
    url: string,
    data?: any,
    config?: AxiosRequestConfig
  ): Promise<T> {
    const response = await apiClient.patch<T>(`${this.baseUrl}${url}`, data, config);
    return response.data;
  }

  protected async delete<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await apiClient.delete<T>(`${this.baseUrl}${url}`, config);
    return response.data;
  }
}
```

### Example Core Service

**Location:** `src/services/api/core/submission.service.ts`

```typescript
import { BaseService } from '../base.service';
import { Submission, CreateSubmissionDto, UpdateSubmissionDto } from '@/types/submission';

class SubmissionService extends BaseService {
  constructor() {
    super('/submissions');
  }

  async getAll(params?: any): Promise<Submission[]> {
    return this.get('/', { params });
  }

  async getById(id: string): Promise<Submission> {
    return this.get(`/${id}`);
  }

  async create(data: CreateSubmissionDto): Promise<Submission> {
    return this.post('/', data);
  }

  async update(id: string, data: UpdateSubmissionDto): Promise<Submission> {
    return this.put(`/${id}`, data);
  }

  async delete(id: string): Promise<void> {
    return this.delete(`/${id}`);
  }
}

export const submissionService = new SubmissionService();
```

### Example Optional Module Service

**Location:** `src/services/api/modules/delivery.service.ts`

```typescript
import { BaseService } from '../base.service';
import { Delivery, CreateDeliveryDto } from '@/types/delivery';
import { featureManager } from '@/lib/feature-manager';

class DeliveryService extends BaseService {
  constructor() {
    super('/deliveries');
  }

  private checkFeature() {
    if (!featureManager.isModuleEnabled('deliveries')) {
      throw new Error('Deliveries module is not enabled');
    }
  }

  async getAll(params?: any): Promise<Delivery[]> {
    this.checkFeature();
    return this.get('/', { params });
  }

  async getById(id: string): Promise<Delivery> {
    this.checkFeature();
    return this.get(`/${id}`);
  }

  async create(data: CreateDeliveryDto): Promise<Delivery> {
    this.checkFeature();
    return this.post('/', data);
  }

  async updateStatus(id: string, status: string): Promise<Delivery> {
    this.checkFeature();
    return this.patch(`/${id}/status`, { status });
  }
}

export const deliveryService = new DeliveryService();
```

---

## State Management

### Config Store

**Location:** `src/store/config.ts`

```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import { AppConfig } from '@/types/config';
import { configLoader } from '@/lib/config-loader';

interface ConfigStore {
  config: AppConfig | null;
  loading: boolean;
  error: Error | null;
  loadConfig: () => Promise<void>;
  getConfig: () => AppConfig | null;
}

export const useConfigStore = create<ConfigStore>()(
  persist(
    (set, get) => ({
      config: null,
      loading: false,
      error: null,

      loadConfig: async () => {
        set({ loading: true, error: null });
        try {
          const config = await configLoader.loadConfig();
          set({ config, loading: false });
        } catch (error) {
          set({ error: error as Error, loading: false });
        }
      },

      getConfig: () => get().config,
    }),
    {
      name: 'vdw-config-storage',
      partialize: (state) => ({ config: state.config }),
    }
  )
);
```

### Features Store

**Location:** `src/store/features.ts`

```typescript
import { create } from 'zustand';
import { ModuleName } from '@/types/features';
import { featureManager } from '@/lib/feature-manager';

interface FeaturesStore {
  enabledModules: ModuleName[];
  updateEnabledModules: () => void;
  isModuleEnabled: (module: ModuleName) => boolean;
}

export const useFeaturesStore = create<FeaturesStore>((set, get) => ({
  enabledModules: [],

  updateEnabledModules: () => {
    const modules = featureManager.getEnabledModules();
    set({ enabledModules: modules });
  },

  isModuleEnabled: (module: ModuleName) => {
    return get().enabledModules.includes(module);
  },
}));
```

---

## Routing & Navigation

### Route Builder

**Location:** `src/lib/route-builder.ts`

```typescript
import { featureManager } from './feature-manager';
import { ModuleName } from '@/types/features';

export interface RouteConfig {
  path: string;
  label: string;
  icon?: string;
  module?: ModuleName;
  isCore: boolean;
}

/**
 * Build dynamic routes based on enabled features
 */
export function buildRoutes(): RouteConfig[] {
  const coreRoutes: RouteConfig[] = [
    { path: '/dashboard', label: 'Dashboard', icon: 'DashboardIcon', isCore: true },
    { path: '/submissions', label: 'Submissions', icon: 'ListIcon', isCore: true },
    { path: '/pdfs', label: 'PDFs', icon: 'PictureAsPdfIcon', isCore: true },
    { path: '/consent', label: 'Consent', icon: 'AssignmentIcon', isCore: true },
  ];

  const optionalRoutes: RouteConfig[] = [
    {
      path: '/deliveries',
      label: 'Deliveries',
      icon: 'LocalShippingIcon',
      module: 'deliveries',
      isCore: false,
    },
    {
      path: '/calendar',
      label: 'Calendar',
      icon: 'CalendarTodayIcon',
      module: 'calendar',
      isCore: false,
    },
    {
      path: '/analytics',
      label: 'Analytics',
      icon: 'BarChartIcon',
      module: 'analytics',
      isCore: false,
    },
    {
      path: '/templates',
      label: 'Templates',
      icon: 'EmailIcon',
      module: 'templates',
      isCore: false,
    },
    {
      path: '/export',
      label: 'Export',
      icon: 'DownloadIcon',
      module: 'export',
      isCore: false,
    },
  ];

  // Filter optional routes based on enabled modules
  const enabledOptionalRoutes = optionalRoutes.filter(
    (route) => route.module && featureManager.isModuleEnabled(route.module)
  );

  return [...coreRoutes, ...enabledOptionalRoutes];
}
```

### Next.js Middleware

**Location:** `src/middleware.ts`

```typescript
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

// Public routes that don't require authentication
const publicRoutes = ['/login', '/consent', '/pdf'];

// Core protected routes (always accessible when authenticated)
const coreRoutes = ['/dashboard', '/submissions', '/pdfs', '/consent', '/settings'];

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Check if route is public
  const isPublicRoute = publicRoutes.some((route) => pathname.startsWith(route));
  if (isPublicRoute) {
    return NextResponse.next();
  }

  // Check authentication
  const token = request.cookies.get('auth-token');
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // Core routes are always accessible
  const isCoreRoute = coreRoutes.some((route) => pathname.startsWith(route));
  if (isCoreRoute) {
    return NextResponse.next();
  }

  // Optional module routes will be checked client-side
  return NextResponse.next();
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico|assets).*)'],
};
```

---

## Component Patterns

### Feature Guard Component

**Location:** `src/components/core/guards/FeatureGuard.tsx`

```typescript
'use client';

import { ReactNode } from 'react';
import { Alert, AlertTitle, Box } from '@mui/material';
import { useFeatures } from '@/hooks/use-features';
import { ModuleName } from '@/types/features';
import { getMissingDependenciesMessage } from '@/utils/feature-helpers';

interface FeatureGuardProps {
  feature: ModuleName;
  children: ReactNode;
  fallback?: ReactNode;
  showAlert?: boolean;
}

export function FeatureGuard({
  feature,
  children,
  fallback,
  showAlert = true,
}: FeatureGuardProps) {
  const { checkModule } = useFeatures();
  const check = checkModule(feature);

  if (!check.enabled) {
    if (showAlert) {
      return (
        <Box p={3}>
          <Alert severity="warning">
            <AlertTitle>Feature Not Available</AlertTitle>
            The {feature} module is not enabled for this deployment.
          </Alert>
        </Box>
      );
    }
    return fallback ? <>{fallback}</> : null;
  }

  if (!check.available) {
    const message = getMissingDependenciesMessage(feature);
    if (showAlert) {
      return (
        <Box p={3}>
          <Alert severity="error">
            <AlertTitle>Missing Dependencies</AlertTitle>
            {message}
          </Alert>
        </Box>
      );
    }
    return fallback ? <>{fallback}</> : null;
  }

  return <>{children}</>;
}
```

### Conditional Render Hook

**Location:** `src/hooks/use-conditional-render.ts`

```typescript
import { ReactNode } from 'react';
import { ModuleName } from '@/types/features';
import { featureManager } from '@/lib/feature-manager';

/**
 * Hook to conditionally render components based on features
 */
export function useConditionalRender() {
  const renderIfEnabled = (
    module: ModuleName,
    component: ReactNode,
    fallback: ReactNode = null
  ): ReactNode => {
    const check = featureManager.checkModuleWithDependencies(module);
    return check.available ? component : fallback;
  };

  const renderWithFallback = (
    condition: boolean,
    component: ReactNode,
    fallback: ReactNode
  ): ReactNode => {
    return condition ? component : fallback;
  };

  return {
    renderIfEnabled,
    renderWithFallback,
  };
}
```

---

## Theme System

### Dynamic Theme Provider

**Location:** `src/app/layout.tsx`

```typescript
'use client';

import { ThemeProvider, CssBaseline } from '@mui/material';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { useEffect, useState } from 'react';
import { getTheme } from '@/styles/theme';
import { useConfigStore } from '@/store/config';

const queryClient = new QueryClient();

export default function RootLayout({ children }: { children: React.ReactNode }) {
  const { config, loadConfig } = useConfigStore();
  const [theme, setTheme] = useState(getTheme());

  useEffect(() => {
    loadConfig();
  }, [loadConfig]);

  useEffect(() => {
    if (config) {
      const newTheme = getTheme(config.branding.mode);
      setTheme(newTheme);
    }
  }, [config]);

  if (!config) {
    return <div>Loading...</div>;
  }

  return (
    <html lang={config.settings.locale}>
      <head>
        <link rel="icon" href={config.branding.favicon} />
        <title>{config.branding.appName}</title>
      </head>
      <body>
        <QueryClientProvider client={queryClient}>
          <ThemeProvider theme={theme}>
            <CssBaseline />
            {children}
          </ThemeProvider>
        </QueryClientProvider>
      </body>
    </html>
  );
}
```

---

## Error Handling

### Error Boundary for Features

**Location:** `src/components/core/error/FeatureErrorBoundary.tsx`

```typescript
'use client';

import React, { Component, ReactNode } from 'react';
import { Alert, AlertTitle, Box, Button } from '@mui/material';

interface Props {
  children: ReactNode;
  featureName?: string;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class FeatureErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Feature error:', error, errorInfo);
  }

  handleReset = () => {
    this.setState({ hasError: false, error: null });
  };

  render() {
    if (this.state.hasError) {
      return (
        <Box p={3}>
          <Alert severity="error">
            <AlertTitle>
              {this.props.featureName
                ? `Error in ${this.props.featureName}`
                : 'Feature Error'}
            </AlertTitle>
            {this.state.error?.message || 'An unexpected error occurred'}
            <Box mt={2}>
              <Button variant="outlined" size="small" onClick={this.handleReset}>
                Try Again
              </Button>
            </Box>
          </Alert>
        </Box>
      );
    }

    return this.props.children;
  }
}
```

---

## Summary

This frontend implementation guide provides:

1. **Complete project structure** for Next.js 15
2. **Configuration system** with validation and dependency checking
3. **Feature management** with guards and conditional rendering
4. **Type-safe implementations** using TypeScript
5. **Helper functions** for feature checking and data filtering
6. **Custom hooks** for accessing config and features
7. **Service layer** with base classes and API integration
8. **State management** using Zustand
9. **Dynamic routing** based on enabled features
10. **Component patterns** for feature guards
11. **Theme system** with dynamic configuration
12. **Error handling** for feature-related issues

All code is production-ready and follows Next.js 15 best practices with full TypeScript support.
