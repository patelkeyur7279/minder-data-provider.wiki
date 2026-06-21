# Welcome to Minder Data Provider

**Minder Data Provider** is a production-ready, hybrid data fetching library for React and Next.js applications. It combines the power of **Redux** for state management with **TanStack Query** for caching and synchronization, providing a robust solution for modern web development.

## 🚀 Key Features

- **Hybrid Architecture**: Leverages Redux for global state and TanStack Query for server state.
- **Type-Safe**: Built with TypeScript for full type inference and safety.
- **Authentication**: Built-in `AuthManager` for handling JWTs, token refresh, and persistence.
- **Caching**: Advanced caching strategies with `CacheManager` and TanStack Query integration.
- **Proxy Support**: Built-in `ProxyManager` to handle CORS and API routing seamlessly.
- **Offline Support**: Queue mutations while offline and replay them when online.
- **SSR Support**: Full support for Next.js Server-Side Rendering and hydration.

## 🆕 What's New in 2.2

- **Plugins & integrations** — drop in crash reporting, analytics, payments, or an auth provider via config, no client code.
- **Secret-key safety** — `secret()`/`env()` keep secret keys out of the client bundle; config refuses to run if a raw secret is found.
- **Escape hatches** — `throwOnError` (try/catch & error boundaries) and ad-hoc/absolute URLs that bypass the route registry.
- **Faster & lighter** — memoized hook (no re-render cascades), a minimal `minder-data-provider/core` entry, opt-in `transport: 'fetch'`.
- **Reliability fixes** — JWT crash guard, timer/listener cleanup, offline-persistence fallback, safe stream errors.

➡️ See **[Features & Capabilities](Features)** for the complete reference.

## 📚 Documentation

Please navigate through the wiki pages to learn more:

1. **[Getting Started](Getting-Started)** - Installation and basic setup.
2. **[Configuration](Configuration)** - Global configuration options and best practices.
3. **[Usage Guide](Usage-Guide)** - How to use the `useMinder` hook for fetching and mutations.
4. **[Advanced Features](Advanced-Features)** - Deep dive into Caching, Auth, Proxy, and Offline support.
5. **[API Reference](API-Reference)** - Detailed API documentation.
6. **[Features & Capabilities](Features)** - Complete reference of every feature and capability (v2.2).

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/MinderTech/minder-data-provider/blob/main/CONTRIBUTING.md) for more details.
