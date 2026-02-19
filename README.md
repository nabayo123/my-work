# 🇷🇼 Kora-Rwanda

# Smart Artisan Heritage \& E-Commerce Authentication System

# A secure, scalable digital authentication and e-commerce platform built to protect Rwandan traditional craftsmanship while empowering local artisans.

# Kora-Rwanda combines:

# •	🛍️ Verified online marketplace

# •	🔐 Heritage ID authentication engine

# •	📱 Low-bandwidth artisan mobile interface

# •	💳 Mobile Money integration (MTN MoMo \& Airtel Money)

# •	🧾 QR-based certificate verification

# •	🛡️ Admin monitoring \& fraud detection

# •	☁️ Cloud-ready deployment architecture

# 

# 👥 Project Author

# Clementine Nabayo

# Rwanda Polytechnic

# Backend Using Java – 2026

# 

# 📋 Features

# 🛍️ Marketplace Features

# ✔ Product Management

# •	Artisan product registration

# •	Image upload support

# •	Proof-of-craft video upload

# •	Digital certificate generation

# •	Unique Heritage ID per product

# ✔ Customer Experience

# •	Browse authentic Rwandan crafts

# •	View artisan story before purchase

# •	Download Certificate of Authenticity

# •	QR code verification after delivery

# 

# 🔐 Heritage Authentication Engine

# •	Unique, non-duplicable Heritage ID

# •	Cryptographically secure ID generation

# •	Digital–Physical binding via QR code

# •	Real-time verification portal

# •	Duplicate detection protection

# •	Fraud monitoring system

# 

# 💳 Payment System

# •	MTN Mobile Money integration

# •	Airtel Money integration

# •	Automatic currency conversion (USD/EUR → RWF)

# •	Escrow-based anti-reversal protection

# •	Automated payment confirmation notifications

# 

# 📱 Low-Bandwidth Artisan Interface

# •	Mobile-optimized web application

# •	3G network compatibility

# •	Multilingual support:

# o	Kinyarwanda

# o	English

# •	Simple icon-based navigation

# 

# 🛡️ Admin Dashboard

# Accessible only to administrators.

# Admin Capabilities:

# •	Approve or reject artisan registrations

# •	Verify cooperative documents

# •	Monitor products \& Heritage IDs

# •	Track sales by province

# •	Monitor payment transactions

# •	Detect fraud activity

# •	Resolve disputes

# •	View system logs

# 

# 🔔 Notification System

# •	SMS alerts to artisans on sale

# •	Delivery updates to customers

# •	Verification confirmation messages

# •	Offline-friendly SMS fallback support

# 

# 🌐 System Architecture

# Kora-Rwanda follows a Three-Tier Architecture:

# 1️⃣ Presentation Layer

# •	Artisan Mobile Web App

# •	Customer Web Marketplace

# •	Admin Dashboard

# 2️⃣ Application Layer (Backend – Spring Boot)

# •	REST API Controllers

# •	Service Layer (Business Logic)

# •	Repository Layer (Database Access)

# •	Authentication Module (JWT + BCrypt)

# •	Heritage ID Engine

# •	Payment Integration Service

# •	Notification Service

# 3️⃣ Data Layer (MySQL)

# •	Normalized relational database (3NF)

# •	Indexed Heritage ID \& Order tables

# •	Cloud-managed database hosting

# 

# 🛠 Technical Stack

# Component	Technology

# Language	Java 17+

# Framework	Spring Boot

# Frontend	HTML5, CSS3, JavaScript (React optional)

# Database	MySQL

# Security	JWT, BCrypt, SSL/TLS

# Payments	MTN MoMo API, Airtel Money API

# Deployment	Cloud (AWS/Azure), Nginx

# Verification	QR Code System

# 

# 🗂 Project Structure

# kora-rwanda/

# │

# ├── backend/

# │   ├── controllers/

# │   ├── services/

# │   ├── repositories/

# │   ├── security/

# │   └── models/

# │

# ├── frontend/

# │   ├── artisan-app/

# │   ├── marketplace/

# │   └── admin-dashboard/

# │

# ├── database/

# │   ├── schema.sql

# │   └── erd.png

# │

# └── README.md

# 

# 🗄 Database Schema

# Main Tables

# •	users

# •	artisans

# •	customers

# •	cooperatives

# •	products

# •	heritage\_tags

# •	certificates

# •	orders

# •	order\_items

# •	payments

# •	verification\_logs

# •	notifications

# 

# 🚀 Getting Started

# ✅ System Requirements

# •	Java 17+

# •	MySQL 8+

# •	Maven

# •	Internet connection for payment testing

# •	Cloud server (for production deployment)

# 

# 🗄 Database Setup

# CREATE DATABASE kora\_rwanda;

# USE kora\_rwanda;

# Import schema:

# database/schema.sql

# 

# ⚙ Configure Application

# Update application.properties:

# spring.datasource.url=jdbc:mysql://localhost:3306/kora\_rwanda

# spring.datasource.username=root

# spring.datasource.password=your\_password

# 

# jwt.secret=your\_secret\_key

# 

# ▶ Run Backend

# mvn spring-boot:run

# Backend runs at:

# http://localhost:8080

# 

# 📖 How It Works

# 🧑 Artisan Workflow

# 1\.	Register account

# 2\.	Upload proof-of-craft video

# 3\.	Submit cooperative/RDB verification

# 4\.	Add product details

# 5\.	System generates Heritage ID + QR code

# 6\.	Attach QR tag to physical product

# 7\.	Receive MoMo payment after sale

# 

# 🛒 Customer Workflow

# 1\.	Browse marketplace

# 2\.	View product certificate

# 3\.	Complete payment

# 4\.	Receive delivery

# 5\.	Scan QR code

# 6\.	View digital certificate + artisan story

# 

# 🛡️ Admin Workflow

# 1\.	Review artisan applications

# 2\.	Monitor suspicious activity

# 3\.	Verify payment logs

# 4\.	Analyze regional sales

# 5\.	Resolve disputes

# 

# 🔐 Security Features

# •	JWT authentication

# •	Role-based access control (Admin, Artisan, Customer)

# •	BCrypt password hashing

# •	HTTPS encrypted communication

# •	Secure Heritage ID generator

# •	Escrow-based anti-fraud logic

# •	API request validation

# 

# 🎯 Functional Requirements

# •	Unique Heritage ID per product

# •	QR-based public verification portal

# •	Secure Mobile Money integration

# •	Digital certificate generation (PDF)

# •	Sales notification system

# •	Admin monitoring dashboard

# 

# 📊 Non-Functional Requirements

# •	99.9% uptime

# •	Pages load within 2 seconds

# •	Scalable to thousands of products

# •	3G network compatibility

# •	Cloud redundancy

# •	Modular maintainable code

# 

# 🐛 Known Limitations

# •	Logistics handled by third-party providers

# •	Payment sandbox required for full testing

# •	Initial deployment limited to Rwanda

# 

# 🚀 Future Enhancements

# •	Blockchain-based immutable Heritage Ledger

# •	Smart Contracts for authenticity

# •	Augmented Reality (AR) product preview

# •	Expansion to Kora-Africa

# •	AI-based fraud detection

# •	Mobile app (Android/iOS)

# 

# 📝 License

# Academic project developed for educational purposes.

# © 2026 Clementine Nabayo

# 

# 🌍 Vision

# Kora-Rwanda aims to create a Digital Renaissance of Rwandan Craftsmanship, protecting heritage while transforming artisans into global entrepreneurs.

# 



