# Pre-Telescopic Astronomy — Interactive 2D / 3D Star Atlas

> **How humanity decoded the Universe before the telescope (6th c. BCE – 1609 CE)**
>
> **[Live Demo (English)](https://mortedancer.github.io/pre-telescopic-astronomy/)** · **[Живое демо (Русский)](https://mortedancer.github.io/pre-telescopic-astronomy/ru.html)** · **[Читать на русском (README.ru.md)](./README.ru.md)**

An interactive, **100% self-contained** HTML5 & Three.js educational atlas demonstrating how ancient and Renaissance astronomers — armed only with shadows, brass arcs, centuries-old eclipse records, and geometry — reached remarkably accurate conclusions about our planet and the cosmos (as well as rational misconceptions that later fell to observation).

- **Zero external dependencies:** Three.js (v0.149.0) is bundled inline in both `index.html` and `ru.html`. Download and open either file directly in any browser — works completely offline.
- **Dual 2D + 3D views:** Every simulator switches smoothly between a crisp HiDPI 2D geometric diagram and an interactive 3D Three.js scene with procedural planetary textures so axial rotation is immediately visible.
- **Bilingual (EN / RU):** Built-in `EN | RU` language switcher in the navigation bar.

---

## Preview

| Eratosthenes: Earth's Circumference (3D) | Aristarchus: Lunar Quadrature (3D) |
| :---: | :---: |
| ![Eratosthenes 3D](./assets/eratosthenes-3d.png) | ![Aristarchus 3D](./assets/aristarchus-3d.png) |

| Ptolemy vs Copernicus: Phases of Venus (3D) | Kepler: Elliptical Orbits & Equal Areas (3D) |
| :---: | :---: |
| ![Ptolemy vs Copernicus 3D](./assets/ptolemy-copernicus-3d.png) | ![Kepler 3D](./assets/kepler-3d.png) |

| Armillary Sphere (3D Instrument) | Planispheric Astrolabe (3D Instrument) |
| :---: | :---: |
| ![Armillary Sphere 3D](./assets/armillary-3d.png) | ![Planispheric Astrolabe 3D](./assets/astrolabe-3d.png) |

---

## Six Interactive 2D / 3D Simulators

Every widget features synchronized sliders, historical presets, live calculation readouts, Play/Pause animation, and 3D camera controls (drag to orbit, scroll to zoom, rotation speed slider, axial/equator overlay toggle, camera reset):

1. **Eratosthenes of Cyrene (~240 BCE) — Measuring Earth's Circumference**
   - Adjust the solstice shadow angle $\theta$ in Alexandria and the Syene–Alexandria baseline $d$; compare Egyptian vs Attic stadia and real modern coordinates.
   - 3D scene aligns Syene (24.1° N) and Alexandria (31.2° N) along the Nile on a textured Earth with toggleable diurnal rotation / noon lock.
2. **Aristarchus of Samos (~270 BCE) — Distances & Sizes of the Moon and Sun**
   - Explore the right triangle Earth–Moon–Sun at exact half-illuminated Moon ($\angle EMS = 90^\circ$) and see why $1/\cos(\alpha)$ explodes near $90^\circ$ ($87^\circ \rightarrow 19\times$ vs real $89.85^\circ \rightarrow 389\times$).
3. **Hipparchus of Nicaea (~130 BCE) — Precession of the Equinoxes**
   - Scrub from 3000 BCE to 14,000 CE to watch Earth's 23.44° axial cone trace the 25,772-year cycle past Thuban (Great Pyramid era), Polaris, and Vega, along with Spica's longitude drift.
4. **Ptolemy (~150 CE) vs Copernicus (1543) — Retrograde Motion & Phases of Venus**
   - Compare Mars's retrograde loop under Ptolemaic epicycles vs Copernican orbital overtaking.
   - Switch to **Phases of Venus (Galileo, 1610)** with a live *"Venus from Earth"* telescope inset showing why Ptolemaic Venus never exceeds a crescent (~35%) while Copernican Venus completes the full cycle.
5. **Tycho Brahe (1572 & 1577) — Diurnal Parallax of SN 1572 & the Great Comet**
   - Log-scale distance slider comparing 12-hour Earth-diameter parallax against Tycho's ~1–2′ naked-eye limit, showing how the Great Comet sliced straight through Aristotle's "crystal spheres."
6. **Johannes Kepler (1609, *Astronomia Nova*) — Elliptical Orbits & Law of Equal Areas**
   - Vary eccentricity from a Circle ($0.00$) to Mars ($0.093$), Mercury ($0.206$), and a Comet ($0.65$), toggle the circular-orbit overlay to inspect the famous **8 arcminutes** residual that broke circular dogma, and compare equal-area sectors $S_1 = S_2$ at perihelion and aphelion.

---

## Summary of Pre-Telescopic Discoveries & Misconceptions

The atlas includes a filterable registry of 14 major conclusions:

| Era | Thinker(s) | Conclusion / Hypothesis | Status |
| --- | --- | --- | --- |
| 6th–4th c. BCE | Pythagoreans, Aristotle | Spherical Earth (round lunar eclipse shadow, southern stars, hull-first ships) | **Confirmed** |
| ~240 BCE | Eratosthenes | Earth's circumference (~40,000 km via solstice shadows) | **Confirmed** |
| ~270 BCE | Aristarchus of Samos | Solar distance & size via lunar quadrature ($1/\cos\alpha$) | **Method valid / refined** |
| ~270 BCE, 1543 | Aristarchus, Copernicus | Heliocentric system | **Confirmed** |
| ~130 BCE | Hipparchus | Precession of the equinoxes (25,772-year cycle) | **Confirmed** |
| 8th–2nd c. BCE | Babylon & Ancient Greece | Saros eclipse cycle & Antikythera mechanism | **Confirmed** |
| 2nd c. BCE – 15th c. | Hipparchus, Ptolemy, Ulugh Beg | Star catalogs & 6-step magnitude scale | **Confirmed** |
| 1054, 1572, 1577 | Song China, Tycho Brahe | Supernovae (SN 1054, SN 1572) & interplanetary comets | **Confirmed** |
| 1609 | Johannes Kepler | Elliptical orbits & law of equal areas | **Confirmed** |
| 4th c. BCE – 16th c. | Aristotle, Ptolemy, Tycho | Geocentrism & "no visible stellar parallax" argument | **Refuted** |
| 4th c. BCE – 16th c. | Eudoxus, Aristotle | Solid crystal spheres & immutable heavens | **Refuted** |
| 4th c. BCE – 1543 | Plato, Ptolemy, Copernicus | Dogma of uniform circular motion, epicycles & equant | **Refuted** |
| 4th c. BCE – 16th c. | Aristotle | Comets & Milky Way as atmospheric phenomena | **Refuted** |
| Antiquity – 16th c. | Ptolemy, medieval cosmologists | Severely underestimated scale of the Universe | **Refuted** |

---

## Six Interactive 2D / 3D Pre-Telescopic Instruments

All 6 instruments in the Instruments section feature live physics/geometry sliders, presets, Play/Pause animation, and switchable 2D Canvas + 3D Three.js models (powered by a single shared WebGL context so all 12 3D scenes stay active with zero context loss):

- **Gnomon & Scaphe** (~15′–30′) — solstices, obliquity (23.5°), latitude, and Earth's circumference.
- **Dioptra & Jacob's Staff** (~10′–20′) — angular diameters of Sun & Moon (~0.5°), star separations.
- **Armillary Sphere** (~10′–15′) — direct ecliptic coordinates.
- **Planispheric Astrolabe** (~30′–1°) — portable analog stereographic sky computer.
- **Mural Quadrant** (Ulugh Beg 40 m radius; Tycho 2 m with transversals, ~1′–2′).
- **Tycho Brahe's Great Sextant** (~1′ — the physical resolution limit of the human eye).

---

## Running Locally

No build step, server, or internet connection required:

```bash
git clone https://github.com/mortedancer/pre-telescopic-astronomy.git
cd pre-telescopic-astronomy
# Open index.html (English) or ru.html (Russian) directly in any modern browser
```

---

## License

Released under the [MIT License](./LICENSE).
