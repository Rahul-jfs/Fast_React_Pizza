# Fast React Pizza Co.

A small single-page React application where a customer enters their name, browses the pizza menu, builds a cart, and places an order with a phone number and delivery address. After ordering, the customer can follow the order status and estimated delivery time, and optionally upgrade the order to priority delivery.

The app talks to a public demo REST API for the restaurant (menu and orders) and to a public reverse-geocoding API to fill in the delivery address from the browser's location.

## Features

- **Welcome / onboarding** – the customer enters a name on the home page; it is stored in the app state and reused across pages.
- **Menu** – pizzas are loaded from the API with a React Router `loader`. Each item shows its image, ingredients, and price, and can be marked as sold out.
- **Cart** – add pizzas, increase or decrease quantities (an item is removed automatically when its quantity reaches zero), delete items, or clear the whole cart. A cart summary bar is shown at the bottom of every page while the cart is not empty.
- **Checkout** – a form that collects first name, phone number, and delivery address. The address can be filled automatically from the device's geolocation. The phone number is validated with a regular expression.
- **Priority delivery** – the customer can opt in to priority for a 20% surcharge on the pizza total.
- **Order tracking** – each order has its own page (`/order/:orderId`) showing the status, minutes left until the estimated delivery, the items with their ingredients, and the price breakdown.
- **Make an existing order priority** – from the order page, a non-priority order can be upgraded to priority (`PATCH` request).
- **Order search** – a search box in the header jumps directly to an order by its number.
- **Privacy** – order pages are public by ID, so names and addresses are not shown there; they are kept for restaurant staff only.

## Tech Stack

| Area | Technology |
| --- | --- |
| UI library | React 19 |
| Build tool / dev server | Vite 7 |
| Routing | React Router 7 (`react-router-dom`, data router with `loader` and `action` functions, `Form`, `useFetcher`, `useNavigation`) |
| State management | Redux Toolkit 2 and React-Redux 9 |
| Styling | Tailwind CSS 4 (via `@tailwindcss/vite`), with a few custom component classes in `src/index.css` |
| Linting / formatting | ESLint 9 (with React Hooks and React Refresh plugins), Prettier 3 with `prettier-plugin-tailwindcss` |
| Hosting | Vercel (SPA rewrite configured in `vercel.json`) |

## External Services

| Service | Used for | Where |
| --- | --- | --- |
| `https://react-fast-pizza-api.jonas.io/api` | Menu (`GET /menu`), order lookup (`GET /order/:id`), order creation (`POST /order`), priority update (`PATCH /order/:id`) | `src/services/apiRestaurant.js` |
| `https://api.bigdatacloud.net` (reverse-geocode-client) | Converting latitude/longitude into a readable address | `src/services/apiGeocoding.js` |

No API keys are required.

## Project Structure

```
Fast_React_Pizza/
├── index.html              # Vite HTML entry point (title, favicon, Google font)
├── vite.config.js          # Vite config: React plugin + Tailwind plugin
├── vercel.json             # Rewrites all routes to index.html for client-side routing
├── eslint.config.js        # ESLint flat config
├── prettier.config.js      # Prettier config (Tailwind class sorting)
├── package.json            # Scripts and dependencies
├── public/
│   └── vite.svg
└── src/
    ├── main.jsx            # React root: StrictMode, Redux Provider, App
    ├── App.jsx             # Router definition (all routes)
    ├── store.jsx           # Redux store: user + cart reducers
    ├── index.css           # Tailwind import, .input and .loader component classes
    ├── features/           # Feature-based modules (state, components, loaders, actions)
    │   ├── cart/           # Cart page, cart items, quantity controls, cart summary bar, cartSlice
    │   ├── menu/           # Menu page (loader) and menu items
    │   ├── order/          # Create order (action), order status page (loader), order items,
    │   │                   #   make-priority action, order search box
    │   └── user/           # Name entry (CreateUser), header username, userSlice (+ address thunk)
    ├── services/
    │   ├── apiRestaurant.js  # Menu, order, create-order and update-order API calls
    │   └── apiGeocoding.js   # Reverse-geocoding API call
    ├── ui/                 # Shared layout and presentational components
    │   ├── AppLayout.jsx   # Header + scrollable main area + cart summary; global loader
    │   ├── Header.jsx, Home.jsx, Button.jsx, LinkButton.jsx, Loader.jsx, Error.jsx
    └── utils/
        └── helpers.js      # formatCurrency, formatDate, calcMinutesLeft
```

## Routes

