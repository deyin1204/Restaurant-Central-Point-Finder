# 🍜 Restaurant Central Point Finder

A single-page web application that calculates the **geometric center point** among multiple locations and searches for nearby restaurants — making it easy for groups of people to find a fair meeting spot for dining.

![UI Dislplay](./demo.png)

---

## ✨ Features

### 1. Multi-Location Input
- Add **2 or more** locations via a text input list.
- **Smart autocomplete**: powered by AMap AutoComplete API, suggestions appear as you type with name and address details.
- **GPS locating**: click the 📍 button on any input row to auto-fill your current GPS position.
- Dynamically **add or remove** locations; a minimum of 2 locations is required.

### 2. Center Point Calculation
- Uses the **Welzl algorithm** (smallest enclosing circle) to compute the optimal center point among all input locations.
- The center is marked on the map with an orange ⊕ icon.
- A semi-transparent blue **search radius circle** is drawn around the center.

### 3. Restaurant Search
- Configurable **search radius** (500 m – 10 km) via a slider.
- Optional **keyword filter** (e.g., "火锅", "sushi"); defaults to "餐厅" (restaurant).
- Calls AMap PlaceSearch API and returns up to **25 nearby restaurants**.
- Each result card shows: name, address, rating ⭐, distance 📍, and category tag.

### 4. Interactive Map
- All input locations are marked with numbered blue circle pins.
- Restaurant results are shown as numbered orange teardrop markers.
- Clicking a result card or map marker **highlights** the marker, pans the map, and opens an **info popup** with name, address, phone, and rating.
- Map auto-fits view to show all markers and the search circle.

### 5. Commute Time Query
- Click **"🕐 查询通勤时间"** on any restaurant card to fetch travel times from **all input locations** to that restaurant simultaneously.
- Supports 4 travel modes per route, switchable independently for each origin:
  | Mode | Icon |
  |------|------|
  | Driving | 🚗 |
  | Transit (public transport) | 🚇 |
  | Walking | 🚶 |
  | Cycling | 🚲 |
- Travel time is color-coded: **green** (≤ 20 min) / **orange** (20–45 min) / **red** (> 45 min).
- The route from **Location 1** to the selected restaurant is drawn on the map as a polyline (color varies by mode).

### 6. Global Travel Mode Selector
- A global mode selector (Driving / Transit / Walking / Cycling) in the search parameters panel sets the **default mode** used when commute queries are first opened.

---

## 🗂️ Project Structure

```
search_centric_restaurant/
└── index.html    # Single self-contained HTML file (UI + logic)
```

---

## 🚀 Getting Started

### Prerequisites
- An **AMap (高德地图) API Key** with the following plugins enabled:
  `Geocoder`, `AutoComplete`, `PlaceSearch`, `Geolocation`, `Circle`, `InfoWindow`, `Driving`, `Transfer`, `Walking`, `Riding`
- An **AMap Security JS Code** (required since AMap Web API v2.0).

### Setup

1. Open `index.html` and replace the placeholder values:

```html
window._AMapSecurityConfig = {
  securityJsCode: 'YOUR_SECURITY_CODE',  // ← your security code
};
```

```html
<script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_KEY_CODE&...">
<!-- Replace YOUR_KEY_CODE with your actual AMap API key -->
```

2. Open `index.html` directly in a browser (no build step required).

---

## 📖 Usage

1. **Enter locations** — type addresses or place names in the input fields (autocomplete will assist). Add more locations with the **＋ 添加位置** button.
2. **Adjust search parameters** — set the search radius and optionally add a restaurant keyword.
3. **Select default travel mode** — choose from Driving / Transit / Walking / Cycling.
4. **Click "🔍 搜索餐厅"** — the app geocodes all inputs, computes the center point, draws the search circle, and fetches nearby restaurants.
5. **Browse results** — click any result card or map marker to highlight it and view details.
6. **Check commute times** — click **"🕐 查询通勤时间"** on a restaurant to see travel durations from every location. Switch modes per row to compare options.

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Map & Geocoding | [AMap Web API v2.0](https://lbs.amap.com/) |
| Center Algorithm | Welzl's Smallest Enclosing Circle |
| Frontend | Vanilla HTML / CSS / JavaScript (no framework) |
| Routing | AMap Driving / Transfer / Walking / Riding plugins |
