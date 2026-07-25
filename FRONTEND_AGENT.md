# Frontend Agent Template — Production-Grade React + PrimeReact Stack

**Author:** Senior Full-Stack Developer  
**Last Updated:** July 2026  
**Stack:** React 18+, PrimeReact, Zustand, TypeScript, Vite  
**Target:** Mobile-responsive, scalable, maintainable frontend architecture  

---

## 🎯 Core Principles

1. **Single Responsibility** — Each component, hook, and utility has one job.
2. **Reusability Over Duplication** — Shared components in `/components/common`.
3. **Type Safety** — Full TypeScript coverage; no `any` types in production code.
4. **Performance First** — Lazy loading, memoization, code splitting at route level.
5. **Accessible & Mobile-First** — WCAG 2.1 AA minimum; test on 375px+ viewports.
6. **State Discipline** — Zustand for global state; React hooks for local state.

---

## 📁 Folder Structure

```
project-root/
├── public/                          # Static assets
│   ├── icons/
│   ├── images/
│   └── fonts/
│
├── src/
│   ├── index.css                    # Global styles (Tailwind + custom)
│   ├── main.tsx                     # App entry point
│   ├── App.tsx                      # Root component + routing
│   ├── vite-env.d.ts                # Vite type declarations
│   │
│   ├── config/                      # Environment & config
│   │   ├── api.config.ts            # API base URL, timeout config
│   │   ├── auth.config.ts           # Auth constants
│   │   └── app.constants.ts         # App-wide constants
│   │
│   ├── hooks/                       # Custom React hooks
│   │   ├── useAuth.ts               # Auth context hook
│   │   ├── useFetch.ts              # Data fetching with cache
│   │   ├── useDebounce.ts           # Debounce utility
│   │   ├── useLocalStorage.ts       # Local storage sync hook
│   │   ├── useMediaQuery.ts         # Responsive breakpoints
│   │   └── index.ts                 # Barrel export
│   │
│   ├── store/                       # Zustand global state
│   │   ├── authStore.ts             # Authentication state
│   │   ├── uiStore.ts               # UI state (modals, sidebars, theme)
│   │   ├── dataStore.ts             # Cached API data
│   │   └── index.ts                 # Barrel export
│   │
│   ├── api/                         # API client layer
│   │   ├── client.ts                # Axios/fetch client config
│   │   ├── interceptors.ts          # Request/response interceptors
│   │   ├── auth.api.ts              # Auth endpoints
│   │   ├── user.api.ts              # User endpoints
│   │   ├── data.api.ts              # Generic data endpoints
│   │   └── types.ts                 # API response types
│   │
│   ├── components/
│   │   ├── common/                  # Reusable UI components (PrimeReact wrappers)
│   │   │   ├── Button.tsx           # Custom button wrapper
│   │   │   ├── Card.tsx             # Custom card wrapper
│   │   │   ├── Modal.tsx            # Custom modal wrapper
│   │   │   ├── Input.tsx            # Custom input wrapper
│   │   │   ├── Badge.tsx            # Custom badge wrapper
│   │   │   ├── Loader.tsx           # Loading spinner
│   │   │   ├── EmptyState.tsx       # No data state
│   │   │   ├── ErrorBoundary.tsx    # Error fallback
│   │   │   └── index.ts             # Barrel export
│   │   │
│   │   ├── layout/                  # Layout components (persistent across routes)
│   │   │   ├── Header.tsx           # Top navigation
│   │   │   ├── Sidebar.tsx          # Side navigation
│   │   │   ├── Footer.tsx           # Footer
│   │   │   ├── MainLayout.tsx       # Main layout wrapper
│   │   │   └── AuthLayout.tsx       # Auth page layout (no header/sidebar)
│   │   │
│   │   ├── auth/                    # Auth-specific components
│   │   │   ├── LoginForm.tsx        # Login form
│   │   │   ├── RegisterForm.tsx     # Register form
│   │   │   ├── ProtectedRoute.tsx   # Auth guard component
│   │   │   └── index.ts             # Barrel export
│   │   │
│   │   ├── dashboard/               # Feature: Dashboard
│   │   │   ├── Dashboard.tsx        # Dashboard page
│   │   │   ├── StatCard.tsx         # Stat card component
│   │   │   ├── ChartWidget.tsx      # Chart wrapper
│   │   │   └── index.ts             # Barrel export
│   │   │
│   │   ├── users/                   # Feature: Users CRUD
│   │   │   ├── UserList.tsx         # Users list page
│   │   │   ├── UserDetail.tsx       # User detail page
│   │   │   ├── UserForm.tsx         # Create/Edit form
│   │   │   ├── UserRow.tsx          # List row component
│   │   │   └── index.ts             # Barrel export
│   │   │
│   │   └── [feature]/               # Other features follow same pattern
│   │       ├── [Feature].tsx        # Main page
│   │       ├── [FeatureSub].tsx     # Sub-components
│   │       └── index.ts
│   │
│   ├── pages/                       # Page components (route-level)
│   │   ├── LoginPage.tsx
│   │   ├── DashboardPage.tsx
│   │   ├── UsersPage.tsx
│   │   ├── NotFoundPage.tsx
│   │   └── index.ts
│   │
│   ├── utils/                       # Utility functions
│   │   ├── formatters.ts            # Date, currency, etc.
│   │   ├── validators.ts            # Form validators
│   │   ├── localStorage.ts          # LS helpers
│   │   ├── errorHandler.ts          # Error parsing
│   │   ├── logger.ts                # Console logging wrapper
│   │   └── index.ts                 # Barrel export
│   │
│   ├── types/                       # Shared TypeScript types
│   │   ├── common.ts                # Common interfaces
│   │   ├── api.ts                   # API response types
│   │   ├── store.ts                 # Store types
│   │   └── index.ts                 # Barrel export
│   │
│   ├── styles/                      # Global styles & theme
│   │   ├── tailwind.config.js       # Tailwind config
│   │   ├── globals.css              # Reset + globals
│   │   ├── theme.css                # PrimeReact theme overrides
│   │   └── variables.css            # CSS custom properties
│   │
│   └── router/                      # React Router config
│       ├── routes.ts                # Route definitions
│       └── Router.tsx               # Router component
│
├── .env.example                     # Environment template
├── .env.local                       # Local env (gitignored)
├── .gitignore
├── tsconfig.json                    # TypeScript config
├── vite.config.ts                   # Vite config
├── tailwind.config.js               # Tailwind CSS config
├── postcss.config.js                # PostCSS config
├── package.json
├── pnpm-lock.yaml                   # Lock file (use pnpm over npm)
└── README.md
```

