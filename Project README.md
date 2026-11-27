# Romford Holidays – Europe Self-Drive Itinerary Chatbot with Live Prices

An AI-powered travel assistant designed for **Romford Holidays** (Romford International Pvt Ltd) that generates customized, day-by-day self-drive itineraries for Switzerland and calculates real-time package quotes using live flight and hotel APIs.

---

## 📋 Project Overview

This project automates the trip-planning and quotation workflow for self-drive European tours. By combining a structured relational database of Swiss destinations with live API pricing data and strict business pricing rules, the chatbot acts as an end-to-end travel consultant.

### Key Features
* **Interactive Discovery:** Captures customer travel dates, trip duration, group composition (adults vs. children), budget tier, and sightseeing preferences (e.g., lakes, snow mountains, towns).
* **Database-Driven Routing:** Selects optimal stay cities, attractions, and accurate point-to-point driving distances/times from a curated Switzerland database.
* **Live API Pricing:** Integrates real-time flight and accommodation rates via **SerpApi** (Google Flights & Google Hotels APIs).
* **Automated Quote Engine:** Applies Romford Holidays' exact pricing formula—factoring in car rentals, Swiss motorway vignettes, nightly parking, attraction tickets, and age-based service charges—to output a complete quote in INR.

---

## 🏗️ Architecture & Deliverables

### 1. Switzerland Travel Database (Google Sheets / Excel)
A 3-sheet relational dataset powering the chatbot's routing and sightseeing logic:
* **Sheet 1: `Stay Cities` (8+ Cities)** – Includes city name, highlights (*Why stay here*), target traveler profile (*Best for*), and nearest international airport (Zurich/Geneva).
* **Sheet 2: `Sightseeing` (25+ Attractions)** – Mapped to nearby stay cities, categorized by type (`lake`, `mountain`, `town`, `snow`), estimated visit duration, and ticket prices in INR.
* **Sheet 3: `Drive Distances`** – Complete distance matrix (in `km` and driving time) sourced from Google Maps connecting all stay cities as well as Zurich (ZRH) and Geneva (GVA) airports.

### 2. Live Price Integration (SerpApi)
* **Google Flights API:** Fetches live round-trip fares from the customer's origin airport (e.g., Kochi `COK`) to Switzerland (`ZRH` / `GVA`) for the requested travel dates.
* **Google Hotels API:** Retrieves live nightly rates matching the customer's budget tier (Standard / Premium / Luxury) and room occupancy.

### 3. Pricing Formula Engine
All quotations strictly adhere to the following calculation logic in **INR**:

$$\text{Total Quote} = \text{Flights} + \text{Hotels} + \text{Car Rental} + \text{Vignette \& Parking} + \text{Sightseeing} + \text{Service Charge}$$

| Component | Calculation Rule |
| :--- | :--- |
| **Flights** | $\text{Live API Flight Price} \times \text{Total Travelers}$ |
| **Hotels** | $\text{Live API Nightly Rate} \times \text{Number of Nights}$ |
| **Car Rental** | $\text{Daily Car Rental Rate} \times \text{Total Days}$ |
| **Vignette, Tolls & Parking** | $\text{Swiss Motorway Vignette} + (\text{Nightly Parking} \times \text{Nights})$ |
| **Sightseeing** | $\sum (\text{Ticket Price from Sheet 2} \times \text{Travelers})$ |
| **Romford Service Charge** | $₹20,000 \times \text{Adults}$ *(Children under 11: Free)* |
| **Per-Person Cost** | $\text{Total Quote} \div \text{Total Travelers}$ |

### 4. AI Chatbot Workflow
Built using a custom LLM assistant platform (e.g., OpenAI Custom GPT / Gemini Gem / Botpress) connected to the database and SerpApi webhooks/actions:
1. **Greet & Qualify:** Collects dates, nights, pax breakdown, budget, and interests.
2. **Route & Schedule:** Queries `Stay Cities` and `Drive Distances` to build a logical geographic loop without backtracking.
3. **Fetch Live Rates:** Triggers SerpApi calls for the exact dates and passenger count.
4. **Generate Output:** Presents a clean day-by-day driving itinerary followed by an itemized INR pricing table.

---

## 🧪 Test Scenario Configuration

The system is validated against the following benchmark customer profile:
* **Travelers:** 2 Adults + 1 Child (Age 8 — *qualifies for free service charge*)
* **Origin:** Kochi (COK), India
* **Destination & Duration:** Switzerland, 7 Nights / 8 Days
* **Travel Window:** May 2027
* **Budget Tier:** Standard
* **Interests:** Lakes and Snow Mountains

---

## 🚀 Setup & Usage Instructions

1. **Clone/Download the Database:** Make a copy of the Switzerland 3-sheet workbook (`Stay Cities`, `Sightseeing`, `Drive Distances`) in Google Sheets or Excel.
2. **Configure SerpApi:**
   * Sign up at [serpapi.com](https://serpapi.com/) and copy your free API key.
   * Configure API endpoints for `engine=google_flights` and `engine=google_hotels` with `currency=INR`.
3. **Connect the Chatbot:**
   * Upload the database sheets into your chosen AI builder's Knowledge Base.
   * Add the SerpApi actions/tools and paste the system prompt enforcing the itinerary structure and pricing formula.
4. **Run Validation:** Input the Test Customer prompt and verify that live API prices populate dynamically into the final INR breakdown table.