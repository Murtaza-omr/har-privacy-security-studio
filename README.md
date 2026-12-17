<div align="center">

<img src="assets/banner.svg" alt="استوديو خصوصية وأمان HAR | HAR Privacy & Security Studio" width="100%"/>

# 🛡️ استوديو خصوصية وأمان HAR
# HAR Privacy & Security Studio

**حلّل ملف HAR الحقيقي محلياً: متعقّبات، كوكيز، ترويسات أمان، أسرار مكشوفة — ثم نزّل نسخة منقّحة أكثر أماناً للمشاركة بعد مراجعتها.**
**Analyze a real HAR file locally: trackers, cookies, security headers, exposed secrets — then download a redacted copy that is safer to share after your review.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Try%20Now-red?style=for-the-badge)](https://murtaza-omr.github.io/har-privacy-security-studio/)
[![Stars](https://img.shields.io/github/stars/Murtaza-omr/har-privacy-security-studio?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/har-privacy-security-studio)

**المبرمج مرتضى | Programmer Mortada** 🔴 صابونة AI

</div>

---

## ▶️ المعاينة الحية | Live Preview

**https://murtaza-omr.github.io/har-privacy-security-studio/**

## ما هذا؟ | What is this?

أدوات فحص الخصوصية مثل Blacklight (أمريكا) وWebbkoll (أوروبا) منتشرة هناك ونادرة بالعربي. هذا الاستوديو يأخذ ملف **HAR** الحقيقي الذي يصدّره متصفحك ويحلّله **محلياً بالكامل على جهازك** — لا يُرفع شيء لأي خادم:

Privacy inspectors like Blacklight (US) and Webbkoll (Europe) are common there and rare in Arabic. This studio takes the real **HAR** file your browser exports and analyzes it **fully locally on your device** — nothing is uploaded:

- 📊 **لوحة تحكم حية**: درجة خصوصية/أمان بخصومات شفافة معلنة، طلبات، نسبة طرف ثالث، متعقّبات، كوكيز، مواضع أسرار، HTTP غير مشفّر، أخطاء، حجم منقول — كلها محسوبة من ملفك فعلياً.
- 👁️ **متعقّبات معروفة** بمطابقة لاحقة النطاق (تحليلات/إعلانات/تسجيل جلسات) مع الشركة والفئة.
- 🍪 **كوكيز**: Secure / HttpOnly / SameSite / العمر / طرف أول أو ثالث — القيم مخفية دائماً.
- 🛡️ **ترويسات أمان** المستند الرئيسي: CSP، HSTS، nosniff، Referrer-Policy، Permissions-Policy، frame protection.
- 🔑 **أسرار مكشوفة**: Authorization وكوكيز وتوكنات وكلمات مرور ومفاتيح API وJWT — بالأسماء فقط، لا تُعرض القيم أبداً.
- 🧽 **تنقيح حقيقي**: تنزيل HAR بنسخة `REDACTED` تشمل أجسام الردود والروابط والترويسات وتبقي الأسماء والبنية، مع إعادة فحص بنفس الأسطح وتقرير بالمتبقي — قبل إرساله لأي دعم فني.
- 💧 شلال توقيت، جدول طلبات قابل للبحث/الفلترة بروابط منقّحة، نطاقات، وتصدير تقرير JSON وCSV بلا أسرار.
- 🔴 **صابونة AI** داخل المشروع: كرة حمراء بعينين تتبعان مؤشرك، تجاوب عن المشروع وبياناتك الحية، والأسئلة العامة من موقع صابونة نفسه — بلا أي مفتاح API منك.
- 🌍 عربي RTL / English LTR بالكامل، تصميم زجاجي حديث بأنيميشن وأيقونات متحركة، يعمل على الهاتف.

## طريقة الاستخدام | How to use

1. افتح الموقع المراد فحصه، ثم DevTools ‏(F12) ← تبويب **Network**.
2. أعد تحميل الصفحة، ثم انقر يميناً على أي طلب ← **Save all as HAR with content** في Chrome/Edge، أو **Save All As HAR** في Firefox.
3. اسحب ملف `.har` إلى الاستوديو (أو الصق محتواه) — أو جرّب المثال الموسوم بوضوح أولاً.
4. اقرأ لوحة التحكم والنتائج مع الدليل والإصلاح لكل ملاحظة.
5. قبل مشاركة الملف مع أي أحد: تبويب **التنقيح والتصدير** ← تنزيل HAR منقّح، وراجعه بنفسك أيضاً.

1. Open the site to inspect, then DevTools (F12) → **Network** tab.
2. Reload, then right-click any request → **Save all as HAR with content** in Chrome/Edge, or **Save All As HAR** in Firefox.
3. Drag the `.har` file into the studio (or paste it) — or try the clearly labeled example first.
4. Read the dashboard and findings with evidence and a fix per issue.
5. Before sharing the file with anyone: **Redact & export** → Download redacted HAR, and still review it yourself.

## ⚠️ تحذير وحدود صادقة | Warning & honest limits

- ملف HAR قد يحتوي كلمات مرور وكوكيز جلسات وتوكنات بنص صريح — **لا تشاركه كما هو أبداً**.
- التحليل لما سجّله الملف فقط؛ لا زيارة للموقع، وقائمة المتعقّبات مضمّنة ومحدودة، والدرجة نموذج خصومات شفاف وليست شهادة امتثال.
- التنقيح بالأنماط قد يفوّت سراً باسم غريب — راجع دائماً قبل المشاركة.
- A HAR can contain passwords, session cookies and tokens in plain text — **never share it raw**.
- Analysis covers only what the file recorded; no site visit, the tracker list is built-in and limited, and the score is a transparent deduction model, not a compliance certificate.
- Pattern redaction can miss an oddly named secret — always review before sharing.

## 🔎 كلمات بحث | Keywords

**English:** HAR analyzer, HAR redactor, privacy inspector, tracker detection, cookie audit, security headers, secret redaction, web privacy, cybersecurity, Arabic RTL, Sabouna AI, Programmer Mortada.

**بالعربي:** تحليل HAR، تنقيح الأسرار، فحص الخصوصية، كشف المتعقبات، تدقيق الكوكيز، ترويسات الأمان، أمن سيبراني دفاعي، صابونة AI، المبرمج مرتضى.

---

<div align="center"><b>المبرمج مرتضى | Programmer Mortada</b> 🔴 صابونة AI</div>