---

## 🔧 Setup & Installation

### Prerequisites
- Node.js 18.x+
- pnpm 8.x+ (faster than npm)

### Initial Setup

```bash
# Create project
npm create vite@latest my-app -- --template react-ts
cd my-app

# Install dependencies
pnpm install

# Install PrimeReact & deps
pnpm add primereact primeicons

# Install state management
pnpm add zustand

# Install routing
pnpm add react-router-dom

# Install HTTP client
pnpm add axios

# Install styling
pnpm add tailwindcss postcss autoprefixer
pnpm add -D @tailwindcss/typography @tailwindcss/forms

# Dev dependencies
pnpm add -D typescript @types/react @types/node
pnpm add -D eslint prettier eslint-config-prettier

# Initialize Tailwind
npx tailwindcss init -p
```

---

## 📝 Key Implementation Patterns

### 1. **State Management with Zustand**

**`src/store/authStore.ts`**
```typescript
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

interface AuthState {
  user: User | null;
  token: string | null;
  isLoading: boolean;
  error: string | null;
  setUser: (user: User) => void;
  setToken: (token: string) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>()(
  devtools(
    persist(
      (set) => ({
        user: null,
        token: localStorage.getItem('token'),
        isLoading: false,
        error: null,
        setUser: (user) => set({ user }),
        setToken: (token) => {
          localStorage.setItem('token', token);
          set({ token });
        },
        logout: () => {
          localStorage.removeItem('token');
          set({ user: null, token: null });
        },
      }),
      { name: 'auth-storage' }
    )
  )
);
```

### 2. **Custom Hook: Data Fetching**

