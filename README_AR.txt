حزمة موقع NCDC جاهزة للرفع على GitHub

الملفات المهمة:
- index.html: الصفحة الرئيسية للموقع.
- desktop.html: نفس الصفحة باسم desktop.html للاحتياط.
- firebase.json: إعداد Firebase Hosting.
- .firebaserc: مربوط بمشروع Firebase: ncdc-mail-a68ff.

الطريقة الأسهل من المتصفح فقط - GitHub Pages:
1) ادخل github.com وسجل دخول.
2) اضغط New repository.
3) سمّه مثلا: ncdc-mail-app.
4) اختر Public أو Private.
5) اضغط Create repository.
6) اضغط uploading an existing file.
7) اسحب ملفات هذه الحزمة كلها داخل GitHub، أو ارفع ملف ZIP ثم فكّه قبل الرفع إذا كنت تستخدم GitHub Desktop.
8) اضغط Commit changes.
9) من Settings ثم Pages.
10) عند Branch اختر main و folder اختر /root.
11) اضغط Save.
12) بعد دقيقة سيظهر رابط مثل:
   https://USERNAME.github.io/ncdc-mail-app/

ملاحظة:
حتى لو استخدمت GitHub Pages، الربط مع Firebase سيبقى يعمل لأن الكود يحتوي إعداد Firebase داخل index.html.

الربط مع Firebase Hosting عن طريق GitHub:
- هذه الحزمة تحتوي firebase.json و .firebaserc، وهي جاهزة لمشروع ncdc-mail-a68ff.
- الربط التلقائي الكامل مع Firebase Hosting غالبا يحتاج إعداد GitHub Actions من Firebase Console أو Firebase CLI.
- إذا أردت بدون CMD نهائيا، استخدم GitHub Pages كاستضافة، وسيظل Firestore وStorage يعملان.

إذا ظهرت مشكلة في رفع الصور/PDF:
- تأكد أن Firebase Storage مفعل.
- تأكد من قواعد Storage وFirestore.
