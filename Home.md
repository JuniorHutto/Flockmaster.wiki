# Welcome to the Flockmaster wiki!
## 🚀 Quick Start Guide
Flockmaster is a web-based management tool designed to take the robust calculations of the Oklahoma State Extension Service sheep records and move them into a mobile-friendly, self-hosted environment.

### 1. Prerequisites
Before deploying, ensure you have the following ready in your environment:

Docker & Docker Compose (Tested on Ubuntu/Fedora)

Internal Network Access (If using Proxmox/Nginx Proxy Manager)

### 2. Deployment
Clone the repository and bring up the stack:

Bash
```
git clone https://github.com/JuniorHutto/Flockmaster.git
cd Flockmaster
docker-compose up -d
```
### 3. Initial Configuration
Once the container is running, access the UI at http://<your-ip>:port.

Sync Spreadsheet Data: If you are migrating from the OSU Excel sheet, use the Import tool (currently supporting CSV).

Define Your Flock: Head to the Flock Overview to verify your initial counts for Ewes, Rams, and Lambs.

### 4. Key Features
Extension Logic: Automatically handles adjusted weaning weights based on OSU standards.

Health Tracking: Log vaccinations, deworming, and weight checks directly from your phone while in the field.

Visual Insights: Live dashboard showing average weights and flock composition.

### 5. How to use this in the App

When you enter a new weight in the **Animal Detail** view, Flockmaster automatically looks up the birth date and birth type to update these metrics in real-time. You no longer need to manually reference the OSU "Hair Sheep Record Keeping" tables.

## 🐑 Calculation Logic & Formulas

Flockmaster automates the standard performance equations used by the **Oklahoma State Extension Service** to ensure your flock data is scientifically comparable, regardless of when a lamb was born or the age of the ewe.

### 1. Adjusted Weaning Weight (60/90/120 Day)

To compare lambs fairly, we must "normalize" their weights to a standard age. Flockmaster uses the standard linear growth formula:

$$Adj. Weight = \left( \frac{\text{Weaning Wt} - \text{Birth Wt}}{\text{Age at Weaning}} \times \text{Standard Age} \right) + \text{Birth Wt}$$

- **Standard Age:** Typically 60 days for hair sheep (common in OSU records).
    
- **Why it matters:** This allows you to compare a lamb born in early January to one born in late February on a level playing field.
    

### 2. OSU Adjustment Factors (The "Multipliers")

Standardizing age isn't enough; we also have to account for the environment. Flockmaster applies multipliers based on:

- **Age of Dam:** Younger ewes (1-2 years) and very old ewes (6+ years) typically produce less milk, so their lambs' weights are "adjusted up."
    
- **Type of Birth/Nursing:** A lamb raised as a triplet has a harder time gaining weight than a single.
    

| **Factor**     | **Description**             | **Adjustment**                    |
| -------------- | --------------------------- | --------------------------------- |
| **Age of Dam** | 1, 2, or 6+ years           | +5% to 15% weight adjustment      |
| **Birth Type** | Single vs. Twin vs. Triplet | Normalized to "Single" equivalent |

### 3. Average Daily Gain (ADG)

This is the primary metric for efficiency in the Flockmaster dashboard. It is calculated between any two weigh-ins:

$$\text{ADG} = \frac{\text{Current Weight} - \text{Previous Weight}}{\text{Days Between Weigh-ins}}$$

## 🗄️ Database Schema

Flockmaster uses a relational structure to ensure data integrity. Unlike a spreadsheet where a typo in an ID can break a formula, our database uses **Foreign Keys** to link lambs to their parents and health records to specific animals.

### Core Tables & Relationships

#### 1. `Animals` Table

This is the master table for every sheep in your flock.

- **ID (PK):** Unique internal identifier.
    
- **Tag_Number:** The physical ear tag (unique).
    
- **Type:** Enum (Ewe, Ram, Wether, Lamb).
    
- **Breed:** (e.g., Dorper, St. Croix, Katahdin).
    
- **Birth_Date:** Used for all age-based calculations.
    
- **Dam_ID / Sire_ID:** Self-referencing foreign keys to track lineage and genetics.
    

#### 2. `Weights` Table

Instead of a single "Weight" column, this table allows for unlimited weigh-ins over time to track ADG (Average Daily Gain).

- **Animal_ID (FK):** Links to the `Animals` table.
    
- **Weight_Date:** The date the measurement was taken.
    
- **Weight_Value:** Measured in lbs.
    
- **Condition_Score:** Optional (1–5) to track body condition alongside weight.
    