**`src/hooks/useFetch.ts`**
```typescript
import { useEffect, useState, useCallback } from 'react';

interface UseFetchOptions {
  skip?: boolean;
  cache?: boolean;
}

export function useFetch<T>(
  url: string,
  options: UseFetchOptions = {}
) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  const refetch = useCallback(async () => {
    try {
      setLoading(true);
      const response = await fetch(url);
      if (!response.ok) throw new Error('Fetch failed');
      const json = await response.json();
      setData(json);
    } catch (err) {
      setError(err as Error);
    } finally {
      setLoading(false);
    }
  }, [url]);

  useEffect(() => {
    if (!options.skip) {
      refetch();
    }
  }, [url, options.skip, refetch]);

  return { data, loading, error, refetch };
}
```

### 3. **Reusable Component: Custom Button**

**`src/components/common/Button.tsx`**
```typescript
import React from 'react';
import { Button as PrimeButton, ButtonProps as PrimeButtonProps } from 'primereact/button';

interface ButtonProps extends PrimeButtonProps {
  variant?: 'primary' | 'secondary' | 'danger' | 'ghost';
  size?: 'small' | 'medium' | 'large';
}

export const Button: React.FC<ButtonProps> = ({
  variant = 'primary',
  size = 'medium',
  className = '',
  ...props
}) => {
  const sizeClass = {
    small: 'p-button-sm',
    medium: 'p-button-md',
    large: 'p-button-lg',
  }[size];

  const variantClass = {
    primary: 'p-button-raised',
    secondary: 'p-button-outlined',
    danger: 'p-button-danger',
    ghost: 'p-button-text',
  }[variant];

  return (
    <PrimeButton
      className={`${sizeClass} ${variantClass} ${className}`}
      {...props}
    />
  );
};
```

### 4. **API Client with Interceptors**

**`src/api/client.ts`**
```typescript
import axios, { AxiosInstance } from 'axios';
import { useAuthStore } from '../store/authStore';

const apiClient: AxiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:3000/api',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor
apiClient.interceptors.request.use(
  (config) => {
    const token = useAuthStore.getState().token;
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      useAuthStore.getState().logout();
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

### 5. **Protected Route Component**

**`src/components/auth/ProtectedRoute.tsx`**
```typescript
import { Navigate } from 'react-router-dom';
import { useAuthStore } from '../../store/authStore';

interface ProtectedRouteProps {
  children: React.ReactNode;
}

export const ProtectedRoute: React.FC<ProtectedRouteProps> = ({ children }) => {
  const { token } = useAuthStore();

  if (!token) {
    return <Navigate to="/login" replace />;
  }

  return <>{children}</>;
};
```

### 6. **Responsive Layout**

**`src/components/layout/MainLayout.tsx`**
```typescript
import React, { useState } from 'react';
import { useMediaQuery } from '../../hooks/useMediaQuery';
import Header from './Header';
import Sidebar from './Sidebar';

interface MainLayoutProps {
  children: React.ReactNode;
}

export const MainLayout: React.FC<MainLayoutProps> = ({ children }) => {
  const [sidebarVisible, setSidebarVisible] = useState(true);
  const isMobile = useMediaQuery('(max-width: 768px)');

  return (
    <div className="flex h-screen bg-gray-50">
      {/* Sidebar - Hidden on mobile by default */}
      {(!isMobile || sidebarVisible) && (
        <Sidebar onClose={() => setSidebarVisible(false)} />
      )}

      {/* Main content */}
      <div className="flex-1 flex flex-col overflow-hidden">
        <Header onMenuClick={() => setSidebarVisible(!sidebarVisible)} />
        <main className="flex-1 overflow-auto p-4 md:p-6">
          {children}
        </main>
      </div>
    </div>
  );
};
```

---

## 🎨 Styling Strategy

### Tailwind + PrimeReact Theme Override

**`src/styles/theme.css`**
```css
:root {
  --primary-color: #3b82f6;
  --primary-dark: #1e40af;
  --secondary-color: #8b5cf6;
  --danger-color: #ef4444;
  --text-primary: #1f2937;
  --text-secondary: #6b7280;
  --border-color: #e5e7eb;
  --bg-light: #f9fafb;
}

