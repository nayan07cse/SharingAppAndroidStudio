# 📱 SharingAppAndroidStudio

An Android application for managing personal items and tracking borrowing activities using contacts.

---

## 🚀 Overview

SharingApp allows users (owners) to:

* Manage their personal items
* Track borrowing status
* Maintain a list of contacts (borrowers)
* Attach images to items

The app demonstrates key **object-oriented design principles** such as:

* Encapsulation
* Abstraction
* Decomposition
* Generalization

---

## 🧩 Features

### 📦 Item Management

* Add, view, edit, and delete items
* Each item includes:

  * Title
  * Maker
  * Description
  * Dimensions (L × W × H)
  * Status (Available / Borrowed)

### 📋 Item Lists

* View all items
* Filter items:

  * Available items
  * Borrowed items

### 👥 Contact Management

* Add contacts (username + email)
* Edit or delete contacts (if not borrowing items)
* Prevent deletion/edit of active borrowers

### 🔄 Borrowing System

* Assign contacts as borrowers
* Track item status:

  * Available
  * Borrowed

### 📸 Image Support

* Attach photos to items
* View and delete item images

---

## 🏗️ Architecture

The app follows a **Model-View-Controller (MVC-like)** structure:

### 📁 Models

* `Item` – Represents an item
* `Contact` – Represents a borrower
* `ItemList` – Manages items
* `ContactList` – Manages contacts

### 📱 Activities (Views + Controllers)

* `MainActivity`
* `ContactsActivity`
* `AddContactActivity`
* `EditContactActivity`
* `EditItemActivity`

### 🔧 Adapter

* `ContactAdapter` – Custom adapter for displaying contacts in a list

According to the tutorial, the app evolves from a simple item app to a **contact-integrated system with borrowing logic** .

---

## 🧠 User Stories

This app is built based on structured user requirements such as:

* Add, view, edit, and delete items
* Track borrowing status
* Manage contacts as potential borrowers
* Prevent editing/deleting active borrowers

---

## 🛠️ Tech Stack

* **Language:** Java
* **Platform:** Android
* **IDE:** Android Studio
* **Build System:** Gradle
* **Min SDK:** API 29 (Android 10)

---

## ⚙️ Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/SharingAppAndroidStudio.git
cd SharingAppAndroidStudio
```

### 2. Open in Android Studio

* Open Android Studio
* Select **Open Project**
* Choose this folder

### 3. Run the app

* Start an emulator or connect a device
* Click ▶️ Run

---

## 📌 Important Notes

* Clear app data if the app crashes due to stored state changes
* Contacts cannot be edited/deleted if they are active borrowers
* Item borrower is stored as a **Contact object (not String)**

---

## 🎯 Learning Objectives

This project demonstrates:

* Object-Oriented Design principles
* UML-based implementation
* Android UI + Activity lifecycle
* Data persistence using file storage

---

## 📸 Demo

🎥 Watch the demo here:
https://archive.org/details/sharing-app_202604

---

## 👤 Author

**Nayan Nath**
GitHub: https://github.com/nayan07cse
