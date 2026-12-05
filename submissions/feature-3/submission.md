# Milestone 4 Submission — Feature 3 (`Safety & Fuel Guard`)

Use the fields below directly on **hackathon.kw**, and upload the 3 PNG screenshots in this folder:
- `01_safety_fuel_audit.png`
- `02_safety_inspector_modal.png`
- `03_safety_active_holds_persisted.png`

---

## English Version (Copy-Paste to hackathon.kw)

### 1. App Link
- Primary URL: https://crudeinference.com/safety/
- Direct Cloud Run URL: https://kgoc-marine-fleet-93163341832.me-central1.run.app/safety/
*(Public access — no login required)*

### 2. Feature Name
Safety & Fuel Anomaly Guard (`Safety & Fuel Guard`)

### 3. What It Does: Input → Output
- **Input:** Physics telemetry across 976 historical trips (`underway_hours`, `onsite_work_hours`, `nonproductive_idle_hours`, `actual_fuel_l`), **720 seeded `VesselAvailability` rows** (585 Available, 97 Weather Restricted, 38 Maintenance), filter presets (`All Flagged`, `High-Burn Outliers`, `Missing Logs`, `Low Burn`, plus categorized `More Filters`), and live HSE hold inputs via the 3-step **`Add HSE Hold`** workflow or 1-click **`Hold Vessel`** button (`Sea-State / Weather Hold`, `Vessel Maintenance Hold`, or `Standby Vessel Protection Lock`).
- **Output:**
  - Benchmarks every trip's recorded diesel against its physics-expected baseline (`underway_hours × underway_rate_lph + (onsite_work_hours + nonproductive_idle_hours) × idle_rate_lph`), isolating **`39` high-burn outliers (`>= 1.30×` up to `2.07×`)** framed strictly as **engineering investigation flags** (never misconduct accusations), **`8` low sensor readings (`<= 0.70×`)**, and **`15` blank logs (`Missing Telemetry Log`)** — quantifying **`880 KWD · mock`** in excess fuel cost and **`1,009+ kg CO₂`** impact across non-rough outliers.
  - Centered **Fuel Audit Inspector** modal showing full physics breakdown, vessel 90-day `VesselAvailability` history (available/maintenance/weather-restricted days & hours), and 1-click **Vessel Maintenance Hold** creation.
  - Persists live `SafetyOverride` rules directly in Cloud SQL PostgreSQL (`Active HSE Holds` tab with `Clear Hold` / `Reactivate`), which **immediately constrain Feature 2 (`/optimizer/`)** in real time so protected standby vessels (`CB-07`) or weather/maintenance-held assets can never be merged.

### 4. Steps to Test It (With Sample Input)
1. **Open Feature 3 (zero login):** Visit https://crudeinference.com/safety/
2. **Audit Physics Fuel Outliers & Vessel Availability (`TR-00012`):**
   - On **`Fuel Audit`**, inspect the 4 KPI cards (`39` high-burn outliers, `880 KWD · mock` excess fuel cost, `15` missing logs, `1` active hold on `CB-07`).
   - Click **`Missing Logs`** (confirm the `15` blank fuel logs appear cleanly) then click **`All Flagged`** and click **`TR-00012`** (`CB-08 · 2.07×`).
   - **Expected Output:** Opens the centered **Fuel Audit Inspector** modal displaying `Physics Expected Fuel Model` (`352.2 L` expected vs `728.8 L` actual = `+376.6 L` / `56.49 KWD · mock`), `Engineering Investigation Note`, and **`CB-08 Availability Context`** (`71` available days, `8` maintenance days / `96` hrs, `11` weather-restricted days / `32` hrs).
