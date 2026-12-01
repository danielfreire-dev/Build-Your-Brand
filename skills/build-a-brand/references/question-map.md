# The question map

Loaded from `SKILL.md` during the interview (round 2 onward) and again when refining a direction (section 7). The rules in `SKILL.md` on rounds, recommendations and the decision log still apply.

These branches are a **map, not a script**. Follow the dependencies, skip what's already answered, and go deepest where this brand's biggest risk is. Mix your own observations and provocations into each round, not just questions.

### 1. Touchpoints: where the brand lives

Ask:
- Which touchpoints carry the brand in year one, and which in three years? Which 2–3 must it win?
- What is the **smallest** application (favicon, avatar, directory icon, embroidery on a cuff, thermal receipt) and the **largest** (billboard, storefront, trade-show wall)?
- Who will produce these day to day: a designer, the founder in Canva, franchisees, a print shop, developers?

**Rule: design for the hardest touchpoint first.** If embroidery or a 16px icon is in the mix, the core mark must survive it. If outdoor is the priority, the brand needs one huge, simple, ownable element.

What each touchpoint demands:

**Digital**
- **Website / web app:** responsive logo lockups, web-font licensing, WCAG contrast (body text ≥ 4.5:1), dark mode, few font files so pages load fast.
- **Mobile app:** the icon must read without the wordmark, from 1024px down to about 29px, next to every other app on the home screen.
- **Social:** circular avatar crop; 1:1, 4:5 and 9:16 formats; video first; safe zones. In a fast scroll a distinctive color or device beats the logo.
- **Email:** limited font support (plan fallbacks), dark mode that inverts logos, images that may be switched off.
- **Digital ads:** tiny sizes and a split-second glance, so people must recognize the brand without reading.
- **Developer surfaces (docs, API reference, CLI, status pages):** a monospace pairing, ANSI terminal colors, a code-highlighting theme, a diagram style.
- **AI agents, MCP servers and connector directories:**
  - the icon and listing in directories and registries
  - the server's name, tool names and descriptions
  - how the brand is described inside AI answers

  See M2M below.
- **Video, podcast, YouTube:** animated logo, lower thirds, thumbnails, cover art that works at 3000px and at thumbnail size, a sonic logo.

**Print and physical**
- **Business cards & stationery:** CMYK or Pantone, paper stock, finishes (letterpress, foil, emboss, edge painting, duplex board), minimum type sizes. A card is a tactile brand moment.
- **Packaging & labels:**
  - shelf impact from about 3 m, and the blink test (recognized in under a second)
  - dielines, and a variant system for flavors and sizes
  - space for regulatory text
  - substrate (kraft, clear, metal, glass), which shifts colors
  - the unboxing
- **Outdoor (billboards, posters, transit):** read in about 3–5 seconds at a distance, about 7 words maximum, huge contrast, simple shapes.
- **Storefront, signage, interiors:** fabrication (channel letters, neon or LED, laser-cut, hand-painted), night illumination, local sign rules, wayfinding, materials.
- **Vehicles:** seen in motion, from the side, on curved surfaces broken by doors and handles.
- **Merch, uniforms, apparel:** embroidery loses fine detail and gradients; screen printing allows only a few spot colors.
- **Events & booths:** large format, seen from across an aisle under harsh lighting.
- **Point of sale, menus, receipts, tickets, stickers:** thermal receipts print one color at low resolution.
- **The product itself:** embossing on hardware, LED colors, on-device screens, labels and tags.
- **Presentations & documents:** templates other people will fill in. Fonts must exist in PowerPoint or Google Slides, or be embedded.

**Sensory:** sound (sonic logo, UI sounds, hold music), scent (retail and hospitality), touch (materials and finishes).

**Forgotten touchpoints.** Brands most often disappear in moments nobody designed. Check which of these exist:
- the favicon, and the preview image that shows when a link is shared
- email signatures, calendar invites, booking pages
- invoices, quotes, receipts, packing slips, shipping labels and tape
- confirmation, password-reset and "your order has shipped" emails
- 404, empty, loading and error states
- video-call backgrounds, and the slide template other people will use
- for MCP servers: error messages, empty results, first-run setup

Each one either carries the brand or falls back to a default. Pick the gaps worth closing and add them to the touchpoint list. Wally Olins counted behavior as part of identity, next to products, environments and communications, so how a complaint gets answered belongs here too.

