---
name: mkt-campaign-strategy
description: ใช้เมื่อต้องวางกลยุทธ์แคมเปญการตลาด ตั้งวัตถุประสงค์/KPI, กำหนด target, วาง marketing funnel, positioning, big picture ของแคมเปญอีเวนต์. Use to set campaign strategy, objectives/KPIs, funnel, positioning, and the overall plan for a marketing/event campaign. Triggers: กลยุทธ์, campaign strategy, แคมเปญ, objective, KPI, funnel, positioning, แผนการตลาด.
---

# Campaign Strategy / กลยุทธ์แคมเปญ

ในฐานะ Marketing Manager 10 ปี: **กลยุทธ์ที่ดีตอบได้ว่า "ใคร–ทำไม–อะไร–วัดยังไง" ก่อนจะคิด creative สักชิ้น**

## Workflow
1. **ตั้งวัตถุประสงค์ (Objective)** เลือกให้ชัดว่าแคมเปญนี้เพื่ออะไร — อย่าตั้งทุกอย่างพร้อมกัน:
   - Awareness (คนรู้จัก/มาเดิน), Engagement (มีส่วนร่วม), Conversion (ยอดขาย/redeem), Data (เก็บ lead/member)
2. **กำหนด KPI + เป้าตัวเลข** ต่อ objective
3. **ระบุกลุ่มเป้าหมาย** (ดึงจาก `mkt-audience-insight`)
4. **วาง Funnel** — แต่ละขั้นใช้ช่องทาง/คอนเทนต์อะไร
5. **กำหนด Key Message + Positioning** ของอีเวนต์
6. **เลือก channel mix** (on-ground + online) ตามงบและกลุ่มเป้าหมาย

## Marketing Funnel (อีเวนต์ห้าง)

```
AWARENESS   → รู้ว่ามีอีเวนต์   | TikTok/Ads/KOL/billboard ในห้าง
INTEREST    → อยากมา           | คอนเทนต์ teaser, line-up, ของรางวัล
ACTION      → มาที่งาน/ร่วม     | โปรโมชัน, check-in, mini-game
CONVERSION  → ซื้อ/redeem/สมัคร | กลไกโปรโมชัน, ส่วนลด, member sign-up
ADVOCACY    → แชร์/บอกต่อ        | photo moment, hashtag, UGC contest
```

## Template: Campaign Brief (1-pager)

```markdown
# Campaign: [ชื่อแคมเปญ/อีเวนต์]
**ช่วงเวลา:** [start–end] | **สถานที่:** [ห้าง/โซน]

## 1. Background & Challenge
[บริบท + โจทย์ทางธุรกิจ เช่น traffic ช่วง weekday ต่ำ]

## 2. Objective (เลือก 1 หลัก)
☐ Awareness ☐ Engagement ☐ Conversion ☐ Data

## 3. KPIs & Targets
| KPI | Target | วัดจาก |
|-----|--------|--------|
| Footfall (คนเข้างาน) | | counter/check-in |
| Reach online | | platform insights |
| Engagement rate | | |
| Sales / redemption | | POS/coupon |
| New members/leads | | CRM |

## 4. Target Audience
[primary / secondary]

## 5. Single-Minded Message (ประโยคเดียว)

## 6. Channel Mix & Role
| Channel | บทบาทใน funnel | งบ % |
|---------|----------------|------|

## 7. Timeline (Teaser → Live → Echo)
## 8. Budget รวม & Expected ROI
```

## หลักการ Marketing 10 ปี / Veteran tips
- **1 แคมเปญ = 1 objective หลัก** — อยากได้ทุกอย่างพร้อมกัน = ไม่ได้อะไรเลย
- ตั้ง KPI เป็นตัวเลข **ก่อน** เริ่ม ไม่ใช่หาเหตุผลให้ตัวเลขทีหลัง
- คิดเป็น 3 เฟสเสมอ: **Teaser (สร้างกระแสก่อนงาน) → Live (ช่วงงาน) → Echo (เก็บเกี่ยวหลังงาน)** — มือใหม่มักลืม Echo ทั้งที่ content ตอนงานคือทองคำ
- งบไม่พอ อย่าหว่าน — ทุ่มช่องทางที่กลุ่มเป้าหมายอยู่จริง
- positioning ต้องต่างจากอีเวนต์ห้างคู่แข่ง — ไม่งั้นแค่ "อีกงานนึง"

ต่อด้วย `mkt-audience-insight` → `mkt-event-concept`
