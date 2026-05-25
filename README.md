# 4-Tier Distributed Information System (SWE212 - Project Study 4)

This repository contains the implementation for **Project Study 4** of the **SWE 212** course. The project focuses on developing a robust, four-tier distributed architecture system featuring a decoupled React frontend, a Spring Boot REST-API backend, and dynamic PDF report generation.

---

## 📐 Architecture Overview

The system is structured into four distinct layers (Tiers) to ensure a separation of concerns and high scalability:
**Tier-4 (Client / Presentation):** A standard local web browser acting as the user interface client.
**Tier-3 (Front-End Server):** Built with Node.js and Vite using React, running the ViewAPI on port `5173`.
**Tier-2 (Back-End Server):** A RESTful API implemented with the Spring Boot framework, running on the JVM on port `8080`.
**Tier-1 (Database System):** Relational database management system (MySQL or PostgreSQL) managing persistent storage on port `3306`.

---

## 🚀 Tech Stack & Specifications

### Back-End (Tier-2)
**Framework:** Spring Boot (v4.0.1) .
**Environment:** Java Virtual Machine (JVM) .
**Reporting Engine:** JasperSoft Community Edition (for PDF generation) .

### Front-End (Tier-3)
**Runtime:** Node.js 
**Build Tool:** Vite
**Library / Components:** React Views

### Database (Tier-1)
**RDBMS:** MySQL (Default Port: 3306)

---

## ✨ Features & Project Status

Based on the core system requirements, here is the implementation breakdown:

| No | Task / Feature 
|----|-----------------
| 1  | Back-end up and running, tested via Postman
| 2  | Front-end views running properly on Node server 
| 3  | Multipart Image Upload functionality 
| 4  | PDF Report Generation using table data (JasperReports)
| 5  | Exception Handling & System Stability

