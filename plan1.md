# 🍰 Delicious Bakery
## Modern MERN Stack E-Commerce Website

> Project Name: **Delicious Bakery**
>
> Technology Stack:
>
> - MongoDB Atlas
> - Express.js
> - React.js (Vite)
> - Node.js
> - Tailwind CSS
> - React Router
> - Axios
> - Context API / Redux Toolkit
> - Cloudinary (Images)
> - JWT Authentication
> - Razorpay (Optional Online Payment)
> - Cash on Delivery

---

# Project Goal

Develop a modern responsive bakery e-commerce website with minimalist UI using MERN Stack.

The project will be developed in **3 Phases** so it can be executed gradually.

---

# Website Theme

Background
White

Theme
Light Mode

Style

✔ Minimalist

✔ Premium

✔ Trending

✔ Elegant

✔ Modern

Accent Colors

Primary
#D2691E

Secondary
#F4A460

Buttons
#8B4513

Success
#22C55E

Error
#EF4444

Text
#222222

Currency

₹ Indian Rupees

---

# Bakery Information

Store Name

Delicious Bakery

Address

Mallanuru,
Near Kuppam,
Chittoor District,
Andhra Pradesh

Phone

8309390783

---

# Tech Stack

Frontend

React

Vite

Tailwind CSS

React Router

Axios

React Icons

Framer Motion

React Toastify

Backend

Node.js

Express.js

JWT

bcrypt

Multer

Cloudinary

MongoDB Atlas

Database

MongoDB Atlas

Deployment

Frontend
Vercel

Backend
Render

Database
MongoDB Atlas

---

# Folder Structure

```
Delicious-Bakery/

client/
│
├── public
├── src
│   ├── assets
│   ├── components
│   ├── context
│   ├── hooks
│   ├── layouts
│   ├── pages
│   ├── routes
│   ├── services
│   ├── utils
│   ├── App.jsx
│   └── main.jsx

server/
│
├── config
├── controllers
├── middleware
├── models
├── routes
├── uploads
├── utils
├── server.js

README.md
```

---

# PHASE 1

## Frontend Only

Ready for MongoDB Integration

---

## Pages

### Home Page

Hero Banner

Featured Cakes

Today's Offers

Categories

Best Sellers

Combo Offers

Testimonials

Newsletter

Footer

---

### Shop Page

Features

Product Grid

Search

Price Filter

Category Filter

Rating Filter

Sort

Pagination

Quick View

Wishlist

Add to Cart

---

### Categories

Birthday Cake

Wedding Cake

Cup Cakes

Brownies

Cookies

Pastries

Breads

Snacks

Drinks

Chocolate

---

### Product Details

Large Image

Image Gallery

Zoom Image

Description

Ingredients

Weight

Price

Reviews

Ratings

Add Cart

Wishlist

Related Products

---

### Login Page

Responsive Mobile UI

Email

Password

Remember Me

Forgot Password

Login Button

Google Login

Create Account

---

### Signup Page

Username

Email

Create Password

Confirm Password

Register Button

Already have account

---

### Cart Page

Product Image

Quantity

Subtotal

Coupon

Delivery Charge

Grand Total

Checkout

---

### Checkout Page

Customer Name

Phone

Address

State

District

Pincode

Payment Method

Cash on Delivery

Online Payment

Place Order

---

### Payment Page

COD

Razorpay

Success

Failed

---

### Order Processing Page

Loading Animation

Preparing Order

Order Confirmed

Delivery Details

Invoice Download

---

### Wishlist Page

Saved Products

Move to Cart

Remove

---

### Reviews Page

Rating

Comments

Images

Verified Purchase

---

### Contact Page

Map

Phone

Address

Contact Form

---

### About Page

Story

Mission

Vision

Bakery Gallery

---

# Components

Navbar

Footer

Hero

Product Card

Category Card

Review Card

Offer Banner

Combo Card

Newsletter

Breadcrumb

Filter Sidebar

Search Bar

Pagination

Loading

Skeleton

Toast Notification

---

# Responsive Design

Desktop

Laptop

Tablet

Mobile

---

# Mobile Login UI

```
-------------------------

Delicious Bakery

Welcome Back

Email

______________

Password

______________

Forgot Password?

[ Login ]

OR

Continue with Google

Don't have account?

Create Account

-------------------------
```

---

# Mobile Signup UI

```
-------------------------

Create Account

Username

Email

Password

Confirm Password

[ Register ]

Already have account?

Login

-------------------------
```

---

# PHASE 2

Backend Development

---

## MongoDB Atlas

Collections

Users

Products

Categories

Orders

Wishlist

Reviews

Coupons

Offers

Payments

---

## API

Authentication

POST

/api/auth/register

POST

/api/auth/login

GET

/api/auth/profile

PUT

/api/auth/update

---

Products

GET

/api/products

GET

/api/products/:id

POST

/ADMIN

PUT

DELETE

---

Categories

GET

POST

PUT

DELETE

---

Cart

GET

POST

PUT

DELETE

---

Wishlist

GET

POST

DELETE

---

Reviews

GET

POST

