# Arabic Version (RTL) — لوحة الأداء المالي

The same FP&A model and measures, fully localized for Arabic-speaking finance teams: page names, titles, KPI labels, measure names (49 measures with Arabic names in display folders), department names, account names, month names, aging buckets, invoice statuses and payment terms are all in Arabic.

نفس النموذج والمقاييس، بواجهة عربية كاملة: أسماء الصفحات والعناوين والمؤشرات وأسماء المقاييس والأقسام والحسابات والأشهر، وفئات أعمار الذمم وحالات الفواتير وشروط الدفع، كلها بالعربية.

**File:** [`FPA_Dashboard_AR.pbix`](FPA_Dashboard_AR.pbix)

## الملخص التنفيذي
![Executive Summary (Arabic)](screenshots/01-executive-summary-ar.png)

## الموازنة والفعلي
![Budget vs Actual (Arabic)](screenshots/02-budget-variance-ar.png)

## الاتجاهات
![Trends (Arabic)](screenshots/03-trends-ar.png)

## رأس المال العامل
![Working Capital (Arabic)](screenshots/04-working-capital-ar.png)

## ما الذي عُرِّب وكيف

- **الأبعاد:** أعمدة محسوبة عربية (`القسم`، `اسم الحساب`، `الحالة`، `شروط الدفع`) بجانب الأعمدة الإنجليزية الأصلية، فتبقى العلاقات والمفاتيح كما هي.
- **أعمار الذمم:** الفئات مكتوبة بالكلمات («من 1 إلى 30 يوماً») لا بالأرقام والشرطة، لأن الأرقام اللاتينية داخل نص عربي قد تنقلب في العرض.
- **محاور الزمن:** تعتمد على عمود الربع العربي («الربع 1 · 2025») مرتّباً زمنياً، بدل تنسيق التاريخ الإنجليزي الافتراضي.
- **الإجماليات:** صفوف وأعمدة الإجمالي في المصفوفة والجدول تحمل «الإجمالي».
- **صفحة تفاصيل الفواتير:** صفحة drillthrough مخفية تُفتح بالنقر بزر الفأرة الأيمن على أي عميل، برؤوس وقيم عربية.

**حدود معروفة:** كلمتا `All` في الشريحة و`Total` في عمود الشلال الأخير نصوص مدمجة في Power BI Desktop، ولا يوفّر Desktop العربية كلغة واجهة لتعريبها.

All fixes from the English version apply here too: plan and actuals capped at the reporting date (30 June 2025), overspend flagged in red, and the moving average stopping where the data ends. See the [main README](../README.md) for the full methodology.
