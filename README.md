Microburbs Property Insight Map
================================

This project is a small, self-contained demo that turns the Microburbs suburb properties API into an interactive, visual tool for exploring property prices within a suburb.

It shows:

- A Leaflet map of properties for sale in a selected suburb
- Each property as a colour-coded marker based on how its price compares to the suburb’s median
- A sortable table view of the same listings
- A simple Node.js/Express proxy that:
  - attaches the required Authorization: Bearer test header
  - avoids CORS issues
  - cleans up invalid JSON tokens from the sandbox

No frameworks, no build step — just HTML, JS, Leaflet, and a tiny Node server.

--------------------------------
1. Project Structure
--------------------------------

Recommended repository layout:

.
├─ index.html          # Frontend UI (Leaflet map + logic)
├─ leaflet/            # Local Leaflet assets (optional if you use CDN)
│   ├─ leaflet.css
│   ├─ leaflet.js
│   └─ images/...
└─ mb-proxy/
    ├─ server.js       # Node/Express proxy for Microburbs API
    └─ package.json    # Proxy dependencies + script

node_modules/ is intentionally not committed. Users run `npm install` inside mb-proxy to restore dependencies.

--------------------------------
2. What the Frontend Does (index.html)
--------------------------------

2.1. Layout & Styling
---------------------

Key elements:

- Header toolbar
  - Suburb input: #suburbInput
  - Band width slider: #bandRange (±5–25%)
  - Load button: #loadBtn
  - Status label: #status
