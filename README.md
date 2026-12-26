# تلاتة في شات واحد

صفحة ويب واحدة بتبعت سؤالك لـClaude وChatGPT وGemini عن طريق الـAPI، وتعرض ردودهم جنب بعض، وزرار «خليهم يتناقشوا» بيخلّي كل واحد يقرا ردود التانيين ويرد عليها بالدور.

مفيش سيرفر: الصفحة بتكلم الـAPI مباشرة من المتصفح، والمفاتيح بتتحفظ على جهازك بس (localStorage).

## الملفات
- `index.html`: الـapp كله.
- `manifest.json` و`icon.svg`: عشان تقدر تضيفه للشاشة الرئيسية زي التطبيق.

## الموديلات الافتراضية (تقدر تغيّرها من ⚙)
| | الموديل | السعر لكل مليون توكن (إدخال / إخراج) |
|---|---|---|
| Claude | `claude-haiku-5-5` | 0.10 / 0.50 دولار |
| ChatGPT | `gpt-6-luna` | 0.10 / 0.50 دولار |
| Gemini | `gemini-2.5-flash-lite` | مجاني بحدود يومية (المدفوع 0.10 / 0.40) |

الأسعار من الصفحات الرسمية يوم 26 ديسمبر 2026. في النسخة المجانية من Gemini، جوجل بتستخدم المحادثات لتحسين منتجاتها.

## المفاتيح
- Claude: https://platform.claude.com/settings/keys (محتاج تشحن رصيد من Billing)
- ChatGPT: https://platform.openai.com/api-keys (محتاج تشحن رصيد من Billing)
- Gemini: https://aistudio.google.com/apikey (مجاني)

## النشر المجاني على GitHub Pages
1. اعمل repo جديد public على GitHub، مثلًا `multi-ai-chat`.
2. Add file ← Upload files، وارفع التلات ملفات.
3. Settings ← Pages ← Branch: `main` ← Save.
4. افتح `https://USERNAME.github.io/multi-ai-chat/` من Chrome على الموبايل، ومن ⋮ اختار «إضافة إلى الشاشة الرئيسية».

الصفحة نفسها مفيهاش أي مفتاح، فمفيش مشكلة إن الـrepo يكون public.
