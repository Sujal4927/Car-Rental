🚗 Vahaka - Driver Booking Platform
Welcome to the Vahaka Driver Booking platform! This repository contains two distinct yet interconnected applications:

📱 Vahaka App - Mobile application for users who want to book drivers
🧑‍✈️ Vahaka Partner - Mobile application for drivers who provide services
📋 Project Overview
Vahaka is a comprehensive driver booking platform that connects passengers with professional drivers. The platform consists of two main applications:

🧭 Vahaka App (User Application)
An intuitive mobile application built with React Native and Expo where users can:

Browse and search for available drivers
Filter drivers by trip type (Business, Weekly, Urgent, Outstation)
Book drivers for specific dates and durations
Manage bookings and view booking history
Manage their profile and payment methods
Rate and review drivers
🚘 Vahaka Partner (Driver Application)
A dedicated mobile application for drivers to:

Create and manage their professional profile
Set their availability and pricing
Manage their vehicle and license information
Accept or reject booking requests
Track their earnings and reviews
Toggle online/offline status
🛠️ Tech Stack
The Vahaka platform is built with modern technologies:

Frontend:

React Native / Expo
TypeScript
Expo Router for navigation
Linear Gradient for UI effects
Custom UI components
Backend:

Firebase Authentication
Firestore Database
Firebase Storage
Cloud Functions (for notifications)
🚀 Getting Started
Follow these instructions to set up both applications for development.

📱 Vahaka App (User App) Setup
Prerequisites
Node.js (v16 or later)
npm or yarn
Expo CLI
Firebase account
Installation Steps
Clone the repository:

git clone https://github.com/yourusername/vahaka.git
cd vahaka
Set up the backend server:

cd vahaka-app/backend
npm install
npm run dev
This will start the backend server required for the app to function properly. Keep this terminal window open while running the frontend.

Install frontend dependencies (in a new terminal window):

cd vahaka-app/frontend
npm install
Configure Firebase:

Create a new Firebase project in the Firebase Console
Enable Email/Password authentication
Create a Firestore database in a region close to your users
Set up storage for profile images
Set up environment variables:

Create a .env.local file in the vahaka-app/frontend directory
Add your Firebase configuration:
EXPO_PUBLIC_APP_FIREBASE_API_KEY=your_api_key
EXPO_PUBLIC_APP_FIREBASE_AUTH_DOMAIN=your_auth_domain
EXPO_PUBLIC_APP_FIREBASE_PROJECT_ID=your_project_id
EXPO_PUBLIC_APP_FIREBASE_STORAGE_BUCKET=your_storage_bucket
EXPO_PUBLIC_APP_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
EXPO_PUBLIC_APP_FIREBASE_APP_ID=your_app_id
Start the development server:

npx expo start --clear
Launch on a device or emulator:

Scan the QR code with Expo Go app on your physical device
Press 'a' to launch on Android emulator or 'i' for iOS simulator
🧑‍✈️ Vahaka Partner (Driver App) Setup
Prerequisites
Node.js (v16 or later)
npm or yarn
Expo CLI
Firebase account (you can use the same project as the user app)
Installation Steps
Navigate to the partner app directory:

cd vahaka-partner
Install dependencies:

npm install
Configure Firebase:

You can use the same Firebase project as the user app
Ensure the Firestore rules are set up correctly for partner access
Set up environment variables:

Create a .env file in the vahaka-partner directory
Add your Firebase configuration:
FIREBASE_API_KEY=your_api_key
FIREBASE_AUTH_DOMAIN=your_auth_domain
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_storage_bucket
FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
FIREBASE_APP_ID=your_app_id
Start the development server:

npx expo start --clear
Launch on a device or emulator:

Scan the QR code with Expo Go app on your physical device
Press 'a' to launch on Android emulator or 'i' for iOS simulator
📱 App Usage
👤 Vahaka User App
Authentication:

Sign up for a new account or log in to an existing account
Complete your profile information
Finding Drivers:

Browse available drivers on the home screen
Use filters to narrow down by trip type or preferences
Search for drivers by name
Booking a Driver:

Select a driver to view their details and pricing
Choose booking dates and duration
Review booking details and pricing
Confirm and pay for the booking
Managing Bookings:

View upcoming and past bookings
Cancel bookings if needed
Rate and review drivers after completed trips
Profile Management:

Update personal information
Manage payment methods
View booking history
🚘 Vahaka Partner App
Authentication:

Sign up for a driver account or log in
Complete your driver profile and vehicle information
Profile Setup:

Add vehicle details (make, model, year, color, plate number)
Upload license information
Set your experience level and about section
Upload profile photo
Setting Preferences:

Set your daily rate
Select trip types you prefer (Business, Weekly, Urgent, Outstation)
Configure your availability calendar
Managing Bookings:

View incoming booking requests
Accept or reject bookings
View upcoming and past bookings
Contact customers if needed
Status Management:

Toggle your online/offline status
Set vacation mode when unavailable for extended periods
