# Bonus · AI Feature Submission (AI Dispatch Co-Pilot · `/copilot/`)

> **Upload these 3 updated `1440×900` screenshots to portal (`submissions/bonus-ai/`):**
> 1. `01_copilot_rough_sea_ai_review.png`
> 2. `02_copilot_fuel_outlier_ai_review.png`
> 3. `03_copilot_saved_briefing_persisted.png`

---

## English Version (Copy & Paste)

### 1. App Link Where the AI Feature Works
https://crudeinference.com/copilot/

*(Direct Cloud Run backup URL: https://kgoc-marine-fleet-93163341832.me-central1.run.app/copilot/ — Publicly accessible without login.)*

### 2. What the AI Does, in One Sentence
Powered by **Gemini 4 (`gemini-4-hydrogen`)** via the `google-genai` Interactions API (`ActionableDispatchBriefing` structured schema), the AI Dispatch Co-Pilot turns free-text supervisor shift directives and 1-click **Quick Briefs** into an **Executive Brief** (with quantified KWD/fuel/CO₂ impact and next-shift handover notes) alongside prioritized **Key Signals & Actions** (`Top AI Safety & Engineering Flags` and 1-click `Apply Hold` recommendations) saved to PostgreSQL.

### 3. Why AI and Not a Fixed Rule
Fixed deterministic rules only check rigid single-parameter thresholds (payload capacity, time windows, or toggle states) and silently pass or drop sailings without explaining cross-domain trade-offs. Live dispatch decisions require synthesizing unstructured supervisor shift requests with conflicting signals—such as recognizing why `TR-QUEUE-07 + TR-QUEUE-08` on `Platform C` saving `155 KWD · mock` (`220.2 L` / `590.1 kg CO₂`) should be placed on `HOLD` when `HSE Strict Weather` is OFF because `Rough/Rough` sea conditions coincide with `CB-03`'s `1.98×` fuel outlier (`TR-00138`)—and distilling that judgment into a clear, low-clutter Executive Brief, prioritized engineering/HSE action signals, and a shift handover note.

### 4. 2 Sample Inputs We Can Try
1. **Sample Input 1 — `Rough-Sea HSE Audit` (1-click Quick Brief chip):**
   - On `https://crudeinference.com/copilot/` (initial pill shows `Gemini 4 Ready`), click the **`Rough-Sea HSE Audit`** Quick Brief pill (or enter `"Audit pending rough sea-state departures on Platform C, flag unsafe merges for hold or review, and recommend corridor weather protection."` and click **`Generate Brief`**).
   - **Expected Live Output:** The header badge switches to **`Live AI Analysis`**. The **`Executive Brief`** recommends placing `TR-QUEUE-07 + TR-QUEUE-08` on `HOLD (high risk)` due to `Rough/Rough` sea states and `CB-03`'s `1.98×` fuel-burn variance (`TR-00138`), explicitly separates `0 KWD` immediate savings from `220.2 L` / `155 KWD (mock)` / `590.1 kg CO₂` deferred savings in **`Quantified Impact`**, and **`Key Signals & Actions`** surfaces rough-sea, `CB-07` standby lock, and fleet outlier flags plus 1-click `Apply Hold` cards.
2. **Sample Input 2 — `Fuel Outlier Investigation` + `Save Brief` (Engineering audit & DB persistence):**
   - Click the **`Fuel Outlier Investigation`** Quick Brief pill (or enter `"Cross-check pending vessel assignments against high fuel-burn engineering outliers (e.g. CB-08 TR-00012 at 2.07x) and recommend preventive maintenance holds."` and click **`Generate Brief`**).
   - **Expected Live Output:** **`Live AI Analysis`** synthesizes the top 3 engineering outliers (`CB-08` `2.07×`, `CB-03` `1.98×`, `CB-06` `1.91×`, `998.8 L` excess burn / `~2,677 kg CO₂` / `110 KWD · mock`) into an actionable **`Executive Brief`**, surfaces **`Engineering Maintenance Hold · CB-08`** (`Apply Hold`) in **`Key Signals & Actions`**, and clicking **`Save Brief`** stores the brief in **`Saved Briefings`** across page reloads.

### 5. Screenshots
- `01_copilot_rough_sea_ai_review.png` — Live `Gemini 4 Co-Pilot` `Rough-Sea HSE Audit` showing `Live AI Analysis`, concise `Executive Brief`, `Quantified Impact`, `Next-Shift Handover`, and `Key Signals & Actions`.
- `02_copilot_fuel_outlier_ai_review.png` — Live `Fuel Outlier Investigation` showing `998.8 L` outlier impact brief, top 3 engineering/HSE flags, `Engineering Maintenance Hold · CB-08` `Apply Hold` action, and `CB-07` enforced lock.
- `03_copilot_saved_briefing_persisted.png` — `Saved Briefings` view after reload (`Gemini 4 Ready` header pill) confirming persisted `Live AI Analysis` shift handover records in Cloud SQL.

---

## النسخة العربية (Copy & Paste)

### ١. رابط التطبيق الذي تعمل فيه ميزة الذكاء الاصطناعي
https://crudeinference.com/copilot/

*(الرابط البديل المباشر على Cloud Run: https://kgoc-marine-fleet-93163341832.me-central1.run.app/copilot/ — يعمل مباشرة دون تسجيل دخول.)*

### ٢. ماذا يفعل الذكاء الاصطناعي، في جملة واحدة
يستخدم مساعد الإرسال الذكي نموذج **Gemini 4 (`gemini-4-hydrogen`)** عبر واجهة Interactions API لتحويل توجيهات المشرف النصية أو أزرار **`Quick Briefs`** بضغطة واحدة إلى ملخص تنفيذي (**`Executive Brief`**) يتضمن الأثر المالي والبيئي وتوصيات تسليم الوردية، إلى جانب أهم إشارات المخاطر الهندسية وتوصيات الإيقاف الوقائي بضغطة زر مع حفظ السجلات في قاعدة البيانات.

### ٣. لماذا الذكاء الاصطناعي وليس قاعدة ثابتة
القواعد البرمجية الثابتة تتحقق فقط من شروط رقمية منفصلة ولا تستطيع الموازنة بين توجيهات المشرف وتداخل المخاطر التشغيلية في وقت واحد؛ بينما يربط الذكاء الاصطناعي حالة البحر المضطربة مع الشذوذ الهندسي لاستهلاك الوقود للسفن (مثل إيقاف دمج `TR-QUEUE-07 + TR-QUEUE-08` على `Platform C` رغم وفر `155 KWD · mock` بسبب تزامن البحر المضطرب `Rough/Rough` مع شذوذ `CB-03` بنسبة `1.98×`) ويصيغها في ملخص تنفيذي واضح قليل التشتت وإجراءات وقائية مباشرة.

### ٤. مثالان لمدخلات يمكننا تجربتها
١. **المثال الأول — `Rough-Sea HSE Audit` (زر سريع بضغطة واحدة):**
   - افتح `https://crudeinference.com/copilot/` (تظهر حالة `Gemini 4 Ready`) واضغط على زر **`Rough-Sea HSE Audit`** ضمن `Quick Briefs` (أو اكتب التوجيه النصي واضغط **`Generate Brief`**).
   - **النتيجة:** يتغير المؤشر إلى **`Live AI Analysis`** ويوصي **`Executive Brief`** بإيقاف دمج `Platform C` مؤقتاً بسبب اضطراب البحر (`Rough/Rough`) وفحص `CB-03` (`1.98×`) مع بيان الوفر المؤجل (`220.2 L` / `155 KWD · mock` / `590.1 kg CO₂`).
٢. **المثال الثاني — `Fuel Outlier Investigation` + `Save Brief`:**
   - اضغط زر **`Fuel Outlier Investigation`**، ثم اضغط **`Save Brief`** وأعد تحميل الصفحة وافتح تبويب **`Saved Briefings`**.
   - **النتيجة:** يلخص النظام شذوذ السفن الثلاث الأعلى (`CB-08` `2.07×` و`CB-03` `1.98×` و`CB-06` `1.91×` بإجمالي `998.8 L` استهلاك زائد)، ويعرض بطاقة **`Apply Hold`** الهندسية للسفينة `CB-08` في **`Key Signals & Actions`**، ويحفظ التقرير في **`Saved Briefings`** بوضع **`Live AI Analysis`**.

### ٥. الصور المرفقة (٣ صور محدثة)
- `01_copilot_rough_sea_ai_review.png`
- `02_copilot_fuel_outlier_ai_review.png`
- `03_copilot_saved_briefing_persisted.png`
