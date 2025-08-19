# Rick and Morty App (alx-graphql-0x03)

This project is part of the **ALX GraphQL curriculum**.  
The objective of this exercise is to implement an **Error Boundary** in a Next.js + TypeScript application and integrate an error monitoring service (Sentry).

---

## 🚀 Getting Started

### 1. Clone Repository
```bash
git clone https://github.com/<your-username>/alx-graphql-0x03.git
cd alx-graphql-0x03/alx-rick-and-morty-app
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Run Development Server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🛡 Error Boundary Implementation

We created an `ErrorBoundary` class component (`components/ErrorBoundary.tsx`) to catch JavaScript errors at runtime.

### Key Features
- Displays a **fallback UI** when errors occur.
- Provides a **"Try again"** button to reset state.
- Logs errors to the console and to **Sentry**.

---

## 🧪 Testing Error Boundary

A test component (`components/ErrorProneComponent.tsx`) intentionally throws an error:

```tsx
const ErrorProneComponent: React.FC = () => {
  throw new Error("This is a test error!");
};
```

It is wrapped with `ErrorBoundary` in `pages/index.tsx`.  
When visiting `/`, you should see the fallback UI:  
**"Oops, there is an error!"**

---

## 📡 Error Monitoring with Sentry

We integrated **Sentry** to capture runtime errors.

### 1. Install Sentry SDK
```bash
npm install @sentry/react @sentry/nextjs
```

### 2. Configure Sentry
Create `sentry.client.config.ts`:

```ts
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: "https://<YOUR_SENTRY_DSN>", // replace with your DSN
  tracesSampleRate: 1.0,
});
```

### 3. Modify ErrorBoundary
In `ErrorBoundary.tsx`, errors are reported to Sentry:
```ts
Sentry.captureException(error, { extra: errorInfo });
```

### 4. Test Monitoring
- Trigger error by visiting `/`.
- Check **Sentry Dashboard** for captured error logs.

---

## 📂 Project Structure

```
components/
 ├── ErrorBoundary.tsx
 └── ErrorProneComponent.tsx
pages/
 ├── _app.tsx
 └── index.tsx
sentry.client.config.ts
```

---

## ✅ Deliverables
- **ErrorBoundary Component** (`components/ErrorBoundary.tsx`)
- **Integration in _app.tsx** (`pages/_app.tsx`)
- **Test Component** (`components/ErrorProneComponent.tsx`)
- **Error Monitoring with Sentry**
- **Updated README.md** (this file)

---

## 👨‍💻 Author
Project developed for **ALX GraphQL curriculum – Project 0x03**
