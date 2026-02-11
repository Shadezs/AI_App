# 🔮 AstroCoach — AI-Powered Personal Astrology App

> **Your birth chart. Your AI coach. Daily guidance that's actually about *you*.**

[![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen)]()
[![Stack](https://img.shields.io/badge/Stack-React%20Native%20%2B%20FastAPI-blue)]()
[![AI](https://img.shields.io/badge/AI-GPT--4o%20%2B%20Claude-purple)]()
[![Timeline](https://img.shields.io/badge/MVP%20Timeline-4--6%20Weeks-orange)]()

---

## What Is This?

AstroCoach turns a user's birth chart into a **personal AI coach** — delivering daily actions, reflections, and on-demand guidance grounded in their unique astrological blueprint. Not horoscopes. Personal growth with cosmic context.

**Core Loop:** Birth chart → Current transits → AI-generated daily reading → 3 concrete actions (DO / AVOID / TRY)

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Business Plan](#2-business-plan)
3. [Technical Architecture](#3-technical-architecture)
4. [Development Stack](#4-development-stack)
5. [AI Content Strategy](#5-ai-content-strategy)
6. [Database Schema](#6-database-schema)
7. [Implementation Guide](#7-implementation-guide)
8. [Go-to-Market Strategy](#8-go-to-market-strategy)
9. [Metrics & Validation](#9-metrics--validation)
10. [Legal & Safety](#10-legal--safety)
11. [Quick Start Checklist](#11-quick-start-checklist)

---

## 1. Product Overview

### Value Proposition

> *"Turn your birth chart into a personal AI coach — daily actions, reflections, and on-demand guidance grounded in your unique astrological blueprint. Not horoscopes. Personal growth with cosmic context."*

### Key Differentiators

| Feature | AstroCoach | Generic Horoscope Apps |
|---|---|---|
| Personalization | Full natal chart + current transits | Sun sign only |
| Content type | Actionable DO/AVOID/TRY | Vague predictions |
| Interaction | AI chat ("Ask My Chart") | Static content |
| Habit building | Streaks + journal prompts | None |

---

## 2. Business Plan

### 2.1 Target Audience

**Primary — "Self-Optimization Millennials"**
- Age 25–38, 65% female, urban, college-educated
- Already using Headspace, Notion, Flo, Co-Star
- Frustrated by vague horoscopes; willing to pay $10–20/month

**Secondary — "Spiritual Explorers"** (21–32, creative professions, deep astrology investment)

**Secondary — "Relationship Navigators"** (28–45, uses astrology for relationship insights)

### 2.2 Monetization

**Freemium Model**

| Tier | Price | Includes |
|---|---|---|
| Free | $0 | Daily reading + 3 actions, 3 chart questions/month, birth chart view |
| Premium Monthly | $12.99/mo | Unlimited questions, weekly deep-dives, early access (6am) |
| Premium Annual | $99.99/yr | All Premium features, 36% savings |

**One-Time Reports**

| Report | Price |
|---|---|
| Full Natal Chart (15-page PDF) | $9.99 |
| Year Ahead Forecast | $19.99 |
| Synastry (Compatibility) | $14.99 |
| Career Blueprint | $12.99 |

**Conversion Triggers:**
- After 3rd daily drop → "See your weekly forecast (Premium)"
- After chat quota hit → Hard paywall with trial offer
- After 7-day streak → "You're committed! Unlock advanced features"

---

## 3. Technical Architecture

```
┌─────────────────┐
│   Mobile App    │
│ (React Native)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    FastAPI      │
│    Backend      │
└────────┬────────┘
         │
   ┌─────┴─────┬──────────┬──────────┐
   ▼           ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌──────────┐
│Supabase│ │ GPT-4o │ │Kerykeion│ │RevenueCat│
│(DB+Auth)│ │Content │ │ Charts  │ │ Payments │
└────────┘ └────────┘ └────────┘ └──────────┘
```

**Philosophy:** Backend-heavy. Leverage Python expertise for the API layer; use AI-assisted code generation for the React Native frontend; pre-built component libraries handle design.

---

## 4. Development Stack

### Frontend
- **Framework:** React Native + Expo (single codebase for iOS + Android)
- **UI Library:** React Native Paper (Material Design, dark mode, accessibility)

```bash
npm install react-native-paper
npm install @react-navigation/native
npm install axios
npm install @react-native-async-storage/async-storage
npm install expo-notifications
```

### Backend
- **Framework:** FastAPI (Python)
- **Key Libraries:**

```python
# requirements.txt
fastapi==0.104.1
uvicorn==0.24.0
kerykeion==4.8.0        # Astrology calculations (Swiss Ephemeris)
openai==1.3.0           # GPT-4o
anthropic==0.7.0        # Claude (backup LLM)
supabase==2.0.0         # Database client
python-dotenv==1.0.0
pydantic==2.5.0
apscheduler==3.10.4     # Cron jobs
```

- **Hosting:** Railway.app or Render.com (deploy from GitHub in 5 min, free tier for MVP)

### Database & Auth
- **Platform:** Supabase (PostgreSQL + Auth + Storage + Edge Functions)
- **Cost:** Free → $25/month at scale

### AI Layer

| Role | Model | Use Case |
|---|---|---|
| Primary | OpenAI GPT-4o | Daily readings (~$0.02/reading) |
| Backup | Anthropic Claude 3.5 Sonnet | Weekly deep-dives, reports |
| Fallback | Cached content | If both APIs fail |

**At 1,000 users:** ~$600/month in AI costs

### Supporting Services

| Service | Purpose | Cost |
|---|---|---|
| OneSignal | Push notifications | Free up to 10k users |
| RevenueCat | Subscription management | 1% of revenue after $2.5k |
| PostHog | Analytics | Free up to 1M events/month |
| Sentry | Error tracking | Free tier |
| Cloudflare | CDN for images | Free |

### Monthly Cost Estimates

| Component | MVP (1k users) | Growth (5k users) |
|---|---|---|
| Supabase | $0–25 | $25 |
| AI (GPT-4) | $300–600 | ~$1,200 |
| Hosting | $0–10 | $20 |
| **Total** | **$300–650** | **~$1,500–2,000** |

---

## 5. AI Content Strategy

### How It Works

**You create once (1–2 hours):**
- 30–50 prompt templates for different transit types
- Interpretation lookup tables (planet/sign/aspect meanings)
- Quality control rules, safety constraints, legal copy

**AI generates daily:**
- Personalized readings (200–250 words)
- 3 actions (DO / AVOID / TRY)
- Journal prompts
- Chat responses

### Tone System

| Tone | When Used | Example |
|---|---|---|
| Reflective/Gentle | Hard transits (Saturn square, Pluto opposition) | "Today's energy asks you to slow down." |
| Balanced/Exploratory | Regular days | "You're feeling the tension between action and rest — honor both." |
| Empowering/Direct | Easy transits (Jupiter trine, Venus sextile) | "This is your cosmic permission slip to act." |

### Template Roadmap

| Phase | Templates | Coverage |
|---|---|---|
| Week 1 (MVP) | 2 | Default daily + Moon transit |
| Month 1 | 15 | All Moon, Mercury Rx, Full/New Moon |
| Month 3 | 30 | Venus, Mars, Eclipse season, Saturn/Jupiter |
| Month 6 | 50 | Rare transits, chart patterns, advanced timing |

### Interpretation Lookup Tables

```python
# app/data/interpretations.py
MOON_SIGN_MEANINGS = {
    "Aries": "Bold, impatient, initiatory, wants immediate action",
    "Taurus": "Grounded, comfort-seeking, resistant to change",
    # ... all 12 signs
}

ASPECT_MEANINGS = {
    "conjunction": "Amplification, merging, intensity",
    "square":      "Tension, friction, growth through challenge",
    "trine":       "Harmony, natural expression, ease",
    "opposition":  "Awareness through contrast, balancing",
    # ...
}
```

---

## 6. Database Schema

### Tables

| Table | Purpose |
|---|---|
| `users` | Account, birth data, subscription status, streak |
| `birth_charts` | Calculated natal chart (JSON, cached forever) |
| `daily_readings` | Pre-generated content (cached 24hr) |
| `chat_messages` | Chat history (for AI context) |
| `journal_entries` | User reflections (client-side encrypted) |
| `purchases` | One-time report purchases |
| `events` | Analytics events |

All tables use **Row-Level Security (RLS)** — users can only access their own data.

### Data We Store vs. Don't Store

✅ **Stored:** Email, birth date/time/location, timezone, subscription status, streaks, chart data, daily readings, chat history (for context), aggregated analytics

❌ **Not stored:** Payment card details, precise GPS, raw journal content, social login data beyond email

---

## 7. Implementation Guide

### 6-Week Development Timeline

```
Week 1 — Backend Foundation
  Days 1-2: FastAPI + Supabase setup, Railway deploy
  Days 3-4: /charts/calculate endpoint (Kerykeion)
  Days 5-7: Daily reading generation + caching

Week 2 — Frontend Basics
  Days 8-9: Expo setup, navigation, placeholder screens
  Days 10-12: Onboarding flow (date → time → location → goal)
  Days 13-14: Daily reading screen

Week 3 — Core Features
  Days 15-16: Chat feature + question quota
  Days 17-18: Push notifications (OneSignal)
  Days 19-21: Paywall + RevenueCat subscriptions

Week 4 — Polish + Beta Prep
  Days 22-23: Birth chart visualization
  Days 24-25: Settings, streak counter, notifications
  Days 26-28: Bug fixes, TestFlight build, recruit 20 testers

Week 5 — Beta Testing
  Days 29-31: Beta launch, Sentry monitoring, tester feedback
  Days 32-35: Fix top issues, improve onboarding if <70% complete

Week 6 — Launch
  Days 36-37: App Store submission (screenshots, descriptions)
  Days 38-40: Landing page, TikToks, Product Hunt draft
  Days 41-42: Soft launch 🚀
```

### Key Code Snippets

**Chart Calculation**
```python
from kerykeion import AstrologicalSubject

def calculate_birth_chart(birth_date, birth_time, birth_location, lat, lon):
    subject = AstrologicalSubject(
        name="User",
        year=dt.year, month=dt.month, day=dt.day,
        hour=dt.hour, minute=dt.minute,
        city=birth_location, lat=lat, lng=lon
    )
    return {
        "planets": { "sun": { "sign": subject.sun.sign, ... }, ... },
        "aspects": [ ... ],
        "ascendant": subject.first_house.sign
    }
```

**Template Selection Logic**
```python
def select_template(transits):
    if transits.get("moon_aspects"):     return "moon_transit"
    elif transits.get("mercury_retrograde"): return "mercury_retrograde"
    elif transits.get("lunar_phase") in ["full", "new"]: return "lunar_phase"
    else:                                return "default_daily"
```

**Daily Cron Job (6am UTC)**
```python
@scheduler.scheduled_job('cron', hour=6, minute=0)
async def generate_all_daily_readings():
    active_users = await db.get_active_users()
    for user in active_users:
        reading = await generate_daily_reading(user['id'], date.today())
        await send_notification(user['id'], title="Your Guidance is Ready ✨")
```

**Safety Filter**
```python
SENSITIVE_KEYWORDS = {
    "medical":   ["diagnosis", "cure", "treatment", "symptom"],
    "legal":     ["lawsuit", "sue", "legal advice"],
    "financial": ["stock", "investment", "crypto"],
    "crisis":    ["suicide", "kill myself", "self-harm"]
}

def check_for_sensitive_content(question: str) -> dict:
    for category, keywords in SENSITIVE_KEYWORDS.items():
        if any(kw in question.lower() for kw in keywords):
            return {"is_sensitive": True, "category": category,
                    "auto_response": SENSITIVE_RESPONSES[category]}
    return {"is_sensitive": False}
```

---

## 8. Go-to-Market Strategy

### 30-Day Launch Plan

| Week | Goal | Actions | Success Metric |
|---|---|---|---|
| 1 | 50–200 beta users | Reddit, Instagram/TikTok, direct invites | 50% activation, 40% D7 retention |
| 2 | Drive engagement | 7-Day Chart Challenge, daily emails, Typeform survey | 60% challenge completion |
| 3 | Fix issues + build hype | Landing page, 10 TikToks/Reels, guest posts | 500 waitlist signups |
| 4 | Public launch | App Store live, Product Hunt, $500 paid ad test, influencers | 1,000 downloads, 15% trial start |

### Retention Loops

**Daily:** 7am push → read daily drop → complete action → streak +1 → evening reminder if not opened

**Weekly:** Sunday 6pm → weekly deep-dive (Premium) → reflection prompt → mid-week check-in

**Cosmic Moment:** Major transit trigger (Full Moon, Mercury Rx) → special reading → shareable badge

### Push Notification Templates

```
"Good morning ☀️ Today's energy: [theme]. Tap to see what to do."
"You're on a 7-day streak! Keep it going 🔥"
"Full Moon tonight 🌕 Special guidance just dropped."
"Tough day? Ask your chart a question — 2 free left this month."
```

---

## 9. Metrics & Validation

### MVP Success Targets (First 60 Days)

| Metric | Target | Why It Matters |
|---|---|---|
| Activation Rate | 70% | Onboarding completion |
| D1 Retention | 50% | First impression |
| D7 Retention | 30% | Product-market fit signal |
| D30 Retention | 15% | Long-term stickiness |
| Trial Start Rate | 20% | Paywall effectiveness |
| Trial → Paid CVR | 40% | Pricing/value alignment |
| Churn Rate | <10%/mo | Subscription health |
| LTV:CAC | >3:1 | Sustainable growth |

> 💡 **Key signals:** D7 > 30% = strong PMF. Trial CVR > 40% = well-timed paywall. LTV:CAC > 3:1 = scalable.

### When to Pivot

Consider pivoting if after 3 months:
- D7 retention < 20% (product not sticky enough)
- Trial conversion < 25% after 100 trials (pricing/value mismatch)
- CAC > LTV (unsustainable)

### When to Scale

Scale when you have:
- D7 retention > 35% consistently
- Trial conversion > 40%
- LTV:CAC > 3:1
- Organic referral growth

---

## 10. Legal & Safety

### Required Disclaimers

**Onboarding Screen:**
> *"[App Name] uses your birth chart and AI to generate personalized guidance. This is for reflection and self-exploration — not a substitute for professional advice. We don't predict the future or guarantee outcomes."*

### Marketing — Do's & Don'ts

✅ **Say this:**
- "Personalized guidance based on your unique birth chart"
- "Daily actions tailored to your astrological transits"
- "Astrology-powered journaling and reflection"

❌ **Never say this:**
- "Predict your future with AI"
- "Guaranteed to improve your life"
- "Scientifically proven astrology"
- "Replaces therapy"

### Sensitive Topic Auto-Responses

| Category | Auto-Response |
|---|---|
| Medical | "I can't provide medical advice. Please consult a doctor." |
| Legal | "I can't give legal advice. Please consult a lawyer." |
| Financial | "I can't predict financial outcomes. Please consult a financial advisor." |
| Crisis | "Please reach out: **988** (Suicide & Crisis Lifeline) or text HOME to **741741**" |

---

## 11. Quick Start Checklist

### Accounts to Create
- [ ] GitHub
- [ ] Supabase
- [ ] OpenAI (GPT-4 API, ~$20 credit to start)
- [ ] Railway.app or Render.com
- [ ] OneSignal
- [ ] RevenueCat
- [ ] Apple Developer ($99/yr)
- [ ] Google Play Developer ($25 one-time)
- [ ] Sentry
- [ ] PostHog

### Local Dev Setup
```bash
# Check versions
python --version   # 3.9+
node --version     # 16+
git --version

# Install Expo CLI
npm install -g expo-cli

# Backend setup
mkdir astro-coach-api && cd astro-coach-api
python -m venv venv && source venv/bin/activate
pip install fastapi uvicorn kerykeion openai supabase python-dotenv

# Frontend setup
npx create-expo-app astro-coach --template blank
cd astro-coach
npm install react-native-paper @react-navigation/native axios
```

### Environment Variables
```bash
# .env
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
SUPABASE_URL=https://....supabase.co
SUPABASE_KEY=eyJ...
DATABASE_URL=postgresql://...
```

### Build Your First Feature: Onboarding Flow

This tests your entire stack in one shot:

1. 4 onboarding screens: **birth date → birth time → location → goal**
2. Frontend submits to `POST /auth/signup`
3. Backend calculates chart with Kerykeion
4. Chart stored in Supabase
5. Home screen fetches + displays daily reading

**Success:** You complete onboarding with your own birth data and see a personalized reading. ✅

---

### Launch Day Checklist

- [ ] App Store listing complete (screenshots, keywords, description)
- [ ] Privacy policy & Terms of Service published
- [ ] Landing page live
- [ ] Product Hunt post ready (publish 7am PT, Tuesday or Wednesday)
- [ ] 10+ TikToks/Reels prepared
- [ ] Beta users notified: "It's live — please leave a review"
- [ ] Astrology subreddits posted (with mod approval)
- [ ] Analytics dashboard open and monitoring
- [ ] Sentry error tracking active
- [ ] $500 paid ads budget staged

---

## Development Philosophy

**Ship fast, iterate faster** — MVP in 6 weeks, then 2-week cycles.

**Use AI as your pair programmer** — paste this document as context when asking Claude or GPT-4 for help.

**Measure everything from Day 1** — you can't improve what you don't track.

**Talk to users constantly** — 10 interviews > 100 assumptions.

---

## Resources

| Resource | Link |
|---|---|
| Astrology charts + education | [astro.com](https://astro.com) |
| React Native docs | [reactnative.dev/docs](https://reactnative.dev/docs) |
| FastAPI docs | [fastapi.tiangolo.com](https://fastapi.tiangolo.com) |
| Supabase docs | [supabase.com/docs](https://supabase.com/docs) |
| Kerykeion (astro library) | [github.com/g-battaglia/kerykeion](https://github.com/g-battaglia/kerykeion) |
| Indie Hackers community | [indiehackers.com](https://indiehackers.com) |

---

*Last updated: February 11, 2026 · Built for solo founders and small teams · Questions? Use this document as context when asking your AI assistant for help.*
