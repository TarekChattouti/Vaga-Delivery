# VagaDelivery - Food & Grocery Delivery Ecosystem

Welcome to the public showcase for **VagaDelivery**, a comprehensive multi-sided marketplace platform for food and grocery delivery. 

> **Note:** This repository is for showcase purposes only and does not contain the application source code.

## 🚀 What We Built

VagaDelivery is an end-to-end delivery ecosystem that connects customers, restaurants/stores, and delivery drivers. The platform orchestrates the entire order lifecycle in real-time, from browsing and ordering to preparation and final delivery. 

The ecosystem consists of four main components:
1. **Client App**: A mobile app for end-users to browse local restaurants, place orders, and track deliveries in real-time.
2. **Restaurant App**: A mobile app for restaurant owners to accept orders, manage menu availability, and notify drivers for pickup.
3. **Driver App**: A mobile app for delivery partners to accept delivery requests, navigate to locations, and track earnings.
4. **Admin Dashboard & API Core**: A web-based admin panel to manage users, finances, and platform settings, powered by a robust API backend.

## 💻 Technologies Used

- **Mobile Apps (Client, Restaurant, Driver)**: React Native, Expo
- **Backend API**: Laravel (PHP), REST APIs
- **Real-time Communication**: Laravel Reverb (WebSockets)
- **Admin Dashboard**: Laravel Filament, Blade, Tailwind CSS
- **Database**: MySQL
- **Payments**: Stripe Integration (Planned)
- **Mapping & Routing**: Google Maps SDK

## 🏗️ Architecture

Our architecture is designed for real-time responsiveness and scalability. The **Laravel Backend** serves as the central nervous system, exposing RESTful endpoints for all apps and utilizing **Laravel Reverb** for WebSocket connections to maintain live state synchronization (e.g., live tracking, instant order notifications).

- **Authentication**: Laravel Sanctum handles multi-guard authentication for distinct user roles (Customer, Driver, Restaurant).
- **WebSockets**: Facilitate instant order broadcasting to nearby drivers and live location updates to the customer.

## 📱 Screenshots

### Client App
- **[Home Screen](https://www.figma.com/design/dn7oPlTEJCw3msfMnhm6Sb/VagaDelivery?node-id=13-1917&m=dev)**: Displays personalized greetings, featured Tunisian dishes (Couscous, Brik, Ojja), and popular restaurants like Dar El Jeld.
- **[Order Tracking](https://www.figma.com/design/dn7oPlTEJCw3msfMnhm6Sb/VagaDelivery?node-id=11-966&m=dev)**: Real-time map interface showing the live location of the delivery driver between the restaurant and the customer.
- **[My Cart](https://www.figma.com/design/dn7oPlTEJCw3msfMnhm6Sb/VagaDelivery?node-id=13-3300&m=dev)**: Order summary with item quantities (e.g., Couscous au poisson, Ojja Merguez), promo code input, and delivery address selection.

*(Note: Click the links above to view the designs in Figma. Exported image files will be added here in the future.)*

## 🔌 API Examples

Here are some examples of our REST API structure:

### Get Nearby Restaurants
```http
GET /api/v1/restaurants?lat=37.7749&lng=-122.4194
Authorization: Bearer {token}
```

### Place an Order
```http
POST /api/v1/orders
Authorization: Bearer {token}
Content-Type: application/json

{
  "restaurant_id": 12,
  "items": [
    {"product_id": 45, "quantity": 2},
    {"product_id": 48, "quantity": 1}
  ],
  "payment_method": "stripe",
  "delivery_address_id": 3
}
```

### WebSocket: Order Tracking
```javascript
// Listening for live delivery updates via Reverb channel
Echo.private(`order.${orderId}`)
    .listen('LocationUpdated', (e) => {
        updateMapMarker(e.latitude, e.longitude);
    });
```

## 🗄️ Database Design

Our relational MySQL database is designed around several core entities:

- **Users**: Central authentication table with roles (Admin, Client, Driver, Restaurant Owner).
- **Stores/Restaurants**: Details, locations, operating hours.
- **Products/Menu**: Categories, items, prices, availability.
- **Orders**: Order status, totals, relationships to customer and store.
- **Order_Items**: Individual items within an order.
- **Deliveries**: Driver assignments, pickup/drop-off timestamps.
- **Payments**: Transaction records, refunds, payout status.

## ✨ Features

- **Multi-App Ecosystem**: Dedicated applications tailored to the specific needs of each user type.
- **Real-Time Tracking**: WebSocket integration for live order status and driver location updates.
- **Intelligent Dispatching**: Automated broadcasting of orders to nearby online drivers.
- **Comprehensive Admin Panel**: Full visibility into platform metrics, active orders, user management, and financial reporting.
- **Marketing & Landing Page**: Public-facing web page optimized to convert new customers and onboard partners.

## 📈 Development Progress

- [x] Foundation: Laravel setup, database schema, and API routing.
- [x] Admin Panel: Filament dashboard, CRUD interfaces, and landing page.
- [ ] Restaurant App: Order management and menu controls.
- [ ] Client App: Browsing, cart, checkout, and tracking.
- [ ] Driver App: Order broadcasting, navigation, and earnings.
- [ ] Orchestration: Driver assignment algorithms and real-time state sync.

---
*Developed by Tarek Chattouti & Team.*