/* Override PrimeReact components */
.p-button.p-button-raised {
  background: var(--primary-color);
  border-color: var(--primary-color);
}

.p-button.p-button-raised:hover {
  background: var(--primary-dark);
}

/* Utility classes for mobile-first */
@media (max-width: 640px) {
  .sm\:hidden {
    display: none !important;
  }
}
```

**`tailwind.config.js`**
```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: 'var(--primary-color)',
        secondary: 'var(--secondary-color)',
      },
      spacing: {
        '128': '32rem',
      },
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
  ],
};
```

---

## 📋 Component Pattern Examples

### Reusable List Component

**`src/components/common/Table.tsx`**
```typescript
import React from 'react';
import { DataTable } from 'primereact/datatable';
import { Column } from 'primereact/column';

interface TableColumn {
  field: string;
  header: string;
  sortable?: boolean;
  width?: string;
}

interface TableProps<T> {
  data: T[];
  columns: TableColumn[];
  loading?: boolean;
  onRowClick?: (row: T) => void;
}

export const Table = React.forwardRef<HTMLDivElement, TableProps<any>>(
  ({ data, columns, loading, onRowClick }, ref) => (
    <DataTable
      ref={ref}
      value={data}
      loading={loading}
      onRowClick={(e) => onRowClick?.(e.data)}
      responsiveLayout="scroll"
      paginator
      rows={10}
      rowsPerPageOptions={[5, 10, 20]}
      className="p-datatable-striped"
    >
      {columns.map((col) => (
        <Column
          key={col.field}
          field={col.field}
          header={col.header}
          sortable={col.sortable}
          style={{ width: col.width }}
        />
      ))}
    </DataTable>
  )
);
```

### Form Component with Validation

**`src/components/users/UserForm.tsx`**
```typescript
import React, { useState } from 'react';
import { Button, Input, Card } from '../common';
import { validateEmail, validateRequired } from '../../utils/validators';

interface UserFormProps {
  onSubmit: (data: UserFormData) => Promise<void>;
  initialData?: UserFormData;
}

export const UserForm: React.FC<UserFormProps> = ({ onSubmit, initialData }) => {
  const [formData, setFormData] = useState(initialData || {});
  const [errors, setErrors] = useState<Record<string, string>>({});
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    const newErrors: Record<string, string> = {};

    if (!validateRequired(formData.email)) newErrors.email = 'Email required';
    if (!validateEmail(formData.email)) newErrors.email = 'Invalid email';

    if (Object.keys(newErrors).length > 0) {
      setErrors(newErrors);
      return;
    }

    try {
      setLoading(true);
      await onSubmit(formData);
    } finally {
      setLoading(false);
    }
  };

  return (
    <Card>
      <form onSubmit={handleSubmit} className="space-y-4">
        <Input
          label="Email"
          value={formData.email}
          onChange={(e) => setFormData({ ...formData, email: e.target.value })}
          error={errors.email}
        />
        <Button type="submit" loading={loading}>
          Save
        </Button>
      </form>
    </Card>
  );
};
```

---

## 🚀 Performance Optimization

### Code Splitting by Route

**`src/router/routes.ts`**
```typescript
import { lazy, Suspense } from 'react';
import { Loader } from '../components/common/Loader';

const DashboardPage = lazy(() => import('../pages/DashboardPage'));
const UsersPage = lazy(() => import('../pages/UsersPage'));

export const routes = [
  {
    path: '/dashboard',
    element: (
      <Suspense fallback={<Loader />}>
        <DashboardPage />
      </Suspense>
    ),
  },
  {
    path: '/users',
    element: (
      <Suspense fallback={<Loader />}>
        <UsersPage />
      </Suspense>
    ),
  },
];
```

### Component Memoization

```typescript
import { memo } from 'react';

interface UserRowProps {
  user: User;
  onClick: (user: User) => void;
}

export const UserRow = memo<UserRowProps>(({ user, onClick }) => {
  return (
    <tr onClick={() => onClick(user)}>
      <td>{user.name}</td>
      <td>{user.email}</td>
    </tr>
  );
}, (prev, next) => {
  return prev.user.id === next.user.id;
});
```

---

## 🧪 Testing & Quality

### Unit Test Example (Vitest)

```typescript
// src/utils/__tests__/validators.test.ts
import { describe, it, expect } from 'vitest';
import { validateEmail } from '../validators';

