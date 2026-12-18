# বাংলার কণ্ঠ — News Portal Demo

## চালানোর নিয়ম
1. Node.js 20 বা সাম্প্রতিক LTS ইনস্টল করুন।
2. এই ফোল্ডারে টার্মিনাল খুলুন।
3. `npm install`
4. `npm run dev`
5. টার্মিনালে দেখানো লোকাল URL ব্রাউজারে খুলুন।

Production build: `npm run build`

## কী আছে
- Responsive Bengali newspaper homepage
- Category navigation, featured story, latest news
- Article reading view, related stories, print and copy link
- Search field, district selector with 64 districts
- Demo admin login and local demo article publishing UI

## গুরুত্বপূর্ণ সীমাবদ্ধতা
এটি একটি কার্যকর frontend prototype। নিউজগুলো ডেমো কনটেন্ট; বাস্তব সংবাদ নয়।
Admin login শুধুই demo state—এটি নিরাপদ authentication নয়। ডেটা ব্রাউজার রিফ্রেশে স্থায়ী থাকে না।
Supabase database, secure authentication, image storage, role permissions, scheduled publishing,
real weather, live news feed, sitemap generation এবং production deployment এখনো সংযুক্ত নয়।
বাস্তব ব্যবহারের আগে Supabase schema + Row Level Security + server-side authorization যোগ করতে হবে।
