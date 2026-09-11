# 📢 Meta Ads — Complete Technical Notes (Zero to Expert)

> **What this covers**: Everything technical about running Meta (Facebook + Instagram) ads — from how the ad system works internally to Pixel tracking, Conversions API, campaign architecture, audience targeting, bidding algorithms, creative specs, analytics, and troubleshooting.
>
> **Who this is for**: Developers, marketers, and founders who want to truly understand Meta Ads — not just click buttons, but know WHY things work.

---

## 📑 Table of Contents

1. [Chapter 1 — How Meta Ads Actually Work (The System)](#chapter-1)
2. [Chapter 2 — Account Architecture: Business Manager, Ad Accounts, Pages](#chapter-2)
3. [Chapter 3 — Campaign Structure: The 3-Level Hierarchy](#chapter-3)
4. [Chapter 4 — Campaign Objectives (What Are You Optimizing For?)](#chapter-4)
5. [Chapter 5 — Audience Targeting (The Real Power of Meta)](#chapter-5)
6. [Chapter 6 — Ad Placements (Where Your Ads Show Up)](#chapter-6)
7. [Chapter 7 — Ad Formats & Creative Specs](#chapter-7)
8. [Chapter 8 — Meta Pixel (Technical Deep Dive)](#chapter-8)
9. [Chapter 9 — Conversions API (CAPI) — Server-Side Tracking](#chapter-9)
10. [Chapter 10 — Custom Conversions & Standard Events](#chapter-10)
11. [Chapter 11 — Bidding, Budget & Delivery System](#chapter-11)
12. [Chapter 12 — Ad Auction: How Meta Decides Which Ad Wins](#chapter-12)
13. [Chapter 13 — Attribution & Reporting Windows](#chapter-13)
14. [Chapter 14 — A/B Testing & CBO vs ABO](#chapter-14)
15. [Chapter 15 — Retargeting & Funnel Strategy](#chapter-15)
16. [Chapter 16 — Lookalike Audiences (Technical Mechanics)](#chapter-16)
17. [Chapter 17 — Ad Policies, Rejections & Account Bans](#chapter-17)
18. [Chapter 18 — Scaling Strategies (Technical)](#chapter-18)
19. [Chapter 19 — Key Metrics & What They Mean](#chapter-19)
20. [Chapter 20 — Meta Ads API (For Developers)](#chapter-20)
21. [Chapter 21 — iOS 14+ / ATT Impact & Privacy Changes](#chapter-21)
22. [Chapter 22 — Troubleshooting Common Problems](#chapter-22)
23. [Chapter 23 — Complete Glossary](#chapter-23)

---

<a id="chapter-1"></a>

## Chapter 1 — How Meta Ads Actually Work (The System)

### 1.1 The Big Picture

Meta owns **Facebook**, **Instagram**, **Messenger**, and **WhatsApp**. When you "run Meta Ads," you're buying ad placements across all these platforms through a single system called **Meta Ads Manager** (`adsmanager.facebook.com`).

```
You (Advertiser)
    │
    ▼
┌─────────────────────────────────────────────────┐
│              META ADS MANAGER                    │
│  (Single dashboard to manage everything)         │
│                                                  │
│  Campaign → Ad Set → Ad                          │
│                                                  │
│  Your ads are shown across:                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ Facebook │ │Instagram │ │Messenger │         │
│  │  Feed    │ │  Stories │ │  Inbox   │         │
│  │  Reels   │ │  Reels   │ │          │         │
│  │  Stories │ │  Feed    │ │          │         │
│  │  Right   │ │ Explore  │ │          │         │
│  │  Column  │ │          │ │          │         │
│  └──────────┘ └──────────┘ └──────────┘         │
│  ┌──────────┐ ┌─────────────────────┐           │
│  │ WhatsApp │ │ Audience Network    │           │
│  │  (Click  │ │ (3rd party apps &   │           │
│  │  to msg) │ │  websites)          │           │
│  └──────────┘ └─────────────────────┘           │
└─────────────────────────────────────────────────┘
```

### 1.2 How Meta Makes Money

Meta's business model is simple: **You pay Meta to show your content to specific people.**

- Meta collects massive amounts of user data (behavior, interests, demographics, device info, browsing activity).
- You define WHO you want to reach and WHAT action you want them to take.
- Meta's algorithm finds those people and shows them your ad.
- You pay based on **impressions** (CPM), **clicks** (CPC), or **actions** (CPA).

### 1.3 The Ad Delivery System (Simplified)

```
1. You create a Campaign (objective: sales, leads, traffic, etc.)
2. You define an Audience (age, location, interests, behaviors)
3. You set a Budget ($50/day) and Bid Strategy (lowest cost, bid cap, etc.)
4. You upload Creative (image/video + copy + CTA)
5. Meta enters your ad into an AUCTION every time a user opens Facebook/Instagram
6. Meta's ML model predicts: "Will THIS user take the action the advertiser wants?"
7. If your ad wins the auction → it's shown to that user
8. Meta charges you based on the outcome
```

> **Key insight**: You're not paying a fixed price. Every single impression is an individual auction. Meta runs **billions of auctions per day**.

---

<a id="chapter-2"></a>

## Chapter 2 — Account Architecture

### 2.1 The Hierarchy

```
Meta Business Suite / Business Manager
    │
    ├── Business Portfolio (Your Company)
    │       │
    │       ├── Ad Account(s)          ← Where campaigns live
    │       ├── Facebook Page(s)       ← Required to run ads
    │       ├── Instagram Account(s)   ← Optional but recommended
    │       ├── Meta Pixel(s)          ← Tracking code for your website
    │       ├── Conversions API        ← Server-side tracking
    │       ├── Product Catalogs       ← For e-commerce/dynamic ads
    │       ├── Custom Audiences       ← Retargeting lists
    │       └── People & Permissions   ← Team access control
    │
    └── Another Business Portfolio...
```

### 2.2 Business Manager vs Personal Account

| Feature | Personal Ad Account | Business Manager |
|---|---|---|
| Ad Account Limit | 1 | Up to 10+ (can request more) |
| Team Access | Only you | Multiple people with role-based access |
| Pixel Management | Basic | Full control, multiple pixels |
| Payment Methods | Limited | Multiple, backup methods |
| API Access | No | Yes (Marketing API) |
| **Recommendation** | Never use for serious advertising | **Always use this** |

### 2.3 Setting Up Business Manager

1. Go to **[business.facebook.com](https://business.facebook.com)**
2. Click **Create Account**
3. Enter: Business Name, Your Name, Business Email
4. Add your **Facebook Page** (or create one)
5. Create or claim an **Ad Account**
6. Add **Payment Method** (credit card, debit card, PayPal, or UPI in India)
7. Connect your **Instagram Account** (Settings → Instagram Accounts → Add)
8. Set up **Meta Pixel** (Events Manager → Connect Data Sources → Web → Meta Pixel)

### 2.4 Key Access Roles

| Role | Can Manage Ads | Can See Billing | Can Manage Settings |
|---|---|---|---|
| Admin | ✅ | ✅ | ✅ |
| Advertiser | ✅ | ❌ | ❌ |
| Analyst | ❌ (view only) | ❌ | ❌ |

---

<a id="chapter-3"></a>

## Chapter 3 — Campaign Structure: The 3-Level Hierarchy

This is the most important concept to understand. Every ad you run follows this structure:

```
CAMPAIGN (Level 1)
│   • Objective: What do you want? (Sales, Leads, Traffic, Awareness)
│   • Special Ad Categories (Housing, Credit, Employment, Politics)
│   • Campaign Budget Optimization (CBO) toggle
│
├── AD SET (Level 2)
│   │   • Audience: WHO sees the ad (targeting)
│   │   • Placements: WHERE the ad appears (Feed, Stories, Reels)
│   │   • Budget & Schedule: HOW MUCH and WHEN
│   │   • Optimization & Delivery: WHAT action to optimize for
│   │   • Bid Strategy: HOW to bid in auctions
│   │
│   ├── AD (Level 3)
│   │       • Creative: The actual image/video/carousel
│   │       • Primary Text (caption)
│   │       • Headline
│   │       • Description
│   │       • Call-to-Action button (Shop Now, Learn More, Sign Up)
│   │       • Destination URL
│   │
│   └── AD (another variation)
│           • Different image, same audience
│
└── AD SET (different audience)
    │
    ├── AD
    └── AD
```

### Why 3 Levels?

- **Campaign** = Your goal (ONE objective per campaign)
- **Ad Set** = Your targeting + budget (test different audiences)
- **Ad** = Your creative (test different images/videos/copy)

> **Analogy**: Think of it like a restaurant:
> - **Campaign** = "We want more dine-in customers" (the goal)
> - **Ad Set** = "Target office workers within 5km during lunch hours" (the audience)
> - **Ad** = "A photo of our lunch special with 'Get 20% off today'" (the creative)

---

<a id="chapter-4"></a>

## Chapter 4 — Campaign Objectives

When you create a campaign, you choose an **objective** — this tells Meta's algorithm what outcome to optimize for.

### 4.1 The 6 Objectives (Current as of 2025+)

| Objective | Goal | Best For | You Pay For |
|---|---|---|---|
| **Awareness** | Maximum reach & impressions | Brand launches, announcements | Impressions (CPM) |
| **Traffic** | Drive clicks to website/app | Blog posts, landing pages | Link Clicks (CPC) |
| **Engagement** | Likes, comments, shares, follows | Growing social proof, page growth | Engagements |
| **Leads** | Collect contact info (forms) | Service businesses, B2B, courses | Leads submitted |
| **App Promotion** | App installs & in-app events | Mobile apps | App Installs |
| **Sales** | Purchase, Add to Cart, Checkout | E-commerce, online stores | Conversions (purchase events) |

### 4.2 Which Objective Should You Choose?

```
Want people to BUY something?        → Sales
Want people to fill a form?          → Leads
Want people to visit your website?   → Traffic
Want people to know your brand?      → Awareness
Want people to install your app?     → App Promotion
Want more likes/comments/followers?  → Engagement
```

### 4.3 The Most Important Concept: Optimization Event

Inside each Ad Set, you choose an **Optimization Event** — the specific action you want:

| Objective | Optimization Events Available |
|---|---|
| Sales | Purchase, Add to Cart, Initiate Checkout, View Content |
| Leads | Lead (instant form), Calls, Messaging conversations |
| Traffic | Link Clicks, Landing Page Views |

> **Critical**: If you choose "Sales" objective with "Purchase" optimization, Meta will show your ad to people most likely to **buy** — not just click. This is why objective selection is crucial. Meta's ML model behaves completely differently based on what you optimize for.

---

<a id="chapter-5"></a>

## Chapter 5 — Audience Targeting (The Real Power of Meta)

### 5.1 Three Types of Audiences

#### 1. Core Audiences (Interest/Demographic Targeting)

You manually define who sees your ad:

| Targeting Dimension | Examples |
|---|---|
| **Location** | Country, State, City, Radius (1–80 km around a pin) |
| **Age** | 13–65+ (can set any range) |
| **Gender** | All, Men, Women |
| **Languages** | English, Hindi, Spanish, etc. |
| **Detailed Targeting** | |
| → Interests | "Online Shopping", "Fitness", "JavaScript", "Startups" |
| → Behaviors | "Engaged Shoppers", "Frequent Travelers", "Small Business Owners" |
| → Demographics | "College Graduate", "Parents", "Anniversary within 30 days" |
| **Connections** | People who like your Page, friends of people who like your Page |

**Example Core Audience**:
```
Location:   India (Mumbai, Delhi, Bengaluru)
Age:        22–35
Gender:     All
Interests:  "Online Shopping" AND "Fashion"
Behaviors:  "Engaged Shoppers"
Exclude:    People who already purchased (Custom Audience)
```

#### 2. Custom Audiences (Retargeting — YOUR Data)

Target people who already interacted with you:

| Source | What It Targets | Use Case |
|---|---|---|
| **Website Traffic** (Pixel) | People who visited your site in last 1–180 days | Retarget visitors who didn't buy |
| **Customer List** | Upload CSV of emails/phone numbers | Target existing customers |
| **App Activity** | People who used your app | Re-engage inactive users |
| **Video Viewers** | People who watched 25%, 50%, 75%, 95% of your video | Warm audience for conversion ads |
| **Instagram/Facebook Engagement** | People who liked, commented, saved, or visited your profile | Retarget engaged followers |
| **Lead Form** | People who opened/submitted your lead form | Follow up with leads |

**Example**: Create a Custom Audience of people who visited your product page in the last 30 days but did NOT purchase → show them a discount ad.

#### 3. Lookalike Audiences (Meta Finds Similar People)

Meta analyzes your source audience (e.g., your best customers) and finds NEW people with similar characteristics:

```
Your Source: 1,000 customers who purchased
    │
    ▼
Meta's Algorithm analyzes:
    - Demographics, Interests, Online behavior
    - Purchase patterns, Device usage
    - Content engagement, App usage
    │
    ▼
Lookalike Audience: 1–10% of country population
    - 1% = Most similar (smallest, highest quality)
    - 5% = Broader reach, slightly less similar
    - 10% = Very broad, lowest similarity
```

> **In India (~500M Facebook users)**: 1% Lookalike = ~5 million people. 5% = ~25 million people.

### 5.2 Audience Size Guidelines

| Audience Size | Quality | Use Case |
|---|---|---|
| < 100,000 | Too small — ad delivery will struggle | Avoid unless retargeting |
| 100K – 500K | Good for retargeting campaigns | Warm audiences |
| 500K – 2M | Ideal sweet spot | Core + Lookalike |
| 2M – 10M | Good for scaling | Broad Lookalike |
| 10M+ | Very broad | Awareness campaigns |

### 5.3 Advantage+ Audience (Meta's AI Targeting)

Meta now offers **Advantage+ Audience** where you provide suggestions (interests, demographics), but Meta's AI decides the final targeting. It uses machine learning to find the best converters.

> **When to use**: When you have the Pixel installed with 50+ conversions/week. Meta's AI can outperform manual targeting when it has enough data.

---

<a id="chapter-6"></a>

## Chapter 6 — Ad Placements

### 6.1 Where Your Ads Can Appear

| Platform | Placement | Format |
|---|---|---|
| **Facebook** | Feed | Image, Video, Carousel |
| | Right Column (Desktop) | Image |
| | Stories | Vertical Video/Image |
| | Reels | Short Vertical Video |
| | In-Stream Video | Mid-roll video ads |
| | Marketplace | Image, Video |
| | Search Results | Image |
| **Instagram** | Feed | Image, Video, Carousel |
| | Stories | Vertical Video/Image |
| | Reels | Short Vertical Video |
| | Explore | Image, Video |
| | Shop | Product images |
| **Messenger** | Inbox | Image |
| | Stories | Vertical |
| **Audience Network** | Banner, Interstitial, Native, Rewarded Video | Various |
| **WhatsApp** | Click-to-WhatsApp (not shown IN WhatsApp) | Button on FB/IG ad |

### 6.2 Advantage+ Placements vs Manual

| Option | What It Does | Recommendation |
|---|---|---|
| **Advantage+ (Auto)** | Meta distributes budget across ALL placements | ✅ Recommended for most campaigns |
| **Manual** | You select specific placements | Use when creative is format-specific |

> **Pro Tip**: Let Meta auto-place unless you have a strong reason not to. The algorithm optimizes spend across placements in real-time. If Instagram Reels is performing better than Facebook Feed, Meta shifts budget automatically.

---

<a id="chapter-7"></a>

## Chapter 7 — Ad Formats & Creative Specs

### 7.1 Ad Formats

| Format | Description | Best For |
|---|---|---|
| **Single Image** | One static image with text | Simple offers, announcements |
| **Single Video** | One video (up to 240 min) | Storytelling, demos, testimonials |
| **Carousel** | 2–10 swipeable images/videos | Multiple products, step-by-step |
| **Collection** | Cover image/video + product grid | E-commerce (mobile only) |
| **Instant Experience** | Full-screen mobile landing page | Immersive brand experience |
| **Dynamic Ads** | Auto-generated from product catalog | Retargeting with exact products viewed |

### 7.2 Creative Specifications

#### Image Ads
| Spec | Feed | Stories / Reels |
|---|---|---|
| **Aspect Ratio** | 1:1 (square) or 4:5 | 9:16 (full vertical) |
| **Resolution** | 1080 × 1080 or 1080 × 1350 | 1080 × 1920 |
| **File Type** | JPG or PNG | JPG or PNG |
| **Max File Size** | 30 MB | 30 MB |
| **Text on Image** | < 20% of image area (recommendation, not enforced but affects delivery) |

#### Video Ads
| Spec | Feed | Stories / Reels |
|---|---|---|
| **Aspect Ratio** | 1:1, 4:5, or 16:9 | 9:16 |
| **Resolution** | 1080 × 1080 minimum | 1080 × 1920 |
| **Duration** | 1 sec – 240 min (15–60 sec recommended) | 1–60 sec (15 sec ideal) |
| **File Type** | MP4 or MOV | MP4 or MOV |
| **Max File Size** | 4 GB | 4 GB |
| **Captions** | Always add! 85% watch without sound | Always add |

### 7.3 Ad Copy Specs

| Element | Character Limit | Recommendation |
|---|---|---|
| **Primary Text** | 125 chars visible (up to 63,206 total) | Hook in first line, keep under 125 for mobile |
| **Headline** | 27 chars visible (up to 255) | Clear value proposition |
| **Description** | 27 chars visible (up to 30) | Supporting detail |
| **CTA Button** | Pre-set options | Shop Now, Learn More, Sign Up, Book Now, Download, Get Offer |

### 7.4 Ad Copy Formula (Proven Framework)

```
Hook (Line 1):     Grab attention — question, bold claim, or pain point
    ↓
Problem (Line 2-3): Describe the pain the reader feels
    ↓
Solution (Line 4-5): Introduce your product/service as the answer
    ↓
Proof (Line 6-7):   Social proof — reviews, numbers, testimonials
    ↓
CTA (Last line):    Tell them exactly what to do next
```

**Example**:
```
🔥 Still losing customers because your website loads in 5+ seconds?

Most visitors leave if a page takes more than 3 seconds to load.
That's money walking out the door every single day.

Our speed optimization service guarantees sub-2-second load times.
✅ 500+ stores optimized | ⭐ 4.9/5 rating | 💰 Avg 40% revenue increase

👉 Book a free audit today — link in bio
```

---

<a id="chapter-8"></a>

## Chapter 8 — Meta Pixel (Technical Deep Dive)

### 8.1 What is the Meta Pixel?

The Meta Pixel is a **JavaScript snippet** you place on your website that:
1. **Tracks visitors** who came from your ads (and organic too)
2. **Fires events** when users take actions (view product, add to cart, purchase)
3. **Feeds data back** to Meta's algorithm so it can optimize delivery
4. **Builds audiences** for retargeting (Custom Audiences)
5. **Measures conversions** and calculates ROAS (Return on Ad Spend)

> **Without Pixel**: Meta is blind. It can drive clicks but has no idea if those clicks led to purchases. You're wasting money.
>
> **With Pixel**: Meta knows exactly which users buy, and finds MORE people like them.

### 8.2 Installing the Pixel

#### The Base Pixel Code (Goes on EVERY page)

```html
<!-- Meta Pixel Code -->
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');

  fbq('init', 'YOUR_PIXEL_ID');    // Replace with your actual Pixel ID
  fbq('track', 'PageView');         // Fires on every page load
</script>
<noscript>
  <img height="1" width="1" style="display:none"
       src="https://www.facebook.com/tr?id=YOUR_PIXEL_ID&ev=PageView&noscript=1"/>
</noscript>
<!-- End Meta Pixel Code -->
```

> **Where to find your Pixel ID**: Events Manager → Data Sources → Your Pixel → Settings → Pixel ID (a 15-16 digit number like `1234567890123456`)

#### For React / Next.js:

```jsx
// pages/_app.js or layout.js
import Script from 'next/script';

export default function App({ Component, pageProps }) {
  return (
    <>
      <Script id="facebook-pixel" strategy="afterInteractive">
        {`
          !function(f,b,e,v,n,t,s)
          {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
          n.callMethod.apply(n,arguments):n.queue.push(arguments)};
          if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
          n.queue=[];t=b.createElement(e);t.async=!0;
          t.src=v;s=b.getElementsByTagName(e)[0];
          s.parentNode.insertBefore(t,s)}(window, document,'script',
          'https://connect.facebook.net/en_US/fbevents.js');
          fbq('init', '${process.env.NEXT_PUBLIC_FB_PIXEL_ID}');
          fbq('track', 'PageView');
        `}
      </Script>
      <Component {...pageProps} />
    </>
  );
}
```

### 8.3 Standard Events (Pre-Defined by Meta)

These are the events Meta recognizes natively. Use them whenever possible — Meta's algorithm is specifically trained on these:

| Event Name | When to Fire | Code |
|---|---|---|
| `PageView` | Every page load (auto from base pixel) | `fbq('track', 'PageView');` |
| `ViewContent` | User views a product/content page | `fbq('track', 'ViewContent', {content_name: 'iPhone 15', content_ids: ['prod_001'], content_type: 'product', value: 999.00, currency: 'USD'});` |
| `AddToCart` | User adds item to cart | `fbq('track', 'AddToCart', {content_ids: ['prod_001'], content_type: 'product', value: 999.00, currency: 'USD'});` |
| `InitiateCheckout` | User starts checkout | `fbq('track', 'InitiateCheckout', {value: 1248.00, currency: 'USD', num_items: 2});` |
| `AddPaymentInfo` | User adds payment info | `fbq('track', 'AddPaymentInfo', {value: 1248.00, currency: 'USD'});` |
| `Purchase` | User completes purchase | `fbq('track', 'Purchase', {value: 1248.00, currency: 'USD', content_ids: ['prod_001', 'prod_007'], content_type: 'product'});` |
| `Lead` | User submits a lead form | `fbq('track', 'Lead', {value: 0, currency: 'USD'});` |
| `CompleteRegistration` | User creates an account | `fbq('track', 'CompleteRegistration', {value: 0, currency: 'USD'});` |
| `Search` | User searches on your site | `fbq('track', 'Search', {search_string: 'laptop', content_category: 'Electronics'});` |
| `Subscribe` | User subscribes to service | `fbq('track', 'Subscribe', {value: 9.99, currency: 'USD', predicted_ltv: 119.88});` |

### 8.4 Custom Events

For tracking anything NOT in the standard list:

```javascript
// Custom event for a quiz completion
fbq('trackCustom', 'QuizCompleted', {
  quiz_name: 'Skin Type Quiz',
  result: 'Oily Skin',
  score: 85
});

// Custom event for a video milestone
fbq('trackCustom', 'VideoWatched75Percent', {
  video_title: 'Product Demo',
  duration: 120
});
```

### 8.5 Verifying Pixel is Working

1. **Meta Pixel Helper** (Chrome Extension): Install from Chrome Web Store → visit your site → the extension icon shows green/red with events detected.
2. **Events Manager → Test Events**: Enter your website URL → perform actions → see events fire in real-time.
3. **Browser DevTools**: Network tab → filter `facebook.com/tr` → see pixel requests.

---

<a id="chapter-9"></a>

## Chapter 9 — Conversions API (CAPI) — Server-Side Tracking

### 9.1 Why CAPI Exists

The browser Pixel has problems:
- **Ad Blockers** block `fbevents.js` → you lose 20–40% of events
- **iOS 14+ ATT** limits browser tracking → you lose iPhone conversions
- **Cookie restrictions** in browsers are getting stricter every year

**CAPI sends events directly from your SERVER to Meta** — ad blockers and iOS restrictions can't stop it.

```
Browser Pixel (Client-Side):
  User's Browser  ──►  facebook.com/tr  (can be blocked!)

Conversions API (Server-Side):
  Your Server  ──►  graph.facebook.com  (CANNOT be blocked!)
```

### 9.2 The Ideal Setup: Pixel + CAPI Together (Redundant Tracking)

```
User visits your site
        │
        ├──► Browser Pixel fires "Purchase" event ──► Meta (client-side)
        │
        └──► Your backend fires "Purchase" event ──► Meta (server-side via CAPI)
        
Meta deduplicates using event_id (same event sent twice = counted once)
```

### 9.3 CAPI Implementation (Node.js Example)

```javascript
const axios = require('axios');

async function sendConversionEvent(eventData) {
  const PIXEL_ID = 'YOUR_PIXEL_ID';
  const ACCESS_TOKEN = 'YOUR_CONVERSIONS_API_TOKEN';
  
  const url = `https://graph.facebook.com/v20.0/${PIXEL_ID}/events`;
  
  const payload = {
    data: [
      {
        event_name: 'Purchase',
        event_time: Math.floor(Date.now() / 1000),  // Unix timestamp
        event_id: eventData.order_id,                 // For deduplication with Pixel
        action_source: 'website',
        event_source_url: eventData.page_url,
        user_data: {
          em: [hashSHA256(eventData.email)],          // Hashed email (SHA-256)
          ph: [hashSHA256(eventData.phone)],          // Hashed phone
          fn: [hashSHA256(eventData.firstName)],      // Hashed first name
          ln: [hashSHA256(eventData.lastName)],       // Hashed last name
          ct: [hashSHA256(eventData.city)],            // Hashed city
          st: [hashSHA256(eventData.state)],           // Hashed state
          zp: [hashSHA256(eventData.zip)],             // Hashed zip
          country: [hashSHA256(eventData.country)],    // Hashed country code
          client_ip_address: eventData.ip,
          client_user_agent: eventData.userAgent,
          fbc: eventData.fbc,                          // Facebook click ID (from _fbc cookie)
          fbp: eventData.fbp,                          // Facebook browser ID (from _fbp cookie)
        },
        custom_data: {
          value: eventData.amount,
          currency: 'INR',
          content_ids: eventData.productIds,
          content_type: 'product',
          num_items: eventData.itemCount,
          order_id: eventData.order_id,
        }
      }
    ],
    access_token: ACCESS_TOKEN,
  };

  try {
    const response = await axios.post(url, payload);
    console.log('CAPI Event Sent:', response.data);
  } catch (error) {
    console.error('CAPI Error:', error.response?.data);
  }
}

// SHA-256 hashing function
const crypto = require('crypto');
function hashSHA256(value) {
  if (!value) return '';
  return crypto.createHash('sha256')
    .update(value.trim().toLowerCase())
    .digest('hex');
}
```

### 9.4 Event Match Quality (EMQ)

Meta rates how well it can match your CAPI events to Facebook users on a scale of 1–10:

| Score | Meaning | Action |
|---|---|---|
| 1–3 | Poor matching | Send more user parameters (email, phone, name) |
| 4–6 | Fair | Add IP address, user agent, fbc/fbp cookies |
| 7–8 | Good | You're doing well |
| 9–10 | Excellent | Maximum optimization power |

> **Always send**: email, phone, fbc cookie, fbp cookie, IP address, and user agent. The more matching parameters, the better Meta can attribute conversions.

---

<a id="chapter-10"></a>

## Chapter 10 — Custom Conversions & Standard Events

### 10.1 Custom Conversions (URL-Based, No Code Needed)

Instead of adding code, you can create conversions based on URL rules:

```
Thank You Page URL contains "/order-confirmation"
    → Count this as a "Purchase" conversion

URL equals "https://mysite.com/lead-submitted"
    → Count this as a "Lead" conversion
```

**Setup**: Events Manager → Custom Conversions → Create → Define URL rule → Assign Category (Purchase, Lead, etc.)

### 10.2 Standard Events vs Custom Conversions vs Custom Events

| Type | Setup | Algorithm Benefit | Use When |
|---|---|---|---|
| **Standard Events** | Code (`fbq('track','Purchase')`) | ✅ Maximum (Meta's ML is trained on these) | Always prefer this |
| **Custom Conversions** | URL rule (no code) | ✅ Good (mapped to standard category) | Can't add code to the site |
| **Custom Events** | Code (`fbq('trackCustom','MyEvent')`) | ⚠️ Limited (Meta doesn't natively understand) | Tracking non-standard actions |

---

<a id="chapter-11"></a>

## Chapter 11 — Bidding, Budget & Delivery System

### 11.1 Budget Types

| Type | How It Works | Use Case |
|---|---|---|
| **Daily Budget** | Meta spends ~this amount per day (can go up to 25% over on high-opportunity days, balances over the week) | Most campaigns |
| **Lifetime Budget** | Meta spends this total over the campaign duration, pacing automatically | Fixed-duration campaigns (event promotions) |

### 11.2 Bid Strategies

| Strategy | How It Bids | Risk | Best For |
|---|---|---|---|
| **Lowest Cost** (default) | Meta bids whatever needed to get most results at lowest cost | CPA can spike during competition | Starting out, testing |
| **Cost Per Result Goal** | Meta targets your specified CPA (e.g., "I want leads at ₹50 each") | May underdeliver if goal is too low | When you know your target CPA |
| **Bid Cap** | You set the maximum bid per auction (e.g., "never bid more than ₹30") | Severely limits delivery if cap is too low | Strict budget control |
| **ROAS Goal** | Meta targets a minimum return on ad spend (e.g., 4x ROAS) | Needs 50+ purchases/week to work | Established e-commerce |

### 11.3 The Learning Phase

When a new ad set launches, Meta enters a **Learning Phase**:

```
New Ad Set Created
        │
        ▼
┌─────────────────────────────┐
│     LEARNING PHASE          │
│  (~50 optimization events   │
│   needed to exit)           │
│                             │
│  • Performance is unstable  │
│  • CPA is higher than usual │
│  • DON'T make changes here! │
│                             │
│  Typically takes 3–7 days   │
└─────────────┬───────────────┘
              │
              ▼ (After ~50 events)
┌─────────────────────────────┐
│     ACTIVE (Optimized)      │
│  • Algorithm has learned    │
│  • Performance stabilizes   │
│  • CPA settles down         │
└─────────────────────────────┘
```

> **Critical Rule**: Do NOT make significant changes during Learning Phase (budget changes > 20%, audience changes, creative changes). Each change RESETS the learning phase!

---

<a id="chapter-12"></a>

## Chapter 12 — Ad Auction: How Meta Decides Which Ad Wins

Every time a user opens Facebook/Instagram, Meta runs an auction among all eligible ads:

### 12.1 The Auction Formula

```
Total Value = (Advertiser Bid) × (Estimated Action Rate) + (Ad Quality Score)
```

| Component | What It Means |
|---|---|
| **Advertiser Bid** | How much you're willing to pay (your bid strategy) |
| **Estimated Action Rate** | Meta's ML prediction: "How likely is THIS user to take the desired action?" |
| **Ad Quality Score** | How good is your ad? Based on: engagement, feedback, relevance, post-click experience |

The ad with the **highest Total Value wins** the auction and is shown to the user.

### 12.2 What This Means for You

- **You don't need the highest budget to win.** A $5/day campaign with amazing creative and high relevance can beat a $500/day campaign with poor creative.
- **Creative quality directly impacts cost.** Better ads → higher quality score → lower CPM → more reach for the same budget.
- **Relevance is everything.** Show the right ad to the right person.

### 12.3 Ad Relevance Diagnostics (Replacing the old Relevance Score)

| Metric | What It Measures | Rating |
|---|---|---|
| **Quality Ranking** | Perceived quality compared to competitors | Above Average, Average, Below Average |
| **Engagement Rate Ranking** | Expected engagement rate vs competitors | Above Average, Average, Below Average |
| **Conversion Rate Ranking** | Expected conversion rate vs competitors | Above Average, Average, Below Average |

Check these in Ads Manager → Columns → Customize → add the three ranking metrics.

---

<a id="chapter-13"></a>

## Chapter 13 — Attribution & Reporting Windows

### 13.1 What is Attribution?

Attribution = **giving credit for a conversion to a specific ad.**

If a user sees your ad on Monday, clicks it, then buys on Wednesday — which ad gets credit? That depends on your **attribution window**.

### 13.2 Attribution Settings

| Window | Meaning |
|---|---|
| **1-day click** | Conversion happened within 1 day of clicking the ad |
| **7-day click** (default) | Conversion happened within 7 days of clicking |
| **1-day view** | Conversion happened within 1 day of SEEING the ad (no click needed) |
| **7-day click, 1-day view** | Default: credit if clicked within 7 days OR viewed within 1 day |

### 13.3 Post-iOS 14 Attribution Reality

| Before iOS 14 | After iOS 14 |
|---|---|
| 28-day click, 28-day view | Max 7-day click, 1-day view |
| Full user-level data | Aggregated, delayed data |
| Real-time reporting | Up to 72-hour delay for some events |
| Unlimited conversion events | Max 8 prioritized events per domain |

---

<a id="chapter-14"></a>

## Chapter 14 — A/B Testing & CBO vs ABO

### 14.1 A/B Testing

**What to test** (one variable at a time):

| Variable | How to Test |
|---|---|
| **Creative** | Same audience, same budget → different images/videos |
| **Copy** | Same creative, same audience → different text |
| **Audience** | Same creative, same budget → different targeting |
| **Placement** | Same everything → Feed vs Stories vs Reels |

**How to run A/B tests in Meta**:
- Method 1: Multiple ads within the same ad set (Meta auto-distributes)
- Method 2: A/B Test tool (Experiments section in Ads Manager)
- Method 3: Duplicate ad set, change one variable

### 14.2 CBO vs ABO

| Feature | CBO (Campaign Budget Optimization) | ABO (Ad Set Budget Optimization) |
|---|---|---|
| **Budget set at** | Campaign level | Ad Set level |
| **Distribution** | Meta distributes across ad sets automatically | You control each ad set's budget |
| **Best for** | Scaling, letting Meta optimize | Testing, when you want equal spend per audience |
| **Control** | Less control per audience | Full control |

**When to use CBO**: You have 3–5 proven ad sets and want Meta to find the winner.
**When to use ABO**: You're testing new audiences and want equal budget distribution.

---

<a id="chapter-15"></a>

## Chapter 15 — Retargeting & Funnel Strategy

### 15.1 The 3-Stage Funnel

```
STAGE 1: TOP OF FUNNEL (TOFU) — Cold Audience
├── Objective: Awareness or Traffic
├── Audience: Interests, Lookalikes, Broad targeting
├── Creative: Educational content, brand story, problem awareness
├── Goal: Get people to your site / watch your video
│
▼
STAGE 2: MIDDLE OF FUNNEL (MOFU) — Warm Audience
├── Objective: Traffic or Engagement
├── Audience: Website visitors (30 days), Video viewers (75%),
│             Instagram engagers, Page engagers
├── Creative: Product demos, testimonials, comparisons, reviews
├── Goal: Build trust and consideration
│
▼
STAGE 3: BOTTOM OF FUNNEL (BOFU) — Hot Audience
├── Objective: Sales or Leads
├── Audience: Add to Cart (7 days), Checkout initiated (7 days),
│             Past purchasers (upsell), Lead form openers
├── Creative: Urgency, discounts, limited-time offers, social proof
├── Goal: Convert to purchase / lead
```

### 15.2 Retargeting Windows

| Audience | Window | Why |
|---|---|---|
| All Website Visitors | 30 days | General retargeting |
| Product Page Viewers | 14 days | High intent, still deciding |
| Add to Cart (no purchase) | 7 days | Highest intent — they wanted it |
| Past Purchasers | 60-180 days | Upsell, cross-sell, repeat purchase |
| Video Viewers (75%+) | 30 days | Engaged but haven't visited site |

---

<a id="chapter-16"></a>

## Chapter 16 — Lookalike Audiences (Technical Mechanics)

### 16.1 How Meta Builds Lookalikes

1. You provide a **Source Audience** (minimum 100 people, 1000+ recommended)
2. Meta's ML analyzes thousands of signals about these people
3. Meta finds the top 1–10% of the target country's population that is most similar

### 16.2 Best Source Audiences for Lookalikes

| Source (Ranked Best → Worst) | Why |
|---|---|
| **Purchasers** (Customer List or Pixel) | Highest quality — find people like your actual buyers |
| **High-Value Purchasers** (top 25% by spend) | Even better — find big spenders |
| **Add to Cart** | Strong purchase intent |
| **Leads** (form submissions) | People who showed interest |
| **Website Visitors** (top 25% by time on site) | Engaged visitors |
| **Page/Profile Engagers** | Low quality — engagement ≠ purchase intent |

### 16.3 Lookalike Size Guide

| Size | Audience | Quality | Best For |
|---|---|---|---|
| 1% | ~5M (in India) | Highest quality | Initial testing, BOFU |
| 2-3% | 10-15M | Good balance | Main scaling audience |
| 5% | ~25M | Broader | Large-scale awareness |
| 10% | ~50M | Very broad | Only for massive budgets |

---

<a id="chapter-17"></a>

## Chapter 17 — Ad Policies, Rejections & Account Bans

### 17.1 Common Rejection Reasons

| Violation | Example | Fix |
|---|---|---|
| **Personal Attributes** | "Are YOU overweight?" (calling out personal characteristics) | Use "Many people struggle with..." instead |
| **Before/After Images** | Weight loss before/after | Avoid or use illustrations instead |
| **Misleading Claims** | "Earn $10,000 in 1 week!" | Use realistic, verifiable claims |
| **Prohibited Content** | Drugs, weapons, adult content, tobacco | Don't advertise these |
| **Landing Page Mismatch** | Ad promises one thing, landing page shows another | Make ad and landing page consistent |
| **Non-Functional Landing Page** | 404 error, broken page | Test your URL before launching |
| **Too Much Text on Image** | Image is 50%+ text | Keep text under 20% of image area |
| **Crypto / Financial Claims** | "Guaranteed returns" | Needs pre-approval + disclaimers |

### 17.2 Avoiding Account Bans

1. **Never run ads from a brand new Facebook account** — age it for at least 2 weeks with normal activity first
2. **Start with small budgets** and scale gradually
3. **Don't switch payment methods frequently**
4. **Don't have multiple ad accounts on the same computer** without Business Manager
5. **Appeal rejections** within 24 hours through Account Quality dashboard
6. **Keep your feedback score above 2** (check at facebook.com/ads/customer_feedback)

---

<a id="chapter-18"></a>

## Chapter 18 — Scaling Strategies (Technical)

### 18.1 Vertical Scaling (Increase Budget)

```
Rule: Increase budget by 20-30% every 2-3 days
      (NOT 100% overnight — that resets learning phase)

Day 1:  ₹500/day
Day 3:  ₹650/day  (+30%)
Day 6:  ₹850/day  (+30%)
Day 9:  ₹1,100/day (+30%)
Day 12: ₹1,400/day (+30%)
```

### 18.2 Horizontal Scaling (More Ad Sets)

```
Instead of 1 ad set at ₹5,000/day:

Create 5 ad sets at ₹1,000/day each:
  ├── Ad Set 1: Lookalike 1% (Purchasers)
  ├── Ad Set 2: Lookalike 2% (Purchasers)
  ├── Ad Set 3: Interest "Online Shopping" 
  ├── Ad Set 4: Lookalike 1% (Add to Cart)
  └── Ad Set 5: Broad targeting (no interests, let Meta find)
```

### 18.3 Creative Scaling

The #1 reason campaigns die: **Creative Fatigue**.

```
Signs of fatigue:
  • CTR dropping
  • CPM increasing
  • Frequency > 3
  • CPA increasing

Solution: Launch 3–5 new creatives every 1–2 weeks
```

---

<a id="chapter-19"></a>

## Chapter 19 — Key Metrics & What They Mean

### 19.1 The Metrics That Matter

| Metric | What It Means | Good Benchmark (India) |
|---|---|---|
| **CPM** | Cost per 1,000 impressions | ₹50–₹300 |
| **CPC** | Cost per link click | ₹2–₹20 |
| **CTR** | Click-through rate (clicks ÷ impressions × 100) | 1%–3% (above 2% is good) |
| **CPA** | Cost per action (purchase, lead, etc.) | Depends on product |
| **ROAS** | Return on Ad Spend (revenue ÷ ad spend) | 2x+ (profitable above 1x) |
| **Frequency** | Average times one person saw your ad | Keep below 3 for cold, below 5 for retargeting |
| **Hook Rate** | % of people who watched 3+ seconds of video | Above 25% is good |
| **Hold Rate** | % who watched to end (ThruPlays ÷ Impressions) | Above 15% is good |
| **Conversion Rate** | Purchases ÷ Link Clicks × 100 | 1%–5% |

### 19.2 The Metrics That DON'T Matter (Vanity Metrics)

| Metric | Why It's Misleading |
|---|---|
| **Likes / Reactions** | People who like your ad rarely buy |
| **Post Engagement** | High engagement ≠ high sales |
| **Reach** | Big number, means nothing without conversions |
| **Impressions** | Same — just means the ad was displayed |

> **Only optimize for metrics that directly impact revenue: CPA, ROAS, and Conversion Rate.**

---

<a id="chapter-20"></a>

## Chapter 20 — Meta Ads API (For Developers)

### 20.1 When to Use the API

- Automating campaign creation/management at scale
- Building custom dashboards and reporting
- Dynamic ad creative generation
- Automated rules (pause/scale based on performance)
- Syncing product catalogs

### 20.2 Getting API Access

1. Go to **[developers.facebook.com](https://developers.facebook.com)**
2. Create a new App (type: Business)
3. Add the **Marketing API** product
4. Generate a **System User Access Token** with `ads_management` and `ads_read` permissions
5. Your API calls go to: `https://graph.facebook.com/v20.0/`

### 20.3 Example API Calls

```bash
# Get all campaigns in an ad account
curl -G \
  "https://graph.facebook.com/v20.0/act_YOUR_AD_ACCOUNT_ID/campaigns" \
  -d "fields=name,status,objective,daily_budget" \
  -d "access_token=YOUR_TOKEN"

# Get ad set insights (performance data)
curl -G \
  "https://graph.facebook.com/v20.0/AD_SET_ID/insights" \
  -d "fields=impressions,clicks,spend,actions,cost_per_action_type" \
  -d "date_preset=last_7d" \
  -d "access_token=YOUR_TOKEN"

# Pause a campaign
curl -X POST \
  "https://graph.facebook.com/v20.0/CAMPAIGN_ID" \
  -d "status=PAUSED" \
  -d "access_token=YOUR_TOKEN"
```

---

<a id="chapter-21"></a>

## Chapter 21 — iOS 14+ / ATT Impact & Privacy Changes

### 21.1 What Changed?

Apple's **App Tracking Transparency (ATT)** framework (iOS 14.5+, April 2021) requires apps to ASK permission before tracking:

```
┌─────────────────────────────────────┐
│  "Facebook" Would Like Permission   │
│  to Track You Across Apps and       │
│  Websites Owned by Other Companies  │
│                                     │
│   [Ask App Not to Track]  [Allow]   │
└─────────────────────────────────────┘
```

~75–85% of users tap **"Ask App Not to Track"**.

### 21.2 Impact on Meta Ads

| Before ATT | After ATT |
|---|---|
| Full conversion tracking | ~30-40% of conversions are untracked |
| Real-time reporting | Up to 72-hour delay |
| 28-day attribution | Max 7-day click attribution |
| Unlimited events | Max 8 conversion events per domain |
| Detailed breakdowns | Limited demographic breakdowns |
| Large retargeting pools | Smaller retargeting audiences |

### 21.3 How to Mitigate

1. **Set up Conversions API (CAPI)** — Server-side tracking bypasses browser restrictions
2. **Verify your domain** — In Business Settings → Brand Safety → Domains
3. **Prioritize your 8 events** — In Events Manager → Aggregated Event Measurement
4. **Use UTM parameters** — Track in Google Analytics as backup
5. **Use Meta's Conversions API Gateway** — Simplified CAPI setup through partners (Shopify, WordPress plugins)

---

<a id="chapter-22"></a>

## Chapter 22 — Troubleshooting Common Problems

| Problem | Likely Cause | Fix |
|---|---|---|
| Ad stuck in "Learning Limited" | < 50 conversions in 7 days | Broaden audience, increase budget, optimize for upper-funnel event |
| High CPM (cost per 1000 impressions) | High competition, poor ad quality, small audience | Improve creative, broaden targeting, test new placements |
| High CTR but no conversions | Landing page issue, wrong audience, page load speed | Fix landing page, check audience intent, speed up site |
| Low CTR (< 0.5%) | Creative is not grabbing attention | Test new hooks, try video, change visual style |
| Ad rejected | Policy violation | Read rejection reason, fix the violation, appeal if wrong |
| Pixel not firing | Code not installed, JS errors, ad blocker | Use Pixel Helper extension, check console errors |
| CAPI events not matching | Missing or wrong event_id, hashing errors | Ensure event_id matches between Pixel and CAPI, check SHA-256 hashing |
| Spending full budget but no results | Wrong objective, wrong optimization event | Switch to Sales/Leads objective with Purchase/Lead optimization |
| Frequency too high (> 5) | Audience is too small, been running too long | Expand audience, refresh creative, pause and relaunch |
| Account disabled | Policy violations, suspicious activity | Appeal in Account Quality center, provide business verification |

---

<a id="chapter-23"></a>

## Chapter 23 — Complete Glossary

| Term | Definition |
|---|---|
| **Ad Account** | Container for your campaigns, ad sets, and ads |
| **ATT** | App Tracking Transparency (Apple's privacy framework) |
| **Attribution** | Credit given to an ad for causing a conversion |
| **Audience Network** | Meta's network of third-party apps/sites where your ads can appear |
| **Bid** | The amount you're willing to pay for a result |
| **CAPI** | Conversions API (server-side tracking) |
| **CBO** | Campaign Budget Optimization |
| **Conversion** | A desired action (purchase, lead, sign-up) |
| **CPA** | Cost Per Action/Acquisition |
| **CPC** | Cost Per Click |
| **CPL** | Cost Per Lead |
| **CPM** | Cost Per 1,000 Impressions (Mille) |
| **Creative** | The visual and text content of your ad |
| **CTA** | Call to Action (button: Shop Now, Learn More) |
| **CTR** | Click-Through Rate |
| **Dynamic Ads** | Ads auto-generated from a product catalog |
| **EMQ** | Event Match Quality (1-10 score for CAPI) |
| **Frequency** | Average number of times a person saw your ad |
| **Impression** | One instance of your ad being displayed |
| **Learning Phase** | Period where Meta's algorithm is optimizing (needs ~50 events) |
| **Lookalike** | Audience of people similar to your source audience |
| **LTV** | Lifetime Value of a customer |
| **Pixel** | JavaScript tracking code for your website |
| **Reach** | Number of unique people who saw your ad |
| **Retargeting** | Showing ads to people who already interacted with you |
| **ROAS** | Return on Ad Spend (revenue ÷ spend) |
| **UTM** | Urchin Tracking Module (URL parameters for analytics) |

---

> 📢 **These notes cover the full technical depth of Meta Ads.** Bookmark this file and reference it whenever you're building campaigns, debugging tracking, or scaling your ad spend. The most important sections to master first are: **Chapter 3** (structure), **Chapter 8** (Pixel), **Chapter 11** (bidding), and **Chapter 15** (funnel strategy).

---

*Last updated: September 2026*
