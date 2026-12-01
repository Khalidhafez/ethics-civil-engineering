# صفحة البحث — GitHub Pages

**تم النشر:** https://khalidhafez.github.io/ethics-civil-engineering/
**المستودع:** https://github.com/Khalidhafez/ethics-civil-engineering

حزمة جاهزة لنشر صفحة بحثك على GitHub Pages، مهيأة لـ **Google** و**Google Scholar**، مع ملف PDF.

## الملفات

| الملف | الوظيفة |
|---|---|
| `index.html` | صفحة البحث، وتحتوي وسوم `citation_*` وSchema.org |
| `ethics-civil-engineering.pdf` | نسخة البحث (114 صفحة) |
| `CITATION.cff` | بيانات الاستشهاد (يظهر زر Cite في GitHub) |
| `robots.txt` | السماح لمحركات البحث بالفهرسة |
| `.nojekyll` | تعطيل معالجة Jekyll غير الضرورية |
| `google-sites-content.md` | محتوى جاهز لـ Google Sites (بديل) |

---

## الروابط مضبوطة مسبقًا

تم استبدال جميع المواضع في `index.html` بالرابط الفعلي:

```
https://khalidhafez.github.io/ethics-civil-engineering/
```

إذا غيّرت اسم المستودع أو حساب GitHub، أعد استبدال الرابط في **5 مواضع** (وسوم Scholar، Open Graph، وSchema.org).

---

## النشر خطوة بخطوة

1. أنشئ حسابًا على **https://github.com** إن لم يكن لديك حساب.
2. اضغط **New repository**.
   - Repository name: `ethics-civil-engineering`
   - Visibility: **Public**
   - اضغط **Create repository**.
3. اضغط **Add file → Upload files**.
4. ارفع هذه الملفات: `index.html`، `ethics-civil-engineering.pdf`، `CITATION.cff`، `robots.txt`، `.nojekyll`.
5. اضغط **Commit changes**.
6. من صفحة المستودع: **Settings → Pages**.
   - Source: **Deploy from a branch**
   - Branch: **main** — Folder: **/ (root)**
   - اضغط **Save**.
7. انتظر دقيقة أو دقيقتين، ثم افتح:
   ```
   https://USERNAME.github.io/REPO/
   ```

### إذا ظهرت 404

- تأكد أن `index.html` في **جذر** المستودع، وليس داخل مجلد.
- تأكد أن النشر من فرع `main` ومن المجلد `/ (root)`.
- انتظر قليلًا ثم أعد تحميل الصفحة.

---

## التحقق بعد النشر

1. افتح الصفحة وتأكد من ظهور العنوان والملخص والكلمات المفتاحية.
2. اضغط **تحميل البحث (PDF)** وتأكد أن الملف يفتح.
3. اضغط `Ctrl+U` لعرض المصدر، وابحث عن:
   - `citation_title`
   - `citation_publication_date` (يجب أن يكون `2026/11/29`)
   - `citation_pdf_url` (يجب أن يكون رابطًا مطلقًا ينتهي بـ `.pdf`)
4. اختبر البيانات المنظمة (اختياري):
   **https://search.google.com/test/rich-results**
5. Google Search Console (اختياري لكنه مفيد):
   - أضف خاصية **URL prefix** برابط موقعك.
   - حمّل ملف التحقق إلى جذر المستودع.
   - استخدم **URL Inspection → Request indexing**.

---

## Google Scholar

- لا يوجد نموذج تقديم يدوي في Scholar؛ الفهرس يزحف إلى الصفحات تلقائيًا.
- بعد النشر، انتظر **2–6 أسابيع** ثم ابحث عن العنوان بين علامتي اقتباس.
- ساعد الزحف بروابط من: **ORCID**، ResearchGate، LinkedIn، صفحة الجامعة.
- تأكد أن الصفحة عامة (Public) وليست محمية بكلمة مرور.

> **مهم:** سجل Zenodo الحالي يحمل وسم `noindex` بسبب حالة "غير موثّق" في نظام الإشراف. هذه الصفحة على GitHub Pages مسار مستقل للفهرسة، لكن الأفضل أيضًا متابعة توثيق حساب Zenodo مع الدعم.

---

## تحديث النسخة

عند نشر نسخة جديدة من البحث:

1. ارفع ملف PDF الجديد بنفس الاسم `ethics-civil-engineering.pdf` (سيستبدل القديم).
2. حدّث `citation_doi` و`citation_publication_date` في `index.html` إذا تغيّر DOI النسخة.
3. حدّث `CITATION.cff` إن لزم.
4. اضغط **Commit changes**.

---

## توحيد الميتاداتا مع Zenodo

لضمان تطابق الصفحة مع سجل Zenodo (مهم لفهرسة Scholar والاستشهاد):

- عدّل عنوان السجل في Zenodo ليطابق عنوان الصفحة والـPDF:
  `أخلاقيات العمل المهني في الهندسة المدنية: بين القيم الدينية والمسؤولية الاجتماعية والتطبيق العملي`
  (أضف النقطتين بعد «الهندسة المدنية»، واحذف المسافة قبل «التطبيق»).
- أضف الانتماء `Independent Researcher` للمؤلف.
- أضف العنوان الإنجليزي المترجم (Translated title) والملخص العربي إلى السجل.

## ملاحظات

- الترخيص **CC BY 4.0** يسمح بإعادة النشر مع الإسناد.
- لا ترفع ملفات لا تملك حقوق نشرها.
- لا تنشئ نسخًا متعددة من الصفحة على نطاقات مختلفة؛ صفحة واحدة قوية أفضل من عدة صفحات مكررة.
- GitHub Pages مجاني وثابت، والرابط دائم ما دام المستودع موجودًا.
