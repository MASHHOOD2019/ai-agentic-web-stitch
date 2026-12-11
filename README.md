# AI Agentic Web - Stitch Design

Static design export of the AI Agentic Web platform: a dark-first design
system, a homepage, and 15 industry demo pages for small owner-run
businesses. Built with Google Stitch, exported as plain HTML.

## What this is

AI Agentic Web is a service that builds custom websites with an AI
assistant for small businesses: the site answers customer questions,
takes booking and quote requests, and hands off to a human when it
should. This repo is the design side of that idea. It is not the
working app. It is the screens, the layout, the colours, and the words,
as static pages you can open in a browser.

The homepage says it plainly: "Intelligent websites and AI-powered
assistants that help small businesses answer customers, manage
enquiries, and simplify everyday workflows." Every demo business on
these pages is a labelled sample, not a real customer.

## Screenshots

These are the repo's own image files, not screenshots of the rendered
pages. Rendered screenshots of the live site are in the next section.

![Homepage hero artwork](assets/img/hero-home.jpg)
*Hero artwork used on the homepage (`assets/img/hero-home.jpg`,
1600x1067, opened and checked on 11 Dec 2026).*

![Dental demo card artwork](assets/img/card-dental.jpg)
*Card artwork for the dental demo (`assets/img/card-dental.jpg`,
1600x1070, opened and checked on 11 Dec 2026).*

![Demo gallery hero artwork](assets/img/hero-gallery.jpg)
*Gallery hero artwork (`assets/img/hero-gallery.jpg`, 1600x1067).*

![Chat playground hero artwork](assets/img/hero-chat-playground.jpg)
*Chat playground hero artwork (`assets/img/hero-chat-playground.jpg`,
1600x900).*

![AI assistant orb artwork](assets/img/orb.jpg)
*Assistant orb artwork (`assets/img/orb.jpg`, 1600x1216).*

## Rendered screenshots

Real rendered screenshots of the live site, captured 11 Dec 2026
in headless Chromium from https://ai-agentic-web-stitch.vercel.app/:

![Live homepage, desktop 1280px](screenshots/ai-agentic-web-stitch/homepage-desktop-1280.png)
*Live homepage at 1280px: hero, Gemini Assistant sample preview, and
the "From a static online brochure to an active digital front desk"
section.*

![Live homepage, phone 390px](screenshots/ai-agentic-web-stitch/homepage-mobile-390.png)
*Live homepage at 390px phone width. The hero text and buttons stay
legible; the assistant tip popup overlaps the chat card at this size.*

![Live dental demo, desktop 1280px](screenshots/ai-agentic-web-stitch/demo-dental-desktop-1280.png)
*Live Demo 01, Harborlight Dental, at 1280px: clinic services, hours,
medical safety notice, and patient care snapshot.*

![Live demo gallery, desktop 1280px](screenshots/ai-agentic-web-stitch/demo-gallery-desktop-1280.png)
*Live industry demo gallery at 1280px: all 15 demo cards with photos
and sample labels.*

## What is real, and what is not

Real: 19 HTML pages, all present in the repo and readable. The
homepage, 15 industry demo pages, a demo gallery, an interactive AI
chat playground page, and an internal setup notes page. The design
system file spells out the real palette: deep midnight `#0F131C`,
electric blue `#3B82F6`, violet `#8B5CF6`. The 19 images in
`assets/img/` are real local files, referenced by local paths. The
homepage references 17 of them and contains zero links to
`lh3.googleusercontent.com` (checked by searching every page).
The live site serves the homepage at the root address.

Not real: nothing on these pages actually works. The chat playground
is a static page with sample conversation text; there is no live AI
behind it in this repo. The booking buttons, quote forms, and demo
links are sample UI. The demo businesses are made-up samples. The
live AI assistant lives in the separate app repo, AI-agentic-Web,
not here. The pictures are stock photos, not photos of real client
businesses.

## Pages