### 2. Gut style and references

- "Describe the feel in 3–5 words." Then grill the words.
- "What do you love the look of, from places, objects, materials, buildings, films and eras to brands, and what *exactly* do you love about each?" The answer you need is the quality ("how little is on the page", "the way the light falls", "how confident the type is"), not the thing. Write down the quality and leave the source behind.
- "Name 3 looks you never want." Anti-references often reveal more than likes.
- "Is anything already decided or emotionally attached?" A color the founder loves, an existing logo, the typeface from the pitch deck. Attachments are real, so find them early.
- Optional quick-fire *this-or-that* pairs: serif or sans? Photography or illustration? Dark or light? Dense or airy? Color-rich or restrained? Handmade or engineered?

### 3. Client model: who's on the other side

Present the model's implications, then ask follow-ups.

- **B2B.** The buyer is a committee (user, champion, economic buyer, IT and security, procurement) and the cycle is long.
  - The brand must signal competence, stability and clarity.
  - It lives in sales decks, LinkedIn, webinars, trade shows, product UI and docs.
  - Enterprise leans toward restraint; SMB toward approachable and fast.
  - *Opportunity:* most B2B brands look alike, so a human, expressive one stands out, provided it still feels safe to the person signing.
- **B2C.** Fast, emotional decisions. The brand must stop the scroll or win the shelf, and distinctive assets do more work than explanation. Social, packaging and community matter most.
- **D2C.** The brand *is* the store. Unboxing, social content and the founder's story carry it, and it must stay consistent across a firehose of content.
- **B2B2C / white-label / franchise.** Two audiences. Decide the brand architecture: co-branded, endorsed or invisible ("powered by"). The system must work next to partners' logos.
- **B2M (business-to-machine).** A business sells to AI agents or automated buyers acting for people.
  - The brand must be machine-legible: the same name and description everywhere, structured data, crisp specs, predictable product and plan names.
  - People still set up and approve the agents, so trust signals for them still matter.
- **M2M (machine-to-machine), for example MCP to MCP.** Software sits on both sides: an AI agent or MCP client discovers your MCP server, decides which tool to call and reads what comes back. Other cases include agent-to-agent protocols (such as A2A agent cards), APIs and IoT. Here the brand is read by models first and humans second, and most of it is structural and verbal:
  - **Identity inside the protocol.**
    - The server's name and display title.
    - A consistent tool-naming scheme (e.g. `verb_noun`).
    - Tool descriptions: the "packaging" a model reads when deciding what to call.
    - The same parameter vocabulary across tools, predictable result shapes, error messages that say what went wrong and how to fix it, server instructions, versioning.

    Consistency *is* the brand: an agent keeps choosing a server whose tools behave predictably.
  - **Write for models, not as marketing.** Descriptions must be precise and specific. Brand voice shows in clarity, naming and consistency, not in adjectives.
  - **Small visual surfaces.** The icon in connector directories, registries and client UIs must read at 16–32px on both light and dark backgrounds. There is also the listing card and the sign-in or consent screen.
  - **Human surfaces.** For the developers and admins who find, install and approve it: README, docs, registry listing, changelog, status page.
  - **Status colors.** Red, amber and green already mean something in dashboards and logs, so a red brand color will fight error states.
- **B2G / public sector.** Accessibility is mandatory. Sobriety, trust and procurement documents dominate.
- **Nonprofit / cause.** Two audiences, donors and beneficiaries. Show beneficiaries with dignity, avoid pity-driven imagery, and make transparency visible.
- **Marketplace / platform.** The brand often steps back so that users' content can shine: a frame, not the painting.
- **Personal brand (creator, consultant, freelancer).** The person's face and voice are the brand, so the identity frames them rather than competing with them.
- **Employer / internal brand.** Recruiting, culture, internal tools.

Many brands are hybrids, so ask which audience leads in year one. If the user's meaning of an acronym isn't clear from context, confirm it in one line.

