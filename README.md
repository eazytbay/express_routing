# Enobs Digitals Website

A simple and professional multi-page web application built with **Node.js** and **Express.js**.  
This project was created as part of an Express checkpoint and demonstrates how to:

- create an Express server
- handle multiple routes
- build a custom middleware
- restrict access based on working hours
- serve static CSS files
- create and style multiple web pages

The website is built for **Enobs Digitals**, a website design brand, and contains three main pages:

- Home
- Our Services
- Contact Us

---

## Project Objective

The goal of this project is to build a web application that:

- contains three pages
- includes a navigation bar on each page
- uses Express to handle routes
- uses a custom middleware to verify the time of each request
- is only accessible during working hours:
  - **Monday to Friday**
  - **9:00 AM to 5:00 PM**
- is styled with CSS

---

## Brand Name

**Enobs Digitals**

## Service Rendered

**Website Design**

---

## Features

- Multi-page website with 3 routes
- Responsive and clean user interface
- Shared navigation bar across all pages
- Custom middleware for working-hours access control
- Static CSS styling using Express
- Professional business web copy for all pages

---

## Pages Included

### 1. Home Page
The home page introduces **Enobs Digitals** and explains the value of having a professional website.

It contains:
- Hero section
- About section
- Value proposition
- Trust-building content
- Call-to-action
- Footer

### 2. Our Services Page
The services page explains what Enobs Digitals offers and how the business works.

It contains:
- Services overview
- Website design services
- Process section
- Why choose us section
- Call-to-action
- Footer

### 3. Contact Us Page
The contact page encourages visitors to get in touch.

It contains:
- Contact introduction
- Business contact details
- Final call-to-action
- Footer

---

## Technologies Used

- **Node.js**
- **Express.js**
- **HTML5**
- **CSS3**

---

## Project Structure

```bash
enobs-digitals/
│
├── app.js
├── package.json
├── middleware/
│   └── timeCheck.js
├── public/
│   └── style.css
└── views/
    ├── home.html
    ├── services.html
    └── contact.html