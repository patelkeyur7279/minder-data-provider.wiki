# Configuration

`minder-data-provider` offers flexible configuration options to tailor the library to your specific needs.

## Global Configuration

The `setGlobalMinderConfig` function is the primary way to configure the library. It should be called once at the start of your application.

### `MinderConfig` Object

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `apiBaseUrl` | `string` | Yes | The root URL of your API (e.g., `https://api.myapp.com`). |
| `routes` | `RouteConfig` | Yes | A dictionary mapping route names to their definitions. |
| `defaults` | `RequestOptions` | No | Default options (headers, params) applied to all requests. |
| `auth` | `AuthConfig` | No | Configuration for the Authentication Manager. |
| `cache` | `CacheConfig` | No | Configuration for the Cache Manager. |
| `proxy` | `ProxyConfig` | No | Configuration for the Proxy Manager (CORS handling). |

### Route Definitions

Routes are defined as key-value pairs, where the key is the `routeName` used in hooks, and the value is an object defining the URL and HTTP method.

```typescript
import { HttpMethod } from 'minder-data-provider/enums';

const routes = {
  // Simple GET request
  getAllPosts: { url: '/posts', method: HttpMethod.GET },
  
  // Route with path parameter (:id)
  getPostById: { url: '/posts/:id', method: HttpMethod.GET },
  
  // POST request
  createPost: { url: '/posts', method: HttpMethod.POST },
};
```

### Authentication Configuration

Configure how tokens are stored and refreshed.

```typescript
auth: {
  storage: StorageType.LOCAL_STORAGE, // or MEMORY, SESSION_STORAGE, COOKIE
  tokenKey: 'auth_token',
  refreshTokenKey: 'refresh_token',
  autoRefresh: true,
}
```

### Proxy Configuration (CORS)

If you are facing CORS issues, you can configure a proxy.

```typescript
proxy: {
  enabled: true,
  url: '/api/proxy', // Your local proxy endpoint
}
```

## Provider Configuration

Alternatively, you can pass configuration directly to the `MinderDataProvider`. This is useful if your configuration depends on runtime variables available in your component tree (though global config is generally preferred for static settings).

```tsx
<MinderDataProvider
  config={{
    apiBaseUrl: process.env.NEXT_PUBLIC_API_URL,
    routes: { ... },
  }}
>
  <App />
</MinderDataProvider>
```
