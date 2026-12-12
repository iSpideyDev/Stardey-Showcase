# ⭐ Stardey

> Your all-in-one Telegram products store.

Stardey is a Telegram-based digital commerce platform designed to make purchasing digital products fast, simple, and convenient.

Initially focused on Telegram Stars and Telegram Premium, Stardey combines automated order processing, external supplier integrations, flexible payment options, and an intuitive shopping experience into a single Telegram bot.

The platform is built with a focus on speed, reliability, competitive pricing, and automation.

---

## ✨ Features

### ⭐ Product Management & Shopping

- Telegram Stars packages
- Telegram Premium subscriptions
- Dynamic product pricing
- Live product price retrieval
- Recipient validation
- Interactive purchasing flow
- Invoice generation

### 📦 Order Management

- Automated order creation and processing
- Order status tracking
- Supplier order synchronization
- Purchase history
- Order cancellation and expiration handling
- Delivery status management

### 💳 Payment System

- Card-to-card payments
- Payment receipt submission
- Manual payment verification
- Owner approval and rejection workflow
- Pending payment management
- Payment status tracking

### 💰 Customer Wallet

- Wallet balance management
- Balance deposits
- Manual deposit verification
- Payments using wallet balance
- Partial wallet payments
- Automatic balance restoration for eligible cancelled or failed orders
- Transaction tracking

### 🚀 Automated Fulfilment

- External supplier API integration
- Automated product delivery
- Recipient and order validation
- Supplier order tracking
- Delivery result handling
- Failure and refund management

### 👤 Customer Experience

- Interactive Telegram interface
- User profiles
- Purchase history
- Clear product and pricing information
- Simple navigation and purchasing flow
- Customer support access
- Custom Telegram emoji support

### 🛠️ Owner Management

- Dedicated owner management panel
- Supplier balance monitoring
- Audit notifications
- Sales statistics
- User broadcasting
- Payment and wallet management
- Order monitoring
- Administrative controls

---

## 🏗️ Architecture

Stardey follows a **feature-based architecture** designed to keep the application modular, maintainable, and extensible.

The project separates shared infrastructure, business logic, database operations, and external integrations.

Main architectural principles include:

- Separation of concerns
- Modular feature development
- Thin Telegram handlers
- Centralized business logic
- Isolated external integrations
- Explicit order and payment state management
- Reliable database transactions
- Prevention of duplicate order execution

External services are accessed through dedicated integration modules, keeping provider-specific implementation details separate from the core business logic.

---

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| Python | Primary programming language |
| python-telegram-bot | Telegram Bot API integration |
| SQLAlchemy | Database ORM |
| PostgreSQL | Relational database |
| Alembic | Database migrations |
| REST APIs | External service integrations |

---

## 🔄 How It Works

A typical purchasing workflow consists of the following steps:

1. **Product Selection** — The customer selects a product and its desired quantity or subscription duration.
2. **Recipient Validation** — The recipient is validated before order creation.
3. **Order Creation** — The system creates an order and generates its invoice.
4. **Payment** — The customer pays using their wallet balance, card-to-card payment, or a combination of available payment methods.
5. **Payment Verification** — Card-to-card payments are reviewed and confirmed.
6. **Fulfilment** — After payment confirmation, the order is submitted to the external supplier.
7. **Delivery** — The system processes the supplier's response and updates the order status.
8. **Order Tracking** — The customer can track the order through the bot and view it in their purchase history.

---

## 🔌 External Integrations

Stardey communicates with external supplier services through REST APIs.

These integrations support:

- Retrieving product information
- Fetching product prices
- Validating recipients
- Creating supplier orders
- Tracking order delivery
- Monitoring supplier account balance

Supplier-specific communication is isolated from the main application logic to support maintainability and potential future provider changes.

---

## 🚀 Future Development

Stardey is designed to expand beyond its initial product offering.

Planned directions include:

- Additional Telegram products and services
- Telegram NFT gifts marketplace
- NFT buying and selling
- NFT showcase creation and management
- Telegram giveaway services
- Telegram advertising services
- Telegram Stars purchasing and cash-out services
- Bulk and installment purchases
- Automated payment processing
- Cryptocurrency payment support
- Additional payment methods
- Online payment gateway integration
- A dedicated Stardey website
- Expansion beyond the Telegram ecosystem

---

## 📌 Project Status

**Core development completed — awaiting official launch.**

The initial product scope and its core features have been implemented. Deployment and launch preparations remain.

**Current Version:** `0.1.8`

**Platform:** Telegram

**Product Language:** Persian

**Project Type:** Private Commercial Project

---

## 📸 Screenshots & Demo

Screenshots and demonstration videos will be added to showcase Stardey's interface, purchasing workflow, wallet system, and management features.

---

## 🔒 Source Code

Stardey is a privately developed commercial project.

The source code and internal implementation are not publicly distributed. This repository serves as a public showcase of the project's capabilities, architecture, and development work.