- Main grid (.container)
  - Left: map card with <div id="map"></div> and a colour legend
  - Right: stats and table:
    - Chips for:
      - total listings (#countChip)
      - median price (#medianChip)
      - current band (#bandChip)
    - Sortable table (#table) with:
      - Band colour
      - Price
      - Beds
      - Type
      - Street

The CSS:

- Implements a dark, dashboard-style UI
- Uses CSS grid for a responsive two-column layout on desktop (stacked on small screens)
- Ensures #map has a fixed height (72vh) so Leaflet can render properly

2.2. Config & Map Initialization
--------------------------------

At the top of the <script>:

- API_BASE points to the local proxy.
- ACCESS_TOKEN is the Microburbs sandbox token.
- Leaflet:
  - Creates a map bound to #map
  - Uses OpenStreetMap tiles
  - Uses a LayerGroup (markers) so markers can be cleared/redrawn easily per search.

2.3. Utility Functions
----------------------

fmtAUD(v)
- Formats numbers as Australian dollars (no decimals).
- Returns "–" for invalid values.

median(arr)
- Computes the median of an array of numbers.
- Used instead of mean to reduce the impact of outliers.

classify(price, med, band)
- Compares a listing’s price to the suburb median:
  - green: price <= median * (1 - band)
  - yellow: between (1 - band) and (1 + band)
  - red: price >= median * (1 + band)
- band is set from the slider (e.g. 0.10 for ±10%).

colorFor(bandColor)
- Maps "red" | "yellow" | "green" to the appropriate hex colour used for markers.

normalizeListing(item)
- Adapts a Microburbs results[] entry into a uniform object the UI can use:
  - Reads:
    - coordinates.latitude/longitude
    - price
    - attributes.bedrooms, attributes.bathrooms
    - property_type
    - address.street, address.sal
    - area_name
  - Converts values to numbers where needed.
  - Skips entries without valid coordinates or price.

Returns a clean object:

- lat, lng
- price
- beds
- baths
- type
- street
- suburb
- areaName
- raw (original item)

This decouples display logic from the raw API shape.

2.4. DOM Wiring & Interaction
-----------------------------

Elements are cached (suburb input, load button, slider, chips, table, etc.)

Key behaviours:

- Band slider:
  - Updates the displayed ±band percentage label and chip in real-time.
- Load button:
  - Calls loadSuburb(suburbName).
- Table headers:
  - Clicking a header with data-sort toggles sorting on that field.
  - Default behaviour prefers band order (red → yellow → green) and then price.

2.5. Fetching & Preparing Data (loadSuburb)
-------------------------------------------

loadSuburb(suburb) performs the following:

1. Validates that a suburb has been entered.
2. Resets UI state:
   - Clears markers
   - Clears the table body
   - Sets status to "Loading…"
3. Requests:
   - GET {API_BASE}/suburb/properties?suburb=<encoded-suburb>
   - With Authorization and Content-Type headers (handled by the proxy).
4. Expects JSON of the form:
   - { results: [ ... ] }
5. For each result:
   - normalizeListing(item) is used to:
     - Extract coordinates
     - Extract price
     - Extract bedrooms/bathrooms, type, street, suburb
     - Skip invalid records
6. If no valid listings remain:
   - Status is updated
   - Listing and median chips are reset.
7. Otherwise:
   - Computes median = median(all listing prices)
   - Reads band = slider value / 100
   - For each listing:
     - band = classify(price, median, band)
     - bandOrder = 0 (red), 1 (yellow), 2 (green)
   - Stores all processed rows in currentRows.
   - Calls:
     - renderMap(suburb)
     - renderTable()
   - Updates:
     - Listings count chip
     - Median price chip
     - Status ("Loaded X listings for <suburb>")

This function turns raw Microburbs data into meaningful, normalized, and classified records for display.

2.6. Rendering the Map (renderMap)
----------------------------------

renderMap(suburbInput):

- Iterates over currentRows.
- For each row:
  - Determines marker colour from its band (red/yellow/green).
  - Creates a Leaflet circleMarker at (lat, lng).
  - Binds a popup showing:
    - Street address
    - Formatted price
    - Property type
    - Beds / baths
    - Suburb name
- Adds each marker to the markers layer group.
- Collects all coordinates into bounds.
- If multiple markers:
  - map.fitBounds(bounds, padding).
- If one marker:
  - map.setView at that marker with a closer zoom.

Outcome:
- All relevant listings are visually represented.
- Colour coding makes over/under-median properties immediately obvious.

2.7. Rendering the Table (renderTable)
--------------------------------------

renderTable():

- Copies currentRows into a local array.
- Applies sorting based on currentSort:
  - Supports sorting by:
    - band (via bandOrder)
    - price
    - beds
    - type
    - street
  - Default: band order, then price descending.
- Renders table rows with:
  - A coloured dot for band
  - Formatted price
  - Beds
  - Type
  - Street

The table mirrors the map:
- Users can scan numerically while the map shows spatial distribution.

--------------------------------
3. What the Proxy Does (mb-proxy/server.js)
--------------------------------

The proxy is a small Node.js/Express server that:

1. Runs locally on http://localhost:3001
2. Exposes one endpoint:
   - GET /suburb/properties?suburb=<NAME>
3. Forwards requests to:
   - https://www.microburbs.com.au/report_generator/api/suburb/properties?suburb=<NAME>
   - Adds the required Authorization: Bearer test header.
4. Reads the upstream response body as text.
5. Sanitizes invalid JavaScript tokens that break JSON:
   - NaN → null
   - Infinity → null
   - undefined → null
6. Returns the cleaned, JSON-safe body to the frontend with content-type application/json.
7. Logs each request for debugging.

This approach solves two real-world issues:

- CORS: the browser calls the local proxy (same-origin friendly).
- Data cleanliness: any invalid sandbox tokens are fixed before JSON.parse.

--------------------------------
4. Proxy Implementation Details
--------------------------------

Key parts of server.js:

- Imports and setup:

  - Uses ES modules (import syntax).
  - Uses express() to create the app.
  - Uses cors() to allow cross-origin requests from the local HTML file.

- Logging middleware:

  - Logs timestamp, method, and URL of each request for transparency.

- /suburb/properties route:

  - Reads the suburb from the query string.
  - Constructs the upstream Microburbs URL.
  - Uses fetch with the Authorization header.
  - Reads the response as text.
  - Performs string replacement:
    - NaN, Infinity, undefined → null
  - Responds with status from upstream and sanitized JSON text.

- Startup:

  - Listens on PORT = 3001
  - Logs "Proxy running at http://localhost:3001"

--------------------------------
5. Proxy Configuration (package.json)
--------------------------------

package.json:

- "type": "module"
  - Enables ES modules (import/export).

- "name": "mb-proxy"
  - Simple name for the proxy package.

- "scripts":
  - "start": "node server.js"
    - Allows running via `npm start`.

- "dependencies":
  - express: HTTP server framework.
  - cors: enables Cross-Origin Resource Sharing.

Users run:

- cd mb-proxy
- npm install
- npm start

to start the proxy.

--------------------------------
6. How to Run the Whole Project
--------------------------------

Step 1: Start the Proxy

- Open a terminal in the mb-proxy folder and run:

  - npm install
  - npm start

- You should see:

  - Proxy running at http://localhost:3001

Step 2: Open the Frontend

- From the project root, open index.html in your browser (double-click is fine or use any static file server).
- In the UI:
  - Enter a suburb name that the API understands (e.g., "Belmont North").
  - Click "Load".
  - Optionally adjust the band slider to change how strict the colour-coding is.

What happens:

- The browser requests:
  - http://localhost:3001/suburb/properties?suburb=<YourSuburb>
- The proxy:
  - Calls the real Microburbs API with the correct bearer token.
  - Sanitizes the data.
  - Returns JSON.
- The frontend:
  - Normalizes the results.
  - Computes the median.
  - Classifies each property as red/yellow/green.
  - Renders:
    - Coloured markers on a Leaflet map.
    - A sortable summary table.

--------------------------------
7. Why This Design Works Well
--------------------------------

- Clear separation of concerns:
  - Frontend handles UI, visualization, and user interaction.
  - Backend proxy handles auth, CORS, and data sanity.

- Self-explanatory for users:
  - Legend explains the colours.
  - Chips show listing count, median, and band.
  - Table plus map let users cross-reference price and location.

- Robust against messy real-world API data:
  - Skips entries without essential fields.
  - Cleans invalid numeric tokens.
  - Uses median instead of average.

- Lightweight but extensible:
  - No frameworks required to run.
  - Easy to extend:
    - More filters (property type, min/max price)
    - Suburb comparisons
    - Hover sync between table and map
