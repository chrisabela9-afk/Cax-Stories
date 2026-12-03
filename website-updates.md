# caxmalta.com — updates to paste into Webador

Text in **[square brackets]** needs a detail from you. Fill it in or delete it before publishing.

---

## 1. About Us page — main heading + new text

**Steps in Webador**
1. Open the About Us page in the editor.
2. Click the top heading "About CAX Chauffeur Service" and change its style from *Heading 2* to **Heading 1** (title).
3. Replace the heading and the paragraphs under it with the text below.
4. Click each photo on the page → image settings → add the alt text listed at the bottom of this section.

**Heading (Heading 1)**

> About CAX — Private Chauffeur Service in Malta

**Text**

> CAX Chauffeur Service is a private chauffeur company based in Malta, run by Chris and a small team of local drivers. We started CAX in [year] with a simple idea: every guest should be met on time, in a clean car, by a driver who knows the island.
>
> **What we do**
> We drive airport transfers to and from Malta International Airport, half-day and full-day private tours, point-to-point rides anywhere in Malta, and transport for weddings and events. For larger groups we provide 8-seater vehicles and can arrange coaches for wedding guests.
>
> **Our cars**
> Our fleet is fully electric: [car models, e.g. Tesla Model Y and an 8-seater electric MPV]. They're quiet, air-conditioned and cleaned before every trip, with room for luggage and child seats on request.
>
> **Why guests choose us**
> - Rated 5.0 ★ on Google by our guests
> - Available 24/7, including early-morning and late-night flights
> - Flight tracking and meet and greet inside the arrivals hall
> - Price agreed before you travel, with no surprises
> - Friendly, English-speaking local drivers who can recommend places to eat and visit
> - [Licensed by Transport Malta / fully insured — keep this only if true]
>
> **Where we go**
> Every town and village in Malta, including Valletta, Sliema, St Julian's, Mellieħa, Mdina, the Valletta Waterfront cruise terminal and the Ċirkewwa ferry terminal for Gozo.
>
> **Book your ride**
> Message us on WhatsApp with your date, pickup, drop-off and number of passengers, and we'll reply with a price. You can also call +356 9922 0409 or email caxmalta@outlook.com.

**Alt text for the 3 photos on About Us** (adjust to what each photo shows)
- Photo 1: `CAX Chauffeur Service electric car in Malta`
- Photo 2: `CAX chauffeur waiting for guests at Malta International Airport`
- Photo 3: `CAX chauffeur car at night in Malta`

---

## 3. Homepage — review count

Find the heading **"Rated 5.0 ★ from 75 Google reviews"** and change it to:

> Rated 5.0 ★ from 80 Google reviews

Tip: update this every month or two, or use **"Rated 5.0 ★ on Google"** so it never goes out of date.

---

## 4. Use "CAX" everywhere (not "C.A.X")

Change these spots:

| Where | Current | Change to |
|---|---|---|
| Site name / logo text in the header (Webador: *Settings → Website name*, or click the header text) | C.A.X Chauffeur Service | CAX Chauffeur Service |
| About Us, first paragraph | C.A.X Chauffeur Service was founded… | (replaced by the new text above) |
| About Us, last paragraph | Trust C.A.X Chauffeur Service… / Book your next trip with C.A.X Chauffeur Service… | (replaced by the new text above) |

While editing the homepage header: the "CAX Chauffeur Service" logo text is currently a **second Heading 1**. Set it to normal text (or Heading 2/paragraph) so "Malta Airport Transfers & Private Chauffeur Tours" is the only Heading 1.

---

## 5. Local business code for Google

**Steps in Webador**
1. Go to **Settings → SEO** (or **Settings → Custom code / Header code**; the name depends on your Webador version). Custom code may need a paid Webador plan.
2. Paste the code below into the **header** (`<head>`) code box for the whole site and save.
3. Publish, then test the homepage at **https://search.google.com/test/rich-results**. It should show a valid "Local business".

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "@id": "https://www.caxmalta.com/#business",
  "name": "CAX Chauffeur Service",
  "alternateName": "CAX Malta",
  "description": "Private chauffeur service in Malta: airport transfers with meet and greet, half-day and full-day private tours, point-to-point rides and wedding and event transport in electric vehicles. Available 24/7.",
  "url": "https://www.caxmalta.com/",
  "telephone": "+35699220409",
  "email": "caxmalta@outlook.com",
  "logo": "https://primary.jwwb.nl/public/v/m/f/temp-abewkrreajywfeykwdhp/cax-logo-high.png",
  "image": "https://primary.jwwb.nl/public/v/m/f/temp-abewkrreajywfeykwdhp/82df424c-bbfc-4800-baa4-248467422703-high-czy9jr.png",
  "hasMap": "https://www.google.com/maps?cid=16408503259949715807",
  "address": {
    "@type": "PostalAddress",
    "addressCountry": "MT"
  },
  "areaServed": [
    { "@type": "Country", "name": "Malta" },
    { "@type": "Place", "name": "Gozo" }
  ],
  "openingHoursSpecification": {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"],
    "opens": "00:00",
    "closes": "23:59"
  },
  "knowsLanguage": "en",
  "sameAs": [
    "https://www.google.com/maps?cid=16408503259949715807",
    "https://facebook.com/share/1BcyEj7bbV/"
  ],
  "makesOffer": [
    { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "Malta airport transfers", "url": "https://www.caxmalta.com/airport-transfers" } },
    { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "Private chauffeur tours in Malta", "url": "https://www.caxmalta.com/private-tours" } },
    { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "Private taxi service in Malta", "url": "https://www.caxmalta.com/taxi-service" } }
  ]
}
</script>
```

**Optional improvements to the code**
- If your Google Business Profile shows a street address or town, add it inside `"address"`, e.g. `"addressLocality": "[Town]"` and `"streetAddress": "[Street]"`. It must match Google exactly.
- Add your Instagram profile link to `"sameAs"`, and your Facebook page's full address instead of the share link.
- Add `"priceRange": "€€"` if you'd like.
- The code deliberately leaves out your star rating. Google doesn't show stars for ratings a business publishes about itself, and it can treat that as spam.
