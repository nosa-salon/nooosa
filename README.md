# تشغيل نوسا (GitHub Pages + Firebase) – ~15 دقيقة

## 1) Firebase (مجاني)
1. console.firebase.google.com ← Add project ← أي اسم.
2. **Build > Firestore Database** ← Create database (Production mode).
3. **Build > Authentication** ← Get started ← فعّل **Email/Password** (سيب التسجيل مفتوح). **اعملي حسابك أنتِ الأول** من تاب Users (إيميلك + باسورد) – ده حساب المالك.
4. **Project settings > Your apps > Web (</>)** ← سجّل تطبيق وانسخ `firebaseConfig` والصقه في أول `index.html` مكان PASTE، واكتبي إيميلك في `OWNER_EMAIL`.
5. **Firestore > Rules** ← الصق محتوى `firestore.rules` وغيّري `OWNER_EMAIL` فيه لإيميلك ← Publish.

## الأدمن الجدد
الأدمن يفتح الصفحة ← "دخول الأدمن" ← "سجّل كأدمن جديد" ← الاسم والتليفون والإيميل والباسورد. طلبه يظهر عندك في "👥 إدارة الأدمن" (تظهر لك أنتِ بس في آخر الصفحة) وتدوسي **موافقة** (أو إيقاف / حذف). رقم التليفون بيتسجل للتواصل بس، مش متحقق منه برسالة.

## 2) GitHub Pages
1. repo جديد على GitHub ← Upload files ← ارفع كل الملفات (index.html, manifest.json, sw.js, icon-192.png, icon-512.png, firestore.rules, README.md).
2. **Settings > Pages** ← Branch: main / root ← Save. اللينك: `https://USERNAME.github.io/REPO/`.
3. في Firebase: **Authentication > Settings > Authorized domains** ← Add domain ← `USERNAME.github.io`.

## 3) الموبايل
افتح اللينك في Chrome (أندرويد) ← ⋮ ← **Install app / Add to Home screen**. على آيفون من Safari ← Share ← Add to Home Screen.

## ملاحظات
- الزائر العادي يشوف الأسعار والعروض بدون دخول. الأدمن يدخل من "دخول الأدمن" في آخر الصفحة.
- عدّل `nosa-v1` في `sw.js` لـ `nosa-v2` كل ما تغيّر ملفات الصفحة نفسها، عشان الموبايل ياخد النسخة الجديدة.
