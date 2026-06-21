# BZmkt — Marketing Manager สาย Event ในห้าง (Creative + Online) for Claude Code

> **A senior creative Marketing Manager (10 yrs, mall-event & online marketing) living in your terminal.**
> Claude Code plugin marketplace ที่รวม Skills ครบทุก flow งานการตลาดอีเวนต์ในห้าง — ตั้งแต่ปั้น **concept** → **production** หน้างาน → **โปรโมตออนไลน์** (social/KOL/ads) → **วัดผล** สองภาษา ไทย/อังกฤษ

[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-7c3aed)](https://docs.claude.com/en/docs/claude-code/plugins)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📦 การติดตั้ง / Installation

```bash
# 1) เพิ่ม marketplace นี้เข้า Claude Code
/plugin marketplace add SpkrtTng/BZmkt

# 2) ติดตั้ง plugin BZmkt
/plugin install BZmkt@bzmkt-marketplace
```

จากนั้นแค่บอก Claude ว่าต้องการความช่วยเหลือเรื่องอีเวนต์/การตลาด Claude จะเรียก skill ที่เหมาะสมเอง — หรือเริ่มจากถาม `mkt-advisor` ก็ได้

---

## 🧭 เริ่มจากตรงไหนดี? / Where to start

ไม่รู้จะเริ่มตรงไหน — เรียก **`mkt-advisor`** (Marketing Manager มือโปร) ให้ช่วยวินิจฉัยและพาเข้า flow ที่เหมาะ:

> "ห้างจะจัดอีเวนต์ช่วงปิดเทอม อยากได้คนเดินเพิ่ม ปรึกษาหน่อย"

---

## 🛠️ Skills ทั้งหมด (16) / Full marketing & event flow

| Skill | ใช้เมื่อ / Use when | Stage |
|-------|---------------------|-------|
| `mkt-advisor` | ขอคำปรึกษา/ไม่รู้จะเริ่มตรงไหน (router) | ทุกขั้น |
| `mkt-campaign-strategy` | วางกลยุทธ์ ตั้ง objective/KPI/funnel | 🎯 Strategy |
| `mkt-audience-insight` | เข้าใจกลุ่มเป้าหมาย persona insight | 🔍 Insight |
| `mkt-event-concept` | ปั้น big idea / theme / photo moment | 💡 Concept |
| `mkt-event-production` | run-of-show, floor plan, vendor, หน้างาน | 🏗️ Produce |
| `mkt-event-budget` | งบประมาณ + ROI | 💰 Budget |
| `mkt-partnership-sponsorship` | หา sponsor / brand collab | 🤝 Partner |
| `mkt-creative-brief` | บรีฟทีม creative/ดีไซน์/เอเจนซี | 📝 Brief |
| `mkt-content-calendar` | ปฏิทินคอนเทนต์ teaser-live-echo | 🗓️ Content |
| `mkt-social-playbook` | คอนเทนต์ TikTok/IG/FB/LINE | 📱 Social |
| `mkt-x-listening-hermes-tweet` | ฟัง real-time signal บน X/Twitter ด้วย Hermes Tweet | 📱 Social |
| `mkt-paid-ads` | ยิงแอด Meta/TikTok/Google + ROAS | 📈 Ads |
| `mkt-influencer-kol` | จ้าง KOL/influencer/ดารา | 🌟 KOL |
| `mkt-promotion-mechanics` | ลุ้นรางวัล/redeem/member/CRM | 🎟️ Promo |
| `mkt-pr-media` | ข่าว PR / สื่อ / crisis | 📰 PR |
| `mkt-measurement` | สรุปผล post-event / ROI / learnings | 📊 Measure |

---

## 🎯 ปรัชญาการออกแบบ / Design philosophy

ทุก skill เขียนจากมุมมอง **Marketing Manager สาย creative ที่ลงสนามจริง 10 ปี** เน้น event ในห้าง + การตลาดออนไลน์:
- 💡 **Creative-first** — เริ่มที่ big idea และ "moment ที่ต้องถ่ายลงโซเชียล"
- 🔗 **On-ground × Online** — อีเวนต์คือ content engine ป้อนช่องทางออนไลน์
- 📊 **วัดผลได้ทุกบาท** — ROI, ROAS, cost/footfall, engagement
- 🌏 **สองภาษา** — ไทย + อังกฤษ ในไฟล์เดียว
- 📋 **Template พร้อมใช้** + **"Veteran tips"** จากสนามจริงในทุก skill

---

## 📂 โครงสร้าง / Repository structure

```
BZmkt/  (marketplace repo)
├── .claude-plugin/
│   └── marketplace.json
└── plugins/
    └── BZmkt/
        ├── .claude-plugin/
        │   └── plugin.json
        ├── skills/               # 16 marketing skills
        │   ├── mkt-advisor/SKILL.md
        │   ├── mkt-event-concept/SKILL.md
        │   └── ...
        └── README.md
```

---

## 🤝 Contributing
PRs ยินดีต้อนรับ — เพิ่ม skill, template, หรือ veteran tips

## 📄 License
MIT © SpkrtTng