Follow-ups:
- Describe the primary person (or agent): role, life stage, what they care about, where they first meet the brand, what they use today.
- What must they **feel in the first five seconds**? Safe, excited, understood, impressed, amused, calm?
- Price position: budget, mid, premium or luxury? Should the look match the price, or deliberately punch above it?
- Geography, languages and scripts. Latin only, or also Arabic and Hebrew (right-to-left), Chinese, Japanese or Korean, Devanagari, Cyrillic? Scripts narrow typeface choices fast.
- Cultural color meanings: check rather than assume. White is tied to mourning in parts of East Asia, red to luck and celebration in China, and green has religious significance in some Muslim-majority countries.

### 4. The business and its story

This branch is where the brand's raw material comes from. Dig hardest here.

- What does it do, in one sentence a 12-year-old would get?
- Why does it exist: the problem, the founder's itch, the belief?
- **Origin material:**
  - where it was founded, and that place's visual vernacular (signage, tiles, transit maps, landscape colors)
  - the founder's craft or previous career
  - how the product is made: its tools, marks, measurements, materials and ingredients
  - rituals, inside jokes, odd habits
- **The name:**
  - meaning, etymology, translations, length, pronunciation
  - its letters: symmetry, interesting shapes, double letters, a strong O, X or Q, ascenders
  - is it locked?
- **New or rebrand?** If a rebrand:
  - what do customers already recognize (a color, symbol, mascot or jingle)?
  - what must survive?
  - why change now?
  - evolution or revolution?
- **Ambition in 3–5 years:** more products, sub-brands, new countries, an exit? The system has to stretch that far.
- **Brand architecture:** one master brand, sub-brands, or named products?
- **Values:** keep only the ones they can prove with a behavior. Skip platitudes like "innovation, integrity, passion".

### 5. Market and category

- Who are the 3–8 competitors or alternatives, including indirect ones ("a spreadsheet", "doing nothing", "the corner shop")?
- Research them yourself where possible and build a **conventions table** of what's already taken:

  | Competitor | Colors | Type | Logo style | Imagery | Tone |
  |---|---|---|---|---|---|

- Ask which conventions to **keep** and which to **break**. A kept cue tells people what kind of business this is; a broken cue gets noticed. A good brand usually keeps 1–2 cues and breaks the rest on purpose, replacing them with something from its own story.
- Positioning: on which dimension is this brand the obvious choice? Fastest, warmest, most expert, cheapest, most beautiful, most ethical, funniest?
- Finish Marty Neumeier's onlyness statement: "[Brand] is the only [category] that [benefit]." If it can't be finished without hedging, the positioning isn't sharp yet.
- What is the one thing competitors can't say?

### 6. Personality

Pick the 2–3 lenses that suit this user rather than running them all.

- **Sliders (fastest).** Pick the 5–6 sliders that matter most for this brand from the pool below, never all fourteen at once. Show one slider per line and ask for a 1–5 score on each, so a quick reply like "2, 4, 5, 1, 3" works:

  ```
  - **Serious ↔ Playful:** 1 – 2 – 3 – 4 – 5
  - **Quiet ↔ Loud:** 1 – 2 – 3 – 4 – 5
  ```

  The pool: Classic ↔ Contemporary, Serious ↔ Playful, Exclusive ↔ Inclusive, Quiet ↔ Loud, Refined ↔ Raw, Geometric ↔ Organic, Rational ↔ Emotional, Minimal ↔ Maximal, Corporate ↔ Indie, Global ↔ Local, High-tech ↔ Handmade, Calm ↔ Energetic, Soft ↔ Sharp, Mature ↔ Youthful.

  Push back on a page of 3s: a slider full of 3s is a beige brand. Ask them to commit to at least three extremes.
- **This, not that.** 4–6 pairs: "Confident, not arrogant. Warm, not cute. Expert, not academic."
- **Archetypes, as a lens rather than a box.** Sage, Explorer, Creator, Ruler, Caregiver, Innocent, Everyperson, Jester, Lover, Magician, Outlaw, Hero. Pick a primary and a secondary.
- **"If the brand were a…"** person at a party, car, hotel, restaurant, musician, city, decade, material, piece of furniture, animal. Ask three and push for specifics: "a 1970s Milanese espresso bar" beats "Italian". Treat the answers as clues to the brand's character, not as looks to reproduce.
- **The tension.** Which two qualities that rarely go together does this brand hold? Clinical and joyful, luxurious and irreverent, technical and tender.

### 7. Visual building blocks

Lock these while refining the chosen direction. Each gets options, a recommendation and its reason.

