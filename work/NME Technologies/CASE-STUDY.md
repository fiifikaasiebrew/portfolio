# NME Technologies: Starlink, CCTV and IT shop website

**Client:** NME Technologies, an IT shop in Area 1, Victoria Park, Sunyani, Ghana
**Role:** Design, copywriting, front-end and back-end development (FKBrew)
**Year:** 2026
**Type:** Business website with online shop and Mobile Money payments

## One-line summary
A fast, monochrome website for a Ghanaian IT shop that sells and installs Starlink, CCTV and Community WiFi. It turns a Facebook and Jiji presence into a proper online shop that takes card and Mobile Money payments.

## The brief
NME sold through Facebook posts and Jiji listings, with no website of its own. The owner wanted:
- a site that looks like a premium tech brand, not a template, with Starlink as the lead service
- the full product range online, with prices, a cart and payment
- the services (Starlink installation, CCTV, Community WiFi, IT supply for companies) explained clearly, with a way to book
- everything a real business site needs: legal pages, cookies, a sitemap and search-engine setup

## The approach
**Design.** Minimal and monochrome, inspired by product sites like Starlink and Tesla: full-screen panels, one message per screen, rectangular buttons and lots of white space. No green, no stock icons, no decorative cards. The Geist typeface keeps it technical and clean.

**Landing screen.** A full-screen slideshow cycles through the four services, six seconds per slide. That timing follows Baymard Institute's research, which recommends 5 to 7 seconds for simple slides. The slideshow:
- pauses while a visitor reads the text or uses the buttons
- stops for good once they pick a slide
- has a visible pause button, as WCAG 2.2.2 requires
- respects reduced-motion settings

**Shop.** The 27 products come from NME's real Jiji catalogue, with prices, grouped into Starlink, Starlink Parts, 4G Routers, Pocket WiFi, Modems, Boosters, Outdoor WiFi, CCTV and IT Equipment.
- **Home page:** category tabs with a sliding underline, plus a "Need a replacement part for your Starlink?" section for the parts business.
- **Starlink product pages:** full specification tables taken from Starlink's official spec sheets.

**Payments.** Stripe does not sign up businesses in Ghana, so checkout runs through Paystack, which Stripe owns. Customers can pay by card, MTN MoMo, Telecel Cash or AirtelTigo Money. Customers who prefer it can send the order and pay on pickup or delivery.

A Cloudflare Worker keeps prices on the server and checks every payment against them, so a price changed in the browser is never accepted.

**Services.** A page for each service (Starlink installation, CCTV, Community WiFi, IT supply for businesses), each with a booking or quote form, plus an overview page.

**Content.**
- Six step-by-step installation guides (Starlink, 4G router, pocket WiFi, WiFi repeater, signal booster, preparing for CCTV).
- Booking and quote forms for each service.
- Privacy policy written with Ghana's Data Protection Act (Act 843) in mind, terms, a cookie consent banner, an XML sitemap, structured data for local search and social sharing images.

**Motion.** Subtle and purposeful:
- sections rise into view as you scroll, one item at a time
- pages crossfade when you move between them
- products fade in one after another when you switch category

All motion uses transform and opacity only and switches off for visitors who prefer reduced motion.

**Image pipeline.** A one-click Python tool for the client. Drop photos into a folder and it:
- removes backgrounds from product shots
- adds the NME watermark
- upscales small images with Real-ESRGAN
- saves every photo at the exact size each spot on the site needs

## Tech
Static HTML, CSS and vanilla JavaScript, generated with Python. Hosted on Cloudflare Workers, with a Worker API for Paystack checkout, payment verification and signed webhooks. Tested with Playwright at laptop, desktop and phone sizes. Image tool built on Pillow, rembg and Real-ESRGAN.

## Highlights for the portfolio
- Online card and Mobile Money checkout, built for the Ghanaian market
- Server-side pricing and payment verification, with webhooks checked by signature
- A landing slideshow that follows usability research and accessibility rules
- 27 real products with live prices, plus a dedicated Starlink parts section
- Six installation guides that answer customer questions before they call
- A photo-preparation tool the client runs themselves

## What is in this folder
| Item | What it is |
|---|---|
| Case study.html | Web version of this case study with every screenshot. Double-click to open in any browser. Keep the `screenshots` folder next to it. |
| 00-cover.jpg | Laptop and phone mock-up, use as the project thumbnail |
| screenshots/ | Web-sized JPGs of every section and page (used by Case study.html) |
| high resolution/ | The same screenshots at double resolution (PNG), for print or large displays |

### Screenshots
- **Landing slideshow:** home-01 (Starlink), home-01b (Community WiFi), home-01c (CCTV), home-01d (IT supply)
- **Home page sections:** home-02 Services, home-03 Shop, home-04 Starlink parts, home-05 Questions, home-06 Visit the shop, home-07 Footer
- **Service pages:** page-01 Starlink, page-02 CCTV, page-03 Community WiFi, page-04 IT supply for businesses, page-05 All services
- **Shop and checkout:** page-06 Shop, page-07 Product, page-12 Cart and payment
- **Guides and company pages:** page-08 Installation guides, page-09 Starlink setup guide, page-10 About, page-11 Contact
- **Phone:** mobile-01 Home, mobile-02 Starlink, mobile-03 Shop, mobile-04 Product

Files ending in `-full` show the whole page from top to bottom.

Note: Starlink is a trademark of Space Exploration Technologies Corp. NME Technologies is an independent seller and installer. Some photos on the site are placeholders until the client's own photos are added.