| Path | Page | Data handling |
| --- | --- | --- |
| `/` | Home – welcome text, name form (or "Continue ordering" link if a name exists) | – |
| `/menu` | Menu list | `loader` fetches the menu |
| `/cart` | Cart review (or empty-cart message) | – |
| `/order/new` | Checkout form | `action` validates the form, creates the order, clears the cart, and redirects to the order page |
| `/order/:orderId` | Order status | `loader` fetches the order; an `action` marks it as priority; ingredients are loaded through a `useFetcher` for `/menu` |

Unknown routes and loader/action errors are shown by the `Error` component.

## State Management

Redux Toolkit holds two slices, configured in `src/store.jsx`:

- **`user`** (`src/features/user/userSlice.js`)
  - `username`: the customer's name.
  - `position` and `address`: filled by the `fetchAddress` async thunk, which asks the browser for the current position (`navigator.geolocation`), reverse-geocodes it, and stores the result.
  - `status` (`idle` / `loading` / `error`) and `error` message for the address lookup.
- **`cart`** (`src/features/cart/cartSlice.jsx`)
  - `cart`: an array of items `{ pizzaId, name, quantity, unitPrice, totalPrice }`.
  - Reducers: `addItem`, `deleteItem`, `increaseItemQuantity`, `decreaseItemQuantity`, `clearCart`.
  - Selectors: `getCart`, `getTotalCartQuantity`, `getTotalCartPrice`, `getCurrentQuantityById`.

The cart lives only in memory, so it is cleared when the page is reloaded.

## Getting Started

### Prerequisites

- **Node.js** 20.19+ or 22.12+ (required by Vite 7)
- **npm** (comes with Node.js)
- An internet connection, because the menu and orders come from remote APIs

### Installation

```powershell
git clone <repository-url>
cd Fast_React_Pizza
npm install
```

### Available Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the Vite development server (default: http://localhost:5173) with hot module replacement |
| `npm run build` | Creates an optimized production build in `dist/` |
| `npm run preview` | Serves the production build locally for a final check |
| `npm run lint` | Runs ESLint over the project |

Prettier is configured but has no npm script. To format the code, run:

```powershell
npx prettier --write .
```

## Deployment

The project is a static single-page app. Build it with `npm run build` and deploy the `dist/` folder to any static host. `vercel.json` already contains the rewrite rule (`/(.*)` → `/index.html`) that Vercel needs so direct links such as `/menu` or `/order/123` work on refresh.

## Notes for Developers

- Prices are displayed in EUR using the `en` locale (`formatCurrency` in `src/utils/helpers.js`).
- The priority surcharge is 20% of the pizza total and is calculated in `CreateOrder.jsx`.
- Form data is posted with React Router's `<Form method="POST">`. The order payload contains the cart as a JSON string in a hidden field.
- The `.input` and `.loader` classes used throughout the UI are defined in `src/index.css`.
- The `application_queries.md` file in the repository root contains the same planning notes as this README's original version.

---

## Developer Notes: Planning and Learning Reference

### How to plan and build a React application

1. Gather application requirements and features
2. Divide the application into pages
   - Think about the overall and page-level UI
   - Break down the desired UI into components
   - Design and build a static version (no state yet)
3. Divide the application into feature categories
   - Think about the state management and the data flow
4. Decide on what libraries to use (technology decisions)

### Project requirement from the business

- Very simple application, where the user can order one or more pizzas from the menu

### Thunk in Redux-Toolkit

- To use the Thunk in Redux-Toolkit, we have to use `createAsyncThunk(actionType, async function)`
  eg: `const fetchAddress = createAsyncThunk("user/fetchAddress", async function(){ ... return; })`

- `createAsyncThunk()` takes 2 arguments: the action type (which we never use directly) and the actual thunk function, which runs as soon as the action is dispatched.

- `createAsyncThunk()` produces 3 additional action types: pending, fulfilled and rejected. These must be handled separately in the reducers, which is how the thunk is connected to the slice.

- The thunk is attached with the `extraReducers` property, which takes a `builder`. Call `addCase()` on the builder for each thunk state and update the state accordingly.

  eg:
  ```js
  const initialState = {
    name: "",
    status: "idle",
    position: {},
    address: "",
    error: "",
  };

  const userSlice = createSlice({
    name: "user",
    initialState,
    reducers: {
      // ...
    },
    extraReducers: (builder) =>
      builder.addCase(fetchAddress.pending, (state, action) => {
        state.status = "loading";
      }),
  });
  ```

### useFetcher()

- `useFetcher()` fetches data from a route without navigating to that page.

- The returned fetcher holds the data that the route's `loader` would return.

  eg: `const fetcher = useFetcher();` followed by `fetcher.load("/menu");`
  Here `fetcher.data` holds the menu data that the menu's `loader` returns.
