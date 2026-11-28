# Lingovato-Turkish 🇹🇷

منصة تدريب التركية للناطقين بالعربية (A1–C2).

- 600 مفردة وتعبير و600 مهمة محادثة موجّهة (100 لكل نوع في كل مستوى). 36 حواراً ثنائياً مترجماً.
- الميكروفون والتسجيل الصوتي، والنطق المرجعي عبر Web Speech API (tr-TR).
- استوديو النطق: نص حر حتى 200 كلمة أو 2000 حرف، مقارنة كلمات وإظهار المطابق والمختلف والمحذوف والزائد. هذا ليس تحليلاً صوتياً للحروف أو اللكنة.
- حفظ التقدم محلياً، اختبار استرشادي، مفضلة، وشهادة إتمام الحوارات غير معتمدة.
- المهام المفتوحة تعتمد على التقييم الذاتي؛ تستخدم قوالب متنوعة مع مفردات فريدة. المحتوى مستوحى من CEFR وليس منهجاً معتمداً.

## تشغيل ونشر
افتح `index.html` للمعاينة، أو شغّل `python -m http.server 8000` من هذا المجلد وافتح http://localhost:8000. للاستخدام العام أنشئ مستودعاً باسم `lingovato-turkish`، وارفع محتويات هذا المجلد إلى جذر الفرع main، ثم Settings → Pages → Deploy from a branch → main → /(root) → Save.

يفضل Chrome وHTTPS مع إذن الميكروفون. قد يعتمد التعرف الصوتي على خوادم مزود المتصفح. لا توجد مفاتيح API أو خادم تابع للمنصة.

## Photos / الصور
- [Two young women talking at a cafe table](https://unsplash.com/photos/two-young-women-talking-at-a-cafe-table-d7jgsEdPcpw), Julio Lopez, Unsplash License. صورة توضيحية وليست توثيقاً لهوية أو جنسية الأشخاص.
- [Bosphorus view from Galata Tower](https://commons.wikimedia.org/wiki/File:Bosphorus_view_from_Galata_Tower.jpg), Maurice Flesier, CC BY-SA 4.0.
- [Cappadociahotairballons](https://commons.wikimedia.org/wiki/File:Cappadociahotairballons.jpg), Hanifece, CC BY-SA 4.0.
- [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). الصور تعرض بروابط خارجية؛ قد تُقص بصرياً لتناسب الواجهة، وتظل الصور خاضعة لتراخيصها الأصلية.

## Files
`index.html` self-contained app (embedded data); `exercise-bank.json` and `dialogues.json` editable data copies (update embedded constants when editing); `.nojekyll` GitHub Pages; `README.md`. No build required.
