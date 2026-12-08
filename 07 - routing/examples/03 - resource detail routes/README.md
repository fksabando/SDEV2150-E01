# Lesson 18, part 1: Resource Detail Routes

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

The server listens on `http://localhost:3000`. Keep it running while you work on the frontend.

---

## Where this example starts

This is the app from the static routing example, with two changes:

- The pages are now `AdminPage.jsx` and `ResourceDirectoryPage.jsx`, and the header link says **Directory**.
- `useResources` has an `addResource` function. It posts the new resource to the backend, then adds it to the list in
  state.

## Lesson focus

In this example, you give every resource its own URL on the admin page:

- a dynamic route, `admin/:resourceId`, with the id read by `useParams()`
- a `NavLink` for each resource in the admin list
- a details card for the resource whose id is in the URL
- `useNavigate()` to open a resource after it's created

---

## Step 1: Add a route with a parameter

A static route matches one exact URL. A dynamic route has a **parameter**: a part of the path that starts with a
colon, and matches any value in that part of the URL.

1. In `src/main.jsx`, add a second admin route, `admin/:resourceId`, that also renders `AdminPage`.
2. In `AdminPage.jsx`, read `resourceId` with `useParams()`, and show it on the page for now.

<details>
<summary>Code for step 1</summary>

In `src/main.jsx`:

```jsx
<Route path="admin" element={<AdminPage />} />
<Route path="admin/:resourceId" element={<AdminPage />} />
```

In `AdminPage.jsx`:

```jsx
import { useParams } from 'react-router';
```

```jsx
const { resourceId } = useParams();
```

Under the "Manage student resources." paragraph:

```jsx
<p className="text-sm">Resource id from the URL: {resourceId ?? 'none'}</p>
```

</details>

**Try it:** type `/admin`, `/admin/tutoring` and `/admin/banana` in the address bar. You'll see "none", "tutoring" and
"banana". The route doesn't know which ids exist.

---

## Step 2: Link each resource to its own URL

1. Replace each `<li>` in the "Current Resources" list with a `NavLink` to `/admin/<the resource's id>`, inside the
   `<li>`. Build the `to` with a template literal.
2. Give the `NavLink` a `className` function, the same way the header links have one. Use `isActive` to highlight the
   selected resource.

<details>
<summary>Code for step 2</summary>

```jsx
import { NavLink, useParams } from 'react-router';
```

```jsx
<li key={resource.id}>
  <NavLink
    to={`/admin/${resource.id}`}
    className={({ isActive }) =>
      `block rounded border p-3 ${isActive ? 'border-sky-500 bg-sky-50' : 'border-gray-200 hover:border-sky-400'}`
    }
  >
    <p className="font-semibold">{resource.title}</p>
    <p className="text-sm text-base-content/70">{resource.category}</p>
  </NavLink>
</li>
```

</details>

**Try it:** click each resource. The URL changes, and the clicked resource is highlighted. The back button goes back to
the previous one.

---

## Step 3: Show the resource whose id is in the URL

1. Find the resource with `resources.find(...)`, using `resourceId`.
2. Remove the "Resource id from the URL" paragraph.
3. Make the "Current Resources" section one column wide (`md:col-span-1`), and add a section beside it
   (`md:col-span-2`) that shows:
   - "Choose a resource to see its details." when there's no id in the URL
   - the `Details` component when the resource was found
   - a message when there's no resource with that id

<details>
<summary>Code for step 3</summary>

```jsx
import Details from '../components/Details';
```

Below the `useResources()` line:

```jsx
const selectedResource = resources.find((resource) => resource.id === resourceId);
```

After the "Current Resources" section:

```jsx
<section className="md:col-span-2">
  {!resourceId && (
    <p className="text-sm text-base-content/70">Choose a resource to see its details.</p>
  )}
  {resourceId && selectedResource && <Details resource={selectedResource} />}
  {resourceId && !selectedResource && !isLoading && (
    <p className="text-sm text-base-content/70">There's no resource with the id {resourceId}.</p>
  )}
</section>
```

</details>

**Try it:**

1. Click a resource, then refresh the page. The same resource is still selected, because the selection is in the URL.
2. Visit `/admin/banana`. You'll see the message for a missing resource.

---

## Step 4: Open a new resource after creating it

There's no link to click after a create, because the code decides when to go there. `useNavigate()` gives you a
function that changes the URL from code.

1. Get `navigate` from `useNavigate()`.
2. In `handleCreateResource`, wait for `addResource` to return the created resource, then navigate to its URL.

<details>
<summary>Code for step 4</summary>

```jsx
import { NavLink, useNavigate, useParams } from 'react-router';
```

```jsx
const navigate = useNavigate();
```

```jsx
async function handleCreateResource(e) {
  e.preventDefault();

  const created = await addResource(formData);
  navigate(`/admin/${created.id}`);
}
```

</details>

**Try it:** click **Add Resource**. After the delay, the new resource opens.

---

## Key concepts

- A dynamic route uses a parameter, written with a colon, to match many URLs with one route.
- `useParams()` reads the parameter's value. It's always a string, or `undefined` when it isn't in the URL.
- A `NavLink`'s `to` can be built from data, and `isActive` styles the link for the current URL.
- `useNavigate()` changes the URL from code.
- When the URL holds the selection, refreshing, the back button and shared links all work.

## Next

The TanStack Query example starts exactly where this one ends.

---

# Push to your GitHub workbook repo

1. Stage all changes:
```sh
git add -A
```
2. Commit:
```sh
git commit -m 'Lesson 18 - resource detail routes'
```
3. Push:
```sh
git push origin main
```