PUT

DELETE

---

Orders

GET

POST

PUT

DELETE

---

Payments

POST

/api/payment

GET

/api/payment/status

---

Authentication

JWT

bcrypt

Protected Routes

Role

User

Admin

---

# MongoDB Collections

Users

```
username

email

password

phone

address

role
```

Products

```
name

price

description

images

category

rating

stock

offer

featured
```

Orders

```
user

products

amount

status

payment

address

date
```

Wishlist

```
user

product
```

Reviews

```
user

product

rating

comment

image
```

---

# PHASE 3

Complete Integration

---

## Authentication

Signup

Username

Email

Password

Confirm Password

Validation

Email Exists

Password Strength

JWT Token

---

Login

Email

Password

JWT Login

Remember Me

Logout

---

Profile

Update Details

Change Password

My Orders

Wishlist

Addresses

---

Admin Dashboard

Login

Dashboard

Orders

Customers

Products

Categories

Reviews

Offers

Coupons

Sales

Reports

Settings

---

# Features

✅ Login

✅ Logout

✅ Signup

✅ JWT

✅ MongoDB Atlas

✅ Combo Offers

✅ Wishlist

✅ Ratings

✅ Reviews

✅ Filters

✅ Search

✅ Responsive

✅ Real Images

✅ Category Wise Products

✅ Cash On Delivery

✅ Razorpay

✅ Order Tracking

✅ Invoice

✅ Admin Dashboard

✅ User Dashboard

✅ Toast Notifications

✅ Loading Skeleton

✅ Pagination

✅ Related Products

✅ Best Sellers

✅ Featured Products

✅ Trending Products

---

# Real Time Product Images

Use Cloudinary

Examples

Birthday Cake

Chocolate Cake

Red Velvet

Black Forest

Cookies

Cupcakes

Bread

Brownies

Pastries

Donuts

---

# User Flow

```
Home

↓

Shop

↓

Product

↓

Add Cart

↓

Cart

↓

Checkout

↓

Payment

↓

Processing

↓

Order Success
```

---

# Authentication Flow

```
Signup

↓

Email Validation

↓

Login

↓

JWT

↓

Dashboard

↓

Logout
```

---

# Future Enhancements

AI Product Recommendation

Voice Search

Dark Theme

Loyalty Points

Gift Cards

Push Notifications

Order Tracking Map

Multi Language

PWA

Android App

iOS App

---

# Deployment

Frontend

Vercel

Backend

Render

Database

MongoDB Atlas

Cloudinary

Image Hosting

---

# Recommended NPM Packages

Frontend

react-router-dom

axios

react-icons

framer-motion

react-toastify

swiper

react-hook-form

yup

tailwindcss

Backend

express

mongoose

jsonwebtoken

bcryptjs

multer

cloudinary

cors

dotenv

nodemon

validator

cookie-parser

helmet

express-rate-limit

morgan

---

# Final Deliverables

✅ Responsive React Website

✅ Mobile Responsive Login

✅ Mobile Responsive Signup

✅ Shopping Cart

✅ Checkout

✅ Payment

✅ Cash On Delivery

✅ Wishlist

✅ Reviews

✅ Ratings

✅ Combo Offers

✅ Filters

✅ Search

✅ MongoDB Atlas Ready

✅ Backend APIs

✅ Authentication

✅ Admin Dashboard

✅ User Dashboard

✅ Full MERN Stack Application

---

## Project Timeline

| Phase | Duration | Deliverables |
|--------|----------|--------------|
| Phase 1 | 7–10 Days | Responsive Frontend UI |
| Phase 2 | 7–10 Days | Backend APIs + MongoDB Atlas Integration |
| Phase 3 | 7–14 Days | Full Authentication, Payments, Order Flow, Admin Dashboard |

---

## Antigravity Execution Plan

### Step 1 – UI Development
- Create responsive React + Tailwind frontend.
- Build all pages and reusable components.
- Use mock JSON data to simulate products.

### Step 2 – Database Preparation
- Create MongoDB Atlas cluster.
- Define collections and Mongoose schemas.
- Configure environment variables and database connection.

### Step 3 – Backend API Development
- Build Express.js REST APIs.
- Implement authentication with JWT and bcrypt.
- Add CRUD operations for products, categories, orders, reviews, and wishlist.

### Step 4 – Full Integration
- Connect frontend to backend using Axios.
- Replace mock data with live MongoDB data.
- Implement image uploads using Cloudinary.
- Enable user registration, login, cart, checkout, COD, and payment workflows.

### Step 5 – Testing & Deployment
- Perform responsive, functional, and security testing.
- Deploy:
  - Frontend: Vercel
  - Backend: Render
  - Database: MongoDB Atlas
- Configure production environment variables and final validation.

---

# Conclusion

**Delicious Bakery** is a production-ready MERN e-commerce application designed with a modern, minimalist, and mobile-first approach. The phased development plan ensures that the frontend is completed first, followed by backend integration and full-stack functionality, resulting in a scalable online bakery platform with authentication, shopping, payments, reviews, wishlist, combo offers, and an admin management system.