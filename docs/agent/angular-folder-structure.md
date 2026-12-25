# Recommended Angular Folder Structure (Modern Standalone Architecture)

This feature-based folder structure organizes your `src/app/` directory by business domain rather than file type, ensuring related components, services, models, and routes stay together and lazy-load cleanly.

## Directory Tree

```text
src/
├── app/
│   ├── core/                  # Singleton services & app-wide logic (imported once)
│   │   ├── auth/              # AuthService, login state, token storage
│   │   ├── guards/            # Route guards (authGuard, roleGuard)
│   │   ├── interceptors/      # HTTP interceptors (JWT token injection, error handling)
│   │   └── models/            # Global TypeScript interfaces (User, ApiResponse)
│   │
│   ├── shared/                # Reusable, "dumb" UI pieces (no business logic)
│   │   ├── components/        # Reusable buttons, modals, data tables, loaders
│   │   ├── directives/        # Custom attribute/structural directives
│   │   ├── pipes/             # Formatting pipes (currency, date, status)
│   │   └── utils/             # Pure helper functions
│   │
│   ├── layout/                # App shell wrappers
│   │   ├── navbar/
│   │   ├── sidebar/
│   │   └── main-layout.ts
│   │
│   ├── features/              # Business domains (lazy-loaded via routes)
│   │   ├── dashboard/
│   │   │   ├── components/    # Feature-specific sub-components
│   │   │   ├── services/      # Dashboard API calls
│   │   │   ├── dashboard.ts   # Main page component
│   │   │   └── dashboard.routes.ts
│   │   └── users/
│   │       ├── models/
│   │       ├── services/
│   │       ├── pages/         # user-list, user-detail
│   │       └── users.routes.ts
│   │
│   ├── app.config.ts          # App providers (provideRouter, provideHttpClient)
│   ├── app.routes.ts          # Top-level lazy-loaded route definitions
│   └── app.ts                 # Root <app-root> component
│
├── environments/              # Environment configs (API base URLs for dev/prod)
└── styles.css                 # Global styles & Tailwind CSS imports
```

## Folder Responsibilities

### 1. `core/` (Singletons & Global Logic)
Put anything instantiated once across the entire application here—such as your Spring Boot JWT `HttpInterceptor`, route guards, and global user session state.

### 2. `shared/` (Stateless UI & Utilities)
Keep `shared/` strictly stateless. Only put reusable UI components, pipes, directives, and pure utility functions here. Never place API calls or feature-specific state in `shared/`.

### 3. `layout/` (Application Shell)
Contains structural wrapper components like the top navigation bar, sidebar, footer, and main layout container that wraps routed feature views.

### 4. `features/` (Business Domains & Pages)
Isolate `features/` by business domain. Think of each feature as a self-contained mini-app (e.g., `orders`, `products`, `users`), while the **pages** are the actual routed screens inside that feature:

```text
features/
└── products/
    ├── pages/                  # Full screens mapped to URLs
    │   ├── product-list.ts     # /products
    │   └── product-detail.ts   # /products/:id
    ├── components/             # Widgets only used on product pages
    │   └── product-card.ts
    ├── services/
    │   └── product.service.ts  # Calls Spring Boot /api/products
    ├── models/
    │   └── product.model.ts    # Matches your Spring Boot DTO
    └── products.routes.ts      # Connects the URLs to the pages
```

* **Single-page features:** If a feature only has one screen (like `dashboard` or `settings`), you can skip the `pages/` subfolder and place `dashboard.ts` directly inside `features/dashboard/`.
* **Lazy loading:** Each feature owns a `*.routes.ts` file referenced by `app.routes.ts` using `loadChildren` or `loadComponent`.
