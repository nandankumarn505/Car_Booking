# Car Rental Booking System

A full‑stack car rental application with user registration, car listings, bookings, payments (test mode), owner and admin dashboards.

This guide provides end‑to‑end setup, installation, and usage steps so a new user can install and run the application without issues.

## Prerequisites

- Node.js 18+ and npm 9+ installed
- MongoDB (local `mongodb://localhost:27017` or MongoDB Atlas)
- Git (optional if using zip)
- Windows, macOS, or Linux

## Project Structure

- `backend/` Express + MongoDB API
- `src/` Vite + React frontend
- `docs/USER_GUIDE.md` Feature usage guide

## Quick Start

1) Download or clone the repository

```bash
git clone <your-repo-url>
cd car_book
```

2) Install dependencies for both frontend and backend

```bash
# Frontend (project root)
npm install

# Backend
cd backend
npm install
```

3) Configure environment variables (backend)

Create `backend/.env` with:

```
MONGODB_URI=mongodb://localhost:27017/car_rental
JWT_SECRET=supersecretjwt
PORT=5001
# Optional: restrict CORS to a single URL in production
FRONTEND_URL=http://localhost:5174

# Optional Stripe keys for payments (test mode)
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
```

4) Start the backend API

```bash
cd backend
npm run dev
# Server runs at http://localhost:5001
```

5) Start the frontend

```bash
cd ..
npm run dev
# App runs at http://localhost:5173 (or 5174 if 5173 is busy)
```

## Initial Data and Admin Access

- An admin account is automatically created during `backend` install via `scripts/createAdmin.js`:
  - Email: `admin@carrental.com`
  - Password: `admin123`
  - Log in and access the Admin Dashboard from the navbar.

- Demo cars and images
  - Run once to seed demo cars:
    ```bash
    cd backend
    npm run seed-demo-cars
    ```
  - If external images are blocked by the browser, switch to Pexels images:
    ```bash
    npm run update-car-images
    ```

## Common Commands

- Reset the database (clears users, cars, bookings):
  ```bash
  cd backend
  npm run reset-db
  ```

- Health check endpoint:
  - `GET http://localhost:5001/api/health` → `{ status: 'OK' }`

## Using the App

- Register or log in (navbar → Login)
- Browse cars on Home
- View details and book a car
- Owners can list/update/delete cars in Owner Dashboard
- Admin can view bookings, users, cars; cancel bookings; delete cars

## Chatbot Assistant

The app includes a built‑in chatbot to help users with common tasks like registration, booking cars, and listing cars.

- Location
  - Mounted globally in `src/App.tsx` and rendered on all pages.
  - Component code: `src/components/Chatbot.tsx`.

- How it appears
  - A floating chat button in the bottom‑right of the screen.
  - Click the button to open/close the chat panel.

- What it can help with
  - Registration: step‑by‑step guide to create an account and choose a role.
  - Booking: how to browse cars, select dates, and confirm a booking.
  - Car listing: owner flow to add a car, upload images, set price, and toggle availability.
  - Pricing, payments, policies, features, locations, and common FAQs.

- Example prompts
  - "how to register"
  - "how to book"
  - "list my car"
  - "price" / "payment" / "refund" / city names like "mumbai"

- How responses work
  - Responses are keyword‑based with fuzzy matching; see `predefinedResponses` and `keywordMappings` in `Chatbot.tsx`.
  - Unrecognized messages fall back to a helpful default response.
  - Includes a short “typing” delay for a natural feel.

- Customization
  - Edit or add responses in `src/components/Chatbot.tsx`.
  - To limit visibility to certain routes, mount `Chatbot` conditionally in `src/App.tsx` or within specific pages.
  - Styling uses Tailwind utility classes; adjust classes in the component for theme/position tweaks.

- Notes
  - The chatbot runs entirely on the client; no backend endpoints are required.
  - External image ORB warnings in the browser do not affect chatbot functionality.

## Troubleshooting

- Frontend port already in use
  - Vite will automatically pick another port (e.g., 5174). Use the shown URL.

- Black screen on Admin page / console error like `Cannot read properties of null (reading 'make')`
  - Cause: Some bookings or cars reference deleted/invalid records.
  - Fix: Reset and reseed data
    ```bash
    cd backend
    npm run reset-db
    npm run seed-demo-cars
    npm run update-car-images
    ```

- Images blocked (ORB) when loading Unsplash
  - Use the Pexels image update script: `npm run update-car-images`
  - Or host images locally via backend uploads.

- MongoDB connection issues
  - Ensure `MONGODB_URI` in `backend/.env` is correct and MongoDB is running.

- Admin login fails
  - Recreate admin: reinstall backend or run `node backend/scripts/createAdmin.js`.

## API Base URLs

- Backend: `http://localhost:5001`
- Frontend: `http://localhost:5173` or `http://localhost:5174`

## Notes

- CORS is permissive for localhost during development. Set `FRONTEND_URL` for production.
- Payments are configured for test mode; you can enter Stripe test cards if keys are set.
- File uploads for car images are served from `backend/uploads/cars`.

## License

For educational use. Add your preferred license as needed.