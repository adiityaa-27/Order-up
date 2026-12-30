# Order Up — Kitchen Ticket Task Board
**Order Up** is a kitchen-themed task board built with vanilla **HTML, CSS, and JavaScript** for managing college tech club event prep. Tasks are **orders**, club members are **chefs**, and finished work is **served**.
No frameworks, no build step, and no backend required — everything persists locally in your browser using `localStorage`.
## Features
- **3-Column Kitchen Ticket Board**
  - **To Do** (*New Tickets*)
  - **In Progress** (*On the Grill*)
  - **Served** (*Ready / Done*)
  - Move tickets using **desktop drag-and-drop** or **quick-move buttons** (`Start Cooking →`, `← Back`, `Serve ✓`, `← Re-open`) for touch/mobile screens.
- **Order Ticket Cards**
  - Displays monospace ticket number (`#101`, `#102`, ...), title, deadline, priority rubber stamp (`RUSH`, `NORMAL`, `PREP`), and assigned chef.
  - Automatically flags overdue unserved tickets in red/amber with an **`OVERDUE`** stamp (checked on render and every 60 seconds).
  - Includes **Edit** and inline two-step **Delete** buttons on every card (no `alert()` or `confirm()` popups).
- **New / Edit Order Form**
  - Clean modal ticket form with title, deadline (`datetime-local`), priority, assigned chef (with autocomplete suggestions from existing chefs), and column selector.
  - Inline validation blocks empty/short titles, missing/invalid dates, and blank chef names.
- **Live Kitchen Summary Bar**
  - Tracks **Total Orders**, **Pending** (`To Do` + `In Progress`), **Served**, and **Overdue** counts in real time.
  - Shows per-chef ticket load chips — click any chip to quick-filter the board by that chef.
- **Search & Filters**
  - Filter tickets by keyword (`#ticket`, task title, chef, priority), **Chef**, or **Priority**.
- **Event Weather Ticket (Open-Meteo API)**
  - Uses the free, no-key [Open-Meteo Forecast API](https://api.open-meteo.com/v1/forecast) to display current temperature, rain probability, and a 3-day outlook.
  - Defaults to **Vellore** (`12.9165, 79.1325`) with quick toggles for **Chennai** and **Bengaluru**.
  - Shows practical club advice when rain is likely (e.g., bringing canopies or moving registration indoors).
  - Includes loading state, 7-second request timeout, graceful error fallback, and a **Retry** button so the board keeps working even offline.
- **Starter Seed Data**
  - Automatically loads 5 realistic college club event orders on first visit so the board looks active immediately.
  - Use **Reset Demo Data** in the footer anytime to restore the sample tickets.
## Project Structure
```text
order-up/
├── index.html   # Semantic layout, board rails, modal form, and weather ticket
