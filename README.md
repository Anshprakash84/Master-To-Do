<h1 align="center">Master To-Do 🗂️</h1>

<p align="center">
A modern, full-stack, real-time to-do application built with <b>React Native</b>, <b>Expo</b>, and <b>Convex</b>.
</p>

---

## 🚀 Project Overview

**Master To-Do** is a cross-platform productivity application that works seamlessly on **Android, iOS, and the web**.  
It demonstrates how to build a **real-time, full-stack mobile application** using modern React Native tooling—without writing any native Swift or Kotlin code.

All task updates are synced instantly across devices using a real-time backend.

---

## ✨ Key Features

### 📝 Task Management
- Create new tasks instantly
- Edit existing tasks
- Mark tasks as completed or active
- Delete individual tasks
- Clear all tasks from the system

### 🔄 Real-Time Sync
- Changes reflect instantly across devices
- No manual refresh required
- Powered by **Convex real-time database**

### 🎨 User Experience
- Clean, modern UI
- Gradient-based design
- Fully responsive layout
- Smooth animations and transitions

### 🌙 Preferences & Settings
- Dark mode toggle
- Task statistics (total, completed, remaining)
- UI toggles for notifications and sync behavior
- Dedicated “Danger Zone” for destructive actions

---

## 🧠 Technical Highlights

- **Frontend**
  - React Native
  - Expo Router (file-based routing)
  - React Navigation (tabs & layouts)
  - TypeScript
  - Linear gradients & custom themes

- **Backend**
  - Convex (serverless real-time database)
  - Type-safe queries and mutations
  - Automatic API generation

- **Platforms**
  - Android
  - iOS
  - Web

---

## 📂 Project Structure

```text
app/
 ├─ index.tsx
 ├─ _layout.tsx
 └─ (tabs)/
     ├─ index.tsx
     └─ settings.tsx

convex/
 ├─ todos.ts
 └─ _generated/

assets/
components/
hooks/
