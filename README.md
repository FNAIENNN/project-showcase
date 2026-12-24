# Project showcase

Seven projects whose code is private. Here is what each one does and the decision I think matters most. Each link opens the full story in my portfolio.

| Project | What it is | Built with |
|---|---|---|
| [Aqua Link](#aqua-link) | Motor control by phone call, app or schedule. Built by me, tested by a friend | ESP32-S3, C++, GSM, KiCad |
| [Kaapari](#kaapari) | Power monitoring app. Built by me, tested by a friend | React Native, Expo, TypeScript |
| [Eye Pilot](#eye-pilot) | Computer control by blinks and gaze. Built by me, tested by a friend | MediaPipe, Electron, TypeScript |
| [Thavvu](#thavvu) | Work site management | Flutter, Supabase, PostgreSQL |
| [S&C ERP](#sc-erp) | Feed and stock ledger for shrimp farms | React, Zustand, Tailwind CSS |
| [MRC Trades](#mrc-trades) | Online shop for live fish | React, TypeScript, TanStack Router |
| [Order & Track](#order--track) | Order status, shared by everyone | JavaScript |

## Aqua Link

**Call the pump. Press 1.** *Built by me, tested by a friend.*

The person who needs to stop a farm motor often isn't standing next to it. Aqua Link starts and stops it by app, phone menu or schedule.

**Key decision:** the stop timer runs on the device. No signal, still stops.

**The hard part:** one 2G modem carries both data and voice calls. Keeping both alive through dropped links took many firmware versions.

[Read more and try the timer](https://mathe-mohan-chandra.vercel.app/#aqua-link)

## Kaapari

**A missing reading is not a power cut.** *Built by me, tested by a friend.*

If a monitor goes silent, did the power fail or did the signal? Kaapari shows mains and generator separately, each with its own reading and time.

**Key decision:** expired data becomes a gap in the chart. A measured zero stays a zero.

![Kaapari voltage chart and power status](docs/kaapari.jpg)

[Read more and try it](https://mathe-mohan-chandra.vercel.app/#kaapari)

## Eye Pilot

**Which blinks did you mean?** *Built by me, tested by a friend.*

People blink all day. A camera that obeys every blink is useless. Eye Pilot turns winks into skip, a long blink into play or pause, and a held gaze into scrolling.

**Key decision:** a blink must last 550 ms to count, a wink needs the other eye open, and a cooldown stops repeats.

**Privacy:** video is processed on the device. No frame is uploaded.

[Read more and try it](https://mathe-mohan-chandra.vercel.app/#eye-pilot)

## Thavvu

**One place for everything that happens on site.**

Attendance, machines, fuel, stock, rentals, cash and food in one app, with separate workspaces for supervisors and heads of department. Android, iOS and web.

**Key decision:** linked changes happen together or not at all. Reject a machine log and its diesel returns to stock in the same database transaction.

[Read more](https://mathe-mohan-chandra.vercel.app/#thavvu)

## S&C ERP

**Where did the feed go?**

Goods receipts, pond feed plans and daily use, all feeding one stock ledger.

**Key decision:** a transfer writes two entries, one out and one in, so stock can't vanish between warehouses.

![S&C ERP stock ledger with sample data](docs/sc-erp.jpg)

[Read more and try it](https://mathe-mohan-chandra.vercel.app/#stock)

## MRC Trades

**Order fish. Know the delivery cost first.**

A fish catalogue, cart and order tracking, with admin views for orders, invoices and transport. Built with Lovable.

**Key decision:** pricing is its own module. Distance sets the cost, and 500 units earns 8% off delivery.

![MRC Trades storefront](docs/mrc-trades.jpg)

[Open the storefront](https://aquagrow-hub-main.vercel.app/) · [Read more](https://mathe-mohan-chandra.vercel.app/#mrc)

## Order & Track

**Where is my order? Already answered.**

One order, four states: placed, preparing, on the way, delivered. Each change is stamped with its time and shown to everyone at once.

**Key decision:** states only move forward, one at a time. An order can't be delivered before it leaves.

[Read more and try it](https://mathe-mohan-chandra.vercel.app/#ordering)
