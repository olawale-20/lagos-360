# Lagos 360 — frontend starter

A responsive Lagos city companion built with React + Vite, Leaflet and editable JSON files. No login, database, Supabase or paid API key is required for this first version.

## Run locally
1. Install Node.js LTS.
2. Extract this folder and open a terminal inside `lagos-360`.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL shown in the terminal.

## Deploy
Run `npm run build`. Publish the generated `dist` folder to Netlify or connect the repository to Netlify/Vercel:
- Build command: `npm run build`
- Publish/output directory: `dist`

## Manual data uploads
Edit JSON files under `src/data/` (these are bundled into the app when you build):
- `places.json`: places and local services
- `events.json`: events
- `transport.json`: transport routes
- `neighbourhoods.json`: neighbourhood guide
- `quiz.json`: quiz questions
- `assistant_knowledge.json`: Eko Guide's local answer library

Keep `source_url`, `verification_status` and `last_verified` fields. Do not use `verified` unless you have checked the information against a primary source or directly with the organisation. Listings marked `sample_do_not_publish` are examples only.

## Landmark photography and image credits

The interface uses photographs hosted on Wikimedia Commons via its `Special:FilePath` redirect. The project does not bundle these images locally, so an internet connection is required to display them. For a production launch, download the chosen files into `public/images/`, update the image paths to local files, and retain the attribution and licence notices below. Check each Commons file page again before publication in case licensing metadata changes.

- Eyo masquerade — “The Eyo Masquerade 01” by Yemi festus, [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:The_Eyo_Masquerade_01.jpg), CC BY-SA 4.0.
- Wole Soyinka Centre for Culture and Creative Arts (formerly National Theatre) — photograph by Beendy234, [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Wole_Soyinka_Centre_for_Culture_and_Creative_Arts_formerly_known_as_National_Theatre,_Iganmu,_Lagos.jpg), CC BY-SA 4.0.
- Third Mainland Bridge — photograph by Olusegun Aderogba, [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Third_mainland_bridge_.jpg), CC BY-SA 3.0.
- Lekki Conservation Centre canopy walk — photograph by Turizimpressions, [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Lekki_Conservation_Center,_Canopy_walk.jpg), CC BY-SA 4.0.
- Tafawa Balewa Square — photograph by Beendy234, [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Tafawa_Balewa_Square_Lagos.jpg), CC BY-SA 4.0.
- Marina, Lagos — photograph by Omoeko Media, [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Marina,_Lagos.jpg), CC BY-SA 4.0.
- Elegushi Beach — photograph by Frankincense Diala, [Wikimedia Commons file page](https://commons.wikimedia.org/wiki/File:Elegushi_Beach.jpg), CC BY-SA 4.0.

For CC BY-SA material, provide creator credit, a link to the licence, note modifications, and comply with ShareAlike requirements when redistributing adaptations. Licence details: https://creativecommons.org/licenses/by-sa/4.0/

## Map limits
Leaflet displays OpenStreetMap tiles. Follow the public tile usage policy: https://operations.osmfoundation.org/policies/tiles/. Do not assume unlimited free map requests. Local place search uses your JSON file; it is not live global search or live traffic routing. Directions open Google Maps.

## Eko Guide limitation
Eko Guide is a local guide, not a generative AI model. It can use the curated `assistant_knowledge.json` answers, recognise the six starter neighbourhoods, look up matching entries in `places.json`, and create Google Maps links for questions phrased like “How do I get from Ikeja to Yaba?”. If the local directory has no suitable food or healthcare listing, it offers a Google Maps search rather than inventing a business. Google Maps provides the route and any live traffic information; this app does not calculate live traffic. A genuinely conversational AI model would require a secure server-side function; never place a private AI API key in browser code.

## Quiz and events
The Lagos Knowledge Club now has 30 starter questions. Each question includes an explanation and a source link for review. Review all questions and sources before a public launch. The Events page intentionally does not display the template record as a real event. Add only confirmed events to `src/data/events.json`, including a reliable organiser/source URL, date, venue and a `last_verified` date. The current file contains a template, not a live events feed.

## Data and safety notes
- Starter listings have `needs_review` or `sample_do_not_publish` status. Confirm addresses, hours and operating status before launch.
- Emergency lines shown in the knowledge file are the Lagos State Government published LASEMA numbers 767 and 112. Recheck the official source before launch: https://www.lagosstate.gov.ng/connect
- Verify healthcare facilities through HEFAMAA (https://hefamaa.lagosstate.gov.ng/) and pharmacy premises through PCN (https://pcn.gov.ng/).
- Events, transport fares and schedules expire; store a source and last-verified date.
- Do not imply Eyo is an annual public event; confirm dates and access through an official announcement.
- Add image permissions and credits for every image you upload.