#### 3. `Health_Records` Table

Used for tracking vaccinations, deworming (FAMACHA scores), and injury notes.

- **Animal_ID (FK):** Links to the `Animals` table.
    
- **Treatment_Date:** When the care was provided.
    
- **Treatment_Type:** (e.g., CD&T, Dewormer, Hoof Trim).
    
- **Withdrawal_Date:** Calculated based on the medication used (crucial for meat animals).
    

---

### Data Flow Example: Calculating Weaning Weight

1. **Input:** User enters a weight for `Tag #105`.
    
2. **Lookup:** System queries `Animals` table for `Birth_Date` and `Dam_ID`.
    
3. **Factor Check:** System checks the `Dam_ID` to find her age at the time of birth.
    
4. **Result:** The UI displays the **Adjusted 60-Day Weight** based on the OSU formulas stored in the application logic.

## 🛠️ Troubleshooting & FAQ

### 1. "Internal Server Error" or Database Connection Issues

If the web app loads but shows no data or an error, the application container likely can't "see" the database container.

- **Check the Network:** Ensure both containers are on the same Docker bridge network.
    
    Bash
    
    ```
    docker network inspect flockmaster_network
    ```
    
- **Environment Variables:** Double-check your `.env` file. Ensure the `DB_HOST` matches the service name defined in your `docker-compose.yml` (usually `db` or `postgres`), not `localhost`.
    

### 2. Accessing via hutto.io (Nginx Proxy Manager)

If you can access the app via IP address but get a **502 Bad Gateway** via your domain:

- **Container Port:** Ensure NPM is pointing to the _internal_ container port (e.g., `80` or `3000`), not the port mapped to your host.
    
- **Websockets:** If your dashboard uses real-time updates, make sure "Websockets Support" is toggled **ON** in the NPM dashboard for `flockmaster.hutto.io`.
    

### 3. Data Persistence

**"I restarted my container and my sheep are gone!"** This happens if volumes aren't mapped correctly. Ensure your `docker-compose.yml` has a persistent mapping so data survives a container pull:

YAML

```
volumes:
  - /home/junior/docker/flockmaster/db_data:/var/lib/postgresql/data
```

### 4. Why are my Adjusted Weights "N/A"?

The OSU logic requires three specific data points to calculate adjusted weights:

1. **Birth Date**
    
2. **Birth Weight** (or a default of 7lbs if not provided)
    
3. **Dam Age** If any of these are missing from the `Animals` table, the formula will return null to avoid giving you inaccurate data.

### Frequently Asked Questions

**Q: Can I run this on a Raspberry Pi?** A: Yes! As long as you use the `arm64` version of the base images in your Dockerfile. It’s a great way to keep the farm server low-power.

**Q: How do I back up my data?** A: Since we use a standard database, you can run a `pg_dump` command via a cron job on your Proxmox host to back up your flock records to your NAS or a cloud drive.
## 🗺️ Future Roadmap

The goal for **Flockmaster** is to move beyond simple record-keeping and toward a fully integrated regenerative farming management system. Here are the features currently in the "paddock" for development:

### 1. GIS & Pasture Management

Leveraging GIS consulting principles to move from animal tracking to land tracking.

- **Interactive Farm Map:** Integrate Leaflet or OpenLayers to digitize pasture boundaries.
    
- **Grazing Logs:** Track which group of sheep is in which paddock and for how long.
    
- **Rest Periods:** Automatically calculate "rest days" for pastures based on grazing intensity to support regenerative soil health.
    

### 2. Mobile-First "Offline" Mode

Barns and pastures often have spotty Wi-Fi.

- **PWA (Progressive Web App) Support:** Enable the app to be "installed" on a phone home screen.
    
- **Local Storage Sync:** Allow users to log weights or health treatments while offline, automatically syncing back to the Proxmox server once back in range of the house Wi-Fi.
    

### 3. Advanced Genetic Insights

Building on the **OSU Extension** logic to help with culling and selection decisions.

- **Ewe Productivity Index:** Rank ewes based on the total pounds of lamb weaned per year relative to their body weight.
    
- **Sire Performance:** Compare Average Daily Gain (ADG) across different rams to identify the best terminal sires for the flock.
    

### 4. Hardware Integration

- **Scale Head Bluetooth Sync:** Directly pull weights from digital scales into the app via Bluetooth to eliminate manual entry errors.
    
- **RFID/EID Tag Scanning:** Use a handheld scanner to instantly pull up an animal’s history just by scanning its ear tag.