**Logo / identifier**
- **Types:**
  - wordmark: best for a distinctive, short name
  - lettermark or monogram: for long names, or when a small icon is needed
  - pictorial symbol
  - abstract mark
  - mascot or character: memorable and warm, but harder to keep consistent
  - emblem or badge: heritage and craft, but poor at small sizes
  - combination mark
  - dynamic or generative identity: changes with context around a fixed core
- **Build the idea from the brand's material:** the letters of the name, the product's shape, a tool or mark from the making process, a detail of the place, the core idea in one gesture.
- **Ask:** does the name need to be *read* (it's new) or only *recognized* (it's known)? Is a standalone icon needed? Which touchpoint is hardest?
- **Plan the system:** primary lockup, horizontal and stacked versions, symbol alone, favicon or app icon, one-color and reversed versions, clear space, minimum size.
- **Test it** against Sagi Haviv's criteria: appropriate, distinctive and memorable, simple. A logo can say very little, so decide which one idea it carries. Could someone doodle it from memory?

**Color**
- **Derive it.** Sample from the brand's world (its materials, place, product, process), then tune for contrast and production.
- **Strategies:**
  - one hero color owned outright and used with total consistency
  - monochrome plus one accent
  - an unexpected duo
  - full spectrum
  - muted or tonal
  - dark-mode first
  - a color-coded system for product lines
- **Ask:** the emotional target, which colors competitors already own, production limits (spot colors, embroidery thread, one-color receipts), dark mode, cultural meanings.
- **When recommending:**
  - Give hex values with roles: primary, secondary, accent, neutrals, and functional colors (success, warning, error, info).
  - Check contrast: body text ≥ 4.5:1, large text ≥ 3:1. Keep status colors distinguishable for color-blind users.
  - Treat neutrals as half the palette. Warm versus cool grays, and off-white versus pure white, carry a lot of personality.
  - Build tints in a perceptual color space (OKLCH) so they step evenly.
  - Flag that the same hex looks different on screen, on coated and uncoated paper, and on kraft, so print needs physical proofs and Pantone matching.

**Typography**
- **Classifications and how they read:**
  - geometric sans: modern, friendly, techy, and very common
  - grotesque / neo-grotesque: neutral, Swiss, confident
  - humanist sans: warm, readable
  - old-style and transitional serifs: literary, trustworthy, editorial
  - didone: fashion and luxury, but fragile at small sizes
  - slab: sturdy, industrial
  - monospace: technical, honest
  - display or experimental: personality, used sparingly
  - script or handwritten: personal, hard to scale
  - variable fonts: motion, responsive type
- **Choose for qualities:** the voice, the touchpoints, the scripts needed. Then check the choice isn't what competitors use.
- **Ask:** what is the licensing budget (free, commercial or custom)? Who will type with it? Non-designers in Google Docs or PowerPoint need fonts available there, or fallbacks.
- **Distinctiveness.** The most common faces (Inter, Montserrat, Poppins, Roboto, Open Sans, Lato, Playfair Display) are fine workhorses but won't make a brand distinctive. If you use one, let something else carry the personality.
- **Less-overused starting points.** Always verify the current license and script support.
  - *Free on Google Fonts:* Fraunces, Instrument Serif, Young Serif, Newsreader, Gloock, DM Serif Display, Bricolage Grotesque, Familjen Grotesk, Schibsted Grotesk, Space Grotesk, Syne, Unbounded, IBM Plex (Sans, Serif, Mono), JetBrains Mono
  - *Free on Fontshare:* Satoshi, General Sans, Switzer, Cabinet Grotesk, Clash Display, Zodiak, Erode, Gambetta, Boska
  - *Commercial:*
    - Klim: Söhne, Tiempos, Signifier
    - Grilli Type: GT America, GT Sectra, GT Alpina
    - Dinamo: ABC Diatype, ABC Favorit
    - Commercial Type: Canela, Druk
    - CoType: Aeonik
    - Pangram Pangram: PP Neue Montreal, PP Editorial New
- **Typographic signatures** can be the brand on their own: tight all-caps, a custom ligature, oversized numerals, a serif italic set against a grotesk, one altered letter in the wordmark that echoes the product.

