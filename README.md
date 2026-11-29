# سَطر (`@satr.sa0`) — استوديو النشر اليومي المزدوج (Instagram Reels + YouTube Shorts)

منظومة أتمتة كاملة تعمل عبر **GitHub Actions** يوميًا الساعة **6:00 مساءً بتوقيت السعودية** لمدة **30 يومًا**:
- تصمّم مقطعًا عموديًا (1080x1920 @ 30fps) بهوية تحريرية فخمة (بيج، أسود، أبيض، بني) وبمحرك هوك بصري قوي في أول 3 ثوانٍ (`Frame 0 Instant Impact` + `Counter Explosion` / `Card Fan` / `Redacted Secret`).
- تولّد تعليقًا صوتيًا بشريًا هادئًا وواقعيًا عبر **ElevenLabs v4** (الأساسي) مع **Fish Audio S2.1 Pro** (البديل المساند) — بدون أي صوت آلي افتراضي.
- تنشر **نفس المقطع تلقائيًا** على **إنستقرام (`@satr.sa0`)** وعلى **YouTube Shorts**، وتحدّث `history.json` لمنع التكرار.

## خطوات التفعيل (إضافة GitHub Secrets)

افتح **Settings → Secrets and variables → Actions → New repository secret** وأضف المفاتيح التالية:

| المفتاح (Secret) | الغرض |
| --- | --- |
| `GEMINI_API_KEY` | كتابة وتطوير سكريبت الحلقة والكابشن المؤنسن يوميًا |
| `ELEVENLABS_API_KEY` | توليد الصوت البشري الهادئ عبر ElevenLabs v4 |
| `ELEVENLABS_VOICE_ID` | *(اختياري)* معرّف صوتك المفضل في ElevenLabs (الافتراضي: Brian الهادئ) |
| `FISH_AUDIO_API_KEY` | *(مساند/بديل)* توليد الصوت عبر Fish Audio S2.1 Pro (`s2.1-pro-free`) |
| `YOUTUBE_CLIENT_ID` | النشر التلقائي على YouTube Shorts (نفس مفاتيح `youtube-bot`) |
| `YOUTUBE_CLIENT_SECRET` | النشر التلقائي على YouTube Shorts |
| `YOUTUBE_REFRESH_TOKEN` | النشر التلقائي على YouTube Shorts |
| `COMPOSIO_API_KEY` | النشر التلقائي على إنستقرام (`@satr.sa0`) عبر اتصالك النشط في **Mcp for all** |

> ملاحظة: إذا فضّلت النشر على إنستقرام مباشرة عبر Meta Graph API بدل Composio، أضف `IG_ACCESS_TOKEN` (ومعرّف حسابك `@satr.sa0` مضبوط مسبقًا: `40278342028480777`).

## تجربة الحلقة الأولى فورًا

من تبويب **Actions** ← اختر **Satr Daily Dual Publisher** ← اضغط **Run workflow** (واترك `day_override` فارغًا أو اكتب `1`).
