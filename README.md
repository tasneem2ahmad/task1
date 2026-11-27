# Frontend Practice | تمارين تطوير الواجهات

[English](#english) | [العربية](#arabic)

<a id="english"></a>

## English

A collection of early frontend exercises exploring album/card layouts, a Bootstrap-style blog page, HTML structure, and CSS positioning. Each HTML file is a standalone exercise.

### Exercises

| File | Description |
| --- | --- |
| [`task1 soft.html`](<task1 soft.html>) | Album layout built with embedded CSS and Flexbox |
| [`sec3.html`](sec3.html) | Album/card layout using Bootstrap classes and embedded CSS |
| [`task2.html`](task2.html) | Blog template with featured content, posts, cards, and sidebar |
| [`sec3 .bootstrap`](<sec3 .bootstrap>) | Duplicate of `sec3.html` stored with a nonstandard extension |

### Preview locally

```powershell
git clone https://github.com/tasneem2ahmad/task1.git
cd task1
Start-Process '.\sec3.html'
```

Open either of the other HTML files in a browser to view that exercise. There is no package-install step or backend application.

### Included technologies

- HTML.
- Embedded CSS and Flexbox.
- Bootstrap class-based layouts.
- An external Google Fonts reference in the blog exercise.

### Roadmap

These exercises are being documented as frontend practice. The following improvements are planned.

- [ ] Package the referenced Bootstrap styles, blog stylesheet, and images with the exercises.
- [ ] Replace machine-specific image paths with repository-relative paths.
- [ ] Implement the album add/edit/delete interactions in JavaScript.
- [ ] Add the script referenced by the blog exercise and check the intended behavior.
- [ ] Improve responsive layouts and semantic HTML across the exercise pages.

### Setup notes

The current source references assets that must be restored or replaced for a complete local preview.

| Exercise | Referenced assets |
| --- | --- |
| `sec3.html` | `bootstrap.css` and images using local Windows paths |
| `task1 soft.html` | `hello.jfif - Shortcut` image references |
| `task2.html` | `css/bootstrap.css`, `css/blog.css`, `images/1.jpeg`, `images/2.jpeg`, and `task2.js` |

The album action buttons are presentational in this version. The roadmap describes the planned interactive behavior.

### Learning focus

- Structuring pages with headings, navigation, sections, cards, and a footer.
- Applying CSS colors, spacing, sizing, and layout rules.
- Working with Bootstrap components and grid classes.
- Understanding relative asset paths when moving a page between computers.

The blog page includes Bootstrap template attribution. Retain relevant credits when adapting the exercise.

### Author

[Tasneem Shehata](https://github.com/tasneem2ahmad)

---

<a id="arabic"></a>

## العربية

### نبذة عن المستودع

مجموعة تمارين أولية لتطوير الواجهات، تتناول بناء تخطيطات ألبوم الصور والبطاقات وصفحة مدونة باستخدام HTML وCSS وتنسيقات Bootstrap. كل ملف HTML يمثل تمرينًا مستقلًا.

### التمارين

| الملف | الوصف |
| --- | --- |
| [`task1 soft.html`](<task1 soft.html>) | تخطيط ألبوم باستخدام CSS مضمّن وFlexbox |
| [`sec3.html`](sec3.html) | ألبوم وبطاقات باستخدام أصناف Bootstrap وCSS مضمّن |
| [`task2.html`](task2.html) | قالب مدونة بمحتوى بارز ومقالات وبطاقات وقائمة جانبية |
| [`sec3 .bootstrap`](<sec3 .bootstrap>) | نسخة مطابقة لملف sec3.html بامتداد غير معتاد |

### العرض محليًا

```powershell
git clone https://github.com/tasneem2ahmad/task1.git
cd task1
Start-Process '.\sec3.html'
```

افتح أيًا من ملفات HTML الأخرى في المتصفح لعرض التمرين المقابل. لا توجد خطوة تثبيت حزم أو تطبيق Backend.

### التقنيات المستخدمة

- HTML.
- CSS مضمّن وFlexbox.
- أصناف Bootstrap لتنسيق البطاقات والتخطيط.
- مرجع خارجي لـGoogle Fonts في تمرين المدونة.

### خطط التطوير القادمة

يوثّق المستودع تمارين لتطوير الواجهات، مع التحسينات التالية ضمن الخطة.

- [ ] إرفاق ملفات Bootstrap وتنسيق المدونة والصور المرتبطة بالتمارين.
- [ ] استبدال مسارات الصور الخاصة بالجهاز بمسارات نسبية داخل المستودع.
- [ ] تنفيذ تفاعلات إضافة الصور وتعديلها وحذفها باستخدام JavaScript.
- [ ] إضافة السكربت المشار إليه في تمرين المدونة والتحقق من السلوك المطلوب.
- [ ] تحسين الاستجابة لأحجام الشاشات وبنية HTML الدلالية.

### ملاحظات الإعداد

يشير الكود الحالي إلى ملفات تحتاج الاستعادة أو الاستبدال للوصول إلى معاينة محلية كاملة.

| التمرين | الملفات المرجعية |
| --- | --- |
| `sec3.html` | `bootstrap.css` وصور بمسارات Windows محلية |
| `task1 soft.html` | مراجع صور باسم `hello.jfif - Shortcut` |
| `task2.html` | `css/bootstrap.css` و`css/blog.css` و`images/1.jpeg` و`images/2.jpeg` و`task2.js` |

أزرار الألبوم عناصر عرض في هذه النسخة؛ السلوك التفاعلي المطلوب موضح في خطة التطوير.

### أهداف التمرين

- تنظيم الصفحات باستخدام العناوين والتنقل والأقسام والبطاقات والتذييل.
- تطبيق الألوان والمسافات والأبعاد وقواعد التخطيط باستخدام CSS.
- التدرب على مكوّنات Bootstrap وأصناف Grid.
- فهم ربط الصور وملفات التنسيق بمسارات نسبية.

صفحة المدونة تحتوي نسبة القالب إلى Bootstrap؛ احتفظ بالإشارات ذات الصلة عند تطوير التمرين.

### المطوّرة

[تسنيم شحاتة](https://github.com/tasneem2ahmad)
