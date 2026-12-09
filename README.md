# openConvert

موقع عربي RTL لتحويل ملفات الصور والصوت والفيديو والمستندات، مع إخراج GIF متحرك من الفيديو، وفحص وتنزيل الروابط التي يستطيع yt-dlp استخراج الوسائط منها. قائمة الصيغ التي تظهر في الموقع تأتي من قدرات المحركات المتاحة على الخادم.

## التشغيل على Windows

المتطلبات: Python 3.12 أو أحدث (أقل من 3.15)، وFFmpeg/FFprobe. LibreOffice مطلوب لتحويل المستندات. yt-dlp وPillow وخادم API يثبتها ملف الاعتمادات.

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
python server.py
```

افتح http://127.0.0.1:8000. يربط الخادم نفسه بواجهة loopback فقط. لإضافة المحركات على Windows عند عدم توفرها:

```powershell
winget install --id Gyan.FFmpeg.Shared --source winget
winget install --id TheDocumentFoundation.LibreOffice --source winget
```

بعد التثبيت، أعد تشغيل التطبيق كي يكتشفها.

## التشغيل على Linux

يثبّت الخادم اعتماداته في `.venv` كما في Windows:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python server.py
```

على Arch Linux يمكن تثبيت FFmpeg وLibreOffice من الحزم:

```bash
sudo pacman -S ffmpeg libreoffice-fresh
```

أو تثبيت LibreOffice عبر Flatpak بدون صلاحيات root. يكتشف الخادم نسخة Flatpak تلقائيًا:

```bash
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install --user flathub org.libreoffice.LibreOffice
```

أعد تشغيل الخادم بعد تثبيت أي محرك جديد.

## ما يعمل حاليًا

- الصور: صيغ الإدخال والإخراج المعلنة تُكتشف من محركات Pillow المثبتة. تشمل صيغًا شائعة وأخرى مثل AVIF وJPEG 2000 متى دعمها المحرك. عند إدخال صورة GIF متحركة إلى صيغة صورة أخرى تخرج كصورة ثابتة للإطار الأول؛ أما الفيديو فيُخرج GIF متحركًا كامل الحركة.
- الصوت والفيديو: يستخدم FFmpeg لفك وترميز الملفات التي تقبلها النسخة المثبتة. قائمة الإخراج تتغير حسب الترميزات المتاحة. تحويل الفيديو يعيد ترميز الصورة والصوت؛ استخراج الصوت متاح عند وجود مسار صوت. يدعم الفيديو أيضًا الإخراج إلى GIF متحرك مع لوحة ألوان محسّنة وحد أقصى للعرض 640 بكسل.
- المستندات والنصوص والعروض وجداول البيانات: LibreOffice يحوّل فعليًا بين `doc/docx/odt/rtf/txt/html`، و`ppt/pptx/odp`، و`xls/xlsx/ods/csv` مع إخراج PDF. جودة التخطيط والخطوط تختلف حسب المستند الأصلي.
- تنزيل الوسائط: yt-dlp يتضمن مستخرجات لآلاف المواقع، لكن عمل الرابط يتغير مع تغييرات المنصات، الجغرافيا، تسجيل الدخول، وقيود النشر. يفحص الموقع الرابط أولًا ويعرض الجودات التي استخرجها فعلًا. لا يدعم هذا الإصدار DRM أو المحتوى الخاص الذي يحتاج جلسة دخول.
- حد الرفع 150 ميغابايت، وحد تنزيل الناتج 512 ميغابايت، والمدة القصوى ساعتان.
- الملفات المؤقتة تُحذف بعد إرسال النتيجة. لا يستخدم الموقع تخزينًا دائمًا.

## واجهات API

- `GET /api/health` حالة المحركات.
- `GET /api/capabilities` الصيغ والمحركات المتاحة حاليًا.
- `POST /api/convert` ملف `file` وصيغة `target` كحقول multipart.
- `POST /api/media/info` رابط JSON بصيغة `{ "url": "https://..." }`.
- `POST /api/media/download` حقول multipart: `url`, `mode`, `quality`, `output_format`.

## التحقق

شغّل التطبيق ثم نفّذ:

```powershell
.venv\Scripts\python.exe tests\integration_smoke.py
.venv\Scripts\python.exe tests\conversion_matrix.py
.venv\Scripts\python.exe tests\media_platform_smoke.py
```

على Linux استبدل `.venv\Scripts\python.exe` بـ `.venv/bin/python`.

الاختبار الأول ينشئ ملفات قصيرة محليًا، ويختبر التحويل وفشل المدخلات غير الصالحة، بما في ذلك الفيديو إلى GIF. مصفوفة الصيغ تختبر كل صيغ الإخراج التي يعرضها المحرك المثبت، وكل تركيبات إدخال/إخراج المستندات والعروض والجداول، بما فيها الصيغ القديمة `doc/ppt/xls`. اختبار يوتيوب ينزّل عينة عامة قصيرة الجودة؛ يحتاج إلى اتصال إنترنت، وقد يتأثر بتغيرات المنصة.

## حدود النشر 

الإعداد الحالي للتشغيل المحلي. قبل فتحه للإنترنت يحتاج إلى مصادقة، وحدود طلبات وحصص لكل مستخدم، عامل معالجة معزول، تنظيف دوري للملفات المؤقتة، وضوابط خروج شبكي أقوى ضد SSRF. محركات تحويل الملفات والتنزيل تستهلك مساحة تخزين ووقت CPU ونقل بيانات؛ الاستضافة العامة قد تفرض تكاليف.
