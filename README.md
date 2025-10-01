# Ashray – Property Rental & Sales Management System

Ashray is a **Core PHP** web platform designed to connect landlords and renters, enabling property listings and rentals with **zero commission**. Users can list or find properties including flats, rooms, and bungalows efficiently.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Future Enhancements](#future-enhancements)
- [Connect With Me](#Connect-with-me)

---

## Project Overview
Ashray provides a streamlined solution for property rentals and sales. Landlords can list their properties with detailed information, while renters can search, filter, and contact landlords directly. The platform supports multiple property types like flats, rooms, and bungalows without charging any commission.

---

## Features
- **User Registration & Login:** Separate login for landlords and renters.
- **Property Listings:** Add, edit, or remove property listings.
- **Property Search & Filters:** Search properties by type, location, or price.
- **Zero Commission:** Platform facilitates direct landlord-renter communication.
- **Responsive Design:** Works across desktop and mobile devices.
- **Admin Panel:** Manage users, listings, and property categories.

---

## Technologies Used
- **Backend:** Core PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript, Bootstrap
- **Server Environment:** XAMPP / Laragon / WAMP

---

## Installation

1. **Clone the repository:**
git clone https://github.com/prajwalnikam/Ashray-Property_Rental_and_Sell_Website.git 
Navigate to the project folder:

cd Ashray
Setup the database:

Create a new MySQL database (e.g., ashray_db).

Import database.sql provided in the project.

Configure database connection:

Open Index.php and update your credentials:

<?php
$host = "localhost";
$username = "root";
$password = "";
$database = "ashray_db";
$conn = mysqli_connect($host, $username, $password, $database);
?>

---


## Run the project:
Start your local server (XAMPP / Laragon / WAMP).

Open your browser and navigate to:
http://localhost/index.php

---

## Usage
Landlords: Register and list properties, edit listings, view renter inquiries.

Renters: Browse and filter properties, contact landlords directly.

Admin: Manage users, listings, and categories from a centralized dashboard.

---

## Project Structure

Ashray/
│
├── images/         # images
├── assets/         # CSS, JS, images
├── uploads/        # uploaded images
├── vendor/         # Vendor Panel pages
├── Contact.php     # Contact Page
├── index.php       # Landing page
└── README.md       # Project documentation

---

## Future Enhancements
Add email notifications for property inquiries.

Integrate map view for property locations.

Implement payment integration for rentals.

Add property reviews and ratings.

Mobile app or PWA version for better accessibility.

---

## 🌐 Connect with Me

<p align="center">
  <a href="https://www.linkedin.com/in/prajwal-nikam-pn2181/" target="blank">
    <img src="https://img.shields.io/badge/LinkedIn-blue?style=for-the-badge&logo=linkedin" alt="LinkedIn">
  </a>
  <a href="mailto:prajwalnikam4@gmail.com" target="blank">
    <img src="https://img.shields.io/badge/Gmail-red?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>
  <a href="https://prajwalnikam.github.io/Portfolio/" target="blank">
    <img src="https://img.shields.io/badge/Portfolio-black?style=for-the-badge&logo=github" alt="Portfolio">
  </a>
</p>