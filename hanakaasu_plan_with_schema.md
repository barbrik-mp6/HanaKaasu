# Hanakaasu Finance App: Development Plan

## **1. Overview**

Hanakaasu is an offline-first finance management app built as a Progressive Web App (PWA). It runs entirely in the browser, supports mobile offline usage, and allows installation as a native app. The app uses **IndexedDB** for local data storage, **React** for the frontend, and follows a modular file structure for scalability.

## **2. Tech Stack Selection**

The stack prioritizes offline functionality, performance, and ease of use for beginners:

| **Category**           | **Technology**                                                         | **Why?**                                                                        |
| ---------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Frontend Framework** | React 18+ (Create React App or Vite PWA Template)                      | Component-based architecture, large ecosystem, PWA support out-of-the-box.      |
| **UI Library**         | Material-UI (MUI) v5 or Chakra UI v2                                   | Pre-built components, accessibility, theming support.                           |
| **State Management**   | Redux Toolkit (for complex state) or Zustand (lightweight alternative) | Centralized state management, easier debugging.                                 |
| **Offline Storage**    | IndexedDB via Dexie.js v3+                                             | Structured data storage, relationships, transactions, better than localStorage. |
| **PWA Features**       | Workbox v6+ (service worker), Web App Manifest                         | Caching, offline pages, installable on mobile/desktop.                          |
| **Build Tools**        | Vite + PWA Plugin or Create React App                                  | Fast builds, HMR (Hot Module Replacement), optimized production bundles.        |
| **Package Manager**    | npm or pnpm                                                            | Standard for JavaScript projects.                                               |

## **3. Data Schema (IndexedDB Structure)**

### Core Data Models

#### 1. **Transactions** (Primary Entity)

```json
{
  "id": "uuid",
  "name": "string",
  "description": "string",
  "amount": "decimal",
  "time": "datetime",
  "transaction_time": "datetime",
  "transaction_type": "enum[income, expense, transfer]",
  "category_type": "enum[income, expense]",
  "status": "enum[active, archived]",
  "is_completed": "boolean",
  "is_recurring_transaction": "boolean",
  "recurring_period": "string",
  "recurring_id": "uuid",
  "account_id": "uuid",
  "category_id": "uuid",
  "from_account_id": "uuid",
  "to_account_id": "uuid",
  "parent_id": "uuid",
  "tag_ids": "array[uuid]",
  "user_id": "uuid"
}
```

#### 2. **Accounts**

```json
{
  "id": "uuid",
  "name": "string",
  "account_type": "enum[cash, bank, wallet]",
  "account_number": "string",
  "bank_name": "string",
  "currency": "string",
  "is_default": "boolean",
  "is_excluded": "boolean",
  "balance": "decimal",
  "user_id": "uuid"
}
```

#### 3. **Categories**

```json
{
  "id": "uuid",
  "name": "string",
  "category_type": "enum[income, expense]",
  "icon": "string",
  "color": "string",
  "parent_id": "uuid",
  "user_id": "uuid"
}
```

#### 4. **Tags**

```json
{
  "id": "uuid",
  "name": "string",
  "description": "string",
  "color": "string",
  "user_id": "uuid"
}
```

#### 5. **Budgets**

```json
{
  "id": "uuid",
  "name": "string",
  "budget_type": "enum[category, account]",
  "budget_period": "enum[daily, weekly, monthly, yearly]",
  "amount": "decimal",
  "spent_amount": "decimal",
  "category_id": "uuid",
  "account_id": "uuid",
  "user_id": "uuid"
}
```

#### 6. **Goals**

```json
{
  "id": "uuid",
  "name": "string",
  "goal_type": "enum[saving, spending]",
  "target_amount": "decimal",
  "current_amount": "decimal",
  "target_date": "date",
  "user_id": "uuid"
}
```

#### 7. **User Settings** (Single Local Profile)

```json
{
  "id": "uuid",
  "name": "string",
  "currency": "string",
  "timezone": "string",
  "theme": "enum[light, dark, auto]",
  "language": "string",
  "created_at": "datetime",
  "last_backup": "datetime"
}
```

## **4. Project File Structure**

The structure is organized by **functionality** (not file type) to make it intuitive for beginners:

```
hanakaasu-finance-app/
├── public/
│   ├── index.html
│   ├── manifest.json
│   ├── icons/
│   │   ├── icon-192x192.png
│   │   └── icon-512x512.png
│   ├── favicon.ico
│   └── offline.html
├── src/
│   ├── index.js
│   ├── App.js
│   ├── serviceWorkerRegistration.js
│   ├── components/
│   │   ├── ui/
│   │   ├── forms/
│   │   ├── charts/
│   │   └── layout/
│   ├── pages/
│   │   ├── Dashboard/
│   │   ├── Transactions/
│   │   ├── Accounts/
│   │   ├── Categories/
│   │   ├── Budgets/
│   │   ├── Goals/
│   │   ├── Reports/
│   │   └── Settings/
│   ├── hooks/
│   ├── services/
│   │   ├── database/
│   │   ├── repositories/
│   │   ├── export/
│   │   ├── import/
│   │   ├── calculations/
│   │   └── sync/
│   ├── store/
│   ├── utils/
│   ├── styles/
│   └── assets/
├── package.json
├── package-lock.json
├── .gitignore
├── README.md
└── workbox-config.js
```

## **5. Development Phases**

(Phases remain same as previously detailed — Foundation → Core Features → Advanced → PWA Polish)

## **6. Key Implementation Considerations**

- **Data Integrity**: Use Dexie.js transactions for atomic updates.
- **Performance**: Indexed fields for queries.
- **Security**: Encrypt sensitive data via Web Crypto API.
- **Offline-First**: Cache static assets, ensure no internet dependency.
- **PWA Features**: Installable, offline-ready, seamless updates.
- **Cross-Browser**: Test on Chrome, Firefox, Safari, Edge.
- **Schema Migration**: Handle changes with versioning.

## **7. Deployment Strategy**

- **Build**: `npm run build` for production bundle.
- **Deploy via GitHub Pages**.
- **Install as PWA**: Manifest-driven install.
- **Updates**: Service worker auto-updates.

## **Next Steps**

1. Clone starter template (Vite + PWA).
2. Implement IndexedDB schema with Dexie.js (structure provided above).
3. Begin with Phase 1 setup.

This plan integrates both the **development roadmap** and the **data schema** for a complete reference.

