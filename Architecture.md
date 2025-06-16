<!--
<p align="center">
  <img src="https://bookcars.github.io/content/bookcars.drawio.png" alt="BookCars Overview Diagram" width="380" />
</p>
-->

## 📐 BookCars Software Architecture

This section provides a comprehensive overview of the **BookCars platform architecture**, covering:

- ✅ API (Backend)
- 💻 Frontend (Customer Web App)
- 🛠️ Admin Panel (Admin & Supplier Dashboard)
- 📱 Mobile App (iOS & Android)

BookCars is built using modern technologies with a strong emphasis on **TypeScript**, scalability, modularity, and developer experience.

---

### 💡 Technologies Overview

| Component      | Technologies Used                                              |
|----------------|----------------------------------------------------------------|
| **API**        | Node.js, Express.js, MongoDB, JWT, Stripe SDK, PayPal SDK     |
| **Frontend**   | React, MUI, Stripe, PayPal, Zod, Vite                          |
| **Admin Panel**| React, MUI, Zod, Vite                                          |
| **Mobile App** | React Native, Expo, Expo Push Notifications, Firebase         |
| **Shared**     | TypeScript, ESLint, Prettier, Husky                            |

---

### 🧠 TypeScript Across the Stack

BookCars uses **TypeScript** for all backend and frontend codebases for the following reasons:

- Provides strong static typing
- Enhances code readability and maintainability
- Enables better developer tooling and autocomplete
- Improves reliability and testability

Shared types are stored in a dedicated package:  
`./packages/bookcars-types`

---

## 🛠️ API

<!--
<p align="center">
  <img src="https://bookcars.github.io/content/bookcars-architecture.drawio.png?raw=true" alt="BookCars API Architecture" width="500" />
</p>
-->

The **BookCars API** is built using **Node.js**, **Express**, and **MongoDB**. It follows the **MVC architecture** and serves as the backend for the admin panel, frontend, and mobile app.

**Security:**  
Uses **JWT** for authentication with public and private routes. Middlewares are used for validating requests and enforcing authentication.

**Main Entry Points:**

- `./api/src/index.ts`: Main API entry point
- `./api/src/app.ts`: Express app and middleware setup
- `./api/src/stripe.ts`: Stripe payment integration
- `./api/src/paypal.ts`: PayPal integration

**Structure:**

```
/api
├── src/
│   ├── models/           # Mongoose models
│   ├── routes/           # Express route handlers
│   ├── controllers/      # Business logic
│   ├── middlewares/      # Auth, error handling, etc.
│   ├── config/           # Environment configs
│   ├── lang/             # i18n translations
│   ├── stripe.ts         # Stripe logic
│   ├── paypal.ts         # PayPal logic
│   ├── app.ts            # App instance
│   └── index.ts          # API bootstrap
├── __tests__/            # Jest unit tests
```

---

## 🌐 Frontend

The **frontend web app** is built with **React** and **MUI**. It allows users to search for available cars, view details, and complete bookings via Stripe or PayPal.

**Key Features:**

- Live search with filters (location, date, time)
- Real-time availability and pricing
- Secure Stripe & PayPal checkout
- User account management

**Structure:**

```
/frontend
├── src/
│   ├── assets/           # CSS and images
│   ├── pages/            # Route-level pages
│   ├── components/       # Reusable UI components
│   ├── models/           # Zod schemas for forms
│   ├── services/         # API clients (Axios)
│   ├── App.tsx           # App and routes
│   └── index.tsx         # Entry point
```

Type definitions are shared from:  
`./packages/bookcars-types`

---

## 🔧 Admin Panel

The **admin panel** is also built with **React** and **MUI**. It provides tools for both platform admins and suppliers.

**Admin Capabilities:**

- Manage suppliers, cars, users, locations, bookings
- Invite suppliers with email-based registration
- View platform-wide bookings and stats

**Supplier Capabilities:**

- Manage their own cars and bookings only
- Limited access compared to platform admins

**Structure:**

```
/backend
├── src/
│   ├── assets/           # CSS and images
│   ├── pages/            # Admin and supplier dashboards
│   ├── components/       # UI components
│   ├── models/           # Zod schemas
│   ├── services/         # API clients
│   ├── App.tsx           # React app
│   └── index.tsx         # Entry point
```

Type definitions are shared from:  
`./packages/bookcars-types`

---

## 📱 Mobile App

The **mobile app** is a native-like application built with **React Native** and **Expo**. Available on Android and iOS, it enables users to perform the same actions as the frontend.

**Features:**

- Browse, search, and book cars
- View and manage bookings
- Stripe & PayPal payments
- Push notifications for updates

**Notifications:**

- Implemented using **Expo Push** and **Firebase Cloud Messaging**
- Triggered by the backend for important events like booking updates

**Structure:**

```
/mobile
├── assets/               # App images
├── screens/              # Pages like Home, Search, Bookings
├── components/           # Reusable UI
├── services/             # API clients
├── App.tsx               # App and navigation
├── types/
│   ├── index.d.ts        # Global types
│   ├── env.d.ts          # Environment types
├── miscellaneous/
│   └── bookcarsTypes.ts  # Extra mobile types
```

---

## 📚 Learn More

Read the full technical article on CodeProject:  
📖 [BookCars: Car Rental Platform with Mobile App](https://www.codeproject.com/Articles/5346604/BookCars-Car-Rental-Platform-with-Mobile-App)
