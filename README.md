# DRPRKS Display Controller

Android application developed in Java for controlling and managing DRPRKS digital display boards through an ESP32-based controller over Wi-Fi.

---

## Overview

DRPRKS Display Controller is designed to provide real-time management and control of digital display systems. The application allows operators to update display content, communicate with ESP32 hardware, monitor connectivity status, and manage display configurations from a mobile device.

The solution is suitable for information displays, digital signage systems, queue displays, industrial information boards, and custom LED display applications.

---

## Features

### Authentication

* Secure login functionality
* Controlled access to display management

### Display Management

* Real-time display content updates
* Multi-field display configuration
* Quick content modification
* Dynamic display control

### Device Connectivity

* ESP32 connection monitoring
* Wi-Fi connectivity verification
* Network status management

### Real-Time Communication

* HTTP communication with ESP32 devices
* Instant display synchronization
* Reliable data transmission

### Local Data Persistence

* SharedPreferences integration
* Automatic data restoration
* Persistent application settings

### User-Friendly Interface

* Simple Android UI
* Fast navigation
* Easy display management workflow

---

## Technology Stack

### Frontend

* Android XML Layouts
* Material Design Components

### Backend Logic

* Java

### Networking

* OkHttp / HTTP Communication

### Local Storage

* SharedPreferences

### Device Communication

* ESP32 Wi-Fi Controller

---

## Project Structure

```text
app/
├── src/main/java
│   └── com/example/drprksdisplay
│       ├── LoginActivity.java
│       └── MainActivity.java
│
├── src/main/res
│   ├── layout
│   ├── drawable
│   ├── values
│   └── mipmap
│
├── AndroidManifest.xml
└── build.gradle.kts
```

---

## Requirements

* Android Studio
* Android SDK 24+
* Java 8+
* ESP32 Device
* Wi-Fi Network

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
```

### Open Project

1. Open Android Studio
2. Select **Open Existing Project**
3. Choose the project folder

### Build Project

```bash
./gradlew build
```

### Run Application

1. Connect an Android device or emulator
2. Click **Run** in Android Studio

---

## Usage

### Step 1

Launch the application.

### Step 2

Login using authorized credentials.

### Step 3

Connect to the ESP32 Wi-Fi network.

### Step 4

Verify device connectivity status.

### Step 5

Enter display content.

### Step 6

Send data to the display controller.

### Step 7

Verify updates on the connected display board.

### Step 8

Modify and resend content whenever required.

---

## Permissions Used

* INTERNET
* ACCESS_NETWORK_STATE
* ACCESS_WIFI_STATE

---

## Key Functionalities

* User authentication
* Real-time display updates
* ESP32 communication
* Wi-Fi connectivity management
* Local data persistence
* Dynamic display control

---

## Future Enhancements

* Multiple display support
* Cloud synchronization
* Remote device monitoring
* Scheduled display updates
* Display templates
* Advanced configuration management

---

## Security Notes

* Store device credentials securely.
* Avoid exposing production endpoints publicly.
* Use secure communication channels in production deployments.

---

## Use Cases

* Digital Signage Systems
* Information Display Boards
* Queue Management Displays
* Industrial Monitoring Displays
* LED Display Systems
* Custom ESP32 Display Solutions

---

## Author

Developed for DRPRKS Display Management System.
