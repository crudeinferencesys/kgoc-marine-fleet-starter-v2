# Milestone 2 Submission — Feature 2 (`Dispatch Optimizer`)

Use the fields below directly on **hackathon.kw**, and upload the 3 PNG screenshots in this folder:
- `01_optimizer_solver_queue.png`
- `02_optimizer_weather_advisory.png`
- `03_optimizer_plan_approved.png`

---

## English Version (Copy-Paste to hackathon.kw)

### 1. App Link
- Primary URL: https://crudeinference.com/optimizer/
- Direct Cloud Run URL: https://kgoc-marine-fleet-93163341832.me-central1.run.app/optimizer/
*(Public access — no login required)*

### 2. Feature Name
Dispatch Consolidation & Pooling Optimizer (`Dispatch Optimizer`)

### 3. What It Does: Input → Output
- **Input:** Live `pending` shift trip queue from PostgreSQL (departure time window `[earliest, latest]`, flexibility flag, destination, passenger count, deck cargo tonnes, sea state), live **`SafetyOverride` HSE locks** from the database (e.g. `CB-07 Standby Vessel Protection Lock`), and two dispatcher solver controls (**`HSE Strict Weather`** ON by default, and **`Milk-Run`** cross-platform pooling toggle), plus human-in-the-loop merge checkboxes.
- **Output:**
  - Deterministic optimization engine that groups overlapping flexible runs, assigns the lowest-cost eligible vessel respecting certified passenger & cargo caps, enforces hard HSE/standby blocks (`CB-07` never merged), and explains every unmerged trip in a **Held / Unmerged Queue** (`Standby Lock`, `Rough Sea Hold`, `Fixed Window`, `High Utilization`, `No Partner`).
  - Side-by-side **Before → After** consolidation cards quantifying **Trips Eliminated**, **Diesel Saved (`L`)**, **Est. Savings (`KWD · mock`)**, **CO₂ Avoided (`kg`)**, and **Dispatcher Minutes Saved**.
  - Clicking **`Approve & Save Plan`** atomically persists a `DispatchPlan` and updates consolidated `Trip` rows in Cloud SQL PostgreSQL (immediately reflected on Control Tower `/` and `/trips/?status=consolidated`), with a 1-click **`Revert Plan`** action under `Saved Plans & Backtest` alongside the 90-day 5-corridor backtest breakdown.

### 4. Steps to Test It (With Sample Input)
1. **Open Feature 2 (zero login):** Visit https://crudeinference.com/optimizer/
2. **Verify Default Safe Consolidation & HSE Guardrails:**
   - Observe the `3` recommended merges (`TR-QUEUE-01+02` Platform A, `TR-QUEUE-03+04` Platform B, `TR-QUEUE-05+06` Offshore Terminal) yielding `-3 trips`, `741.6 L` diesel saved, `492 KWD · mock`, `1,987.5 kg CO₂`, and `45 mins saved`.
   - Observe **`CB-07 Standby Lock`** in **Active HSE Guardrails** and `TR-QUEUE-07`/`TR-QUEUE-08` (`Rough Sea Hold`), `TR-QUEUE-09` (`Standby Lock`), `TR-QUEUE-11` (`Fixed Window`), `TR-QUEUE-12` (`High Utilization`) safely held on the right.
3. **Test Live What-If Constraint Toggles (`Sample Input`):**
   - Uncheck **`HSE Strict Weather`**, check **`Milk-Run`**, and click **`Run Solver`**.
   - **Expected Output:** Solver dynamically updates to **`4` pairs** (`961.8 L`, `647 KWD`, `2,577.6 kg CO₂`) surfacing the Platform C pair (`TR-QUEUE-07 + TR-QUEUE-08`) stamped with an amber **`Rough Sea Advisory`** badge (while `CB-07` remains strictly locked). Re-enable **`HSE Strict Weather`** and click **`Run Solver`**.
