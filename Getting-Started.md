# Getting Started

This guide will help you get up and running with `minder-data-provider` in your React or Next.js application.

## Installation

Install the package using npm or yarn:

```bash
npm install minder-data-provider
# or
yarn add minder-data-provider
```

## Basic Setup

### 1. Wrap your application

Wrap your root component with `MinderDataProvider`. This provides the necessary context for authentication, caching, and the API client.

```tsx
// src/App.tsx or src/pages/_app.tsx
import { MinderDataProvider } from 'minder-data-provider';

const App = ({ Component, pageProps }) => {
  return (
    <MinderDataProvider>
      <Component {...pageProps} />
    </MinderDataProvider>
  );
};

export default App;
```

### 2. Configure the Library

You need to configure the library with your API base URL and route definitions. You can do this globally at the entry point of your app.

```typescript
// src/config/minder.ts
import { setGlobalMinderConfig } from 'minder-data-provider';
import { HttpMethod } from 'minder-data-provider/enums';

setGlobalMinderConfig({
  apiBaseUrl: 'https://api.example.com/v1',
  routes: {
    // Define your API routes here
    getUsers: { url: '/users', method: HttpMethod.GET },
    getUser: { url: '/users/:id', method: HttpMethod.GET },
    createUser: { url: '/users', method: HttpMethod.POST },
  },
  // Optional: Default headers
  defaults: {
    headers: {
      'Content-Type': 'application/json',
    },
  },
});
```

Make sure to import this configuration file in your main entry file (e.g., `src/index.tsx` or `src/pages/_app.tsx`) so it runs before any components mount.

```typescript
import './config/minder'; // Import the config
```

## Next Steps

Now that you're set up, check out the **[Usage Guide](Usage-Guide)** to learn how to fetch and modify data!
