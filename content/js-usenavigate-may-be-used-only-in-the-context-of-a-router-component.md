---
error: "useNavigate() may be used only in the context of a <Router> component."
error_full: |
  Uncaught Error: useNavigate() may be used only in the context of a <Router> component.
      at invariant (react-router.js:...)
      at useNavigateUnstable (react-router.js:...)
      at useNavigate (react-router.js:...)
      at App (App.jsx:6:20)
cat: javascript
description: "A React Router hook (`useNavigate`, `useLocation`, `useParams`, `<Link>`) ran in a component that isn't rendered inside a router. Usually the router is placed too low in the tree, a test renders without one, or two copies of react-router are installed."
tldr: "Wrap the component tree in the router at the top level, e.g. `<BrowserRouter><App /></BrowserRouter>` in `main.jsx`, and don't call `useNavigate` in the same component that renders `<BrowserRouter>`. In tests wrap with `<MemoryRouter>`. Check `npm ls react-router` for duplicate versions."
keywords: usenavigate may be used only in the context of a router component uselocation react router dom browserrouter memoryrouter routerprovider jest testing library react-router v6 v7 duplicate
related: [js-invalid-hook-call, js-nextrouter-was-not-mounted]
---
## What it means

React Router's hooks read the router from React context. When a component calls `useNavigate()` and no `<BrowserRouter>`, `<MemoryRouter>`, `<HashRouter>` or `<RouterProvider>` is above it, there's no context and the hook throws. The same message appears for `useLocation()`, and `<Link>` outside a router fails similarly.

## Cause 1: the router is inside the component that uses the hook

```jsx
// App.jsx: wrong, App itself is not inside the router
function App() {
  const navigate = useNavigate();   // throws
  return (
    <BrowserRouter>
      <Routes>...</Routes>
    </BrowserRouter>
  );
}
```

A component's own JSX doesn't wrap that component. Move the router up to the entry file:

```jsx
// main.jsx
import { BrowserRouter } from "react-router-dom";

ReactDOM.createRoot(document.getElementById("root")).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
```

Now every component under `App` can use the hooks.

## Cause 2: components outside RouterProvider

With the data router (`createBrowserRouter` + `<RouterProvider>`), only components rendered through routes are inside the router. A navbar or provider rendered next to `<RouterProvider>` is not:

```jsx
// wrong: Navbar is a sibling of the router
<>
  <Navbar />                       {/* uses useNavigate -> throws */}
  <RouterProvider router={router} />
</>
```

Put shared UI in a layout route instead:

```jsx
const router = createBrowserRouter([
  {
    element: <Layout />,           // renders <Navbar /> and <Outlet />
    children: [
      { path: "/", element: <Home /> },
      { path: "/about", element: <About /> },
    ],
  },
]);
```

The same applies to context providers that call `useNavigate` (e.g. an auth provider): render them inside the layout route, not around `<RouterProvider>`.

## Cause 3: tests render without a router

```jsx
render(<LoginForm />);   // throws in Jest/Vitest
```

Wrap it:

```jsx
import { MemoryRouter } from "react-router-dom";

render(
  <MemoryRouter initialEntries={["/login"]}>
    <LoginForm />
  </MemoryRouter>
);
```

Storybook stories need a router decorator for the same reason.

## Cause 4: two copies of React Router

If the router *is* at the top and it still fails, the hook and the router may come from different module instances, so they don't share context. Check:

```bash
npm ls react-router react-router-dom
```

Fix by aligning versions so only one `react-router` is installed. In React Router v7 the package is `react-router` (`react-router-dom` just re-exports it), so import everything from one package consistently. A component library that bundles its own copy of react-router causes the same problem: it should list react-router as a peer dependency.

## Cause 5: calling the hook outside a component

Hooks only work while rendering a component. Calling `useNavigate()` in a plain utility module or an API interceptor at load time fails. Get `navigate` in a component and pass it in, or with the data router call `router.navigate("/login")` on the router object.
