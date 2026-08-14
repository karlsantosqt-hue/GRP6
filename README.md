# 🚚 Real-Time Fleet Tracking Module - Logistics 2 Fleet Management System

A production-ready, interactive **Real-Time Fleet Tracking Module** built for the **Logistics 2 Fleet Management System**. Built with HTML5, Leaflet.js Map API, JavaScript, Tailwind CSS / Custom Logistics CSS, PHP (Laravel Architecture), REST API controllers, and PostgreSQL database schema definitions.

---

## 🌟 Implemented Functions & Features

### 1. Real-Time Interactive Map Tracking
- **Interactive Leaflet.js Canvas**: Renders all active fleet vehicles on OpenStreetMap tiles centered on Philippines / Metro Manila transport corridors.
- **Custom Truck Markers**: Displays custom vehicle pins with vehicle code tags (`TRK-101`), live speed callouts (`48 km/h`), and status pulse indicators.
- **5-Second Auto-Refresh**: Background interval fetching live vehicle positions and telemetry from `GET /api/vehicles/live` without reloading the page.
- **Map Controls**: Includes pan, zoom, custom status filters (*All Vehicles*, *Active*, *Maintenance*), Recenter button, and Fullscreen toggle mode.

### 2. Live Vehicle Information Panel
- Clicking any vehicle marker or dispatch item opens a detailed panel displaying:
  - **Vehicle ID & Code**: `TRK-101` (Plate Number: `NKI-8821`)
  - **Driver Name & Employee ID**: Harvey Villarin (`DRV-1001`)
  - **Current Speed**: km/h
  - **Current GPS Location**: Latitude, Longitude & Location Name
  - **Fuel Level**: Visual progress bar & percentage (%)
  - **Vehicle Status**: Active, Idle, Maintenance
  - **Destination**: e.g., Quezon City Logistics Hub
  - **Trip Start Time**: Timestamp of departure

### 3. Dynamic ETA (Estimated Time of Arrival) Engine
- Uses the **Haversine Formula** (spherical Earth distance) to compute remaining distance between current GPS position and target destination:
  - **Remaining Distance (KM)**: Updated continuously.
  - **Remaining Travel Time**: e.g., `22 mins` or `1 hr 15 mins` based on real-time speed.
  - **Expected Arrival Time**: Formatted timestamp (e.g. `11:48 AM`).
  - Automatically shifts ETA forward if a driver is delayed in heavy traffic.

### 4. Turn-by-Turn Route Visualization & Traffic Color Coding
- Draws turn-by-turn polyline road geometry from origin through current position to destination.
- **Color-Coded Status**:
  - 🟢 **Green Polyline**: **On Time** (Speed $\ge 25\text{ km/h}$)
  - 🟡 **Yellow Dashed Polyline**: **Delayed / Slow Traffic** (Speed $10\text{--}25\text{ km/h}$)
  - 🔴 **Red Polyline**: **Critical Delay** (Speed $< 10\text{ km/h}$)

### 5. Driver Mobile Tracking & "Start Trip" Workflow
- **"Start Trip" Action (`POST /api/trip/start`)**:
  - Sets departure time to NOW.
  - Changes vehicle status from `Idle` to `Active`.
  - Creates a new active dispatch record in PostgreSQL.
- **Browser Geolocation Telemetry (`POST /api/location/update`)**:
  - Accesses driver device GPS sensor via `navigator.geolocation.watchPosition()`.
  - Transmits coordinates every 5 seconds to the REST API.
  - Includes a Driver Simulator modal with step-by-step position movement and arrival simulation buttons.

### 6. Geofenced Arrival Monitoring
- **Proximity Detection**: Detects when vehicle GPS is within 50 meters ($\le 0.05\text{ km}$) of target destination.
- **Automated Trip Completion**:
  - Automatically marks trip as `Completed`.
  - Returns vehicle status to `Idle`.
  - Logs **Actual Arrival Timestamp**, **Total Distance (KM)**, **Total Duration (Mins)**, and **Fuel Consumption (Liters)**.
  - Triggers a green arrival alert banner.

### 7. Dashboard Analytics Overview Bar
- Real-time counters displaying:
  - **Active Trips**: Currently dispatched dispatches.
  - **Completed Trips**: Total finished today.
  - **Delayed Trips**: Count of delayed dispatches.
  - **Avg ETA Accuracy**: Precision rating (97.4%).
  - **Total Distance Today**: Fleet mileage in KM.
  - **Total Fuel Consumed**: Logistics fuel volume in Liters.