**Shape language and graphic devices**
- **Corner radius** is a personality setting: 0 reads precise and architectural, 4–8px friendly-professional, full pill soft and playful. Pick one and apply it everywhere: buttons, photo crops, cards, die-cuts.
- **Base shapes:**
  - circles: community, completeness
  - squares: stability, order
  - triangles and arrows: direction, energy
  - organic blobs: approachable, but overused in tech
  - lines: precision
- **Graphic devices, each built from the brand:**
  - a frame derived from the mark
  - a crop rule (images always cropped into the symbol's shape)
  - a supergraphic: a giant fragment of the mark bleeding off the edges
  - a pattern built from a letter of the name or a mark from the process
  - a texture from the product's material
  - a highlight or underline treatment
  - labels as a system
  - color-block layouts

**Imagery**
- **Photography.** Decide:
  - the subject: people, product, place, process, details
  - the light: natural, flash, hard studio shadows
  - the grade: warm film, cool clinical, saturated, washed out
  - the composition
  - the casting: real customers or models

  Ban the clichés: handshakes, people pointing at laptops, glowing AI brains, smiling headset-wearing support agents.
- **Illustration styles:** flat vector, line, editorial hand-drawn, collage, risograph and grain, 3D or clay, isometric, pixel, technical or blueprint, scientific or botanical. Avoid flat faceless people with tiny heads and long limbs, often called "Corporate Memphis", which has become a cliché.
- **AI-generated imagery:** set a policy (allowed? disclosed?) and lock one consistent style if it's used.
- **Charts and data visualization** are a brand surface for B2B and M2M, so give them a style too.

**Iconography:** line or filled, stroke weight matched to the type, corners matched to the shape language. Draw custom icons, or adapt a library such as Phosphor, Lucide or Material Symbols.

**Layout, grid and spacing**
- Dense or airy? Centered and calm, or asymmetric and editorial? Type-led or image-led?
- Use a **spacing scale** built from one base unit (4 or 8 px), so the rhythm is consistent on every page.
- **Color proportion:** roughly 60% dominant, 30% secondary, 10% accent is a starting point.
- Whitespace signals confidence and luxury.

**Motion** is part of the identity, not decoration added at the end.
- **Three motion lenses, weighted like the design lenses.** These distill each designer's published articles, courses and talks; they didn't write or endorse this skill.
  - **Emil Kowalski: restraint.** *"Should this animate at all?"* Leads for developer tools, dashboards, enterprise and regulated B2B.
  - **Jakub Krehel: production polish.** *"Is this subtle and refined enough to ship?"* Leads for consumer apps, D2C, marketing sites and luxury.
  - **Jhey Tompkins: play.** *"What could this become?"* Leads for kids, culture and creative studios. Elsewhere keep it for onboarding, empty states, the 404 page and launches.

  As a rule of thumb, a Vignelli-led brand moves like Kowalski, a Rand-led brand like Krehel, and a Scher-led brand like Tompkins. State the motion weighting in the same recap as the design weighting.
- **Derive it from the personality.** Snappy and springy reads energetic or playful. A slow ease-out reads calm or premium. Linear reads mechanical.
- **Apply Emil Kowalski's frequency rule.** Actions people repeat all day (menus, toggles, tabs) get little or no motion. Anything started from the keyboard never animates. Rare moments (the logo reveal, a launch, onboarding, a success state) can be expressive. The best motion in everyday UI goes unnoticed: if people remark on an animation every time, it's too loud, unless delight is the point (kids, games, celebrations).
- **Time it by lens.** Kowalski-led: under 300 ms, around 180 ms for most UI. Krehel-led: 200–500 ms for smoothness. Tompkins-led: whatever serves the effect. Smaller elements move faster than large ones.
- **Choose easing by what the element is doing:**
  - entering: ease-out (fast start, gentle stop)
  - leaving: ease-in
  - changing while it stays on screen: ease-in-out
  - continuous loops and progress bars: linear
  - interactive elements: a spring without overshoot (`bounce: 0`), or an equivalent custom curve

  Always use custom `cubic-bezier()` curves, never the browser's default `ease`. Bounce and elastic easing belong only to playful brands and celebration moments, never on dropdowns, toggles, menus, modals or error states. For a playful brand in pure CSS, `linear()` can describe a bounce or spring.
- **Set motion tokens:** 2–3 durations (for example 150 ms small, 250 ms medium, 400 ms large) and 1–2 custom easing curves.
- **Enter and exit:**
  - a standard entrance combines opacity 0 → 1 with a small rise (about 8 px → 0); a slight blur (4 px → 0) makes the element seem to come into focus, but use it on a few hero moments, not every section
  - exits are quieter than entrances: less movement, shorter, because attention has already moved on (unless the exit itself matters, such as a deliberate dismissal or deletion)
  - scale animations start from about 0.9–0.95, never from zero
  - things grow from where they come from: a dropdown opens from its trigger (`transform-origin: top center`), not from its own center
- **Feedback:**
  - buttons press in slightly on `:active` (`scale(0.97)`)
  - hover changes take 150–200 ms rather than snapping
  - icon swaps such as copy → check cross-fade with opacity and a small scale, so the change registers
- **Build it to perform:**
  - animate only `transform`, `opacity`, `filter` and `clip-path`, never `width`, `height`, `top` or `left`
  - use `clip-path: inset()` for image and section reveals
  - use CSS transitions rather than keyframes for anything a user can retrigger, so the motion can change course mid-flight instead of jumping
  - keep `will-change` for the few elements that need it
- **Pick one signature behavior,** such as how the logo resolves or how panels arrive, and reuse it.
- **Respect reduced motion** in everything you build. Put movement inside `@media (prefers-reduced-motion: no-preference)`, or under `reduce` replace it with a plain fade or an instant change. Avoid vestibular triggers (big zooms, spins, parallax), and give any loop a way to pause.

A starting point for motion tokens in a mockup (tune the values to the lens weighting):

```css
:root {
  --dur-sm: 150ms;
  --dur-md: 250ms;
  --dur-lg: 400ms;
  --ease-out: cubic-bezier(0.22, 1, 0.36, 1);    /* entering */
  --ease-in: cubic-bezier(0.55, 0, 1, 0.45);     /* leaving */
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1); /* changing in place */
}
@media (prefers-reduced-motion: no-preference) {
  .reveal { opacity: 0; transform: translateY(8px);
            transition: opacity var(--dur-md) var(--ease-out),
                        transform var(--dur-md) var(--ease-out); }
  .reveal.is-in { opacity: 1; transform: none; }
}
```

**Sound** (video, apps, retail, podcasts): a 2–3 second sonic logo, UI sounds, a music mood.

**Materials and finishes** (physical brands):
- Paper: uncoated reads natural and crafted; coated reads sharp and commercial.
- Finishes: foil, emboss and deboss, spot UV, letterpress, edge painting.
- Substrates: kraft, recycled, metal, wood, fabric.
- A sustainability stance, kept honest.

### 8. Verbal identity (usually worth one round)

Visual and verbal identity have to agree. A playful look with stiff copy feels fake.
- Tone sliders: formal ↔ casual, serious ↔ funny, respectful ↔ irreverent, enthusiastic ↔ matter-of-fact.
- Words to own; words to ban.
- Tagline, if any; naming conventions for products and plans.
- Test: rewrite one boring line ("Your order has shipped", "Error 404", "Thanks for subscribing") in the brand's voice.
- **For M2M / MCP, the verbal identity is most of the brand.** Settle:
  - the tool-naming scheme
  - a house style for tool descriptions (what each must say, in what order)
  - a consistent parameter vocabulary
  - the voice of error messages

### 9. Practicalities and constraints

- **Budget and timeline.** These decide custom type, print finishes, photo shoots and illustration commissions.
- **Who maintains the brand?** A founder in Canva needs a simple, template-friendly system. An in-house team can run a richer one.
- **Tools in use** (Canva, Figma, Google Workspace, PowerPoint, Shopify, Webflow…). Fonts and colors must work in them.
- **Existing assets** that must be kept or used up.
- **Accessibility beyond the baseline:** older audiences, low vision, dyslexia-friendly needs.
- **Legal.** Trademark searches for the name and mark belong to a professional: flag the need, don't give legal advice. Check font and image licenses.
- **Rules from a parent brand, franchise or partner.**
- **Mockup content.** The name, title and contact details for the business card; the main offer and headline for the landing page; a real topic for the slides. Ask once near the end of the interview. If the user would rather not say, use clearly marked placeholders.
- **Success criteria.** How will they know in six months that the brand works? It's recognized without the logo? The deck lands? People pick it off the shelf? Agents keep choosing the server?
