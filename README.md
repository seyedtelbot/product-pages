<div align="center">

# TelBot Studio — Product Pages

### Public introductions for licensed Telegram bot products
### معرفی عمومی محصولات لایسنسی ربات تلگرام

Source code is **not** in this repository — marketing pages only.  
سورس محصول در این مخزن نیست — فقط صفحات معرفی.

[English](#-english) · [فارسی](#-فارسی)

<br />

[Telegram](https://t.me/seyedalderson) · [Instagram](https://www.instagram.com/seyedalderson) · [LinkedIn](https://www.linkedin.com/in/seyedalderson)

</div>

---

# 🇬🇧 English

## What is this repo?

**TelBot Studio** (`seyedtelbot`) sells **licensed commercial Telegram bots**. This repository is the **public storefront**: what each product is, who it is for, planned capabilities, and how to request a license or demo.

| You will find here | You will **not** find here |
|--------------------|----------------------------|
| Product overviews | Full application source |
| Audience & use cases | Secrets, tokens, VPS paths |
| How to contact for licensing | Private admin / ops runbooks |

Private product code lives under private repos in the same org. Personal / lab projects are under [`Seyed-Lab-Repo`](https://github.com/Seyed-Lab-Repo), not this org.

## Products

### 1. VPN Seller

Commercial Telegram bot for **VPN sales and service management** — sold under license.

| | |
|--|--|
| **For** | VPN resellers / operators |
| **Does** | Plan sales, wallet, renewals, user + seller admin flows on Telegram |
| **Panels** | Designed for **multiple** VPN management panels / protocols (not locked to one vendor) |
| **Status** | In design / development — public listing active; full app not shipped yet |
| **Details** | [`products/vpn-seller.md`](./products/vpn-seller.md) |
| **Code repo** | Private: [`seyedtelbot/VPNSeller`](https://github.com/seyedtelbot/VPNSeller) (licensees only) |

### 2. Tattoo Scheduler

Telegram booking bot for **tattoo studios / shops**.

| | |
|--|--|
| **For** | Tattoo studios that already use Telegram with clients |
| **Does** | End-to-end booking, health/consent, deposits, reminders, studio admin |
| **Delivery** | Planned as hosted SaaS under the studio brand |
| **Status** | In design / development — coming soon |
| **Details** | [`products/tattoo-scheduler.md`](./products/tattoo-scheduler.md) |
| **Code repo** | Private: [`seyedtelbot/Tattoo-scheduling`](https://github.com/seyedtelbot/Tattoo-scheduling) (licensees / SaaS customers as agreed) |

## Shared infrastructure

Licensed products share private packages in [`TelBot-Modules`](https://github.com/seyedtelbot/TelBot-Modules) (navigation engine, core services, UX contract). That repo is **not** a standalone consumer product — it backs the bots above.

## How to get a license / demo

1. Read the product detail page for the bot you care about.
2. Contact for pricing, tiers, pre-registration, or a demo:

- Telegram: [t.me/seyedalderson](https://t.me/seyedalderson)
- Instagram: [instagram.com/seyedalderson](https://www.instagram.com/seyedalderson)
- LinkedIn: [linkedin.com/in/seyedalderson](https://www.linkedin.com/in/seyedalderson)

3. After agreement, private repository and/or hosted access is provisioned per product terms.

> Final public price lists and formal license-term URLs are not published here yet — ask via contact channels.

## Org map

| Repository | Role | Visibility |
|------------|------|------------|
| [`product-pages`](https://github.com/seyedtelbot/product-pages) | Public product intros (this repo) | Public |
| [`VPNSeller`](https://github.com/seyedtelbot/VPNSeller) | VPN sales bot | Private (license) |
| [`Tattoo-scheduling`](https://github.com/seyedtelbot/Tattoo-scheduling) | Tattoo booking bot | Private (license / SaaS) |
| [`TelBot-Modules`](https://github.com/seyedtelbot/TelBot-Modules) | Shared packages | Private |

**Hosting:** GitHub `seyedtelbot` for development · aligned GitLab group for release.

---

# 🇮🇷 فارسی

## این مخزن چیست؟

**TelBot Studio** (`seyedtelbot`) ربات‌های تلگرام **تجاری لایسنسی** می‌فروشد. این مخزن **ویترین عمومی** است: هر محصول چیست، برای کیست، چه قابلیت‌هایی برنامه‌ریزی شده، و چطور لایسنس یا دمو بگیرید.

| اینجا هست | اینجا نیست |
|-----------|------------|
| معرفی محصولات | سورس کامل اپلیکیشن |
| مخاطب و کاربرد | سکرت، توکن، مسیر VPS |
| راه ارتباط برای لایسنس | ران‌بوک خصوصی ادمین/عملیات |

کد خصوصی محصولات در مخازن خصوصی همین ارگ است. پروژه‌های شخصی/آزمایشگاهی در [`Seyed-Lab-Repo`](https://github.com/Seyed-Lab-Repo) هستند.

## محصولات

### ۱. VPN Seller

ربات تلگرام تجاری برای **فروش و مدیریت سرویس VPN** — فروش با لایسنس.

| | |
|--|--|
| **مخاطب** | فروشندگان / اپراتورهای VPN |
| **کار** | فروش پلن، کیف پول، تمدید، ربات کاربر + ادمین فروشنده روی تلگرام |
| **پنل** | طراحی‌شده برای **چند** پنل / پروتکل مدیریت VPN (قفل به یک وندور نیست) |
| **وضعیت** | طراحی / توسعه — معرفی عمومی فعال؛ اپ کامل هنوز منتشر نشده |
| **جزئیات** | [`products/vpn-seller.md`](./products/vpn-seller.md) |

### ۲. Tattoo Scheduler

ربات نوبت‌دهی تلگرام برای **استودیوهای تتو**.

| | |
|--|--|
| **مخاطب** | استودیوهایی که تلگرام کانال اصلی ارتباط با مشتری است |
| **کار** | نوبت‌دهی سرتاسری، فرم سلامت، بیعانه، یادآوری، ادمین استودیو |
| **ارائه** | برنامه‌ریزی‌شده به‌صورت SaaS میزبانی‌شده زیر برند استودیو |
| **وضعیت** | طراحی / توسعه — به‌زودی |
| **جزئیات** | [`products/tattoo-scheduler.md`](./products/tattoo-scheduler.md) |

## لایسنس / دمو

۱. صفحهٔ جزئیات محصول را بخوانید.  
۲. برای قیمت، سطوح، پیش‌ثبت‌نام یا دمو پیام بدهید:

- [تلگرام](https://t.me/seyedalderson) · [اینستاگرام](https://www.instagram.com/seyedalderson) · [لینکدین](https://www.linkedin.com/in/seyedalderson)

۳. پس از توافق، دسترسی مخزن خصوصی و/یا میزبانی طبق شرایط همان محصول فعال می‌شود.

> فهرست قیمت عمومی نهایی و URL رسمی شرایط لایسنس هنوز اینجا منتشر نشده — از کانال‌های تماس بپرسید.

---

<div align="center">

**TelBot Studio** — Licensed Telegram bots, public intros only.  
**TelBot Studio** — ربات‌های لایسنسی تلگرام؛ فقط معرفی عمومی.

</div>
