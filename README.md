# Bardiyah for Claude

![Bardiyah](assets/icon.png)

Bardiyah is a workspace for content creators. This plugin connects Claude to your own Bardiyah account, so you can capture content ideas, write video scripts section by section, plan your shoots, schedule posts on your content calendar and manage your bio page, all from a conversation. It works fully in Arabic and English.

## What's inside

- **The Bardiyah connector**, which signs you in to your Bardiyah account and gives Claude access to your ideas, projects, scripts, production plans, content calendar and bio page.
- **Six skills** that teach Claude how to work in Bardiyah:
  - `bardiyah-workspace`: the shared rules for working in your workspace.
  - `write-video-script`: write, continue or rate a script, section by section, following your own writing settings.
  - `content-ideas`: brainstorm, save, find and develop ideas.
  - `plan-a-shoot`: shoot days, locations, equipment, storyboards, series and thumbnail briefs.
  - `content-calendar`: posts of every type, with captions, hashtags, carousels and media links.
  - `bio-page`: your link-in-bio page at bardiyah.com/bio/.

## Getting started

1. Add the plugin.
2. Open its **Connectors** tab, connect Bardiyah and sign in with your Bardiyah account. In Claude Code, run `/mcp` and sign in there.
3. Ask Claude, for example:
   - "Show me all my content ideas in Bardiyah."
   - "Write a short video script about AlUla in Bardiyah."
   - "Plan a shoot day next Thursday for the AlUla script."
   - "Schedule a carousel for Friday at 6 pm."

You need a Bardiyah account. Some features depend on your Bardiyah plan.

## Data and privacy

- The plugin connects to one server only: `https://bardiyah.com/mcp`, run by Bardiyah Technologies. You sign in with OAuth, and Claude reaches only your own workspace and what your team shares with you.
- Only what you ask Claude to save (ideas, script text, plans, posts, media links you give, bio page content) is sent, to that server only, and stored in your Bardiyah account. Claude reads back only what it needs for the task you asked for.
- The plugin never uploads files from your computer. You add media files to a post in Bardiyah itself.
- The plugin cannot delete anything and has no access to billing information.
- The plugin contains only Markdown instructions and JSON configuration. It runs no code, downloads nothing, and sends nothing anywhere else.
- Privacy policy: https://bardiyah.com/en/privacy-policy
- Terms of service: https://bardiyah.com/en/terms-of-service

## Support

https://bardiyah.com/contact

---

## بردية لـ Claude

بردية مساحة عمل لصناع المحتوى. تربط هذه الإضافة Claude بحسابك في بردية، فتسجل أفكارك، وتكتب سكربتات الفيديو قسمًا قسمًا، وتخطط للتصوير، وتجدول منشوراتك في تقويم المحتوى، وتدير صفحة البايو، كل ذلك من المحادثة وبالعربية أو الإنجليزية.

**البداية:** أضف الإضافة، ثم افتح تبويب **Connectors** واربط بردية وسجل الدخول بحسابك.

**البيانات:** تتصل الإضافة بخادم واحد فقط هو `https://bardiyah.com/mcp`. ما تطلب حفظه فقط يُرسل إليه ويُحفظ في حسابك في بردية. لا ترفع الإضافة أي ملفات من جهازك، ولا تستطيع حذف أي شيء، ولا تصل إلى بيانات الفوترة.