### 8. Real-Time Alert Notifications Drawer
- Slide-out alert drawer logging:
  - **Vehicle Arrived**: Destination reached alerts.
  - **Route Deviation**: Generated when vehicle strays $> 3\text{ km}$ off path.
  - **Excessive Idle Time**: Triggered when speed $= 0\text{ km/h}$ for prolonged periods.
  - **Traffic Delay**: Generated when speed drops on highways.

### 9. Enterprise Cross-System Integration Interfaces
- Data exchange interface (`POST /api/integration/system`) connecting:
  - **Logistics 1 (Smart Supply Chain & Procurement)**: Receive Delivery Requests, Send Delivery Status.
  - **HR3 (Workforce Operations)**: Receive Driver Info, Send Driver Shift Assignments.
  - **HR4 (Compensation & Payroll)**: Send Driver Trip Logs & Overtime Hours.
  - **Financial Management System**: Receive Budget Allocation, Send Fuel & Transport Cost Reports.

---

## 📡 REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/trip/start` | Driver initiates a trip dispatch (sets departure time & active state) |
| `POST` | `/api/location/update` | Driver GPS coordinates telemetry update (lat, lng, speed, fuel) |
| `GET` | `/api/vehicles/live` | Retrieves live location, status, speed, and active trip data for all vehicles |
| `GET` | `/api/trips/active` | Retrieves list of all active dispatches with route colors and progress |
| `GET` | `/api/trip/{id}/route` | Retrieves turn-by-turn polyline geometry & traffic delay details |
| `GET` | `/api/trip/{id}/eta` | Calculates remaining distance, travel time, and expected arrival time |
| `GET` | `/api/analytics/dashboard` | Retrieves fleet summary counters and metrics |
| `GET` | `/api/notifications` | Retrieves real-time alert notifications |
| `POST` | `/api/integration/system` | Data exchange interface for Logistics 1, HR3, HR4, Financial Management |

---

## 🗄️ Database Tables (`database/postgresql/schema.sql`)

- `vehicles`: `id`, `vehicle_code`, `plate_number`, `type`, `status`, `fuel_level`
- `drivers`: `id`, `name`, `employee_id`, `role`, `score`, `dispatch_count`
- `vehicle_locations`: `id`, `vehicle_id`, `latitude`, `longitude`, `speed`, `timestamp`
- `trips`: `id`, `vehicle_id`, `driver_id`, `origin`, `destination`, `origin_lat`, `origin_lng`, `dest_lat`, `dest_lng`, `departure_time`, `estimated_arrival`, `actual_arrival`, `total_distance`, `total_duration`, `fuel_consumption`, `status`
- `notifications`: `id`, `trip_id`, `vehicle_id`, `type`, `message`, `severity`, `is_read`, `created_at`

---

## 💻 Local Environment Setup (XAMPP / Apache)

1. **Repository Files**:
   - Core files located in `C:\xampp\htdocs\GRP6\`.
2. **Access in Browser**:
   - Open: `http://localhost/GRP6/routes/`
3. **Hard Refresh**:
   - Press `Ctrl + F5` (or `Ctrl + Shift + R`) to clear browser cache.

---

## 📋 Future Enhancements & To-Do Checklist

- [x] **Real-Time Interactive Map**: Leaflet.js with custom truck markers & 5s refresh.
- [x] **Live Vehicle Info Drawer**: Display speed, driver, fuel level, status, and destination.
- [x] **Dynamic ETA Engine**: Haversine formula calculation for remaining distance and time.
- [x] **Route Visualization**: Green/Yellow/Red traffic status color-coded polylines.
- [x] **Driver Mobile Tracking**: Browser Geolocation API & `POST /api/location/update`.
- [x] **Geofenced Arrival Monitoring**: Automatic completion when distance $\le 50\text{ meters}$.
- [x] **Enterprise System Integration**: Data exchange interface for Logistics 1, HR3, HR4, Financial System.
- [ ] **WebSockets / Server-Sent Events (SSE)**: Upgrade 5-second polling to sub-second instant push notifications.
- [ ] **Offline GPS Telemetry Buffer**: Store driver GPS updates in mobile IndexedDB when traveling through dead-zones and bulk upload when back online.
- [ ] **Driver Photo Verification**: Require drivers to capture a photo upon trip completion.
