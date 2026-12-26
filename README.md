# Vroom Driver 🚗

The driver app of **Vroom**, a ride-hailing platform built as a university team project.

## Screenshots
<p>
  <img src="screenshots/DashBoard1.png" width="220" alt="Dashboard" />
  <img src="screenshots/DashBoard2.png" width="220" alt="Dashboard statistics" />
  <img src="screenshots/Trip.png" width="220" alt="Trip" />
  <img src="screenshots/History.png" width="220" alt="Ride history" />
  <img src="screenshots/Profile.png" width="220" alt="Profile" />
</p>

## Features
- Authentication with OTP verification
- Online / offline driver status
- Driver dashboard with ride statistics
- Trip flow with rider PIN verification and trip timer
- Profile and vehicle details
- Ride history
- Wallet balance
- Ratings and reviews
- Push notifications
- Arabic and English (RTL support), light and dark mode

## Tech Stack
React Native · TypeScript · Zustand · Axios · i18next · Pusher · Firebase Cloud Messaging · MMKV · Lottie

## Architecture
Feature-based modules with Clean Architecture ideas and an MVVM-style pattern.

```
src/
├── core/        # theme, storage, i18n, network, realtime, location, stores
├── modules/     # auth, home, ride, wallet, profile, activities, notifications, ...
├── navigation/  # stacks, tabs, drawer, deep linking
└── shared/      # reusable components and hooks
```
## Team
### (Masa Hammoud)
- **Authentication:** built the complete auth flow
- **Driver status:** built online / offline switching
- **Profile:** built the profile module, including vehicle details
- **Wallet:** built the balance view
- **History:** built the ride history
- **Notifications:** integrated push notifications and the notifications feature
- **Ratings:** built the rating and review feature
- **Theming:** implemented light and dark mode

### Aya Yassien
-her part of the work

## Getting Started
You need the React Native environment, the Vroom backend,
and your own Firebase `google-services.json` in `android/app/`.

```bash
npm install
npm run android
```
