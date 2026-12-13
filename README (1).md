# YatraGo

A flight and train ticket booking web app built as a single HTML file. Search routes, compare fares, choose seats or berths, pay through a simulated UPI or net banking step and get a ticket with a booking reference.

**Live demo:** https://buddhadebsadhukhan100.github.io/YatraGo/

## Features

### Flights
- **Domestic** and **International** tabs, with 28+ airlines linked to their official websites (IndiGo, Air India, Akasa Air, SpiceJet, Emirates, Qatar Airways, Singapore Airlines, Lufthansa and more)
- International search works between any two cities, in India or abroad
- **Layovers and connecting flights:** non-stop, 1-stop and 2-stop options with a full itinerary (flight numbers, layover city and duration, change of flight, transit visa reminder)
- Filter by number of stops and sort by cheapest, fastest or earliest
- Three fare types (Saver, Standard, Flexi), budget airline tags and a "Cheapest" badge
- Cabin choice: Economy, Premium Economy or Business
- **Seat map** for every flight leg, with free, front-row and extra-legroom seats

### Trains
- 48 railway cities across India
- Classes: Sleeper, AC 3 Tier, AC 2 Tier, First AC and Chair Car, with seats left
- **Coach and berth selection** (for example S1/24, Lower Berth, Middle Berth, Upper Berth)

### Booking and payment
- Passenger details with validation (name, age, email)
- Payment flow with **PhonePe, Google Pay, Paytm, BHIM, UPI ID and net banking** (simulated, see the note below)
- Ticket with booking reference, seats, payment method and transaction number
- **Downloadable PDF ticket** for both flights and trains (built in the browser, no library needed)
- **My bookings** page to view and cancel tickets (saved in the browser with `localStorage`)
- Responsive design that works on phones and desktops

## Tech used

- HTML, CSS and vanilla JavaScript
- No frameworks and no build step
- Hosted on GitHub Pages

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in any browser.

## Important note

This is a demo project. Flight and train timetables, fares and seat availability are generated sample data, not live IRCTC or airline data. Payments are simulated, so no real money is charged and no bank details are collected.

## Future improvements

- Real train timetables from a public Indian Railways dataset
- Live flight data from an API such as Amadeus, through a small backend
- A real payment gateway such as Razorpay
- Round-trip search

## Author

[@buddhadebsadhukhan100](https://github.com/buddhadebsadhukhan100)
