# ShootBook — Photography Booking Tracker

A lightweight, single-file web app for photographers to track client bookings and visualise them on a monthly calendar. No installation, no server, no account — just open the HTML file in any browser and start booking.

---

## Features

- **Monthly calendar view** — see all bookings at a glance, colour-coded by payment status
- **Booking list view** — searchable and filterable list of all shoots
- **Rich booking details** — client name, phone, email, shoot type, location, date/time, price, and payment status
- **Payment tracking** — mark sessions as Unpaid, Deposit Paid, or Paid in Full
- **Dashboard stats** — live totals for bookings, this month's count, total revenue, and pending payments
- **Add from calendar** — click any day to instantly add a booking for that date
- **Edit & delete** — update or remove any booking at any time
- **Persistent storage** — all data is saved in your browser's local storage so it survives page refreshes

---

## How to use

1. Open `photography-booking-app.html` in any modern web browser (Chrome, Firefox, Safari, Edge)
2. Click **+ New Booking** or tap any calendar day to add your first shoot
3. Fill in the client details and hit **Save Booking**
4. Switch between the **Calendar** and **All Bookings** tabs to manage your schedule

> **Note:** Data is stored in your browser's local storage. It is tied to the browser and device you use. To back up your bookings, keep the browser's local storage intact or export data manually in future versions.

---

## Tech stack

- Pure HTML, CSS, and vanilla JavaScript — no frameworks or dependencies
- Browser `localStorage` for data persistence
- Fully self-contained in a single `.html` file

---

## AI Assistance

This application was designed and built with the assistance of **Claude**, an AI assistant made by [Anthropic](https://www.anthropic.com). Claude helped architect the app structure, write the HTML/CSS/JavaScript, and design the dark modern UI — all based on requirements provided by the developer.

While AI assisted in the creation process, the project concept, feature decisions, and final review were directed by the developer.

---

## Customisation ideas

- Add a photo gallery or mood board link per booking
- Export bookings to CSV or PDF for invoicing
- Add a contract/deposit reminder system
- Sync with Google Calendar via the Google API
- Add multi-photographer support

---

*Built with ❤️ and AI assistance.*