4. **Test Cherry-Picking, PostgreSQL Persistence & Revert:**
   - Optionally uncheck/check any merge card (KPI strip updates live) and click **`Approve & Save Plan`**.
   - **Expected Output:** Creates a persisted `DispatchPlan` in PostgreSQL; switch to **`Saved Plans & Backtest`** to inspect the `Approved` plan and 90-day 5-corridor summary (and click **`Revert Plan`** anytime to cleanly restore the pending queue).

### 5. Screenshots Attached (3 PNGs)
1. `01_optimizer_solver_queue.png` — Live `/optimizer/` Shift Queue Solver showing 4 impact KPIs, 3 Before→After merge diff cards, `CB-07 Standby Lock`, and explicit reasons in the Held Queue.
2. `02_optimizer_weather_advisory.png` — Toggling `HSE Strict Weather` OFF + `Milk-Run` ON reveals Platform C `TR-QUEUE-07 + TR-QUEUE-08` with an amber `Rough Sea Advisory` warning (`4` pairs, `647 KWD`).
3. `03_optimizer_plan_approved.png` — `Saved Plans & Backtest` tab right after **`Approve & Save Plan`**, showing the persisted `Approved` PostgreSQL plan (`-3` trips, `741.6 L`, `492 KWD`, `Revert Plan` button) and the 90-day 5-corridor backtest breakdown.

---

## Arabic Summary (النسخة العربية — اختياري للإضافة بجانب الإنجليزي)

١. **رابط التطبيق:** https://crudeinference.com/optimizer/ (وصول عام مباشر بدون تسجيل دخول)
٢. **اسم الميزة:** محرك دمج وتحسين رحلات الأسطول (`Dispatch Optimizer`)
٣. **ماذا تفعل (المدخل ← المخرج):**
   - **المدخل:** طلبات الوردية المعلقة في قاعدة البيانات (النوافذ الزمنية المرنة، الوجهات، الركاب، الحمولة، وحالة البحر)، مع قيود السلامة البحرية النشطة (`CB-07 Standby Lock`) وخيارات المُرحِّل (`HSE Strict Weather` و `Milk-Run`).
   - **المخرج:** دمج ذكي للرحلات المتداخلة مع اختيار القارب الأنسب تكلفة وسعة، احترام صارم لقواعد السلامة (مع عرض سبب استبعاد كل رحلة غير مدمجة)، مقارنة مرئية قبل الدمج ← بعد الدمج مع حساب الوفورات (الرحلات المُلغاة، لترات الديزل، الدينار الكويتي، وتقليل CO₂)، وحفظ الخطة في قاعدة بيانات PostgreSQL مع إمكانية التراجع بضغطة زر (`Revert Plan`).
٤. **خطوات التجربة مع مثال لمدخل:**
   - افتح https://crudeinference.com/optimizer/ لمشاهدة ٣ عمليات دمج آمنة (`-3` رحلات، `741.6` لتر، `492` د.ك) مع بقاء `CB-07` والرحلات العاصفة محمية.
   - ألغِ تحديد **`HSE Strict Weather`** وحدد **`Milk-Run`** ثم اضغط **`Run Solver`**: يظهر خيار دمج رحلتي `Platform C` (`TR-QUEUE-07 + TR-QUEUE-08`) مع شارة تحذير **`Rough Sea Advisory`** لتقارير المراجعة.
   - أعد تفعيل **`HSE Strict Weather`** ثم اضغط **`Approve & Save Plan`** لحفظ الخطة في PostgreSQL، وانتقل إلى تبويب **`Saved Plans & Backtest`** لاستعراض السجل التاريخي وخيار **`Revert Plan`**.
٥. **صور الشاشة المرفقة:** ٣ صور توضح واجهة الدمج والقيود، وضع المراجعة في الطقس الصعب، وتأكيد حفظ الخطة مع ملخص الـ ٩٠ يوماً.
