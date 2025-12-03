# Usage Guide

The primary way to interact with your API is through the `useMinder` hook. It handles data fetching, caching, loading states, and mutations.

## Data Fetching (GET)

By default, `useMinder` automatically fetches data when the component mounts.

### Basic Fetch

```tsx
import { useMinder } from 'minder-data-provider';

const UserProfile = ({ userId }) => {
  // 'getUser' must be defined in your global config routes
  const { data, loading, error } = useMinder('getUser', {
    params: { id: userId } // Replaces :id in the route URL
  });

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return <h1>{data.name}</h1>;
};
```

### Query Parameters

You can pass query parameters (like `?page=1&sort=desc`) in the `params` object as well.

```tsx
const { data } = useMinder('getPosts', {
  params: { 
    page: 1, 
    limit: 10, 
    sort: 'desc' 
  }
});
```

### Manual Fetching

If you don't want to fetch automatically (e.g., wait for a button click), set `autoFetch` to `false`.

```tsx
const { data, refetch } = useMinder('generateReport', {
  autoFetch: false
});

return <button onClick={() => refetch()}>Generate Report</button>;
```

---

## Mutations (POST, PUT, DELETE)

For operations that modify data, use the `mutate` function returned by the hook.

### Creating Data (POST)

```tsx
const CreateUserForm = () => {
  const { mutate, loading } = useMinder('createUser', { 
    autoFetch: false // Important: Don't fetch on mount for mutations
  });

  const handleSubmit = async (userData) => {
    const result = await mutate(userData); // Pass body data here
    
    if (result.success) {
      alert('User created!');
    }
  };

  return <form onSubmit={...}>...</form>;
};
```

### Updating Data (PUT/PATCH)

You can pass both body data and dynamic parameters (like IDs) to `mutate`.

```tsx
const { mutate } = useMinder('updateUser', { autoFetch: false });

const handleUpdate = async (id, updates) => {
  await mutate(
    updates, // 1st arg: Request Body
    { 
      params: { id } // 2nd arg: Dynamic Params
    }
  );
};
```

### Deleting Data (DELETE)

For DELETE requests that typically don't have a body, pass `undefined` as the first argument.

```tsx
const { mutate } = useMinder('deleteUser', { autoFetch: false });

const handleDelete = async (id) => {
  await mutate(
    undefined, // No body
    { 
      params: { id } // Path param for ID
    }
  );
};
```

## Request Cancellation

You can cancel an ongoing request using the `cancel` function.

```tsx
const { cancel } = useMinder('longRunningTask');

// Cancel on component unmount
useEffect(() => {
  return () => cancel();
}, [cancel]);
```
