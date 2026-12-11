# 🚗 CarRental

Welcome to CarRental a car booking platform! 

1. Passengers: Passengers who want to rent a car.
2. Owners: Owners who manage the cars on the platform.

## 📋 Project Overview

CarRental is a comprehensive car booking platform that connects passengers with car owners.

### 👦 Passengers

A website built with React where users can:
- Browse and search for available cars
- Book cars for specific dates and durations
- Manage bookings and view booking history
- Check availability of cars

### 🤵 Owners

A website for owners to:
- Create and manage their professional profile
- Set their availability and pricing
- Manage their vehicle information
- Manage bookings and view booking history
- Accept or reject booking requests
- Track their earnings and reviews

## 🛠️ Tech Stack

The CarRental platform is built with modern technologies:

- **Frontend**:
  - Reactjs
  - Linear Gradient for UI effects
  - Custom UI components

- **Backend**:
  - Node.js
  - Express.js
  - MongoDB

  # 🚀 Getting Started

Follow these instructions to set up for development.

### 📱 CarRental Setup

#### Installation Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/Car-Rental.git
   ```

   **Backend**

2. **Set up environment variables (backend)**:
   - Create a `.env` file in the `/server` directory
   - Add your environment variables:
   ```
   MONGODB_URI=your_mongodb_uri
   JWT_SECRET=your_jwt_secret_key
   IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
   IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
   IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
   ```

3. **Set up the backend server**:
   ```bash
   cd server
   npm install
   ``` 
4. Start the backend
   ```bash
   npm run server
   ``` 

   This will start the backend server required for the website to function properly. Keep this terminal window open while running the frontend.

**Frontend**

1. **Set up environment variables**:
   - Create a `.env` file in the `/client` directory
   - Add your environment variables:
   ```
   VITE_CURRENCY=""
   VITE_BASE_URL=your_base_url
   ```

2. **Install frontend dependencies** (in a new terminal window):
   ```bash
   cd client
   npm install
   ```
4. Start the frontend
   ```bash
   npm run dev
   ``` 

## 📱 Usage

### 👤 Passenger

1. **Authentication**:
   - Sign up for a new account or log in to an existing account

2. **Finding Cars**:
   - Browse available cars on the home screen
   - Use filters to narrow down by pickup location

3. **Booking a Car**:
   - Select a car to view details and pricing
   - Choose booking dates and duration
   - Review booking details and pricing

4. **Managing Bookings**:
   - View past and current bookings

### 🤵 Vahaka Partner App

1. **Authentication**:
   - Sign up as owner or log in
   - Complete your profile and list cars

2. **Profile Setup**:
   - Add car details (brand, model, year, fuel type, transmission, seating capacity)
   - Add pickup location
   - Upload car photo

3. **Setting Preferences**:
   - Set your daily price
   - Configure your availability calendar

4. **Managing Bookings**:
   - View incoming booking requests
   - Accept or reject bookings
   - View upcoming and past bookings


