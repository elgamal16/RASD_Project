<div dir="rtl" align="right">

<div align="center">

# رَصْد | RASD (Churn Radar)

**اعرف من العملاء على وشك المغادرة، وتحرّك قبل أن يرحلوا.**

العربية · [English](./README.md)

![React](https://img.shields.io/badge/Frontend-React%2018%20%2B%20Vite-61dafb?logo=react&logoColor=white)
![Laravel](https://img.shields.io/badge/Backend-Laravel%2012-ff2d20?logo=laravel&logoColor=white)
![FastAPI](https://img.shields.io/badge/AI%20Service-FastAPI-009688?logo=fastapi&logoColor=white)
![XGBoost](https://img.shields.io/badge/Model-XGBoost%20%2B%20SMOTE-orange)

</div>

![لوحة النتائج](./docs/screenshots/02-results-dashboard.png)

منصة ويب لفريق الاحتفاظ بالعملاء: ترفع ملف عملاء، يتحقق النظام من بنيته، ثم يقدّر نموذج XGBoost احتمال تسرب كل عميل، ويقترح عرض استبقاء مناسباً، ويتيح إرسال حملة بريد أو فتح محادثة واتساب بنقرة واحدة.

مشروع لمقرر AI 2، جامعة المنصورة.

## المحتويات

- [الميزات](#الميزات)
- [لقطات من التطبيق](#لقطات-من-التطبيق)
- [المعمارية](#المعمارية)
- [النموذج والنتائج](#النموذج-والنتائج)
- [التشغيل السريع](#التشغيل-السريع)
- [متغيرات البيئة](#متغيرات-البيئة)
- [ملف الرفع](#ملف-الرفع)
- [الاختبارات](#الاختبارات)
- [النشر](#النشر)
- [القيود](#القيود)
- [مستندات المشروع](#مستندات-المشروع)
- [الفريق](#الفريق)

## الميزات

- **رحلة تحليل كاملة:** تسجيل الدخول ← رفع CSV/XLSX ← التحقق من الأعمدة والقيم ← التحليل ← النتائج وقائمة العملاء ← محاكاة العتبة أو إعداد حملة.
- **درجة خطر لكل عميل:** منخفض (أقل من 30%)، متوسط (30% إلى أقل من 50%)، مرتفع (50% فأكثر).
- **مؤشرات تفسيرية:** أسباب تقريبية لكل عميل مشتقة من أهمية الخصائص وانحراف القيم عن متوسط بيانات التدريب. للاسترشاد وليست إثباتاً لعلاقة سببية.
- **عروض استبقاء مقترحة** حسب حالة العميل.
- **محاكاة العتبة وتقدير التكلفة** لمعرفة أثر تغيير حد الخطر.
- **حملات محفوظة وسجل للتحليلات والحملات**، مع تصدير النتائج CSV.
- **واجهة ثنائية اللغة** (عربي RTL وإنجليزي LTR).
- **إرسال آمن افتراضياً:** وضع الحملات الافتراضي `dryrun` ولا يرسل رسائل فعلية. الإرسال الحقيقي يحتاج `NOTIFY_MODE=live` مع إعداد SMTP للبريد أو Twilio للرسائل، والإرسال التلقائي بعد التحليل يحتاج `AUTO_NOTIFY_ENABLED=true`.
- **زر واتساب:** في جدول العملاء يفتح محادثة واتساب مع رسالة مجهزة، دون مزوّد رسائل ودون إعداد.

## لقطات من التطبيق

اللقطات من تشغيل التطبيق على ملف العينة `data/sample_upload.csv` (200 مشترك)، وليست تقييماً عاماً لأداء النموذج.

<table dir="rtl">
  <tr>
    <td width="50%"><img src="./docs/screenshots/01-upload.png" alt="رفع الملف"><br><b>رفع الملف</b> — CSV وXLSX حتى 15 MB، مع تنزيل ملف عينة وخطوات الرحلة الأربع.</td>
    <td width="50%"><img src="./docs/screenshots/02-results-dashboard.png" alt="لوحة النتائج"><br><b>لوحة النتائج</b> — الإجماليات، توزيع مستويات الخطر، التسرب حسب نوع العقد، وإمكانية الوصول للفئة المعرضة للخطر.</td>
  </tr>
  <tr>
    <td width="50%"><img src="./docs/screenshots/03-customers-table.png" alt="جدول المشتركين"><br><b>جدول المشتركين</b> — بحث وفلاتر، الدافع الرئيسي لكل مشترك، زر واتساب لكل صف، وتحديد كل المعرضين لخطر مرتفع بنقرة.</td>
    <td width="50%"><img src="./docs/screenshots/04-campaign-studio.png" alt="استوديو الحملات"><br><b>استوديو الحملات</b> — الجمهور والعرض والقناة (واتساب، بريد، أو القناة الذكية)، مع معاينة الرسائل والمستبعدين قبل الإرسال.</td>
  </tr>
  <tr>
    <td width="50%"><img src="./docs/screenshots/05-model-performance.png" alt="أداء النموذج"><br><b>أداء النموذج</b> — المقاييس ومصفوفة الارتباك ونطاقات الخطر وحجما التدريب والاختبار.</td>
    <td width="50%"><img src="./docs/screenshots/06-feature-importance.png" alt="العوامل الرئيسية للتسرب"><br><b>العوامل الرئيسية للتسرب</b> — ترتيب أهمية الخصائص؛ لا يحدد اتجاه التأثير ولا يثبت سببية.</td>
  </tr>
  <tr>
    <td width="50%"><img src="./docs/screenshots/07-analyses-history.png" alt="سجل التحليلات"><br><b>سجل التحليلات</b> — فتح نتائج أي تحليل سابق أو حذفه.</td>
    <td width="50%"><img src="./docs/screenshots/08-settings.png" alt="الإعدادات"><br><b>الإعدادات</b> — خادم SMTP للبريد الصادر. كلمة المرور تُخزَّن مشفّرة ولا تُعرض بعد الحفظ.</td>
  </tr>
</table>

## المعمارية

```mermaid
flowchart LR
    B["المتصفح<br/>React + Vite"] -->|REST + bearer token| L["Laravel API<br/>المصادقة · التحقق · التخزين · الحملات"]
    L -->|رمز داخلي مشترك| F["خدمة FastAPI<br/>استدلال XGBoost"]
    L --> D[("MySQL / SQLite")]
    F --> M["ai/model/model.joblib"]
```

| المكوّن | المجلد | الدور |
|---|---|---|
| الواجهة | `frontend/` | React 18، TypeScript، Vite، Tailwind CSS، TanStack Query، Recharts، i18next |
| الخادم | `laravel-backend/` | المصادقة، التحقق من الملفات، التخزين، التحليلات، الحملات، إعدادات البريد |
| خدمة الذكاء الاصطناعي | `ai_service/` | FastAPI تقرأ `ai/model/model.joblib` وتتحقق وتحلل الملفات، ومحمية برمز داخلي مشترك |
| النموذج والتدريب | `ai/` | المعالجة المسبقة والتدريب وتعريف الأعمدة |
| البيانات | `data/` | `telco_original.csv` للتدريب و`sample_upload.csv` (200 سجل) للتجربة |
| المستندات | `docs/`، `evaluation_materials/` | المقترح والعرض وأدلة المذاكرة والورقة البحثية ونتائج التقييم |

## النموذج والنتائج

- **البيانات:** 7,043 عميلاً و21 عموداً، منهم 1,869 عميلاً تسرّب (حوالي 26.5%).
- **المعالجة:** LabelEncoder مع `get_dummies`، ثم SMOTE داخل pipeline على بيانات التدريب فقط.
- **النموذج:** `XGBClassifier` (100 شجرة، `max_depth=5`، `learning_rate=0.1`).
- **التقسيم:** 80/20 بـ `random_state=42` (5,634 للتدريب و1,409 للاختبار).

| المقياس (الاختبار) | القيمة |
|---|---:|
| Accuracy | 80.55% |
| Precision | 63.8% |
| Recall | 61.4% |
| F1 | 62.6% |
| ROC-AUC | 0.854 |

الأرقام من تقسيم واحد للبيانات، وليست ضماناً للأداء على بيانات جديدة. التفاصيل في [evaluation_materials/ml_submission](./evaluation_materials/ml_submission).

## التشغيل السريع

**المتطلبات:** Docker (أو Python 3.13) لخدمة الذكاء الاصطناعي، وPHP 8.2+ مع Composer، وNode.js مع npm، وSQLite أو MySQL.

### 1. خدمة الذكاء الاصطناعي

من جذر المشروع:

```bash
docker build -f ai_service/Dockerfile -t rasd-ai .
docker run --rm -p 8001:8000 -e AI_SERVICE_TOKEN=<secret> rasd-ai
```

### 2. Laravel API

```bash
cd laravel-backend
cp .env.example .env
composer install
php artisan key:generate
```

في `.env` اضبط `AI_SERVICE_URL=http://127.0.0.1:8001` و`AI_SERVICE_TOKEN` بنفس قيمة الخطوة السابقة، ثم اختر قاعدة البيانات:

<details>
<summary><b>الخيار أ: SQLite (الأسرع للتجربة المحلية)</b></summary>

غيّر `DB_CONNECTION=sqlite` واحذف الأسطر `DB_HOST` و`DB_PORT` و`DB_DATABASE` و`DB_USERNAME` و`DB_PASSWORD`، ثم أنشئ ملف القاعدة:

```bash
touch database/database.sqlite          # Linux / macOS
type nul > database\database.sqlite     # Windows (cmd)
```
</details>

<details>
<summary><b>الخيار ب: MySQL</b></summary>

اترك `DB_CONNECTION=mysql` واضبط بيانات `DB_*` لقاعدة أنشأتها مسبقاً.
</details>

ثم أنشئ الجداول وحساب التجربة وشغّل الخادم:

```bash
php artisan migrate --seed
php artisan serve --port=8000
```

### 3. الواجهة الأمامية

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

القيمة الافتراضية `VITE_API_URL=http://127.0.0.1:8000`. افتح <http://localhost:5173>. أمر `npm run build` للإنتاج فقط.

### 4. تسجيل الدخول

الأمر `migrate --seed` ينشئ حساباً تجريبياً للتشغيل المحلي:

| الحقل | القيمة |
|---|---|
| Username | `admin` |
| Password | `12345678` |

> [!WARNING]
> هذا حساب للتجربة على جهازك فقط. غيّر كلمة المرور من صفحة الإعدادات، أو عدّل `laravel-backend/database/seeders/DatabaseSeeder.php`، قبل نشر المشروع على أي خادم متاح للجمهور. تشغيل `php artisan db:seed` مرة أخرى يعيد كلمة المرور إلى القيمة أعلاه.

الجلسة صالحة 7 أيام.

## متغيرات البيئة

| المتغير | أين | الوصف |
|---|---|---|
| `AI_SERVICE_URL` | Laravel | عنوان خدمة الذكاء الاصطناعي |
| `AI_SERVICE_TOKEN` | Laravel + خدمة AI | رمز سري مشترك، يجب أن يتطابق في الاثنين |
| `NOTIFY_MODE` | Laravel | `dryrun` (الافتراضي، لا إرسال فعلي) أو `live` |
| `AUTO_NOTIFY_ENABLED` | Laravel | إرسال تلقائي بعد التحليل، الافتراضي `false` |
| `TWILIO_AUTH_TOKEN`، `TWILIO_WHATSAPP_FROM` | Laravel | لإرسال الرسائل الفعلي عبر Twilio |
| `CORS_ALLOWED_ORIGINS` | Laravel | أصل الواجهة، يجب ضبطه في الإنتاج |
| `VITE_API_URL` | الواجهة | عنوان Laravel API |

كلمات مرور SMTP تُخزَّن مشفّرة بمفتاح `APP_KEY`، فاحتفظ بنسخة منه لأن تغييره يجعل بيانات SMTP المحفوظة غير قابلة للقراءة. لا ترفع ملفات `.env` ولا الرموز السرية إلى GitHub.

## ملف الرفع

- **الصيغ:** CSV وXLSX، بحد أقصى 15 MB.
- **الأعمدة المطلوبة:** `customerID` وأعمدة النموذج الـ18: `gender`، `SeniorCitizen`، `Partner`، `Dependents`، `tenure`، `PhoneService`، `MultipleLines`، `InternetService`، `OnlineSecurity`، `OnlineBackup`، `DeviceProtection`، `TechSupport`، `StreamingTV`، `StreamingMovies`، `Contract`، `PaperlessBilling`، `PaymentMethod`، `MonthlyCharges`.
- **اختيارية:** `PhoneNumber` و`Email` ولا يدخلان في النموذج. نقص الأعمدة المطلوبة يوقف التحليل، والصفوف ذات الأخطاء المانعة تُستبعد، وأخطاء الهاتف والبريد تظهر كتحذيرات.
- جرّب بـ [`data/sample_upload.csv`](./data/sample_upload.csv).

## الاختبارات

```bash
# Laravel
cd laravel-backend && php artisan test

# خدمة الذكاء الاصطناعي
python -m pytest ai_service/tests -q

# الواجهة
cd frontend && npm test
```

## النشر

تفاصيل الاستضافة في [laravel-backend/README.md](./laravel-backend/README.md). خدمة Python تحتاج مضيفاً يدعم تشغيل خدمة دائمة (مثل Docker)، ولا تعمل على استضافة PHP المشتركة. أبقِ `NOTIFY_MODE=dryrun` إلى أن تتأكد من مزوّد الرسائل وإجراءات موافقة العملاء.

## القيود

- المشروع مجرّب على بيانات Telco فقط، وليس على بيانات شركة حقيقية.
- المقاييس من تقسيم واحد للبيانات.
- أسباب التسرب لكل عميل مؤشرات استرشادية وليست سببية.
- ملف `data/telco_original.csv` يشبه مجموعة IBM Telco Customer Churn المعروفة، لكن المستودع لا يوثّق مصدره الأصلي ولا ترخيصه. أضفهما قبل إعادة التوزيع.

## مستندات المشروع

- [المقترح (Project Proposal)](./docs/RASD_Project_Proposal.pdf)
- [العرض التقديمي (Presentation)](./docs/RASD_Project_Presentation.pdf)
- [دليل المشروع](./RASD_Project_Guide_AR.pdf)
- [الورقة البحثية](./evaluation_materials/research_paper/RASD_Research_Paper.pdf)

## الفريق

| الاسم | الدور |
|---|---|
| Abdurhman Elgamal | قائد الفريق |
| Abdurhman Ezzat | عضو |
| Abdurhman Sabry | عضو |
| Marwan Elsaka | عضو |
| Ali Yasser | عضو |

تحت إشراف Dr. Sara Elmetwally والمعيد Mohamed Salama، نوفمبر 2026.

</div>
