---
name: mkt-event-budget
description: ใช้เมื่อต้องวางงบประมาณอีเวนต์/แคมเปญ, แตกรายการค่าใช้จ่าย, จัดสรรงบ media vs production, คำนวณ ROI/ROAS/cost per ที่จับต้องได้ หรือควบคุมงบหน้างาน. Use to build an event/campaign budget, cost breakdown, media-vs-production allocation, ROI/ROAS/cost-per metrics, or budget control. Triggers: งบประมาณ, budget, ค่าใช้จ่าย, ROI, ROAS, cost per, จัดสรรงบ, ควบคุมงบ.
---

# Event & Campaign Budget / งบประมาณและ ROI

Marketing Manager 10 ปีปกป้องทุกบาท — **"งบไม่ใช่ค่าใช้จ่าย แต่คือการลงทุนที่ต้องมีผลตอบแทนวัดได้"**

## Workflow
1. **ตั้งกรอบงบรวม** + เป้า ROI/objective
2. **แตกหมวดค่าใช้จ่าย** (production / media / talent / promotion / operation)
3. **จัดสรร media vs non-media** ให้สมดุล (อีเวนต์ที่ไม่มีงบโปรโมต = จัดให้ตัวเองดู)
4. **กันสำรอง (contingency)** ~10%
5. **คำนวณ ROI ที่คาดหวัง** ก่อนอนุมัติ
6. **ควบคุม actual vs budget** ระหว่างงาน

## Template: Budget Breakdown

```markdown
| หมวด | รายการ | ประมาณการ | Actual | หมายเหตุ |
|------|--------|-----------|--------|----------|
| **Production** | โครงสร้าง/ดีคอร์/photo set | | | |
| | เสียง-แสง-จอ LED | | | |
| | เวที + การแสดง/MC | | | |
| **Media (online)** | Facebook/IG/TikTok ads | | | ดู mkt-paid-ads |
| | KOL/influencer | | | ดู mkt-influencer-kol |
| **Media (offline)** | สื่อในห้าง/billboard/PR | | | |
| **Talent** | ศิลปิน/พิธีกร/นักแสดง | | | |
| **Promotion** | ของรางวัล/ของแจก/coupon | | | |
| **Operation** | staff/security/ทำความสะอาด/permit | | | |
| **Contingency** | สำรอง ~10% | | | |
| | **รวม** | **X** | | |
```

## คำนวณ ROI / ประสิทธิภาพงบ

```
ROI (%)   = (มูลค่าที่ได้กลับ − งบที่ใช้) / งบที่ใช้ × 100
ROAS      = รายได้จากโฆษณา / ค่าโฆษณา        (เป้า > 1, ดีคือ 3–5+)
CPM       = ค่าสื่อ / (impression/1,000)
CPE       = ค่าใช้จ่าย / engagement
Cost/Footfall = งบรวม / จำนวนคนเข้างาน
Cost/Lead = งบ / จำนวน lead ที่เก็บได้
```
> ตัวอย่าง: งบ 500,000 ได้คนเข้างาน 20,000 → Cost/Footfall = 25 บาท/คน — เทียบกับเบนช์มาร์กว่าคุ้มไหม

## หลักการ Marketing 10 ปี / Veteran tips
- **กฎคร่าวๆ: production : media ≈ 60:40 หรือ 50:50** — สร้างงานสวยแต่ไม่มีคนรู้ = เสียเปล่า
- ตั้ง **KPI ต่อบาท** ก่อนเริ่ม (cost/footfall, cost/lead) เพื่อเทียบงานครั้งหน้า
- ต่อรอง vendor แบบ package + ขอ in-kind/barter จาก partner เพื่อลดงบจริง (ดู `mkt-partnership-sponsorship`)
- **อย่าใช้งบหมดก่อนงาน** — กันไว้ส่วนนึงสำหรับ "Echo" หลังงาน (ยิงคอนเทนต์ตอนงานที่เวิร์ก)
- เก็บใบเสร็จ/actual ทุกบาท → ทำ wrap report งบจริง vs ประมาณการ = หลักฐานขอเพิ่มงบปีหน้า
- ของรางวัลแพงไม่ได้แปลว่าคนมาเยอะ — กลไก (mechanics) สำคัญกว่ามูลค่า

ดูกลไกของรางวัลที่ `mkt-promotion-mechanics` · สรุปผลที่ `mkt-measurement`
