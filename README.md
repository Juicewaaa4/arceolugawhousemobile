# Arceo's Lugaw House POS Application

A simple mobile Point of Sale (POS) application for Arceo's Lugaw House business using Kotlin with Jetpack Compose.

## Features

### Authentication
- Simple login system with role-based access
- Two roles: Admin and Cashier
- Cloud-based authentication

### Cashier Features
- View product list of menu items
- Point of Sale cart with unlimited quantities
- Calculate total price and change
- Raw Inventory Management (Restock and Deduct ingredients)

### Admin Features
- Product Management (Add, Edit, Delete menu items)
- Daily Book (Track Expenses)
- Monthly Summary
- Analytics and Transaction History
- User Management and Activity Logs
- Raw Inventory Management (Track stocks like Hotdog, Rice, etc.)

## Design

### Color Palette
- Primary Yellow: #FFC107
- Secondary Orange: #FF9800
- Background: #F5F5F5
- Surface/Card: #FFFFFF
- Text Primary: #212121
- Text Secondary: #757575

### Design Guidelines
- Minimalist and uncluttered UI
- Dynamic components using Material 3
- Real-time updates and interactive modals

## 🚀 Features (v2.0)
- **Cloud Sync:** Uses Firebase Firestore for real-time cloud synchronization.
- **Firebase Auth:** Secure login for Admin and Cashier roles.
- **Raw Inventory Module:** Decoupled raw ingredient tracking from POS sales.
- **Daily Book & Monthly Summary:** Track expenses, revenues, and compute net profits per day/month.

## 🛠 Tech Stack
- **Language:** Kotlin
- **UI Framework:** Jetpack Compose (Material 3)
- **Database:** Firebase Firestore (Cloud NoSQL)
- **Authentication:** Firebase Auth
- **Architecture:** MVVM (Model-View-ViewModel) with Kotlin Coroutines & Flow

## 🔐 Demo Credentials
> [!IMPORTANT]
> To test the app, use the following demo accounts (ensure they are registered in your Firebase Authentication console):
- **Admin:** `admin@test.com` | Password: `admin123`
- **Cashier:** `cashier@test.com` | Password: `cashier123`

## Getting Started

1. Clone the repository
2. Open in Android Studio
3. Ensure `google-services.json` is configured.
4. Build and run the application
