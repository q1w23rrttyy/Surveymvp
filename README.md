<div dir="rtl">

# المعمارية
```mermaid
flowchart TD
 C[NTRIP Caster] -->|RTCM3| S[Foreground Service]
 S -->|RTCM3 عبر Bluetooth| R[مستقبل GNSS]
 R -->|NMEA| P[NmeaParser] --> F[StateFlow]
 F --> T[Projector: Proj4J] --> E[Stakeout Engine] --> U[Compose + MapLibre]
 S -->|GGA| C
```
**لماذا MapLibre؟** مفتوح المصدر، بلا رسوم ترخيص، ويقرأ MBTiles محلياً.

## الملفات (app/src/main/java/com/survey/mvp)
Nmea.kt (المحلل)، Geo.kt (الإسقاط والتسقيط)، GnssService.kt (الاتصال والإعدادات)، MainActivity.kt (الواجهة).

## ضبط يدوي
- عدّل `Config`، واقرن المستقبل، وفعّل فيه GGA وGSA وGST واستقبال RTCM3.
- ضع `base.mbtiles` (نقطي) في مجلد files للتطبيق، بصور تملك ترخيص تنزيلها.
- الإحداثيات تتبع مرجع محطة التصحيح (غالباً ITRF بحقبة محددة). للمرجع المحلي مثل Karbala 1979 تلزم معاملات تحويل معتمدة ومعايرة على نقاط ضبط.
- توافق Trimble/Leica يعتمد على الطراز: يجب أن يتيح NMEA عبر Bluetooth SPP.
- أضف Gradle Wrapper عبر Android Studio.

## خطة الاختبار
1. **المكتب:** جمل NMEA مسجلة، منها checksum خاطئ وبلا Fix. قارن تحويل UTM ببرنامج مرجعي.
2. **الاتصال:** 30 دقيقة والشاشة مقفلة، ثم اقطع الإنترنت وBluetooth وتأكد من إعادة الاتصال وتغير الحالة.
3. **الدقة:** ارصد نقطتي ضبط معلومتين 10 مرات مع إعادة تهيئة RTK. حد مقترح: 2–3 سم أفقياً و3–5 سم رأسياً.
4. **المناسيب:** تحقق من ارتفاع العصا حتى مركز طور الهوائي، وقارن Z بنقطة BM. جيويد المستقبل قد يخطئ بعشرات السنتيمترات.
5. **التسقيط:** سقّط مسافة معلومة وتحقق بالشريط من الاتجاه وإشارة القطع/الردم.
</div>