3. **Create a Persisted HSE Hold & Verify Cross-Slice Enforcement (`Sample Input`):**
   - Switch to **`Add HSE Hold`**:
     - Step 1: Select **`Sea-State / Weather Hold`** (`High` severity) → Next Step.
     - Step 2: Select **`Platform A`** → click **`Skip optional & submit with defaults`**.
   - **Expected Output:** Shows confirmation (`HSE Override Active · Platform A`, affecting `3` queued runs). Open **`Active HSE Holds`** (or reload `/safety/?tab=holds`) to confirm both `Platform A` and `CB-07` persist in PostgreSQL.
   - **Cross-Slice Check:** Visit `https://crudeinference.com/optimizer/` → **`Platform A`** runs (`TR-QUEUE-01`, `TR-QUEUE-02`, `TR-QUEUE-11`) are immediately blocked under **`Held Queue`** (`Weather Hold`) and listed under **`HSE Locks`**.
   - Return to `/safety/?tab=holds` and click **`Clear Hold`** on `Platform A` to restore the queue cleanly.

### 5. Screenshots Attached (3 PNGs)
1. `01_safety_fuel_audit.png` — Live `/safety/` Fuel Audit workspace with 4 KPI cards (`39` outliers, `880 KWD · mock`, `15` missing logs, `1` active hold) and paginated telemetry anomaly ledger.
2. `02_safety_inspector_modal.png` — Centered Fuel Audit Inspector modal on `TR-00012` (`2.07×`) showing physics baseline variance (`+376.6 L`), engineering investigation framing, and `CB-08` 90-day `VesselAvailability` metrics.
3. `03_safety_active_holds_persisted.png` — `Active HSE Holds` tab persisted in PostgreSQL showing both `Platform A` (`Sea-State / Weather Hold`) and `CB-07` (`Standby Vessel Protection Lock`) actively constraining `/optimizer/`.

---

## Arabic Summary (النسخة العربية — اختياري للإضافة بجانب الإنجليزي)

١. **رابط التطبيق:** https://crudeinference.com/safety/ (وصول عام مباشر بدون تسجيل دخول)
٢. **اسم الميزة:** حارس السلامة البحرية وتدقيق شذوذ الوقود (`Safety & Fuel Guard`)
٣. **ماذا تفعل (المدخل ← المخرج):**
   - **المدخل:** بيانات الرحلات التاريخية (٩٧٦ رحلة)، وسجلات جاهزية السفن الـ ٧٢٠ (`VesselAvailability`: متاحة، صيانة، تقييد طقس)، مع أوامر إنشاء وتفعيل قواعد السلامة (`Sea-State / Weather Hold`، `Vessel Maintenance Hold`، `Standby Lock`).
   - **المخرج:** حساب الاستهلاك الفيزيائي المتوقع لكل رحلة وعزل **٣٩ حالة استهلاك مرتفع (`>= 1.30×`)** كتنبيهات **فحص هندسي** (بدون اتهامات بسوء استخدام) و **١٥ سجلاً مفقوداً** (`Missing Logs`) بتكلفة زائدة مقدّرة **٨٨٠ د.ك (افتراضي)**، مع نافذة فحص متكاملة تعرض جاهزية القارب، وحفظ قيود السلامة في PostgreSQL لتقييد مُحسّن الدمج (`/optimizer/`) فورياً ومنع دمج القوارب المحمية أو المسارات المقيدة بالطقس.
٤. **خطوات التجربة مع مثال لمدخل:**
   - افتح https://crudeinference.com/safety/ واضغط على **`TR-00012`** لمعاينة نافذة التدقيق الفيزيائي (`2.07×`) وبيانات صيانة وجاهزية `CB-08`.
   - انتقل إلى **`Add HSE Hold`** وأدخل مثال القيد: **`Sea-State / Weather Hold`** بدرجة **`High`** على وجهة **`Platform A`** ثم اضغط **`Skip optional & submit with defaults`**.
   - افتح تبويب **`Active HSE Holds`** (وحدث الصفحة للتأكد من الحفظ في PostgreSQL)، ثم انتقل إلى `/optimizer/` لتشاهد حظر رحلات **`Platform A`** تلقائياً في قائمة الانتظار المقيدة، ثم عد واضغط **`Clear Hold`** لإعادة الحالة الطبيعية.
٥. **صور الشاشة المرفقة:** ٣ صور توضح لوحة تدقيق الوقود والمؤشرات، نافذة الفحص المركزية للرحلة `TR-00012` مع سجل الجاهزية، وتبويب قيود السلامة النشطة المحفوظة في قاعدة البيانات.
