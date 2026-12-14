# ACES V7.7 - 3D resilience update

Extract and upload all contents to the repository root. For GitHub Pages deploy main / root. For local testing use a local HTTP server (python -m http.server 8000), then open http://localhost:8000.

Three.js and GSAP keep their original versions; dependency loading now tries jsDelivr and unpkg, with retries and timeouts. WebGL context restoration resumes the live renderer when possible. Internet and WebGL 2 are still required; remote images are unchanged. Reduced-motion preference is respected. Photo fallback remains for unsupported devices.

V8 adds Section 4 Our Story with independent reversible scroll motion. Section 5 is linked, not implemented. Founders card uses original logo as on reference.

V8.1: Section 4 photo gallery uses verified reference-site image URLs; remote images require internet. No founders portrait was supplied. Existing local stage photo is used as frame background.

V9: shared WebGL renderer, separate story scene, extruded typography, remote photos with local stage image fallback. Browser rendering not verified.

Sample screen photo references: Pexels 34612567 (Caleb Oquendo), 12046457 (S L V), 4472346 (Jimmy Tomas). Remote image loading is unverified; existing embedded fallback textures retained. These are illustrative stock images, not ACES portfolio photos.

Step 3: relocated milestone list to previous progress area; scroll-driven active milestone and year geometry; original scene transforms and screen textures unchanged.

Step 4.1: Restored two-column story and quote, gated milestone progress, centered title, reversible full-width expansion. Desktop DOM scroll checks passed with external resources disabled. Live WebGL not verified.


Step 4.2: integrated centered timeline heading into existing pinned stage; removed separate heading viewport; quote fades during expansion; milestone reveal and progression start after full-width arrival. Original WebGL scene code and preceding sections unchanged. Desktop layout and reverse state tested offline in Chromium; live WebGL and remote textures not verified.

## Step 4.3 - Cinematic Section 3 to Section 4 handoff
Adds an isolated desktop scroll-driven transition across the final 88% of a viewport before Our Story enters. The outgoing production photo composition is temporarily carried forward in a masked visual surface while the existing Section 4 camera entrance runs underneath; the story copy is progressively revealed. Scroll position determines every state, including reverse. The approved Section 4.2 timeline and original section markup remain unchanged. Mobile and reduced-motion retain the original layout. Layout/progression tested in Chromium using local HTML with external resources blocked; live WebGL and remote photographic textures were not verified.

Step 4.4: Scroll-driven cinematic sweep, blackout, centered 1992 reveal and architectural arrival. Desktop uses the existing shared Three.js sculpture; mobile/reduced motion retains the existing layout.

Step 4.5: Extended blackout handoff runway, retimed overlapping reveal and motion curves, exact destination DOM bounds, stable portal render buffer, and matching edge shading. Live WebGL not verified.

Step 4.6: Pinned cinematic sweep. The production section's final viewport is held stationary using scroll-linked translation beginning exactly when its lower edge reaches the viewport bottom. A directional black wipe follows the red/white sweep; the pin releases behind the completed blackout. The fixed transition overlay continues through the centered sculpture reveal, hold and architectural arrival. Native scroll remains available and reverse scrolling restores the same states. Desktop layout/progress checked in Chromium with external resources blocked; live WebGL and texture rendering not verified.

Step 4.7: Camera pullback and delayed reframing. The original 1992 mesh stays fixed at its final world-space position and rotation; camera distance and target change with independent scroll curves. The pinned sweep and blackout are retained. Live WebGL visual verification not performed.


Step 4.8: Illuminated Architectural Timeline bar only. The existing milestone state drives a reversible red progress ruler and pointer; all milestone thresholds, original copy, 3D scene, transitions, and mobile/reduced-motion fallback remain unchanged.

## Step 4.9 — Section 5 / Sequential Production Vault
Adds an isolated sticky scroll sequence with mechanical doors, procedural Three.js equipment, one active category at a time, and reversible equipment disassembly. Existing section scripts are unchanged; Gear links now target the new local section. The source screenshot is used for the four brand artwork crops (low resolution; replace with approved original high-resolution logos). Audio names cross-checked against ACES public services page. The original draft's equipment stats are retained in their corresponding chapters. The mobile/reduced-motion version is static. WebGL fallback is an illustrative SVG. Procedural equipment is not vendor-certified photorealistic asset geometry. The next section remains a link to the original draft.