describe('validators', () => {
  it('should validate correct email', () => {
    expect(validateEmail('test@example.com')).toBe(true);
  });

  it('should reject invalid email', () => {
    expect(validateEmail('invalid')).toBe(false);
  });
});
```

### ESLint & Prettier

**.eslintrc.cjs**
```javascript
module.exports = {
  root: true,
  env: { browser: true, es2020: true },
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'plugin:@typescript-eslint/recommended',
    'prettier',
  ],
  rules: {
    'react/react-in-jsx-scope': 'off',
    '@typescript-eslint/no-explicit-any': 'error',
  },
};
```

**.prettierrc**
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

---

## 🔐 Security Best Practices

1. **Sanitize User Input** — Use DOMPurify for HTML content
2. **HTTPS Only** — Enforce in production
3. **CSRF Protection** — Include token in headers
4. **XSS Prevention** — React escapes by default; use `dangerouslySetInnerHTML` sparingly
5. **Secrets Management** — Use `.env.local` (gitignored); never commit secrets
6. **Content Security Policy** — Set CSP headers on server

**.env.example**
```
VITE_API_URL=http://localhost:3000/api
VITE_APP_NAME=MyApp
VITE_ENVIRONMENT=development
```

---

## 📱 Mobile Responsiveness Checklist

- [ ] Minimum viewport width: 375px (iPhone SE)
- [ ] Touch targets ≥ 44px (iOS) / 48px (Android)
- [ ] Test on Chrome DevTools device emulation
- [ ] Sidebar collapses on mobile (Tailwind: `hidden md:block`)
- [ ] Images use `srcSet` or lazy loading
- [ ] Forms have proper input types (email, tel, number)
- [ ] No horizontal scroll on mobile

---

## 🎯 Common Workflows

### Adding a New Feature

1. Create folder in `src/components/[feature]/`
2. Define types in `src/types/`
3. Create API calls in `src/api/[feature].api.ts`
4. Add Zustand store slice if needed
5. Build components (list → detail → form)
6. Add route in `src/router/routes.ts`
7. Create tests in `__tests__` folder

### Adding Global State

1. Create store in `src/store/[feature]Store.ts`
2. Export hook: `export const use[Feature]Store = create(...)`
3. Use in component: `const { data } = use[Feature]Store()`
4. Keep stores small and focused

### Error Handling

```typescript
// Centralized error handler
export const handleApiError = (error: unknown): string => {
  if (axios.isAxiosError(error)) {
    return error.response?.data?.message || 'API Error';
  }
  return 'Unknown error occurred';
};
```

---

## 📊 Build & Deploy

### Development
```bash
pnpm run dev
```

### Production Build
```bash
pnpm run build
pnpm run preview
```

### Environment-specific Builds
```bash
VITE_ENVIRONMENT=production pnpm run build
```

### Deployment (Vercel/Netlify)
```bash
# Environment variables should be set in platform dashboard
# Build command: pnpm run build
# Output directory: dist/
```

---

## 🔗 Useful Links

- [React 18 Docs](https://react.dev)
- [PrimeReact Component Library](https://primereact.dev)
- [Zustand Docs](https://github.com/pmndrs/zustand)
- [Tailwind CSS](https://tailwindcss.com)
- [React Router](https://reactrouter.com)
- [Vite](https://vitejs.dev)

---

## 🚨 Common Pitfalls to Avoid

| Pitfall | Solution |
|---------|----------|
| Using `any` types | Enforce strict TypeScript |
| Over-fetching data | Implement pagination, filtering |
| Component re-renders | Use `memo()`, `useMemo()` appropriately |
| Global state for everything | Keep only app-wide state in Zustand |
| Missing error boundaries | Wrap features in `<ErrorBoundary />` |
| No loading states | Always show feedback during async ops |
| Hardcoded values | Move to `config/` and `types/` |

---

**Status:** Template ready for new projects ✅  
**Last Reviewed:** July 2026
