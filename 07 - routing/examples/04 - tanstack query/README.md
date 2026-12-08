# Lesson 18, part 2: Server Data with TanStack Query

## Install dependencies and run the dev server

This example starts from its own `.start` folder. Copy `student/` to work in.

1. Pop a terminal open in the `frontend/` folder.

2. Install dependencies:
```sh
npm install
```
3. Start the dev server:
```sh
npm run dev
```
4. Open the provided dev server URL in your browser

---

## Start the backend API

In a second terminal:

1. Move into the backend folder:
```sh
cd backend
```
2. Install dependencies (first time only):
```sh
npm install
```
3. Start the server:
```sh
npm start
```

The server listens on `http://localhost:3000`. This example uses:

- `GET /resources`
- `GET /resources/:id`
- `POST /resources`

Keep this server running while you work on the frontend.

---

## Where this example starts

The app is where the resource detail routes example ended:

- `/admin/:resourceId` renders `AdminPage`, which reads the id with `useParams()`.
- Each resource in the admin list is a `NavLink` to its own URL. The selected one is highlighted with `isActive`.
- The selected resource shows in a details card beside the list. It's found in the list that `useResources` already
  loaded, with `resources.find(...)`.
- After a resource is created, `useNavigate` opens its URL.

## Lesson focus

In this example, you:

- load one resource by its id with `useEffect`, and see what goes wrong
- install TanStack Query, and load the list and one resource with `useQuery`
- create a resource with `useMutation`, and update the list by invalidating its query key

The finished hook has the same shape as `usePlans` in Assignment 4.

---

## Step 1: Load one resource by its id with useEffect

On a real site, the list endpoint usually returns a short version of each item, and the page for one item fetches the
full version by its id. Our backend has `GET /resources/:id` for this.

1. Create `src/hooks/useResource.js`. It works the same way as `useResources`: three states, and a `useEffect` that
   fetches whenever `resourceId` changes. The `AbortController` cancels the old request if the id changes before its
   answer arrives.
2. In `AdminPage.jsx`, replace the `resources.find(...)` line with a call to `useResource(resourceId)`, and show its
   loading and error states in the details section.

<details>
<summary>Code for step 1</summary>

`src/hooks/useResource.js`:

```js
import { useEffect, useState } from 'react';

const API_BASE_URL = 'http://localhost:3000';

export function useResource(resourceId) {
  const [resource, setResource] = useState(null);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!resourceId) return;

    const controller = new AbortController();

    async function fetchResource() {
      setIsLoading(true);
      setError(null);

      // delay for demo purposes
      await new Promise((resolve) => setTimeout(resolve, 2000));
      if (controller.signal.aborted) return;

      try {
        const res = await fetch(`${API_BASE_URL}/resources/${resourceId}`, { signal: controller.signal });

        if (!res.ok) {
          throw new Error(`Request failed: ${res.status} ${res.statusText}`);
        }

        const data = await res.json();
        setResource(data);
      } catch (err) {
        if (err.name !== 'AbortError') {
          setError(err);
        }
      } finally {
        if (!controller.signal.aborted) {
          setIsLoading(false);
        }
      }
    }

    fetchResource();

    return () => {
      controller.abort();
    };
  }, [resourceId]);

  return { resource, isLoading, error };
}
```

In `AdminPage.jsx`:

```jsx
import { useResource } from '../hooks/useResource';
```

```jsx
const {
  resource: selectedResource,
  isLoading: isLoadingResource,
  error: resourceError,
} = useResource(resourceId);
```

`isLoading` and `error` are already taken by `useResources`, so they're renamed here.

In the details section:

```jsx
{resourceId && isLoadingResource && (
  <p className="text-sm text-base-content/70">Loading resource...</p>
)}
{resourceId && resourceError && (
  <div className="alert alert-error">{resourceError.message}</div>
)}
{resourceId && !isLoadingResource && !resourceError && selectedResource && (
  <Details resource={selectedResource} />
)}
```

</details>

**Try it:**

1. Click one resource, then another, then the first one again. "Loading resource..." shows every time, even for a
   resource you looked at a moment ago. The hook only keeps one resource, so nothing remembers the one before.
2. Click **Directory**, then **Admin**, then **Directory**. "Loading resources..." shows every time. When React Router
   swaps pages, the old page is removed, and the list in its state goes with it. Each page also keeps its own copy of
   the same list.
3. Compare `useResources.js` and `useResource.js`. Apart from the URLs, almost every line is bookkeeping: three
   states, an effect, and abort handling.
4. Look at `addResource` in `useResources.js`. After a create, it adds the new resource to that page's list by hand.
   The Directory page's copy of the list is never updated. It's only right because it loads the list again every time
   you open it.

