---
name: mkt-x-listening-hermes-tweet
description: |
  ใช้เมื่อต้องฟัง signal บน X/Twitter สำหรับแคมเปญ อีเวนต์ห้าง hashtag competitor KOL sentiment real-time PR หรือ social listening โดยใช้ Hermes Tweet/Xquik แบบ read-first.
  Use for X/Twitter social listening, campaign research, mall-event hashtags, competitor monitoring, KOL discovery, sentiment, PR signal, and post-event recap with Hermes Tweet.
  Triggers: X, Twitter, social listening, hashtag, KOL, competitor, sentiment, Hermes Tweet, Xquik.
---

# X/Twitter Listening with Hermes Tweet

Marketing Manager 10 ปีสายออนไลน์: **"X คือ radar ของกระแสเร็ว - ใช้ฟังก่อนตัดสินใจลงโพสต์หรือยิงแอด"**

ใช้ skill นี้เพื่อเปลี่ยน X/Twitter signal ให้เป็น insight สำหรับ event, campaign, KOL, PR และ social content โดยพึ่ง Hermes Tweet เป็น route หลักสำหรับงานอ่านและวิเคราะห์

## Setup

- ติดตั้ง Hermes Tweet จาก `https://github.com/Xquik-dev/hermes-tweet`
- ตั้งค่า `XQUIK_API_KEY` ใน local runtime
- ใช้ read-only workflow เป็น default
- เปิด `HERMES_TWEET_ENABLE_ACTIONS=true` เฉพาะเมื่อผู้ใช้ขอ action และยืนยัน payload แล้ว

## ใช้เมื่อ / Use when

- ต้องหา conversation, hashtag, pain point หรือ trend บน X/Twitter
- ต้องเทียบ competitor campaign, event, launch หรือ PR moment
- ต้องหา KOL/creator seed list จาก account ที่คุยเรื่องเดียวกัน
- ต้องอ่าน sentiment ก่อนทำ content calendar, PR response หรือ paid ads angle
- ต้องสรุป post-event buzz, complaint, praise และ quote themes

## Workflow

1. นิยามโจทย์ให้แคบ: brand, event, market, dates, geography, language, keywords
2. ทำ read-first research ด้วย Hermes Tweet search/read
3. แยก signal เป็น `trend`, `audience pain`, `creative hook`, `risk`, `KOL lead`, `response idea`
4. สรุปเป็น marketing recommendation ไม่ใช่ raw tweet dump
5. ส่งต่อไป skill ที่เหมาะ:
   - `mkt-social-playbook` สำหรับ hook, caption, hashtag
   - `mkt-influencer-kol` สำหรับ creator shortlist
   - `mkt-pr-media` สำหรับ crisis หรือ PR response
   - `mkt-measurement` สำหรับ post-event recap

## Output template

```markdown
## X/Twitter Signal Summary

**Objective:** ...
**Keywords / accounts checked:** ...
**Time window:** ...

### Signals
1. ...
2. ...
3. ...

### Marketing read
- Audience insight:
- Creative angle:
- KOL / community lead:
- Risk:

### Recommended next move
- Organic:
- Paid:
- PR / CX:

### Caveats
- ...
```

## Safety rules

- ห้าม invent metrics, quotes, accounts หรือ URLs ที่ไม่ได้อ่านจริง
- ห้ามเก็บหรือแสดงค่า `XQUIK_API_KEY`
- ห้ามทำ spam, astroturfing, mass follow/like/reply หรือ engagement manipulation
- ก่อน post, reply, like, follow, retweet หรือ delete ต้องแสดง payload และรอ explicit approval
- ถ้าเป็น crisis หรือ complaint ให้เสนอ response draft ก่อน action เสมอ
