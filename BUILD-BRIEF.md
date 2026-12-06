# Selah — Master build brief

## Purpose and identity
Selah: a casual Catholic’s guide to the Rosary as a foundation for meditation and a deeper exploration of the mystery of existence. Secondary motto: Pause. Reflect. Wonder. A private, contemplative, mobile-first sanctuary. No login or backend required.

## Visual design
Deep cobalt and ultramarine, ivory typography, antique gold, jewel-toned accents; expressive biblical art inspired by the luminous atmosphere of the Reims Cathedral stained glass, without literal window frames, arches or architectural borders. Art should blend into the page. The twenty approved paintings are now supplied as image assets; the website uses these exact paintings according to the artwork specification below. Gentle bead illumination, accessible contrast, reduced-motion support.

## Content
Include full traditional English Catholic prayers: Sign of the Cross, Apostles’ Creed, Our Father, Hail Mary, Glory Be, optional Fatima Prayer, Hail Holy Queen and closing prayer. Include all 20 Joyful, Luminous, Sorrowful and Glorious mysteries. Each mystery must clearly describe the event, give its Scripture or traditional reference, explain its spiritual fruit in one concise sentence, offer a short meditation and a question. Themes: family, friendship, romantic and other relationships, God/Higher Power, consciousness, suffering, love, mortality, identity, faith, doubt and existential wonder. Maintain Catholic foundations without prescribing personal feelings. Do not assume the reader has children, a spouse, or a particular family structure. Use loved ones or people we care about where appropriate. Preserve Mary’s motherhood and other parent-child relationships within the biblical stories and use imaginative reflections on those moments to explore universal human experiences of love, vulnerability, wonder and letting go.

## Schedule
Monday/Saturday Joyful; Tuesday/Friday Sorrowful; Wednesday/Sunday Glorious; Thursday Luminous. Optional traditional Sunday override: Advent Joyful, Lent Sorrowful. Manual selection always available.

## Prayer flow
Opening: Sign of the Cross, Creed, Our Father, three Hail Marys (faith, hope, charity), Glory Be. Each decade: announce and explain mystery, Our Father, ten Hail Marys, Glory Be, optional Fatima Prayer. Closing: Hail Holy Queen, closing prayer, Sign of the Cross.

## Latest UX revision
One stationary Hail Mary screen per decade. Each Amen tap marks exactly one completed bead and updates the counter in place, without scrolling or replacing the prayer. The tenth tap advances to Glory Be. Back reverses progress, including returning from Glory Be. Save every step locally. Keep the story, virtue and contemplation question visible. Standard font and compact spacing should aim to fit a normal iPhone viewport; allow scrolling when needed for accessibility. Never truncate prayer text. Preserve mystery library, intentions, settings, resume and manual choice.

## Deployment
Static HTML/CSS/JavaScript, relative paths for GitHub Pages project sites, web manifest and icon for home screen installation, service worker for offline caching. Verify on iPhone Safari and installed home-screen mode, including all five decades, resume, undo, optional Fatima prayer, seasonal selection and offline loading. Do not claim device testing until completed.

## Approved artwork — all twenty mysteries
Use the original approved Joyful/Sorrowful collection (not the later smiling revision) and the matching Glorious/Luminous collection. Both original contact sheets are included in `references/` for visual verification. The individual caption-free crops are in `artwork/`. Preserve the expressive, loosely impressionistic brushwork, simplified faces, subdued expressions, symbolic compositions and cobalt, gold, cream and muted red palette. Do not regenerate, add smiles, beautify faces, or add architectural frames. Keep titles as accessible HTML text, not embedded in the paintings.

Show the appropriate painting at each mystery introduction and in its library entry; use the fixed Assumption painting on the home screen. Keep full artwork visible where practical, softly blending edges into the blue interface. Avoid large artwork in the stationary Hail Mary view so all prayer text and beads remain readable; preserve the artwork toggle. Use relative paths, descriptive alt text and cache the assets for offline use. Update the service-worker cache version when integrating.

### Asset mapping (in decade order)

**Joyful**
- 1. `joyful-01-annunciation.jpg`
- 2. `joyful-02-visitation.jpg`
- 3. `joyful-03-nativity.jpg`
- 4. `joyful-04-presentation.jpg`
- 5. `joyful-05-finding-in-the-temple.jpg`

**Sorrowful**
- 1. `sorrowful-01-agony-in-the-garden.jpg`
- 2. `sorrowful-02-scourging-at-the-pillar.jpg`
- 3. `sorrowful-03-crowning-with-thorns.jpg`
- 4. `sorrowful-04-carrying-of-the-cross.jpg`
- 5. `sorrowful-05-crucifixion.jpg`

**Glorious**
- 1. `glorious-01-resurrection.jpg`
- 2. `glorious-02-ascension.jpg`
- 3. `glorious-03-descent-of-the-holy-spirit.jpg`
- 4. `glorious-04-assumption.jpg`
- 5. `glorious-05-coronation-of-mary.jpg`

**Luminous**
- 1. `luminous-01-baptism-of-the-lord.jpg`
- 2. `luminous-02-wedding-at-cana.jpg`
- 3. `luminous-03-proclamation-of-the-kingdom.jpg`
- 4. `luminous-04-transfiguration.jpg`
- 5. `luminous-05-institution-of-the-eucharist.jpg`

### Asset limitations
The individual images are cropped from the approved contact sheets, approximately 288–304 pixels wide by 365–411 pixels tall. They are appropriate for modest mobile display, not large high-resolution prints. Original sheets are retained. This release integrates all twenty assets into the website and offline cache. Physical iPhone and deployed offline testing remain outstanding.

## Homepage and app icon
Use the approved Assumption painting as the fixed, unframed homepage artwork and use the approved abstract close-up of golden rosary beads and a plain cross trailing beyond the edges on a textured cobalt background as the iPhone icon. Immediately beneath Selah, retain the motto “Pause. Reflect. Wonder.” followed by the existing tagline. At the bottom of the homepage, below navigation, display a discreet definition in small gold lettering: “Selah · Hebrew. Understood to mean pause, reflect, and contemplate.” Mystery introductions retain their corresponding artwork.


## Ownership and publication
Free personal use, reserved applicable rights; no open-source license. See LICENSE, PRIVACY.md, TERMS.md, CREDITS.md and APP-STORE-BRIEF.md. Privacy, About and Terms are linked from the home and settings screens. Settings offers deletion of saved local records. Before publishing, confirm owner name, support contact, prayer translation permissions and name clearance. Native app is not built.