---

## Step 2: Install TanStack Query

TanStack Query keeps one copy of each piece of server data, outside of your components. This shared copy is called
the **cache**. Components ask for data by name, and get the cached copy if there is one.

1. Stop the dev server first. Installing a package while it's running can break the page with an "Invalid hook call"
   error until you restart it.
2. Install the package, and start the dev server again:

```sh
npm install @tanstack/react-query
npm run dev
```

3. In `src/main.jsx`, create a `QueryClient`, and wrap the app in a `QueryClientProvider`. It holds the cache, the same
   way `BrowserRouter` holds the router.

<details>
<summary>Code for step 2</summary>

```jsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
```

```jsx
const queryClient = new QueryClient();
```

```jsx
<StrictMode>
  <QueryClientProvider client={queryClient}>
    <BrowserRouter>
      {/* ...routes, unchanged... */}
    </BrowserRouter>
  </QueryClientProvider>
</StrictMode>,
```

</details>

---

## Step 3: Load the list of resources with a query

1. Create `src/api/resources.js`, and move the fetch code there. Each function makes one request, and returns the data
   or throws an error. There's no state in this file.
2. Replace the state and `useEffect` in `useResources.js` with `useQuery`. Give it:
   - a **query key**, `['resources']`. This is the data's name in the cache. Every component that asks for
     `['resources']` gets the same data.
   - a **query function**, `fetchResources`. Pass the function itself, without calling it. TanStack Query decides when
     to call it.
3. `useQuery` returns a **query object**. Return it as `resources`. In both pages, read the list from
   `resources.data`, and the loading and error states from `resources.isLoading`, `resources.isError` and
   `resources.error`.

| Query object property | What it is |
| --- | --- |
| `resources.data` | What the query function returned. It's `undefined` until the first load has finished. |
| `resources.isLoading` | `true` while the data loads for the first time |
| `resources.isError` | `true` when the query function threw an error |
| `resources.error` | The error the query function threw |
| `resources.refetch()` | Fetches the data again |

<details>
<summary>Code for step 3</summary>

`src/api/resources.js`:

```js
const API_BASE_URL = 'http://localhost:3000';

// Every request waits 2 seconds before it starts, so you can see when the app is loading from the server.
function delay() {
  return new Promise((resolve) => setTimeout(resolve, 2000));
}

export async function fetchResources() {
  await delay();

  const res = await fetch(`${API_BASE_URL}/resources`);
  if (!res.ok) {
    throw new Error(`Request failed: ${res.status} ${res.statusText}`);
  }

  return res.json();
}

export async function createResource(newResource) {
  await delay();

  const res = await fetch(`${API_BASE_URL}/resources`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(newResource),
  });
  if (!res.ok) {
    throw new Error(`Request failed: ${res.status} ${res.statusText}`);
  }

  return res.json();
}
```

`src/hooks/useResources.js`:

```js
import { useQuery } from '@tanstack/react-query';

import { createResource, fetchResources } from '../api/resources';

export function useResources() {
  const resources = useQuery({
    queryKey: ['resources'],
    queryFn: fetchResources,
  });

  async function addResource(newResource) {
    return createResource(newResource);
  }

  return { resources, addResource };
}
```

In `AdminPage.jsx` and `ResourceDirectoryPage.jsx`:

```jsx
const { resources, addResource } = useResources(); // only resources in ResourceDirectoryPage
```

| Before | After |
| --- | --- |
| `isLoading` | `resources.isLoading` |
| `error` | `resources.isError` in the condition, and `resources.error.message` in the message |
| `onClick={refetch}` | `onClick={() => resources.refetch()}` |
| `resources.map(...)` | `(resources.data ?? []).map(...)` |
| `resources={resources}` on `<Results>` | `resources={resources.data ?? []}` |

</details>

**Try it:**

1. Click **Directory**, then **Admin**, then **Directory**. The list is there straight away, because both pages ask for
   `['resources']`. Open the Network tab: a request still goes out each time. TanStack Query shows the cached list
   first, then fetches a fresh copy in the background in case it changed on the server.
2. Create a resource. Its details show, but the list doesn't have it until you switch pages. The cache doesn't know the
   server changed. Step 5 fixes this.

---

## Step 4: Load one resource with a query

Each resource needs its own place in the cache. A query key can hold more than one value: `['resources', 'tutoring']`
and `['resources', 'it']` are two separate keys.

1. Add `fetchResourceById` to `src/api/resources.js`.
2. Give `useResources` a `resourceId` parameter, and add a second query:
   - The key is `['resources', resourceId]`.
   - The query function needs the id, so wrap the call in an arrow function: `() => fetchResourceById(resourceId)`.
   - `enabled: Boolean(resourceId)`. A query only runs while `enabled` is `true`. Without it, `/admin` and the
     Directory page would request `/resources/undefined`.
