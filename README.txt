تطبيق الإجازات القرآنية - جامع مبارك بن عسكر الهاجري
=====================================================

أولاً: إنشاء قاعدة البيانات (مرة واحدة، مجاناً)
1) ادخل إلى https://console.firebase.google.com بحساب Google، واضغط "Create a project"، وسمّه مثلاً: hajri-ijazat
2) من القائمة: Build ← Authentication ← Get started ← Sign-in method ← فعّل "Anonymous".
3) من القائمة: Build ← Firestore Database ← Create database ← اختر الموقع (مثلاً europe-west أو me-central) ← Start in production mode.
4) في Firestore افتح تبويب Rules، واحذف ما فيه، والصق محتوى ملف firestore.rules، ثم Publish.
5) من رمز الترس: Project settings ← Your apps ← اضغط رمز الويب </> ← سجّل التطبيق ← انسخ كتلة firebaseConfig.
6) (تم) بيانات الربط موضوعة في ملف config.js.

ثانياً: الرفع على GitHub Pages (مجاناً)
1) في github.com اضغط + ثم New repository، واكتب الاسم: quran-ijazat، واختر Public، ثم Create repository.
2) اضغط "uploading an existing file"، واسحب كل الملفات الموجودة داخل هذا المجلد (وليس المجلد نفسه)، ثم Commit changes.
3) من Settings ← Pages: في Source اختر Deploy from a branch، وفي Branch اختر main و /(root)، ثم Save.
4) بعد دقيقة أو دقيقتين يصبح الرابط: https://alyman954.github.io/quran-ijazat/
5) للتحديث لاحقاً: ارفع الملفات الجديدة بالطريقة نفسها (Add file ← Upload files) فتحل محل القديمة.

ثالثاً: البدء
- افتح الرابط وأنشئ كلمة سر المشرف العام (تظهر أول مرة فقط، وإن كنت أنشأتها سابقاً فستظهر شاشة الدخول مباشرة).
- أضف المعلمين وأرقامهم السرية من تبويب "المعلمون".
- أرسل الرابط للمعلمين، ومن متصفح الجوال: "إضافة إلى الشاشة الرئيسية" أو "تثبيت التطبيق".
