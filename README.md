# نشر سياسة الخصوصية وشروط استخدام تي بايلوت على Vercel

يحتوي المشروع على صفحتين ثابتتين، ويمكن فتح كل ملف HTML في المتصفح للمعاينة.

| الصفحة | الملف | الرابط بعد النشر |
| --- | --- | --- |
| سياسة الخصوصية | `index.html` | `https://privacy.tpilot.io/` |
| شروط الاستخدام | `terms/index.html` | `https://privacy.tpilot.io/terms/` |

## ١ اعتماد النسخة

1. افتح `index.html` وابحث عن الحقلين المظللين. استبدل **بيان النقل المعتمد أو رابطه** و**جدول الاحتفاظ المعتمد أو رابطه** بالنص أو الرابط المعتمد لكل منهما.
2. بعد اعتماد النص، حدّث سطر «نسخة للمراجعة» في كل صفحة إلى تاريخ السريان الفعلي بصيغة «تاريخ السريان · …».

## ٢ نشر الصفحة على Vercel

يمكنك استيراد المستودع من **Vercel → Add New → Project** واختيار `abiniser/privacy_terms`. اختر **Other**، واجعل مجلد المشروع جذر المستودع، واترك أمر البناء فارغًا. لخيار الطرفية، اتبع الخطوات التالية. [ربط مستودع GitHub بـ Vercel](https://vercel.com/docs/git/vercel-for-github)


1. افتح PowerShell داخل مجلد المستودع الذي يحتوي على `index.html`، ثم نفّذ الأوامر التالية. عند إعداد المشروع، اختر حساب Vercel المطلوب وأنشئ مشروعًا مستقلًا باسم `tpilot-privacy` إذا كان الاسم متاحًا. اختر **Other** وأبقِ أمر البناء فارغًا إذا طُلب منك ضبط إعدادات البناء.

   ```powershell
   npx.cmd vercel login
   npx.cmd vercel --prod
   ```

   افحص رابط النشر الأول الذي يعرضه Vercel. [طريقة نشر HTML ثابت](https://vercel.com/docs/builds/configure-a-build#skip-build-step)

2. في المشروع الجديد، افتح **Settings → Domains → Add Domain**، وأضف `privacy.tpilot.io` إلى بيئة **Production**. انسخ قيمة **CNAME** التي يعرضها Vercel لهذا النطاق. [إعداد نطاق مخصص على Vercel](https://vercel.com/docs/domains/set-up-custom-domain)

## ٣ إعداد DNS في Spaceship

أظهر استعلام DNS العام في ١ ديسمبر ٢٠٢٦ أن `tpilot.io` يستخدم خادمي أسماء Spaceship، `launch1.spaceship.net` و`launch2.spaceship.net`. لم يظهر سجل للنطاق الفرعي `privacy.tpilot.io` عند الاستعلام.

1. افتح **Spaceship → Advanced DNS Manager** واختر `tpilot.io`.
2. انتقل إلى **DNS records → Custom records → Add record** وأدخل القيم الآتية. [دليل سجلات DNS في Spaceship](https://www.spaceship.com/en-GB/knowledgebase/dns-records-types/)

   | الحقل | القيمة |
   | --- | --- |
   | **Type** | `CNAME` |
   | **Host** | `privacy` |
   | **Value** | اسم المضيف الذي يعرضه Vercel لهذا النطاق |
   | **TTL** | القيمة الافتراضية |

3. إذا عرض Vercel طلب تحقق من الملكية، أضف سجل **TXT** في Spaceship بالاسم والقيمة اللذين يعرضهما. يكفي تعديل السجلات التي يعرضها Vercel لهذا النطاق الفرعي.
4. ارجع إلى **Domains** في Vercel وتحقق من قبول إعداد DNS وتفعيل HTTPS. يمكنك التحقق أيضًا من PowerShell. يجب أن يعرض الأمر الأول هدف CNAME نفسه، وأن يعرض الأمر الثاني حالة HTTP ناجحة.

   ```powershell
   Resolve-DnsName privacy.tpilot.io -Type CNAME
   curl.exe -fsSI https://privacy.tpilot.io/
   curl.exe -fsSI https://privacy.tpilot.io/terms/
   ```

5. افتح الصفحتين في نافذة خاصة وعلى الهاتف. إذا طُلب تسجيل الدخول، راجع **Settings → Deployment Protection** وحدد نطاق الحماية بحيث تكون صفحتا الإنتاج متاحتين للزائر. [إعدادات حماية النشر في Vercel](https://vercel.com/docs/deployment-protection)

## ٤ إضافة الرابط في تطبيق تي بايلوت

1. في مستودع الجوال، افتح `src/shared/config/env.ts` وحدّث كلا الرابطين.

   ```ts
   privacyUrl: 'https://privacy.tpilot.io/' as string | null,
   termsUrl: 'https://privacy.tpilot.io/terms/' as string | null,
   ```

   شاشة إنشاء الحساب في النسخة التي راجعناها تستخدم القيمتين لفتح الوثيقتين عبر `Linking.openURL`.

2. لربط صفّي **سياسة الخصوصية** و**شروط الاستخدام** في الإعدادات، افتح `src/features/settings/screens/SettingsScreen/SettingsScreen.tsx`. استورد `Linking` من `react-native` و`env` من `@/shared/config/env` إن لم يكونا مستوردين. استخدم المعالج التالي لصف الخصوصية، واستعمل `env.termsUrl` في صف الشروط. [توثيق فتح الروابط في Expo SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/linking/)

   ```tsx
   onPress={() => {
     if (env.privacyUrl) void Linking.openURL(env.privacyUrl);
   }}
   ```

3. إذا كان اختبار `src/test/config/env.test.ts` يتوقع قيمة `null` للرابطين، حدّث توقعاته. جرّب الرابطين من شاشة إنشاء الحساب قبل تسجيل الدخول، ثم من الإعدادات بعد الدخول، على Android وiOS قبل إصدار التحديث.
