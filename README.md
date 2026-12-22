
<div align="center">

# 🔐 NextPro – Smart Access Control System

### Intelligent Mobile-Based Door Access & Device Management

<p>
  <img src="https://img.shields.io/badge/Platform-iOS-blue?style=for-the-badge&logo=apple"/>
  <img src="https://img.shields.io/badge/Language-Swift-orange?style=for-the-badge&logo=swift"/>
  <img src="https://img.shields.io/badge/Framework-SwiftUI-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Architecture-MVVM-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/IoT-BLE%20%7C%20MQTT-purple?style=for-the-badge"/>
</p>

**NextPro is a modern iOS-based smart access control application designed to manage connected access control devices, remotely operate doors, and manage users and access permissions through a unified mobile interface.**

</div>

---

## 📱 About The Project

NextPro is a cloud-connected access control solution developed for commercial environments, providing a convenient and secure way to manage doors, devices and users.

The application integrates mobile technologies with IoT communication protocols to enable seamless interaction between iOS devices and access control hardware.

It provides administrators with centralized device management, user management, account switching and door access functionality.

### 🎯 Key Highlights

- Smart door access and remote door operations.
- Bluetooth Low Energy (BLE) communication.
- MQTT-based IoT device communication.
- Device and user management.
- Multi-account management and account switching.
- Secure authentication and credential storage.
- Real-time device communication and status handling.

---

## ✨ Core Features

### 🔓 Smart Door Access

- Remote door unlocking functionality.
- Bluetooth-based door operations.
- MQTT-based communication with connected devices.
- Door-wise access management.
- Device information and door details.
- Dedicated remote door control interface.

### 📡 IoT Device Management

- BLE device discovery and communication.
- MQTT integration for connected access controllers.
- Device onboarding and Wi-Fi configuration.
- Device information and management.
- Communication handling for different controller models.

### 👥 User Management

- User registration and authentication.
- User listing and management.
- Account-based user access.
- Profile management.
- Access permission management.

### 🔐 Authentication & Security

- Login and OTP-based authentication flows.
- Password recovery functionality.
- Secure credential storage using Keychain.
- User agreement and authentication management.
- Account switching functionality.

### 👤 Profile & Account Management

- User profile management.
- Multiple account support.
- Country code selection.
- Account switching interface.
- User information management.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Swift |
| UI Framework | SwiftUI |
| Apple Frameworks | UIKit, CoreBluetooth |
| Architecture | MVVM, Modular Architecture |
| IoT Communication | BLE, MQTT |
| Networking | REST API, URLSession |
| Push Notifications | Firebase Cloud Messaging |
| Secure Storage | Keychain |
| Local Storage | UserDefaults |
| Development Tools | Xcode, Git |
| Dependency Management | CocoaPods / Swift Package Manager |

---

## 🏗️ Application Architecture

The application follows the MVVM architectural pattern to maintain separation of concerns, improve code maintainability and support scalable development.

### Architecture Overview

```text
NextPro iOS Application
│
├── Presentation Layer
│   ├── Home
│   ├── Open Door
│   ├── User Management
│   ├── Profile
│   ├── Login
│   └── Account Switching
│
├── ViewModel Layer
│   ├── DeviceDetailsViewModel
│   ├── AuthenticationViewModel
│   ├── ProfileViewModel
│   └── UserManagementViewModel
│
├── Networking Layer
│   ├── APIConfig
│   ├── NetworkManager
│   └── API Services
│
├── IoT Communication Layer
│   ├── BLE Communication
│   ├── MQTT Communication
│   └── Device Management
│
└── Security & Storage
    ├── KeychainManager
    ├── FCMTokenManager
    └── UserDefaults
```

---

## 🔌 IoT & Hardware Integration

NextPro communicates with connected access control hardware through modern IoT communication technologies.

**Bluetooth Low Energy (BLE)**
- Device discovery and scanning.
- BLE-based door access operations.
- Device connectivity and communication management.

**MQTT**
- Cloud-connected controller communication.
- Device-specific MQTT topic handling.
- Real-time device data communication.

**Access Control Hardware**
- Integration with BC220 access controllers.
- Integration with TC434 access controllers.
- Door and device-level access management.

---

## 📂 Main Application Modules

| Module | Description |
|---|---|
| Home | Centralized application dashboard |
| Open Door | Remote door access and control |
| Device Details | Device information and operations |
| User Management | Manage application users |
| Login | User authentication |
| Profile | User profile management |
| Account Switcher | Switch between accounts |
| Network Manager | API communication management |
| Keychain Manager | Secure credential management |
| FCM Token Manager | Push notification token management |

---

## 🚀 Development Highlights

- Developed reusable SwiftUI components for scalable UI development.
- Implemented MVVM-based application architecture.
- Integrated BLE and MQTT communication for IoT access control.
- Implemented secure authentication and Keychain-based storage.
- Developed account switching and multi-account workflows.
- Integrated REST APIs for backend communication.
- Worked on device connectivity and communication management.
- Implemented Firebase Cloud Messaging token management.

---

## 🔮 Project Vision

NextPro aims to simplify modern access control by connecting mobile applications, cloud infrastructure and intelligent hardware into a unified ecosystem.

The goal is to deliver a secure, scalable and user-friendly access management experience for commercial properties and connected facilities.

---

<div align="center">

### 🔐 NextPro – Smarter Access. Connected Control.

**Built with Swift ❤️ for the Apple Ecosystem**

</div>
