# 🚌 Cloud-Native Bus Ticketing & Secure Payment System - Task 2

**Student:** Hemanth| **Roll No:** Y24DS3242
**College:** Acharya Nagarjuna University (ANU)
**Tech:** HTML, CSS, JavaScript | **Deployment:** GitHub Pages / Cloud

## What it Does
Complete Bus Ticket Booking App with Search, Seat Selection, Passenger Details, Secure Payment, E-Ticket Generation & Booking History. Just like RedBus / AbhiBus - but built by Nikitha!

## Features
- Search Buses: From / To, Date, Sort by Price / Rating / Time
- 3 Buses: Nikitha Express AC Sleeper, Telangana Superfast, Cloud Travels Volvo AC
- Seat Selection: 20 Seats - Available / Booked / Women Only / Selected
- Passenger Details: Name, Age, Phone (10-digit validation), Email
- Secure Payment: Card / UPI / NetBanking
- Card Validation: 16-digit + Luhn Check Algorithm, Expiry MM/YY, CVV 3-digit
- UPI Validation: Format check - name@bank
- Price Calculation: Base Fare + GST 5% + Convenience Fee ₹0 = Total Payable
- E-Ticket: PNR Number, Transaction ID, Route, Seats, Amount, Status PAID
- My Bookings: All bookings saved in browser + Clear History
- Download: Ticket (Text) + Audit Log (JSON)

## How Security Works
1. Input Validation: Phone must start with 6-9, 10 digits. Card must pass Luhn Check.
2. CVV Masked: Password field. CVV is NEVER stored in LocalStorage - PCI-DSS Principle.
3. Auditable: Every payment gets Transaction ID + Timestamp + Full Audit Log.
4. Demo Mode: No real money is deducted. Gateway Ready: Razorpay / Stripe / PayU.

## Cloud Architecture (Real-World)
- Frontend: GitHub Pages / AWS S3 + CloudFront (CDN)
- Backend (Future): AWS Lambda / Node.js + DynamoDB / MongoDB for real Bookings
- Payment: Razorpay / Stripe integration in payNow()
- Scalable: Serverless - Handles 1000s of bookings

## Real-World Use
Online bus ticket booking for travellers - Search, Book, Pay, Get E-Ticket in 1 minute.