Step 4.9.1: inline Section 5 CSS and scroll controller for local Chrome compatibility; static visible fallback before initialization.


## Step 4.9.2 - Frameless Section 5
Full-viewport transparent canvas, right-offset camera composition, soft environmental mask and radial floor fade. Existing door, chapter and equipment animation timing retained. Earlier sections unchanged. Mobile/reduced-motion static layout retained.

## Step 4.9.3 — individual brand-name showcase
Replaces screenshot crops in the rendered Section 5 with independent, crisp HTML brand-name wordmarks (not official trademark artwork). Original crop files remain in assets for reference only. Audio brand names are supported by ACES services page and redesign copy, with JBL visibly identifiable in supplied screenshot. Avolites and Blackmagic are supported by ACES careers page; AJA and CM are visibly identifiable in supplied screenshot; Encore is named on ACES services page. Other screenshot logos were not legible enough to identify reliably, so the original inventory is not fully reproduced. Authentic logo artwork could not be downloaded in this environment.
Sources: https://www.acesny.com/copy-of-services ; https://www.acesny.com/copy-of-contact-1 ; https://aces-redesign-preview-26929.netlify.app/ ; supplied Section 5 screenshot.
Scroll controller uses individual deterministic staggered opacity and translation with no changes to 3D geometry, camera, or timing. Mobile/reduced-motion fallback uses one open category accordion.

## Step 5.0 - Our Work / Cinematic Gallery Experience
Added Section 6 with a scroll-controlled lighting-bloom handoff, full-screen event image, expanding photo accordion, and editorial gallery. Includes category filters, automatic featured-image rotation with hover/focus pause, and image dialog navigation. The desktop entrance is reversible; mobile/reduced-motion uses a static responsive gallery. Existing gear code and assets are retained; the handoff temporarily compensates the gear pin's vertical position. Work links now point to the local section.

Five image URLs were verified against the original ACES preview website: lighting.jpg, home-2.jpg, work/w01.jpg, video-walls.jpg and house-dark.jpg. These are remotely hosted, not bundled; network access is required. The original complete portfolio manifest and commencement photography were unavailable, so the commencement filter displays an explicit unavailable message rather than an invented photo. The accordion uses five photographs across four verified categories. The lighting handoff is a CSS bloom over the existing stage, not a geometric match cut or independently rotating Three.js fixtures. Browser navigation was blocked by environment policy; live WebGL, image loading, and gallery interaction were not verified. JavaScript syntax and archive integrity were checked.

## Step 5.1 — Living Convention Center
Adds Section 7 only: portfolio image handoff, procedural Three.js architectural exterior and three interior levels, reversible scroll cutaway, room highlights, partnership counter, original CTA and testimonials. The geometry is conceptual, not a surveyed or photorealistic Albany Capital Center model. The gallery image and Three.js imports are remote; SVG fallback included. Section 8 is not implemented; the package CTA links to the original preview.

## Step 5.2 - Architectural Continuum
Replaces the Section 6-to-7 photo handoff with a shared gallery exit, red light sweep, structural line reveal and materialization of the existing Three.js model. No gallery image is cloned or transformed into the building. Existing room sequence, copy, links and assets retained. Desktop scroll progress drives the entire transition in both directions. Mobile/reduced-motion retains static layout. Model is conceptual; live browser/WebGL testing remains outstanding.


## Step 5.4 - Seamless Vault Closure
Removed the Section 4 equipment navigation strip. A desktop-only 90svh extension keeps the existing timeline pinned at TODAY while a viewport overlay reuses the original vault door styling. Closed doors conceal the normal document handoff, then the original Section 5 opening sequence resumes. Reverse scroll derives all positions from scroll geometry; mobile and reduced-motion users get a direct transition without the strip. The original equipment motion and other sections are unchanged.
