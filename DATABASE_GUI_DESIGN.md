# Database Design & GUI Design — Imagify

**Project:** Imagify — AI-Powered Text-to-Image Generation Platform
**Repository:** [ManiishPal/imagify](https://github.com/ManiishPal/imagify)
**Date:** 2026-03-18
**Author:** Manish Pal

---

## Table of Contents

1. [Database Design](#1-database-design)
   - 1.1 [Overview](#11-overview)
   - 1.2 [Entity-Relationship (ER) Diagram](#12-entity-relationship-er-diagram)
   - 1.3 [Collections & Schemas](#13-collections--schemas)
     - 1.3.1 [User Collection](#131-user-collection)
     - 1.3.2 [Transaction Collection](#132-transaction-collection)
   - 1.4 [Relationships Between Collections](#14-relationships-between-collections)
   - 1.5 [Indexes & Constraints](#15-indexes--constraints)
   - 1.6 [Design Decisions & Rationale](#16-design-decisions--rationale)
2. [GUI Design](#2-gui-design)
   - 2.1 [Design Principles & Technology](#21-design-principles--technology)
   - 2.2 [Color Palette & Typography](#22-color-palette--typography)
   - 2.3 [Application Layout](#23-application-layout)
   - 2.4 [Page Designs](#24-page-designs)
     - 2.4.1 [Home Page](#241-home-page)
     - 2.4.2 [Result Page](#242-result-page)
     - 2.4.3 [Buy Credits Page](#243-buy-credits-page)
   - 2.5 [Shared UI Components](#25-shared-ui-components)
     - 2.5.1 [Navbar](#251-navbar)
     - 2.5.2 [Login / Sign Up Modal](#252-login--sign-up-modal)
     - 2.5.3 [Footer](#253-footer)
   - 2.6 [Navigation Flow](#26-navigation-flow)
   - 2.7 [Responsive Design](#27-responsive-design)
   - 2.8 [State-Driven UI (AppContext)](#28-state-driven-ui-appcontext)

---

## 1. Database Design

### 1.1 Overview

Imagify uses **MongoDB Atlas**, a cloud-hosted NoSQL document database, accessed through the **Mongoose ODM** (Object Document Mapper). The database name is `imagify`.

| Property | Value |
|----------|-------|
| Database Type | NoSQL Document Store |
| Provider | MongoDB Atlas (Cloud) |
| ODM | Mongoose ^8.16.4 |
| Connection | `MONGODB_URI` environment variable |
| Database Name | `imagify` |

**Why MongoDB?**
- The application's data (users and transactions) maps naturally to JSON-like documents.
- There is no complex relational querying; the relationship between users and transactions is a simple one-to-many reference via `userId`.
- MongoDB Atlas provides scalable, managed cloud infrastructure suitable for a SaaS deployment on Vercel.

---

### 1.2 Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    USER {
        ObjectId _id PK
        String   name
        String   email UK
        String   password
        Number   creditBalance
    }

    TRANSACTION {
        ObjectId _id PK
        String   userId FK
        String   plan
        Number   amount
        Number   credits
        Boolean  payment
        Number   date
    }

    USER ||--o{ TRANSACTION : "has many"
```

**Legend:**
- `PK` — Primary Key (auto-generated MongoDB `ObjectId`)
- `UK` — Unique Key (enforced by Mongoose `unique: true`)
- `FK` — Foreign Key reference (stored as a String value of the user's `_id`)

---

### 1.3 Collections & Schemas

#### 1.3.1 User Collection

**Collection name:** `users`

This collection stores every registered account. Passwords are never stored in plain text; they are hashed with **bcrypt** (10 salt rounds) before saving.

| Field | Mongoose Type | Required | Default | Constraints | Description |
|-------|---------------|----------|---------|-------------|-------------|
| `_id` | ObjectId | Auto | Auto | Primary Key | MongoDB auto-generated unique identifier |
| `name` | String | Yes | — | — | Display name entered during registration |
| `email` | String | Yes | — | Unique index | Email address used for login |
| `password` | String | Yes | — | bcrypt hash | Hashed password (never stored in plain text) |
| `creditBalance` | Number | No | `5` | — | Number of image-generation credits remaining |

**Mongoose Schema Definition:**
```js
const userSchema = new mongoose.Schema({
    name:          { type: String,  required: true },
    email:         { type: String,  required: true, unique: true },
    password:      { type: String,  required: true },
    creditBalance: { type: Number,  default: 5 },
})
```

**Business Rules enforced by the schema:**
- Every new user starts with **5 free credits** (`creditBalance` default).
- Email uniqueness is enforced at the database level to prevent duplicate accounts.
- `creditBalance` is decremented by 1 each time the user generates an image and is incremented by the number of `credits` purchased after a successful Razorpay payment verification.

---

#### 1.3.2 Transaction Collection

**Collection name:** `transcations`

> **Note:** The collection name follows the original implementation spelling ("transcation"), which is preserved for backward compatibility.

This collection records every payment attempt initiated by a user. A transaction document is created *before* payment is confirmed (`payment: false`) and updated to `payment: true` only after the Razorpay callback is verified. This two-phase design prevents credits from being added without a confirmed payment.

| Field | Mongoose Type | Required | Default | Description |
|-------|---------------|----------|---------|-------------|
| `_id` | ObjectId | Auto | Auto | MongoDB auto-generated unique identifier |
| `userId` | String | Yes | — | The `_id` (as string) of the purchasing user |
| `plan` | String | Yes | — | Credit plan selected: `"Basic"`, `"Advanced"`, or `"Business"` |
| `amount` | Number | Yes | — | Payment amount in the configured currency (e.g., USD) |
| `credits` | Number | Yes | — | Number of credits to be awarded on successful payment |
| `payment` | Boolean | No | `false` | `false` = payment pending; `true` = payment verified |
| `date` | Number | No | — | Unix timestamp (`Date.now()`) recorded at order creation |

**Mongoose Schema Definition:**
```js
const transcationSchema = new mongoose.Schema({
    userId:  { type: String,  required: true },
    plan:    { type: String,  required: true },
    amount:  { type: Number,  required: true },
    credits: { type: Number,  required: true },
    payment: { type: Boolean, default: false },
    date:    { type: Number },
})
```

**Credit Plans stored in transactions:**

| Plan ID | Price (USD) | Credits Awarded |
|---------|-------------|-----------------|
| `Basic` | $10 | 100 |
| `Advanced` | $50 | 500 |
| `Business` | $250 | 5,000 |

---

### 1.4 Relationships Between Collections

The two collections have a **one-to-many** relationship: one user can have many transactions.

```
USER (_id)
    │
    │ 1
    │
    │ *
TRANSACTION (userId  ──► USER._id)
```

- The reference is **stored by value** (userId as a String), not as a Mongoose `ObjectId` population reference.
- There is no cascading delete; transaction history is preserved even if a user account were removed.
- Transactions are looked up by `userId` during payment verification to update `payment` status and then credit the user.

---

### 1.5 Indexes & Constraints

| Collection | Field | Index Type | Purpose |
|------------|-------|------------|---------|
| `users` | `email` | Unique Index | Prevents duplicate account registration |
| `users` | `_id` | Primary (default) | Used by JWT payload (`{id: user._id}`) for auth lookups |
| `transcations` | `_id` | Primary (default) | Referenced by Razorpay `receipt` to find and update transaction |

Mongoose automatically creates the unique index on `email` when the schema is compiled. No additional indexes are manually defined, as the query patterns (lookup by `_id`, by `email`) are efficiently served by these defaults.

---

### 1.6 Design Decisions & Rationale

| Decision | Rationale |
|----------|-----------|
| **NoSQL over RDBMS** | Simple document structure; no complex joins required; MongoDB Atlas simplifies cloud deployment |
| **Two-phase transaction (payment: false → true)** | Prevents race conditions and credit fraud; credits are only added after Razorpay signature verification |
| **creditBalance on User document** | Avoids a separate balance collection; balance changes are infrequent (per image, per purchase), keeping writes simple |
| **userId stored as String** | Keeps schema lightweight; avoids the overhead of full Mongoose population for this read pattern |
| **bcrypt for passwords** | Industry-standard adaptive hashing; 10 salt rounds provide strong security while keeping registration performant |
| **No session storage** | JWT-based stateless auth means the database is not burdened with session documents |

---

## 2. GUI Design

### 2.1 Design Principles & Technology

| Principle | Implementation |
|-----------|----------------|
| **Single-Page Application (SPA)** | React 19 + Vite; client-side routing via `react-router-dom` |
| **Utility-First CSS** | Tailwind CSS ^3.4.17; rapid, consistent styling without custom CSS files |
| **Responsive Design** | Tailwind breakpoint utilities (`sm:`, `md:`, `lg:`) for mobile-first layout |
| **Animated Interactions** | Motion (Framer Motion) library for entrance animations and hover/tap feedback |
| **Toast Notifications** | `react-toastify` (bottom-right) for non-blocking user feedback |
| **Global State** | React Context API (`AppContext`) shares auth token, user info, and credit balance |

---

### 2.2 Color Palette & Typography

**Background Gradient (App Shell):**
```
from-teal-50  →  to-orange-50
(#f0fdfa)        (#fff7ed)
```

**Key Colors:**

| Purpose | Color / Class | Hex |
|---------|---------------|-----|
| Primary CTA (buttons) | `bg-black` / `bg-zinc-900` | `#18181b` |
| Login Button | `bg-zinc-800` | `#27272a` |
| Link / Highlight | `text-blue-600` | `#2563eb` |
| Credit Badge | `bg-blue-100` | `#dbeafe` |
| Cards (plans) | `bg-white` + `drop-shadow-sm` | — |
| Backdrop overlay | `bg-black/30` (modal) | semi-transparent |
| Progress bar | `bg-blue-500` | `#3b82f6` |

**Typography:**
- Font stack: System default sans-serif (Tailwind default)
- Heading sizes: `text-3xl` to `text-7xl` (responsive scaling)
- Body text: `text-sm` to `text-base`
- Key headline style: Mixed weight — normal text + `text-blue-600` highlight for the word "image" on the landing page

---

### 2.3 Application Layout

The overall shell wraps all pages in a gradient background container with horizontal padding that adapts to screen size:

```
┌──────────────────────────────────────────────────────┐
│  Gradient background: teal-50 → orange-50             │
│  Padding: px-4 (mobile) → sm:px-10 → lg:px-28        │
│                                                        │
│  ┌────────────────────────────────────────────────┐   │
│  │                   NAVBAR                        │   │
│  └────────────────────────────────────────────────┘   │
│                                                        │
│  ┌────────────────────────────────────────────────┐   │
│  │            MODAL (Login/Sign Up)                │   │
│  │         (fixed overlay, z-10, blur)             │   │
│  └────────────────────────────────────────────────┘   │
│                                                        │
│  ┌────────────────────────────────────────────────┐   │
│  │          PAGE CONTENT (Routes)                  │   │
│  │      / → Home                                   │   │
│  │      /result → Result                           │   │
│  │      /buy → BuyCredit                           │   │
│  └────────────────────────────────────────────────┘   │
│                                                        │
│  ┌────────────────────────────────────────────────┐   │
│  │                   FOOTER                        │   │
│  └────────────────────────────────────────────────┘   │
│                                                        │
│  ┌────────────────────────────────────────────────┐   │
│  │           TOAST CONTAINER (bottom-right)        │   │
│  └────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────┘
```

**React Component Hierarchy:**
```
App
├── ToastContainer (react-toastify, position="bottom-right")
├── Navbar
├── Login (rendered only when showLogin === true)
└── Routes
    ├── "/"      → <Home>
    │              ├── <Header>
    │              ├── <Steps>
    │              ├── <Description>
    │              ├── <Testimonials>
    │              └── <GenerateBtn>
    ├── "/result" → <Result>
    └── "/buy"    → <BuyCredit>
    (+ <Footer> rendered outside Routes, always visible)
```

---

### 2.4 Page Designs

#### 2.4.1 Home Page

**Route:** `/`

The landing page consists of five stacked sections:

```
┌─────────────────────────────────────────────┐
│ HEADER SECTION                              │
│  ┌───────────────────────────────────────┐  │
│  │ Badge: "Best text to image convertor ★"│  │
│  │                                        │  │
│  │  Turn text to [image], in seconds.     │  │
│  │  (large hero headline, 4xl–7xl)        │  │
│  │                                        │  │
│  │  "Unleash your creativity with AI..."  │  │
│  │  (subtitle paragraph)                  │  │
│  │                                        │  │
│  │  [ Generate Images ★★★ ]  (black CTA)  │  │
│  │                                        │  │
│  │  [ img ][ img ][ img ][ img ]...       │  │
│  │  (6 sample AI-generated images)        │  │
│  │  "Generated images from imagify"       │  │
│  └───────────────────────────────────────┘  │
├─────────────────────────────────────────────┤
│ STEPS SECTION                               │
│  How-it-works: 3 numbered steps             │
│  (icons + descriptions)                     │
├─────────────────────────────────────────────┤
│ DESCRIPTION SECTION                         │
│  Product feature highlights                 │
│  (text + illustration)                      │
├─────────────────────────────────────────────┤
│ TESTIMONIALS SECTION                        │
│  User review cards                          │
│  (avatar + name + star rating + quote)      │
├─────────────────────────────────────────────┤
│ GENERATE BUTTON SECTION                     │
│  Final CTA repeated at page bottom          │
└─────────────────────────────────────────────┘
```

**Behaviour:**
- The "Generate Images" CTA navigates to `/result` if the user is logged in, or opens the Login modal if not.
- All sections animate into view using Motion (`initial: opacity 0.2 / y 100` → `whileInView: opacity 1 / y 0`).

---

#### 2.4.2 Result Page

**Route:** `/result`

```
┌─────────────────────────────────────────────┐
│                                             │
│              [ Image Preview ]              │
│           (max-w-sm, rounded card)          │
│   ─────────────────────────────────────     │
│    Blue progress bar (bottom of image)      │
│    appears when loading = true              │
│                                             │
│   "Loading..."  (visible only when loading) │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │  Describe what you want to generate │   │
│  │  [           text input           ] │   │
│  │                       [ Generate ] │   │
│  └─────────────────────────────────────┘   │
│  (input bar shown until image is generated) │
│                                             │
│  [ Generate another ]  [ Download ↓ ]      │
│  (shown only after image is generated)      │
│                                             │
└─────────────────────────────────────────────┘
```

**States:**

| State | UI Shown |
|-------|----------|
| Initial (no image generated) | Sample image + prompt input bar |
| Loading (API call in progress) | Sample image + animated blue progress bar + "Loading..." text |
| Image generated | AI-generated image + "Generate another" + "Download" buttons |

**Interaction Flow:**
1. User types a text prompt and clicks **Generate**.
2. A POST request is made to `/api/image/generate-image` with the JWT token in headers.
3. A blue progress bar animates across the bottom of the image during loading.
4. On success, the image is displayed and the prompt input is replaced with action buttons.
5. **Download** uses an HTML anchor (`<a href={image} download>`) to save the base64 image locally.

---

#### 2.4.3 Buy Credits Page

**Route:** `/buy`

```
┌─────────────────────────────────────────────┐
│           [ Our Plans ] (pill badge)         │
│          Choose the plan (heading)           │
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  Basic   │  │ Advanced │  │ Business │  │
│  │  [logo]  │  │  [logo]  │  │  [logo]  │  │
│  │ Personal │  │ Business │  │Enterprise│  │
│  │          │  │          │  │          │  │
│  │  $10     │  │  $50     │  │  $250    │  │
│  │ /100 cr. │  │ /500 cr. │  │/5000 cr. │  │
│  │          │  │          │  │          │  │
│  │[Purchase]│  │[Purchase]│  │[Purchase]│  │
│  └──────────┘  └──────────┘  └──────────┘  │
│           (cards scale on hover)            │
└─────────────────────────────────────────────┘
```

**Behaviour:**
- If the user is not logged in, clicking a plan button opens the **Login modal** instead of initiating payment.
- On click (logged-in user), a POST to `/api/user/pay-razor` creates a Razorpay order; the Razorpay checkout modal opens.
- On successful payment, Razorpay calls the handler, which verifies the payment via `/api/user/verify-razor`, then credits are added and the user is redirected to `/`.

---

### 2.5 Shared UI Components

#### 2.5.1 Navbar

Appears on every page. Adjusts its right-hand content based on authentication state.

```
┌─────────────────────────────────────────────┐
│  [Imagify Logo]           [Pricing] [Login] │  ← Guest
│                                             │
│  [Imagify Logo]  [★ Credits: N] Hi, Name 👤│  ← Logged-in user
└─────────────────────────────────────────────┘
```

| Element | Guest | Logged-in |
|---------|-------|-----------|
| Logo (link to `/`) | ✓ | ✓ |
| "Pricing" text link → `/buy` | ✓ | — |
| Login button → opens modal | ✓ | — |
| Credit badge → `/buy` | — | ✓ |
| "Hi, {name}" | — | ✓ (hidden on mobile) |
| Profile icon + logout dropdown | — | ✓ |

---

#### 2.5.2 Login / Sign Up Modal

A **full-screen backdrop overlay** (blur + 30% black tint) with a centred white card. Toggled via the `showLogin` state in `AppContext`.

```
┌─────────────── [blur + overlay] ─────────────────┐
│                                                   │
│   ┌─────────────────────────────────────────┐    │
│   │  Login  (or "Sign Up")              [✕] │    │
│   │  "Welcome back! Please sign in..."      │    │
│   │                                         │    │
│   │  [Sign Up only]                         │    │
│   │  ┌──[👤]─ Write Your Name ───────────┐  │    │
│   │  └────────────────────────────────────┘  │    │
│   │                                         │    │
│   │  ┌──[✉]─ Your Email ──────────────────┐ │    │
│   │  └─────────────────────────────────────┘ │    │
│   │                                         │    │
│   │  ┌──[🔒]─ Your Password ──────────────┐ │    │
│   │  └─────────────────────────────────────┘ │    │
│   │                                         │    │
│   │  Forgot Password?                       │    │
│   │  [ Login / Create Account ]  (full CTA) │    │
│   │  Don't have an account? Sign up         │    │
│   └─────────────────────────────────────────┘    │
│                                                   │
└───────────────────────────────────────────────────┘
```

- **Login mode:** Email + Password fields.
- **Sign Up mode:** Name + Email + Password fields.
- Toggling between modes is instant (no page navigation).
- On success, JWT token is stored in `localStorage`; modal is dismissed.
- Body scroll is locked while the modal is open (`document.body.style.overflow = 'hidden'`).

---

#### 2.5.3 Footer

Minimal footer rendered below all page routes. Contains the Imagify logo, copyright text, and social/info links.

---

### 2.6 Navigation Flow

```mermaid
flowchart TD
    Start([User opens app]) --> Home["Home Page (/)"]

    Home -->|Click 'Generate Images'\nUser logged in| Result["/result — Result Page"]
    Home -->|Click 'Generate Images'\nUser not logged in| Modal["Login/Sign Up Modal"]
    Home -->|Click 'Pricing' or credit badge| Buy["/buy — Buy Credits Page"]

    Modal -->|Successful login/register| Home
    Modal -->|Close ✕| Home

    Result -->|Submit prompt| APICall["POST /api/image/generate-image"]
    APICall -->|Credits > 0| ImageDisplay["Display generated image"]
    APICall -->|No credits| ErrorToast["Toast: Insufficient credits"]
    ImageDisplay -->|Download| DownloadFile["Save image locally"]
    ImageDisplay -->|Generate another| Result

    Buy -->|Click plan\nUser logged in| RazorpayModal["Razorpay Payment Modal"]
    Buy -->|Click plan\nUser not logged in| Modal
    RazorpayModal -->|Payment success| Credits["Credits added → redirect /"]
    RazorpayModal -->|Payment failed| Buy

    Home -->|Click logout| GuestHome["Home Page (guest state)"]
```

---

### 2.7 Responsive Design

Tailwind CSS breakpoints used throughout the application:

| Breakpoint | Min Width | Key Changes |
|------------|-----------|-------------|
| `sm:` | 640 px | Larger padding, bigger buttons, show username in Navbar |
| `md:` | 768 px | Increased horizontal padding |
| `lg:` | 1024 px | Maximum horizontal padding (`px-28`) |

**Examples from the codebase:**

| Component | Mobile | Desktop |
|-----------|--------|---------|
| Logo width | `w-28` (112px) | `lg:w-40` (160px) |
| Credit badge padding | `px-4 py-1.5` | `sm:px-6 sm:py-3` |
| Username ("Hi, {name}") | Hidden (`max-sm:hidden`) | Visible |
| Hero headline | `text-4xl` (300px max-width) | `sm:text-7xl` (590px max-width) |
| Sample images | `w-10` (40px) | `width={70}` (70px) |
| Plans layout | Single-column wrap | Horizontal flex wrap |

---

### 2.8 State-Driven UI (AppContext)

The `AppContext` provides global state that drives conditional rendering across all pages and components.

| State Variable | Type | Purpose | UI Impact |
|----------------|------|---------|-----------|
| `user` | Object \| null | Currently logged-in user object | Navbar shows credits/logout vs. login button; Home CTA navigates vs. opens modal |
| `showLogin` | Boolean | Controls Login modal visibility | Modal rendered when `true`; body scroll locked |
| `token` | String \| null | JWT token for API authorization | Sent as header on protected API calls |
| `credit` | Number | User's current credit balance | Displayed in Navbar credit badge |
| `backendUrl` | String | Base URL of the Express API | Used by Axios for all API requests |

**Context flow for image generation:**

```
User clicks "Generate"
    → Result.jsx calls generateImage(prompt) from AppContext
        → Axios POST /api/image/generate-image (with token header)
            → On success: update credit balance (loadCreditsData())
            → Return base64 image string
    → Result.jsx updates local state: setImage(), setIsImageLoaded(true)
    → React re-renders: shows generated image + Download button
```
