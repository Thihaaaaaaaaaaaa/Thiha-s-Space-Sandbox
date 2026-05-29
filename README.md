# ORRERY — A Telescope to the Edge of Existence

An interactive, cinematic 3D visualization of the observable universe, built with Three.js.
Zoom seamlessly through five cosmic scales — Solar System → Nearby Stars → Milky Way →
Local Group → the cosmic web of the Observable Universe. Click any astronomical body to
open an illustrated **parchment dossier** with real physical data and live history.

## Run locally

```bash
npm start        # serves on http://localhost:3000
```
You can also open `index.html` directly, but serving it is recommended so the parchment
art (in `assets/`) and the live data fetches behave exactly as in production.

## Deploy on Render

Ships a zero-dependency Node server, so it deploys with **no build step**.

- **Blueprint:** push to a Git repo → Render → *New → Blueprint*. `render.yaml` does the rest.
- **Manual Web Service:** Runtime *Node*, Build Command *(empty)*, Start Command `node server.js`.
- **Static Site:** Publish Directory `.` (root). Make sure the `assets/` folder ships with it.

## "Is this static? How does it work?"

It's a **client-side app** — all the 3D, physics motion and UI run in your browser. There is
no game engine or backend doing the simulation. Two things come over the network:

1. **Libraries** (Three.js, GSAP) load from a CDN.
2. **Live encyclopedia data** is fetched on demand when you click a body.

The astronomy works as a **hybrid**, so it's genuinely useful offline *and* richer online:

- **Baked-in physics** — radius, mass, gravity, day/year length, temperature, moon counts and
  a radiation/magnetosphere note are stored in the app for every major body. These are physical
  constants, so they never go stale and need no API key. This is what fills the left "Almanac"
  page instantly.
- **Live history** — the right "Encyclopædia" page is pulled at click-time from **Wikipedia's
  REST summary API** (`en.wikipedia.org/api/rest_v1/page/summary/…`). It's free, needs no key,
  is CORS-enabled, and returns an overview paragraph plus a thumbnail. If you're offline or a
  page isn't found, the dossier silently falls back to the baked text. Content is shown with
  attribution (Wikipedia, CC BY-SA).

### Optional: live orbital figures (Solar System OpenData)
The [Solar System OpenData API](https://api.le-systeme-solaire.net) can supply live gravity,
radius, temperature and moon counts. As of late 2025 it requires a **free bearer token**. To
enable it, grab a token from their *generatekey* page and paste it into the top of the script:

```js
const SOLAR_API_TOKEN = 'your-token-here';
```
When set, matching almanac values are refreshed live and tinted green. Left blank (the default),
the app uses the baked constants — no key, no setup.

> Want zero-config live data with **no key at all**? Wikipedia already covers it. The Solar
> System API is only needed if you specifically want live orbital numbers rather than baked ones.

## The parchment "book" dossier

Click any body and a hand-illustrated journal swings in: an arched **banner** holds the name,
a **ribbon** tag shows its type, a left page lists the **almanac** (physics + radiation), the
right page tells its **history**, and a wax **seal** stamps it shut. The art is sliced from the
uploaded paper-UI sprite sheets into `assets/` (`page`, `banner`, `ribbon`, `bookmark`, `seal`).

## Controls

| Action | Result |
| --- | --- |
| **Scroll / pinch** | Zoom between cosmic scales |
| **Drag** | Orbit the camera around the current focus |
| **Click a body** | Fly to it + open its parchment dossier |
| **Search bar** | Jump to any named object |
| **Layer toggles** | Orbits · Labels · Grid · Constellations · Expansion · Cinematic Mode |

## Cinematic rendering

Full-resolution post-processing: UnrealBloom, a film-grade pass (teal-orange grade, vignette,
chromatic aberration, animated grain), SMAA anti-aliasing, ACES tone-mapping with gentle
exposure breathing, letterbox bars and a slow idle camera drift. Toggle **Cinematic Mode** off
for a clean render.

## What's inside

- 12,000-point parallax starfield, spectral-class colours (O B A F G K M), twinkle
- Animated Solar System: 8 planets, moons, Saturn's rings, asteroid belt
- 120,000-particle Milky Way: spiral arms, dust lanes, golden core, Magellanic Clouds
- Local Group: Andromeda, Triangulum and ~50 dwarf galaxies
- Cosmic web: clusters, filaments and voids out to the 46-billion-ly horizon
- Procedural GLSL nebulae, depth fog, subtle cosmic-expansion drift
- Parchment book dossiers with baked physics + live Wikipedia history

## Notes on scale

True cosmic distances span ~40 orders of magnitude, which no single floating-point coordinate
space can hold. ORRERY uses a continuous *field-of-view* value (log₁₀ light-years) that
crossfades five purpose-built layers — the classic "powers of ten" technique — so the journey
feels seamless while staying numerically stable. Distances and relative positions are accurate
to scale within each layer; some body *sizes* are exaggerated for visibility.

## Credits

Three.js · GSAP · Wikipedia REST API (CC BY-SA) · Solar System OpenData (optional) ·
paper-UI sprite art provided by the user.
