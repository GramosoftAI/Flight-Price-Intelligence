# ✈️ How to Scrape Google Flights Data — Competitor Fare Price Analysis

<p align="center">
  <strong>Scrape Google Flights data in real time to compare airfares across airlines. Travelers find the cheapest flight, airlines and OTAs benchmark competitor fares. React dashboard + GcrawlAI Google Flights API.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19.2-61dafb?style=flat-square&logo=react" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-6.0-3178c6?style=flat-square&logo=typescript" alt="TypeScript 6">
  <img src="https://img.shields.io/badge/Vite-8.0-646cff?style=flat-square&logo=vite" alt="Vite 8">
  <img src="https://img.shields.io/badge/TailwindCSS-v4.3-38bdf8?style=flat-square&logo=tailwindcss" alt="Tailwind CSS v4">
  <img src="https://img.shields.io/badge/Engine-GcrawlAI%20Google%20Flights%20API-10b981?style=flat-square" alt="GcrawlAI Engine">
  <img src="https://img.shields.io/badge/License-MIT-teal?style=flat-square" alt="MIT License">
  <img src="https://img.shields.io/badge/Airports-IATA%2FICAO%20Autocomplete-orange?style=flat-square" alt="Airport Coverage">
</p>

<div align="center">
  <a href="https://gcrawlai.com" target="_blank">
    <img src="https://img.shields.io/badge/GcrawlAI-Official_Platform-008080?style=for-the-badge&logo=googlechrome&logoColor=white" alt="GcrawlAI Website">
  </a>
  <a href="https://gcrawlai.com/playground" target="_blank">
    <img src="https://img.shields.io/badge/Playground-50_Free_Requests-blue?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Interactive Playground">
  </a>
  <a href="https://gcrawlai.com/docs" target="_blank">
    <img src="https://img.shields.io/badge/API_Docs-Google_Flights-darkgreen?style=for-the-badge&logo=swagger&logoColor=white" alt="API Documentation">
  </a>
  <a href="https://gcrawlai.com/guide/documentation" target="_blank">
    <img src="https://img.shields.io/badge/Help_Center-User_Guides-teal?style=for-the-badge&logo=bookstack&logoColor=white" alt="User Guides">
  </a>
  <a href="https://github.com/GramosoftAI/how-to-scrape-google-flights-data/stargazers">
    <img src="https://img.shields.io/github/stars/GramosoftAI/how-to-scrape-google-flights-data?style=for-the-badge&logo=github&color=gold" alt="GitHub Stars">
  </a>
</div>

<br/>

> **What is this?**
> An open-source **competitor fare price analysis** tool built by **Gramosoft Private Limited**. It pulls live Google Flights data through the **GcrawlAI Google Flights API** (`POST /api/v1/google-flights`) and shows every competing fare side by side, so you can act on it from either side of the ticket:
> * **Travelers** use it to find the cheapest flight, the cheapest day, and the best price-versus-convenience trade-off.
> * **Airlines, OTAs and travel managers** use it to see where competitors are cheaper, equal or more expensive, and to price smarter.
>
> Built with **React 19, TypeScript 6 and Vite 8**.

---

## ⚡ Quick Navigation

