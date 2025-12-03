# Advanced Features

## Authentication Manager

`minder-data-provider` includes a built-in `AuthManager` that handles the complexities of token-based authentication.

### Features
- **Automatic Header Injection**: Automatically adds `Authorization: Bearer <token>` to all requests.
- **Token Persistence**: Saves tokens to LocalStorage, SessionStorage, Cookies, or Memory.
- **Auto-Refresh**: Automatically refreshes expired tokens using a refresh token flow (if configured).

### Usage
You typically don't interact with `AuthManager` directly in components. Instead, use the `useAuth` hook (if exposed) or rely on the automatic handling.

To manually set a token (e.g., after a custom login flow):
```typescript
import { AuthManager } from 'minder-data-provider';

AuthManager.setToken('your-access-token', 'your-refresh-token');
```

## Caching & State Management

We use **TanStack Query** under the hood for powerful caching capabilities.

- **Stale-While-Revalidate**: Data is shown from cache while a background fetch updates it.
- **Window Focus Refetching**: Automatically refetch data when the user returns to the tab.
- **Deduplication**: Multiple components requesting the same data only trigger one network request.

### Customizing Cache
You can override cache settings in `useMinder`:

```tsx
useMinder('getData', {
  staleTime: 5 * 60 * 1000, // Data is fresh for 5 minutes
  gcTime: 10 * 60 * 1000,   // Keep unused data in cache for 10 minutes
});
```

## Offline Support

The `OfflineManager` ensures your app works even with unstable connections.

- **Request Queueing**: Mutations made while offline are queued.
- **Auto-Replay**: When the connection is restored, queued requests are automatically replayed in order.
- **Persistence**: The queue is persisted to storage, so it survives page reloads.

This happens automatically! You just need to ensure your `MinderDataProvider` is mounted.

## Server-Side Rendering (SSR)

Full support for Next.js SSR and hydration.

### `getDehydratedState`
Helper to pre-fetch data on the server and pass it to the client.

```tsx
// pages/index.tsx (Next.js Page Router)
import { getDehydratedState, minder } from 'minder-data-provider';

export const getServerSideProps = async () => {
  const dehydratedState = await getDehydratedState(async () => {
    await minder('getPosts'); // Pre-fetch data
  });

  return { props: { dehydratedState } };
};
```
