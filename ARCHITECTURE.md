# بنية المشروع المعمارية — Scrap2Invention Architecture

يتبع التطبيق نمط **Clean Architecture + MVVM** مع فصل صارم بين الطبقات لضمان سهولة الصيانة، وقابلية استبدال مزودي الذكاء الاصطناعي، والاستعداد للتوسع مستقبلاً إلى **iOS** و **Web** عبر **Kotlin Multiplatform (KMP)** دون إعادة كتابة المنطق الأساسي.

## هيكل الحزم (`app/src/main/java/com/example/`)

| الطبقة | المسار | المسؤولية |
| :--- | :--- | :--- |
| **Domain** | `domain/ScrapModels.kt`, `domain/ScrapJsonCodec.kt` | نماذج الأعمال النقية (مستخدم، قطعة خردة، مشكلة، اختراع، مرحلة بناء، تقرير عطل، مشروع) غير مرتبطة بأندرويد؛ جاهزة للنقل إلى وحدة `shared` في KMP مستقبلاً. |
| **AI Abstraction** | `ai/ScrapAiProvider.kt`, `ai/LocalPreviewAiProvider.kt` | واجهة موحدة لـ 8 مهام ذكاء اصطناعي متخصصة مع إمكانية تبديل المزود (Firebase AI Logic، خادم خلفي آمن، أو مزود المعاينة المحلي). |
| **Media & Hardware** | `media/MediaHelper.kt` | إدارة الكاميرا (`FileProvider`)، نسخ الوسائط محلياً، فحص أبعاد وإضاءة الصور، استخراج إطارات الفيديو (`MediaMetadataRetriever`)، التعرف الصوتي (`SpeechRecognizer`)، والمشاركة. |
| **Data & Persistence** | `data/local/*`, `data/ScrapRepository.kt` | قاعدة بيانات Room (`scrap2invention.db`) لحفظ الحسابات، مخزون الخردوات، المشاريع، تقدم المراحل، وتقارير الأعطال. |
| **UI & State** | `ui/ScrapViewModel.kt`, `ui/components/*`, `ui/screens/*`, `ui/theme/*` | إدارة الحالة عبر `StateFlow`، شاشات Jetpack Compose الـ 14 بنمط Material 3 مع دعم كامل لاتجاه RTL ومخططات هندسية عبر `Canvas`. |

## تدفق البيانات الأساسي
1. **تصوير الخردة ← التحليل ← التأكيد ← المخزون:**
   `ScrapCaptureScreen` → `MediaHelper` → `ScrapAiProvider.analyzeScrapImage` → `MaterialAnalysisScreen` (تأكيد/تصحيح المستخدم) → `ScrapRepository.upsertScrapItem` (Room).
2. **تحديد المشكلة ← التفكير الهندسي ← 3 اختراعات ← البناء:**
   `ProblemDefinitionScreen` → `ScrapAiProvider.generateInventions(problem, fullInventory)` → `SuggestedInventionsScreen` → `InventionDetailScreen` → `BuildStepsScreen` (تأكيد كل مرحلة يحفظ الحالة في Room).
3. **تشخيص الأعطال ← الإصلاح ← إعادة الاختبار:**
   `TroubleshootingScreen` → `MediaHelper.extractVideoFrames` (عند رفع فيديو) → `ScrapAiProvider.diagnoseFault` → حفظ التقرير في `diagnostic_reports` → إعادة اختبار المرحلة.
4. **اكتمال المشروع ← تدوير المتبقي:**
   إكمال المرحلة الأخيرة يحدّث حالة القطع المستخدمة (`USED_UP`) والمتبقية (`REMAINING`) ويولّد اختراعات جديدة تستفيد من المتبقي لتقليل الهدر.