- [Who Is It For?](#-who-is-it-for)
- [Find Cheaper Flights (For Travelers)](#-find-cheaper-flights-for-travelers)
- [Benchmark Competitor Fares (For Airlines & OTAs)](#-benchmark-competitor-fares-for-airlines--otas)
- [How to Scrape Google Flights Data (Step by Step)](#-how-to-scrape-google-flights-data-step-by-step)
- [Why Use an API Instead of DIY Scraping?](#-why-use-an-api-instead-of-diy-scraping)
- [Dashboard Features](#-dashboard-features)
- [API Specification](#-api-specification)
- [AI Agent Integration (MCP & Python)](#-ai-agent-integration-mcp--python)
- [Quickstart & Installation](#-quickstart--installation)
- [Responsible Use](#-responsible-use)
- [FAQ](#-frequently-asked-questions-faq)
- [Contributing & Community](#-contributing--community)

---

## 👥 Who Is It For?

| You are... | You want to... | What the tool gives you |
| :--- | :--- | :--- |
| **A traveler** | Pay less for the same trip | Cheapest fare for your route, cheaper alternatives to any flight, and a 7-day price view to pick the best date |
| **A frequent or corporate traveler** | Book within policy and budget | Price comparison across airlines, stops and departure times |
| **An airline revenue manager or owner** | Stay competitive without leaving money on the table | Side-by-side view of cheaper, equal and pricier competitors on your route and time window |
| **An OTA or metasearch team** | Check your prices against the market | Live competitor fares for rate comparison |
| **A travel analyst or developer** | Collect fare data | Structured JSON via API, ready for dashboards, alerts and research |

---

## 💸 Find Cheaper Flights (For Travelers)

Select a flight you are considering, and the dashboard shows how every other option compares:

* 🟢 **Cheaper options**: flights that cost less than your pick, with the exact dollar and percentage saving.
* 🔵 **Same price range**: flights at a similar price with a different departure time or routing, useful when schedule matters more than cost.
* 🔴 **More expensive options**: shows what you would pay for a premium alternative.

Ways to save:

1. **Shift your date.** The **7-day rolling fare matrix** compares neighboring days (for example Tuesday versus Friday) in one click.
2. **Flex your departure time.** The **±1h to ±10h proximity slider** shows cheaper flights that leave slightly earlier or later.
3. **Compare airlines and stops.** Filter by carrier, and split results into non-stop, 1 stop and 2+ stops to see what a layover really saves.
4. **Sort what matters.** Sort by price, duration or arrival time.
5. **Pick your currency.** Prices can be requested in USD, EUR, GBP, INR, AED, SGD and more.

```text
                       Your pick: IndiGo 6E-204 ($145)
                                       │
          ┌────────────────────────────┼────────────────────────────┐
          ▼                            ▼                            ▼
 🟢 CHEAPER OPTIONS           🔵 SAME PRICE RANGE          🔴 MORE EXPENSIVE
 SpiceJet SG-102: $128 (-$17) Air India AI-506: $145 ($0)  Emirates EK-542: $280 (+$135)
 "Save $17"                   "Compare schedules"          "Premium alternative"
```

---

## 📈 Benchmark Competitor Fares (For Airlines & OTAs)

Choose your own flight as the reference and see the competitive picture around it:

* **Price positioning**: how many competitors undercut you, match you, or charge more, and by how much.
* **Departure-window analysis**: use ±1h to ±2h for direct substitutes, ±3h to ±5h for morning, midday and evening behavior, and ±6h to ±10h for full-day patterns.
* **Gap spotting**: find hours where no low-cost competitor operates, which may support higher pricing.
* **Undercut alerts, by design**: see which carriers are priced below you on shared routes so you can decide whether to match.
* **Day-of-week patterns**: compare midweek business demand with weekend peaks using the 7-day matrix.
* **Carrier and alliance filters**: focus on the airlines you actually compete with.
* **Rate comparison for OTAs**: check your displayed fares against what Google Flights shows travelers.

> Tip: the dashboard shows a snapshot per search. To monitor routes continuously, call the API on a schedule and store results (see the Python example below).

---

## 🧭 How to Scrape Google Flights Data (Step by Step)

**1. Get an API key.** Create a free account at [gcrawlai.com](https://gcrawlai.com). You get **50 free requests per month**, no credit card required.

**2. Send a search request.**

```bash
curl -X POST "https://gcrawlai.com/gc/api/v1/google-flights" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_GCRAWLAI_API_KEY" \
  -d '{
    "origin": "MAA",
    "destination": "DXB",
    "outbound_date": "2027-01-15",
    "currency": "USD"
  }'
```

**3. Read the response.** You get `search_metadata` (cheapest, highest and average price, total flights found) and a `flights` array with airline, flight number, times, duration, stops and price.

**4. Compare.** Open the dashboard to see cheaper, equal and pricier competitors for any flight.

**5. Automate.** Call the same endpoint from Python, Node or an AI agent to track routes over time.

---

## ⚖️ Why Use an API Instead of DIY Scraping?

Google Flights is a dynamic, script-heavy page. Scraping it with Puppeteer, Playwright or Selenium means maintaining selectors, handling bot detection and CAPTCHAs, and running proxies and headless browsers. A single API request handles that and returns clean JSON.

| Approach | Setup | Maintenance | Output |
| :--- | :--- | :--- | :--- |
| **GcrawlAI Google Flights API** | Minutes (API key + one request) | Handled by the API | Structured JSON |
| **DIY Puppeteer / Playwright** | Days (browsers, proxies, parsers) | Ongoing | Raw HTML you parse yourself |
| **GDS APIs (Amadeus / Sabre)** | Contracts and certification | Vendor-managed | Distributed inventory only |

---

## 🛠️ Dashboard Features

* **Real-time fare extraction**: airline, flight number, departure and arrival times, duration, stops, price and currency.
* **Three-way fare categorization**: cheaper, same price range and more expensive, calculated against your reference flight.
* **Departure proximity windows**: slider from ±1h to ±10h.
* **7-day rolling fare matrix**: one-click date switching with filters preserved.
* **IATA and ICAO airport autocomplete**: 3-letter and 4-letter codes plus city queries such as "London All Airports" (`LON`).
* **Carrier and stop filters**: benchmark specific airlines or alliances, and split by non-stop, 1 stop and 2+ stops.
* **Multi-parameter sorting**: by price, duration or arrival time.

---

## 🔑 API Specification

### Endpoint
```http
POST https://gcrawlai.com/gc/api/v1/google-flights
Content-Type: application/json
X-API-Key: your_gcrawlai_api_key
```

### Request payload (TypeScript)

```typescript
export interface GoogleFlightsPayload {
  origin: string;          // 3-letter IATA origin code (e.g., "JFK", "MAA")
  destination: string;     // 3-letter IATA destination code (e.g., "LHR", "DXB")
  outbound_date: string;   // YYYY-MM-DD ISO format (e.g., "2027-01-15")
  return_date?: string;    // Optional: roundtrip return date (YYYY-MM-DD)
  cabin_class?: "economy" | "premium_economy" | "business" | "first";
  currency?: string;       // Default: "USD" (supports EUR, GBP, INR, AED, SGD, etc.)
  adults?: number;         // Default: 1
}
```

### Example response

```json
{
  "status": "success",
  "search_metadata": {
    "origin": "MAA",
    "destination": "DXB",
    "outbound_date": "2027-01-15",
    "total_flights_found": 42,
    "cheapest_price": 128,
    "highest_price": 490,
    "average_price": 215.5
  },
  "flights": [
    {
      "flight_id": "fl_6e_204_20270115",
      "airline": "IndiGo",
      "airline_code": "6E",
      "flight_number": "6E-204",
      "departure_airport": "MAA",
      "departure_time": "2027-01-15T08:15:00",
      "arrival_airport": "DXB",
      "arrival_time": "2027-01-15T11:05:00",
      "duration_minutes": 260,
      "stops": 0,
      "price": 145,
      "currency": "USD",
      "is_direct": true
    }
  ]
}
```

---

## 🤖 AI Agent Integration (MCP & Python)

### A. Claude Desktop / Cursor (MCP server)

```json
{
  "mcpServers": {
    "gcrawlai-flights": {
      "command": "npx",
      "args": ["-y", "@gcrawlai/mcp-server"],
      "env": {
        "GCRAWLAI_API_KEY": "YOUR_GCRAWLAI_API_KEY"
      }
    }
  }
}
```

### B. Python: find the cheapest fare and compare competitors

```python
import os
import requests

def search_flights(origin: str, destination: str, date: str) -> dict:
    """Fetches live Google Flights data via the GcrawlAI API."""
    response = requests.post(
        "https://gcrawlai.com/gc/api/v1/google-flights",
        headers={
            "X-API-Key": os.environ["GCRAWLAI_API_KEY"],
            "Content-Type": "application/json",
        },
        json={"origin": origin, "destination": destination, "outbound_date": date},
        timeout=30,
    )
    response.raise_for_status()
    return response.json()

def compare_to_reference(data: dict, flight_number: str) -> None:
    """Prints cheaper, equal and pricier flights compared with a reference flight."""
    flights = data["flights"]
    ref = next(f for f in flights if f["flight_number"] == flight_number)
    cheaper = [f for f in flights if f["price"] < ref["price"]]
    pricier = [f for f in flights if f["price"] > ref["price"]]
    print(f"Reference: {ref['airline']} {ref['flight_number']} at {ref['price']} {ref['currency']}")
    print(f"Cheaper: {len(cheaper)} | Equal: {len(flights) - len(cheaper) - len(pricier) - 1} | Pricier: {len(pricier)}")
    for f in sorted(cheaper, key=lambda x: x["price"]):
        print(f"  {f['airline']} {f['flight_number']}: {f['price']} (save {ref['price'] - f['price']})")

if __name__ == "__main__":
    result = search_flights("MAA", "DXB", "2027-01-15")
    print("Cheapest overall:", result["search_metadata"]["cheapest_price"])
    compare_to_reference(result, "6E-204")
```

---

## ⚡ Quickstart & Installation

### Prerequisites
* **Node.js** `v18+`
* **Package manager**: `npm`, `pnpm` or `yarn`
* **GcrawlAI account**: free API key at [gcrawlai.com](https://gcrawlai.com) (50 requests included)

### 1. Clone the repository
```bash
git clone https://github.com/GramosoftAI/how-to-scrape-google-flights-data.git
cd how-to-scrape-google-flights-data
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables
Create `.env.local` in the project root:
```env
VITE_API_BASE_URL=https://gcrawlai.com/gc/api/v1
VITE_API_KEY=your_gcrawlai_api_key_here
```

### 4. Run the dev server
```bash
npm run dev
```
Open [http://localhost:5174](http://localhost:5174) in your browser.

### 5. Build for production
```bash
npm run build
npm run preview
```

> **Production tip:** Vite bundles `VITE_*` variables into client code. For public deployments, proxy the API through a small backend (Cloudflare Workers, Vercel Functions, FastAPI or Nginx) that adds the `X-API-Key` header server-side, and never commit your key.

---

## ⚖️ Responsible Use

* Review and follow the terms of service of the data sources you collect from, including Google's.
* Respect applicable laws and privacy rules, and keep request volumes reasonable.
* Prices and availability change quickly. Treat results as a snapshot and confirm on the airline or booking site before buying.
* Airlines and OTAs should use competitor fare data within competition and pricing laws that apply in their markets.

This section is general information, not legal advice.

---

## ❓ Frequently Asked Questions (FAQ)

<details>
<summary><strong>1. How can I find a cheaper flight with this tool?</strong></summary>
<br>
Search your route, pick the flight you are considering, and check the "Cheaper options" list. Then use the 7-day matrix to try nearby dates and the proximity slider to try nearby departure times. Filter by airline and stops to see the trade-offs.
</details>

<details>
<summary><strong>2. How does it help airlines and OTAs?</strong></summary>
<br>
Pick your own flight as the reference. The dashboard shows which competitors are cheaper, equal or pricier within the departure window you choose, so you can see where you are undercut and where you have room on price.
</details>

<details>
<summary><strong>3. How do I scrape Google Flights data?</strong></summary>
<br>
Send a POST request to the GcrawlAI Google Flights endpoint with an origin, destination and outbound date. The API returns structured JSON with prices, airlines, times and stops. See the <a href="#-how-to-scrape-google-flights-data-step-by-step">step-by-step guide</a>.
</details>

<details>
<summary><strong>4. What is the difference between this and GDS APIs (Amadeus / Sabre)?</strong></summary>
<br>
GDS APIs return inventory distributed through ticketing systems and are usually tied to contracts and fees. This project reads the consumer-facing results shown on Google Flights, which can include carriers not available through GDS feeds.
</details>

<details>
<summary><strong>5. Can I get prices in other currencies?</strong></summary>
<br>
Yes. Pass the <code>currency</code> parameter (for example <code>USD</code>, <code>EUR</code>, <code>GBP</code>, <code>INR</code>, <code>AED</code>, <code>SGD</code>).
</details>

<details>
<summary><strong>6. How many free requests do I get?</strong></summary>
<br>
Every GcrawlAI account includes <strong>50 free requests per month</strong>, no credit card needed.
</details>

<details>
<summary><strong>7. Can I deploy the dashboard on Vercel, Netlify or Docker?</strong></summary>
<br>
Yes. It is a standard Vite + React single-page app. Run <code>npm run build</code> and deploy the <code>dist/</code> folder to Vercel, Cloudflare Pages, Netlify or AWS S3/CloudFront.
</details>

---

## 👥 Contributing & Community

Contributions are welcome.
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/fare-alerts`).
3. Commit your changes (`git commit -m "feat: add fare drop alerts"`).
4. Push the branch (`git push origin feature/fare-alerts`).
5. Open a Pull Request.

### Links
* **Main Platform**: [gcrawlai.com](https://gcrawlai.com)
* **Interactive Playground**: [gcrawlai.com/playground](https://gcrawlai.com/playground)
* **API Documentation**: [gcrawlai.com/docs](https://gcrawlai.com/docs)
* **User Guides & Help Center**: [gcrawlai.com/guide/documentation](https://gcrawlai.com/guide/documentation)
* **Contact Support**: [gcrawlai.com/contact-us](https://gcrawlai.com/contact-us)
* **Core Open-Source Engine**: [GramosoftAI/GcrawlAI](https://github.com/GramosoftAI/GcrawlAI)
* **Google Maps Lead Generation**: [GramosoftAI/Google-Maps-Lead-Generation](https://github.com/GramosoftAI/Google-Maps-Lead-Generation)
* **Parent Organization**: [Gramosoft Private Limited](https://gramosoft.tech)

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

<p align="center">
  Built with ❤️ by <a href="https://gramosoft.tech">Gramosoft Private Limited</a>
  <br>
  <strong>Cheaper flights for travelers. Smarter fares for airlines. Powered by GcrawlAI.</strong>
</p>
