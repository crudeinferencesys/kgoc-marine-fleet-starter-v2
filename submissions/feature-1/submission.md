# Milestone 2 Submission — Feature 1 (`Trips & Utilization`)

Use the fields below directly on **hackathon.kw**, and upload the 3 PNG screenshots in this folder:
- `01_trips_ledger.png`
- `02_trip_inspector_telemetry.png`
- `03_log_new_trip_persisted.png`

---

## English Version (Copy-Paste to hackathon.kw)

### 1. App Link
- Primary URL: https://crudeinference.com/trips/
- Direct Cloud Run URL: https://kgoc-marine-fleet-93163341832.me-central1.run.app/trips/
*(Public access — no login required)*

### 2. Feature Name
Trips & Utilization Ledger + Guided Shift Booking (`Trips & Utilization`)

### 3. What It Does: Input → Output
- **Input:**
  - Operational search/filters across 976 historical KJO sailings and live pending shift requests (presets: `All`, `Pending`, `Half-Empty`, `Fuel Outliers`, plus categorized `More Filters` by route, vessel class/load band, weather, and fuel audit).
  - Or a dispatcher logs a new shift sailing via the 3-step **`Log New Trip`** workflow (destination, mission type, vessel, passenger count, cargo tonnes, departure time, sea state, priority, and optional flexible-window toggle).
- **Output:**
  - Live PostgreSQL fleet utilization KPIs (`43.2%` avg max utilization across `976` historical runs, `616` half-empty sailings `<50%`, `572.6 h` / `13,440 L` avoidable idle fuel, and live pending queue count).
  - Instant server-side **capacity overload protection** (rejects invalid payloads like heavy cargo on a small crew boat and recommends a suitable Utility/Multi-purpose vessel before saving).
  - Persists valid booking requests to PostgreSQL, immediately flags **Half-Empty (`<50%`)** trips ready for Dispatch Optimizer consolidation, shows a centered **Trip Telemetry Inspector** (`KWD` fuel variance, physics fuel audit, corridor siblings, HSE hold status), and exports any filtered subset to **CSV**.

### 4. Steps to Test It (With Sample Input)
1. **Open the feature (zero login):** Visit https://crudeinference.com/trips/
2. **Audit Half-Empty & Fuel-Outlier Runs:**
   - Click **`Fuel Outliers`** in the preset bar, navigate to `TR-00012` (or click any trip ID), and inspect the centered **Trip Telemetry Inspector** showing its physics-based expected vs. actual diesel consumption (`2.07×` burn — `729 L` actual vs `352 L` expected, flagged strictly for engineering investigation) and same-day corridor siblings.
   - Click **`Export CSV`** to download the filtered ledger.
3. **Test Live Capacity Overload Guardrail (`Negative Input`):**
   - Switch to the **`Log New Trip`** tab.
   - Step 1: Select **`Offshore Terminal`** + **`Material Delivery`** → click **Next Step**.
   - Step 2: Select **`CB-03`** (`0.5 t` max cargo), set Passengers **`4`**, Cargo **`3.0`** tonnes → click **`Skip optional & submit with defaults`**.
   - **Expected Output:** Blocked before saving with explicit feedback (`CB-03 max cargo is 0.5 t`) recommending a higher-capacity vessel (`CB-05`).
4. **Log & Persist a Valid Shift Trip (`Sample Input`):**
   - Switch to **`Log New Trip`**:
     - Destination: **`Platform A`** (`36 nm`)
     - Mission Type: **`Passenger Transfer`**
     - Vessel: **`CB-01`** (`20` pax / `0.5 t` cap)
     - Passengers: **`5`**, Cargo: **`0.1`** t
     - Click **`Skip optional & submit with defaults`** (applies `08:30`, `Calm`, `Routine`, `Flexible Window`).
   - **Expected Output:** Displays **`Shift Request Queued`** (`TR-LIVE-*`), marks it **`Half-Empty (<50%)`**, increments the live queue KPI, and persists across page reloads in Cloud SQL PostgreSQL (you can also click **`Cancel`** on the new row in `Trip Ledger` afterward).

### 5. Screenshots Attached (3 PNGs)
1. `01_trips_ledger.png` — Live `/trips/` Trip Ledger with 4 PostgreSQL KPI cards, quick preset filters, utilization bars, and live pending queue.
2. `02_trip_inspector_telemetry.png` — Centered Trip Telemetry Inspector modal on `TR-00012` displaying the `2.07×` Physics-Based Fuel Audit (`+56.5 KWD` variance) and engineering investigation flag.
3. `03_log_new_trip_persisted.png` — 3-step `Log New Trip` confirmation (`Shift Request Queued`) showing a newly persisted `Half-Empty` pending trip ready for optimization.

---

## Arabic Summary (النسخة العربية — اختياري للإضافة بجانب الإنجليزي)

١. **رابط التطبيق:** https://crudeinference.com/trips/ (وصول عام مباشر بدون تسجيل دخول)
٢. **اسم الميزة:** سجل الرحلات واستغلال الأسطول وحجز رحلات الوردية (`Trips & Utilization`)
٣. **ماذا تفعل (المدخل ← المخرج):**
   - **المدخل:** تصفية وبحث عبر ٩٧٦ رحلة تاريخية وطلبات الوردية الحالية، أو إدخال طلب رحلة جديد عبر ٣ خطوات (الوجهة، نوع المهمة، القارب، عدد الركاب، الحمولة بالطن، والوقت/حالة البحر).
   - **المخرج:** مؤشرات فورية لاستغلال الأسطول (٤٣.٢٪ متوسط الاستغلال، ٦١٦ رحلة أقل من ٥٠٪، ١٣,٤٤٠ لتر وقود هدر توقف)، فحص فيزيائي لاستهلاك الوقود عند النقر على أي رحلة، منع فوري للحمولة الزائدة قبل الحفظ، وحفظ الطلبات الجديدة في قاعدة بيانات PostgreSQL مع تنبيه الرحلات نصف الفارغة وتصدير CSV.
٤. **خطوات التجربة مع مثال لمدخل:**
   - افتح https://crudeinference.com/trips/ واضغط على **`Fuel Outliers`** ثم اختر **`TR-00012`** لمعاينة تدقيق الوقود (`2.07×`).
   - انتقل إلى تبويب **`Log New Trip`** وأدخل مثال الرحلة: الوجهة **`Platform A`**، المهمة **`Passenger Transfer`**، القارب **`CB-01`**، الركاب **`5`**، الحمولة **`0.1`** طن، ثم اضغط **`Skip optional & submit with defaults`**.
   - ستظهر رسالة تأكيد الحفظ **`Shift Request Queued`** مع تصنيف **`Half-Empty`** وتبقى مسجلة في قاعدة البيانات حتى بعد تحديث الصفحة.
٥. **صور الشاشة المرفقة:** ٣ صور توضح سجل الرحلات والمؤشرات، نافذة تدقيق الوقود للرحلة `TR-00012`، وتأكيد حفظ رحلة جديدة في قاعدة البيانات.