| Page | File |
|---|---|
| Homepage | `ai_agentic_web_homepage/code.html` |
| Industry demo gallery | `industry_demo_gallery/code.html` |
| Interactive AI chat playground | `interactive_ai_chat_playground/code.html` |
| Internal setup notes (not part of the site) | `internal_setup_notes_not_part_of_the_website/code.html` |
| Demo 01 Dental / Medical Clinic | `demo_01_dental_medical_clinic/code.html` |
| Demo 02 Real Estate Agency | `demo_02_real_estate_agency/code.html` |
| Demo 03 Big Retailer | `demo_03_big_retailer/code.html` |
| Demo 04 Restaurant / Cafe | `demo_04_restaurant_cafe/code.html` |
| Demo 05 Law / Finance | `demo_05_law_finance/code.html` |
| Demo 06 Specialty Shop | `demo_06_specialty_shop/code.html` |
| Demo 07 E-Commerce / Shopify Store | `demo_07_e_commerce_shopify/code.html` |
| Demo 08 Home Services | `demo_08_home_services/code.html` |
| Demo 09 Single Real Estate Agent | `demo_09_single_real_estate_agent/code.html` |
| Demo 10 Retail Audit Dashboard | `demo_10_retail_audit_dashboard/code.html` |
| Demo 11 Salon / Spa | `demo_11_salon_spa/code.html` |
| Demo 12 SaaS QA / Documentation Audit | `demo_12_saas_qa_docs_audit/code.html` |
| Demo 13 Gym / Fitness | `demo_13_gym_fitness/code.html` |
| Demo 14 Car Dealership / Auto Service | `demo_14_car_dealership_auto/code.html` |
| Demo 15 Wholesaler / Distributor | `demo_15_wholesaler_distributor/code.html` |

Four extra stills sit alongside the pages as `screen.jpeg` files:
`ai_assistant_orb`, `editorial_mobile_ai_motion`,
`luxury_suv_showroom_auto_demo`, `quiet_luxury_workspace`.

## How it works

There is no build step and no backend. Each page is one
self-contained HTML file. Styling comes from Tailwind CSS loaded from
a CDN (`https://cdn.tailwindcss.com`), plus a small inline config
that sets the dark-first colours and fonts. Images come from
`assets/img/`. That is the whole stack: open a file, the browser
fetches Tailwind from the CDN, and the page renders.

On Vercel, `vercel.json` rewrites the root address `/` to
`/ai_agentic_web_homepage/code.html`, so the homepage loads at the
bare domain.

The design system is written down in
`ai_agentic_web_design_system.md`: colours, typography, layout and
spacing, elevation, shapes, motion, voice and content rules, and
components. The homepage, the demos, and the gallery all follow it.

## Run it

These commands serve the static HTML locally. The local serve was
checked on this machine on 11 Dec 2026 (see Verification status).

Serve the repo locally:

    cd ai-agentic-web-stitch
    python3 -m http.server 8000

Then open `http://localhost:8000/ai_agentic_web_homepage/code.html`
in a browser. The Vercel rewrite that serves the homepage at the
bare root only works on Vercel, not on a local server, so locally
each page opens at its own folder, for example
`http://localhost:8000/demo_01_dental_medical_clinic/code.html`.
The local serve was checked on 11 Dec 2026: the homepage file
returns 200.

Live site (checked by fetching its page text on 11 Dec 2026):

    https://ai-agentic-web-stitch.vercel.app/

## Requirements

- A modern browser.
- Internet access. The pages load Tailwind CSS from a CDN, so
  without internet they render unstyled. The images are local and
  load offline.
- Nothing to install. No Node, no build tools, no keys, no accounts.

## Verification status (11 Dec 2026, plain words)

Verified by reading the files on this machine: all 19 pages exist
with the titles listed above; the design system file and its palette;
all 19 images in `assets/img/` open (dimensions checked, two opened
and looked at: `hero-home.jpg` is a modern house photo,
`card-dental.jpg` is a dental clinic photo); zero
`lh3.googleusercontent.com` links in any page; the Vercel rewrite;
the live site returns the real homepage text (fetched 11 Dec 2026,
13:49 UTC).

Verified by rendering in a browser on 11 Dec 2026: the live site
was opened in headless Chromium and the homepage (1280px and 390px),
the dental demo, and the demo gallery were all captured as real
screenshots (see Rendered screenshots above). All four show the
real pages with photos, text, and navigation rendering correctly.
The local `python3 -m http.server` run was also checked: the
homepage file serves with status 200.

Not verified: the chat playground page and the other 14 demo pages
were not opened in a browser, so they have no rendered screenshots
yet. The local root address does not serve the homepage (the
Vercel rewrite is Vercel-only).
