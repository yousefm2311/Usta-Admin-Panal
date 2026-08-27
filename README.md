<div align="center">
  <!-- You can add your logo here -->
  <!-- <img src="assets/logo.png" alt="Usta Admin Logo" width="120" /> -->

  # Usta Admin Panel

  **A comprehensive, feature-rich admin dashboard for managing the Usta services platform.**

  [![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white)](https://flutter.dev/)
  [![GetX](https://img.shields.io/badge/GetX-FF2D55?style=for-the-badge&logo=dart&logoColor=white)](https://pub.dev/packages/get)
  [![Dart](https://img.shields.io/badge/Dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
</div>

---

## 📖 Overview

The **Usta Admin Panel** is a powerful and scalable Flutter-based dashboard built to manage all operations of the Usta platform. It provides administrators with complete control over users (customers and artisans), services, financial transactions, marketing campaigns, and system settings. The project is structured using a clean, modular architecture powered by the GetX ecosystem, ensuring high performance, easy maintenance, and scalability.

---

## ✨ Key Features

*   📊 **Dashboard & Analytics:** Real-time insights, platform metrics, and performance tracking.
*   👥 **User Management:** Full control over **Customers** and **Artisans** (Service Providers), including profiles, orders, and account statuses.
*   🛒 **Orders & Requests:** Track, manage, and monitor the timeline of service orders and customer requests.
*   💳 **Payments & Withdrawals:** Comprehensive financial module handling transactions, payouts, wallet summaries, and artisan withdrawal requests.
*   🏷️ **Categories Management:** Dynamically manage service categories and sub-categories offered on the platform.
*   💬 **Complaints & Reviews:** Monitor user feedback, resolve disputes/complaints, and manage platform reviews.
*   📢 **Notifications Center:** Send targeted and broadcast push notifications to users.
*   🎁 **Marketing & Promo:** Manage discount coupons, referral programs, and user reward systems.
*   🤖 **AI Integration:** Specialized AI module for smart insights and automated operations.
*   ⚙️ **Settings & Security:** Configure general platform settings, commission rates, security policies, and application features.
*   🔐 **Roles & Permissions:** Advanced Role-Based Access Control (RBAC) to manage admin staff and their permissions.
*   📝 **Reports & Logs:** Generate detailed system reports, monitor activity logs, and track system health.

---

## 🏗 Architecture & Tech Stack

This project follows a **Feature-Based Modular Architecture** utilizing the **GetX Pattern** (Controllers, Views, Services) for state management and dependency injection.

### Core Technologies
*   **UI Framework**: [Flutter](https://flutter.dev/) (SDK ^3.9.2)
*   **State Management & Routing**: [GetX](https://pub.dev/packages/get)
*   **Networking**: [Dio](https://pub.dev/packages/dio)
*   **Local Storage**: [GetStorage](https://pub.dev/packages/get_storage)
*   **Data Visualization**: [fl_chart](https://pub.dev/packages/fl_chart)
*   **Localization**: [intl](https://pub.dev/packages/intl)

### 📂 Directory Structure

The codebase is organized logically to separate core utilities from business logic and UI components:

```text
lib/
├── core/                       # Core app configurations
│   ├── bindings/               # GetX dependency bindings
│   ├── constants/              # App-wide constants (colors, assets, endpoints)
│   ├── routing/                # App routes and navigation setup
│   ├── services/               # Core global services
│   ├── theme/                  # App styling and themes
│   └── utils/                  # Helper functions and utilities
│
├── data/                       # Data layer
│   ├── models/                 # Data models and entities
│   └── providers/              # API providers and repositories
│
├── layout/                     # Main structural layout
│   ├── navigation/             # Sidebar and topbar navigation
│   └── widgets/                # Layout-specific components
│
└── widgets/
    └── modules/                # Feature-based modular architecture
        ├── ai/                 # AI insights & features
        ├── analytics/          # Platform analytics
        ├── artisans/           # Artisan management (Controllers, Services, Views)
        ├── auth/               # Authentication module
        ├── categories/         # Service categories
        ├── complaints/         # Dispute resolution
        ├── customers/          # Customer management
        ├── dashboard/          # Main dashboard overview
        ├── logs/               # Activity and system health logs
        ├── marketing/          # Coupons, referrals, rewards
        ├── notifications/      # Push notifications center
        ├── orders/             # Order tracking and timelines
        ├── payments/           # Financials and payouts
        ├── profile/            # Admin profile settings
        ├── reports/            # System reports
        ├── requests/           # Service requests
        ├── reviews/            # Ratings and reviews
        ├── roles/              # Admin roles and permissions
        ├── settings/           # Platform settings and configurations
        └── withdrawals/        # Artisan withdrawal requests
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your local machine:
*   [Flutter SDK](https://docs.flutter.dev/get-started/install) (Version >= 3.0.0)
*   [Dart SDK](https://dart.dev/get-dart)
*   An IDE like Visual Studio Code or Android Studio.

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/usta_admin_panal.git
   cd usta_admin_panal
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the App**
   To run the application on your desired platform (Web/Windows/macOS/Linux):
   ```bash
   flutter run -d chrome  # For Web testing
   ```

---

## 🛠 Code Standards & Best Practices

- **Modularity:** Every feature must be encapsulated within its own module under `lib/widgets/modules/`.
- **State Management:** Use GetX Controllers for business logic. Keep UI (Views) dumb and purely for rendering.
- **API Calls:** Route all API requests through `Dio` and keep endpoints centralized in `lib/core/constants/`.
- **Localization:** Ensure all user-facing text is localized using the `intl` package for multilingual support.

---

## 📄 License

This project is proprietary and confidential. Unauthorized copying, distribution, or modification is strictly prohibited.
