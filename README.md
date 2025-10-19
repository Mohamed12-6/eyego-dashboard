# 🚀 Eyego Dashboard

A **responsive dashboard** built using **Next.js**, **React**, **Tailwind CSS**, and **Redux Toolkit** — developed as part of the Eyego Frontend Internship Technical Task.

---

## 🧠 Overview

This project is a responsive **Admin Dashboard** that allows a user to log in (mock authentication), visualize team data in both **table** and **chart** views, and export the table data to **PDF** or **Excel** formats.

Everything is state-managed via **Redux Toolkit**, styled using **Tailwind CSS**, and fully dockerized for deployment.

---

## 🧩 Features

✅ **Authentication (Mocked)**  
- Login with email and password (no real backend, stored in Redux).  
- Logout system that updates navbar dynamically.  

✅ **Dashboard Layout**  
- Sidebar navigation.  
- Top Navbar with dynamic login/logout button.  
- Responsive 2-column grid (Charts + DataTable).

✅ **Data Table**  
- Displays mock team members data.  
- Supports filtering, sorting, and pagination (extendable).  
- **Export to Excel (XLSX)** using `xlsx` package.  
- **Export to PDF** using `jsPDF` + `html2canvas`.

✅ **Charts**  
- Interactive **Bar Chart** built with `recharts`.  
- Shows data summary by role (from Redux state).

✅ **State Management**  
- Redux Toolkit slices for `auth` and `data`.  
- Global state accessible across all pages.

✅ **Responsive Design**  
- Optimized for mobile and desktop using Tailwind breakpoints.

✅ **Dockerized Deployment**  
- Multi-stage Dockerfile for efficient build and production run.  
- Lightweight image (~200MB).  

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-------------|
| Frontend | React + Next.js |
| State Management | Redux Toolkit |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Data Export | jsPDF + html2canvas + xlsx |
| Deployment | Docker |

---

## 📁 Project Structure