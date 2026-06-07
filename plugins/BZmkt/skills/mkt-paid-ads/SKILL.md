---
name: mkt-paid-ads
description: ใช้เมื่อต้องวางแผนยิงแอดออนไลน์ performance marketing (Meta/Facebook/Instagram, TikTok, Google, YouTube), ตั้ง campaign objective, targeting, budget pacing, A/B test, หรือ optimize ROAS/CPC/CPM/CPL. Use to plan paid digital ads (Meta, TikTok, Google), targeting, budget pacing, A/B testing, or optimize ROAS/CPC/CPL. Triggers: ยิงแอด, paid ads, facebook ads, tiktok ads, google ads, performance marketing, ROAS, targeting, A/B test, optimize.
---

# Paid Ads & Performance / ยิงแอดและ performance marketing

Marketing Manager 10 ปีสายตัวเลข: **"แอดที่ดีไม่ใช่แอดที่สวย แต่คือแอดที่ cost ต่ำสุดต่อผลลัพธ์ที่ต้องการ — แล้วสเกลมันขึ้น"**

## Workflow
1. **เลือก objective ให้ตรง** funnel — อย่ายิง awareness แล้วหวังยอดขาย
2. **วาง audience** — core / lookalike / retargeting
3. **เตรียม creative หลายตัว** (ad ตายที่ creative เป็นหลัก)
4. **ตั้ง budget + pacing** (teaser หนัก → live เร่ง → echo retarget)
5. **A/B test** hook/visual/audience
6. **อ่านผล + optimize** ทุก 2-3 วัน ตัดตัวแพง เทเงินตัวถูก

## Campaign Objective ↔ Funnel
```
Awareness/Reach   → คนรู้ว่ามีงาน (CPM ถูก, reach กว้าง)
Traffic/Engagement→ คนสนใจ คลิกดู (CPC/CPE)
Lead/Conversion   → ลงทะเบียน/redeem/ซื้อ (CPL/CPA, ROAS)
```

## Audience Strategy (3 ชั้น)
- **Cold (core)** — ความสนใจ + พื้นที่รอบห้าง (radius targeting!) + อายุ/เพศตาม persona
- **Warm (lookalike)** — คล้ายคนที่ engage/ลูกค้าเดิม
- **Hot (retargeting)** — คนที่ดูคลิป/เข้าเพจ/ทักแชท แต่ยังไม่มา → ปิดการขาย

> สำหรับอีเวนต์ห้าง: **geo-targeting รอบห้าง (3-10 กม.)** คุ้มสุด — คนใกล้มางานง่ายกว่า

## Template: Ad Plan

```markdown
| Campaign | Objective | Audience | Placement | Creative | งบ/วัน | KPI |
|----------|-----------|----------|-----------|----------|--------|-----|
| Teaser awareness | Reach | cold + geo 5km | Reels/TikTok | video hook x3 | | CPM |
| Live traffic | Traffic | warm | FB/IG | carousel | | CPC |
| Echo redeem | Conversion | retarget | all | offer | | CPL/ROAS |
```

## เมตริกที่ดูจริง
```
CPM  = ค่า / 1,000 impression      (วัดความถูกของ reach)
CTR  = คลิก / impression           (>1-2% โอเค — วัด creative)
CPC  = ค่า / คลิก
CPL/CPA = ค่า / lead หรือ action
ROAS = รายได้ / ค่าแอด             (เป้าตามมาร์จิน)
Frequency = อย่าให้เกิน ~3-4 (คนเบื่อ/รำคาญ)
```

## หลักการ Marketing 10 ปี / Veteran tips
- **80% ของผลมาจาก creative ไม่ใช่ targeting** — เตรียม ad หลายตัว ปล่อยให้ algorithm หาตัวชนะ
- **เริ่มงบเล็ก ทดสอบ แล้วสเกลตัวที่เวิร์ก** — อย่าทุ่มหมดหน้าตักวันแรก
- ดู **CTR ก่อน** — CTR ต่ำ = creative/hook ไม่โดน แก้ที่ creative ไม่ใช่เพิ่มงบ
- retargeting คนดูคลิป teaser = ROAS ดีที่สุดช่วง live/echo อย่าลืมเปิด
- **geo-radius รอบห้าง** คือ cheat code ของอีเวนต์ห้าง — คนใกล้ convert ดีกว่ามาก
- หยุดตัวที่ frequency สูง+ผลตก อย่าฝืนดัน — เปลี่ยน creative ใหม่
- ผูก pixel/conversion API ให้ครบ ไม่งั้นวัด conversion ไม่ได้ = ยิงตาบอด

ดึง creative ที่เวิร์กจาก `mkt-social-playbook` · สรุป ROAS ที่ `mkt-measurement`
