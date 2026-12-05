[Español](README.es.md)

# Ecommerce

Ecommerce is a full-stack e-commerce application built with **React Native (Expo)** for the frontend and **Strapi** as a headless CMS backend. It covers product, user, and order management, with JWT authentication, a persistent cart, and advanced search.

## Main features

- **Frontend:** mobile and web app with Expo/React Native, with Expo Router support.
- **Backend:** Strapi CMS with a SQLite database (development) and RESTful endpoints.
- **State management:** Context API for authentication, cart, and search.
- **Persistence:** AsyncStorage for local data (cart, session, history).
- **UI:** React Native Paper and reusable components.
- **Authentication:** JWT, automatic expiration, and session handling.
- **Notifications:** toasts for user feedback.

## Project structure

```
├── app/         # Expo/React Native frontend
│   ├── src/
│   │   ├── api/           # API consumption logic
│   │   ├── components/    # Components organized by domain
│   │   ├── contexts/      # Global contexts (Auth, Cart, Search)
│   │   ├── hooks/         # Custom hooks
│   │   ├── layouts/       # Reusable layouts
│   │   ├── lib/           # Authentication and fetch utilities
│   │   ├── navigation/    # Navigation (Tabs, Stacks)
│   │   ├── screens/       # Screens grouped by domain
│   │   ├── styles/        # Global and form styles
│   │   └── utils/         # Constants, helpers, and utilities
│   └── assets/            # Images and fonts
├── server/      # Strapi backend
│   ├── config/           # Strapi configuration
│   ├── data/             # Sample data and uploads
│   ├── src/              # Strapi source code
│   └── scripts/          # Seed scripts
└── README.md
```

## Installation and development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/its-camilo/Ecommerce.git
   cd Ecommerce
   ```

2. **Install dependencies:**
   ```bash
   yarn install
   cd app && yarn install
   cd ../server && yarn install
   ```

3. **Configure environment variables:**
   - Edit `app/src/utils/constants.js` and set `API_URL` to your local IP for development.

4. **Start the backend (Strapi):**
   ```bash
   yarn develop
   # or from the server folder
   cd server && yarn develop
   ```

5. **Start the frontend (Expo):**
   ```bash
   cd app && yarn start
   ```

6. **(Optional) Seed sample data:**
   ```bash
   cd server && yarn seed:example
   ```

## Quick links

- **Strapi Admin:** http://localhost:1337/admin
- **Expo frontend:** http://localhost:8081

## Main conventions and patterns

- Navigation is centralized in `src/utils/screensName.js`.
- All screens use the `BasicLayout` layout.
- API calls live in `src/api/`, with authenticated fetch through `authFetch`.
- Contexts are in `src/contexts/` and custom hooks in `src/hooks/`.
- Shared components are in `src/components/Shared/`.
- Forms use Formik + Yup.

## License

MIT (see `LICENSE`).
