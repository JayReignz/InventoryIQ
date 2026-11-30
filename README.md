# InventoryIQ – Android Inventory Management Application

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)

## Project Overview

InventoryIQ is a native Android inventory management application designed to simplify inventory tracking, stock management, and inventory organization.

Developed using Java, Android Studio, and SQLite, the application provides account registration, user authentication, persistent database storage, inventory CRUD operations, and optional SMS notifications for zero-stock inventory items.

The application demonstrates practical mobile software engineering and concepts relevant to warehouse operations, industrial automation, and inventory management.

## Application Screenshots

### Authentication and Notification Configuration

<p align="center">
  <img src="inventoryiq-login.jpg" width="260" alt="InventoryIQ Login Screen">
  <img src="inventoryiq-sms-notifications.jpg" width="260" alt="SMS Notification Configuration">
</p>

### Inventory Dashboard

<p align="center">
  <img src="inventoryiq-dashboard.jpg" width="650" alt="InventoryIQ Dashboard">
</p>

### Inventory Records

<p align="center">
  <img src="inventoryiq-inventory-list.jpg" width="650" alt="Inventory Records">
</p>

### Edit Inventory Item

<p align="center">
  <img src="inventoryiq-edit-item.jpg" width="300" alt="Edit Inventory Item">
</p>

## Key Features

- User account registration and authentication
- Native Android user interface
- SQLite database integration
- Create, Read, Update, and Delete (CRUD) operations
- Inventory item and SKU tracking
- Stock quantity management
- Inventory location tracking
- Persistent local data storage
- Optional zero-stock SMS notifications
- Android runtime permission management
- User logout functionality

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Java | Core application development |
| Android SDK | Native Android functionality |
| Android Studio | Development and debugging |
| SQLite | Local database storage |
| XML | User interface layouts |
| Gradle | Build and dependency management |
| Git | Version control |
| GitHub | Source code management |

## Software Architecture

InventoryIQ follows a modular application structure that separates user interface functionality, database operations, inventory management, and permission handling.

| Component | Responsibility |
| --- | --- |
| MainActivity.java | Account registration and user login |
| InventoryActivity.java | Inventory dashboard and CRUD operations |
| DatabaseHelper.java | SQLite database management |
| SmsPermissionActivity.java | SMS configuration and permission handling |
| AndroidManifest.xml | Application configuration and permissions |
| XML Layouts | Application user interface |

This approach improves code organization, readability, maintainability, and future extensibility.

## Database Management

InventoryIQ uses SQLite to store and manage application data locally.

Inventory records contain:

- Item name
- Stock Keeping Unit (SKU)
- Available quantity
- Storage location

The application allows users to create new records, retrieve stored inventory, update existing information, and delete inventory items through a centralized dashboard.

## Functional Testing

The application was originally tested using the Android Studio emulator and subsequently installed and tested on a physical Samsung Galaxy Z Fold 6.

| Test Case | Result |
| --- | --- |
| Application installation | Passed |
| Application startup | Passed |
| Account registration | Passed |
| User login | Passed |
| Create inventory item | Passed |
| Retrieve inventory records | Passed |
| Update inventory item | Passed |
| Delete inventory item | Passed |
| SQLite persistence | Verified during original development |
| SMS configuration interface | Passed |
| Physical SMS delivery | Pending verification |
| Folded and unfolded screen rendering | Tested; narrow-screen layout improvements identified |

All four CRUD operations were successfully demonstrated on a physical Android device.

## Engineering Applications

InventoryIQ demonstrates concepts applicable to:

- Warehouse inventory management
- Industrial spare parts tracking
- Robotics maintenance inventory
- Equipment and component tracking
- Manufacturing operations
- Stock management systems
- Mobile enterprise applications

The demonstration screenshots use fictional industrial inventory records representing sensors, motors, robotic grippers, encoders, and safety components.

## Getting Started

### Prerequisites

- Android Studio
- Android SDK
- Compatible Java development environment
- Android emulator or physical Android device

### Installation

1. Clone or download this repository.
2. Extract InventoryManagementApp.zip.
3. Open the extracted project in Android Studio.
4. Allow Gradle to synchronize project dependencies.
5. Select an Android emulator or connected physical device.
6. Build and run the application.

## Development Approach

InventoryIQ was developed incrementally, beginning with user interface design and navigation, followed by database integration, account authentication, inventory CRUD operations, and SMS permission handling.

Individual features were tested throughout development to identify issues early and ensure consistent application functionality.

The project reinforced the importance of modular software design, database integration, input handling, application testing, and user-centered mobile development.

## Future Enhancements

- Improved responsive layouts for narrow mobile screens
- Inventory search and filtering
- Barcode and QR code scanning
- Configurable low-stock thresholds
- Cloud database synchronization
- Inventory analytics and reporting
- Role-based user access
- Enhanced notification delivery
- Modernized user interface

## Academic Background

Originally developed as part of CS-360: Mobile Architecture and Programming at Southern New Hampshire University.

Bachelor of Science in Computer Science  
Concentration in Software Engineering

## Author

**Jimmie Fields III**

Robotics Engineer III | Founder & Software Engineer | Industrial Automation

[GitHub Profile](https://github.com/JayReignz)
