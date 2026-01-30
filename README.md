# Library Admin App

React Native mobile application for library/study point administrators built with Expo.

## Features

- Admin authentication
- Dashboard with statistics
- Library management
- Seat management (fixed/unfixed)
- Member management
- Payment tracking and fee management
- Attendance system
- Push notifications

## Setup Instructions

1. Install dependencies:
```bash
npm install
```

2. Update API configuration in `src/config/api.js`:
```javascript
const API_BASE_URL = 'http://your-backend-url.com/api/v1';
```

3. Start the development server:
```bash
npm start
```

4. Run on device/emulator:
- Press `a` for Android
- Press `i` for iOS
- Scan QR code with Expo Go app

## Building for Production

### Android APK
```bash
npx expo build:android
```

### iOS IPA
```bash
npx expo build:ios
```

## Project Structure

```
src/
  ├── screens/          # Screen components
  ├── navigation/       # Navigation setup
  ├── context/          # React Context (Auth)
  ├── config/           # Configuration files
  └── theme.js          # Theme and colors
```

## Notes

- Make sure the backend API is running and accessible
- Update the API base URL in `src/config/api.js`
- For production builds, configure app.json with your app details


# lib_admin_app_expo