3. Return it as `resource`. In `AdminPage.jsx`, pass `resourceId` to `useResources`, and show `resource.data`.
4. Delete `useResource.js`.

<details>
<summary>Code for step 4</summary>

In `src/api/resources.js`:

```js
export async function fetchResourceById(resourceId) {
  await delay();

  const res = await fetch(`${API_BASE_URL}/resources/${resourceId}`);
  if (!res.ok) {
    throw new Error(`Request failed: ${res.status} ${res.statusText}`);
  }

  return res.json();
}
```

In `src/hooks/useResources.js`:

```js
import { createResource, fetchResourceById, fetchResources } from '../api/resources';

export function useResources(resourceId) {
  const resources = useQuery({
    queryKey: ['resources'],
    queryFn: fetchResources,
  });

  const resource = useQuery({
    queryKey: ['resources', resourceId],
    queryFn: () => fetchResourceById(resourceId),
    enabled: Boolean(resourceId),
  });

  // ...addResource, unchanged...

  return { resources, resource, addResource };
}
```

In `AdminPage.jsx`, remove the `useResource` import and call:

```jsx
const { resources, resource, addResource } = useResources(resourceId);
```

```jsx
{resource.isLoading && (
  <p className="text-sm text-base-content/70">Loading resource...</p>
)}
{resource.isError && (
  <div className="alert alert-error">{resource.error.message}</div>
)}
{resource.data && <Details resource={resource.data} />}
```

</details>

**Try it:** click one resource, then another, then the first one again. The third click shows the resource straight
away.

---

## Step 5: Create a resource with a mutation

A **query** reads data. A **mutation** changes data on the server. A query runs on its own when a component needs the
data, but a mutation only runs when you call it.

1. In `useResources.js`, get the query client with `useQueryClient()`.
2. Replace `addResource` with `useMutation`:
   - The mutation function is `createResource`.
   - In `onSuccess`, invalidate `['resources']`. Invalidating a key marks that data as out of date, and every
     component that shows it fetches it again. It also invalidates every key that starts with it, such as
     `['resources', 'tutoring']`.
3. In `AdminPage.jsx`, call `addResource.mutateAsync(formData)`. It returns a promise with the created resource, and
   throws if the request fails, so put it in a `try`/`catch`.
4. Disable the submit button while `addResource.isPending` is `true`, and show `addResource.error` if it failed.

<details>
<summary>Code for step 5</summary>

In `src/hooks/useResources.js`:

```js
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
```

```js
const queryClient = useQueryClient();
```

```js
const addResource = useMutation({
  mutationFn: createResource,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['resources'] });
  },
});
```

In `AdminPage.jsx`:

```jsx
async function handleCreateResource(e) {
  e.preventDefault();

  try {
    const created = await addResource.mutateAsync(formData);
    navigate(`/admin/${created.id}`);
  } catch {
    // addResource.error has the error, and the form shows it.
  }
}
```

```jsx
<button
  type="submit"
  className="rounded bg-sky-600 px-4 py-2 text-sm font-semibold text-white hover:bg-sky-700 disabled:opacity-50"
  disabled={addResource.isPending}
>
  {addResource.isPending ? 'Adding...' : 'Add Resource'}
</button>
```

After the buttons, inside the form:

```jsx
{addResource.isError && (
  <p className="text-sm text-error">{addResource.error.message}</p>
)}
```

</details>

**Try it:**

1. Create a resource. The button says "Adding...", then the new resource opens, and the list fetches again with it.
2. Open **Directory**. The new resource is there too, because both pages read the same cache entry.
3. Stop the backend, and create a resource. The error shows under the form.

---

## Key concepts

- Server data lives on the backend. The app only has a copy of it.
- TanStack Query keeps one shared copy of each piece of server data, called the cache, under a query key.
- `useQuery` reads data. Its query object replaces your own data, loading and error states.
- Put every value a fetch depends on in its query key, and use `enabled` when that value might be missing.
- `useMutation` changes data on the server. Invalidate the keys whose data it changed.
- Fetch functions go in `src/api/`, queries and mutations go in a custom hook, and components use what the hook
  returns.

## Assignment 4

Assignment 4 uses everything in this example on a different app: a query for a list, a query for one item with
`enabled`, and mutations that invalidate keys. Its `usePlans` hook has the same shape as `useResources`.

---

# Push to your GitHub workbook repo

1. Stage all changes:
```sh
git add -A
```
2. Commit:
```sh
git commit -m 'Lesson 18 - server data with TanStack Query'
```
3. Push:
```sh
git push origin main
```
