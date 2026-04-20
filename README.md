# Wearable
### *Wear the Moment.*

---

## Tagline

Wearable is an adaptive digital fashion magazine that responds to your body, environment, and emotional state, transforming passive content consumption into an immersive, embodied human computer interaction.

---

## Project Description

Wearable is a web-based interactive media installation built as a digital fashion magazine. Rather than presenting static editorial content, the site functions as a living interface where user behavior directly shapes what they see, hear, and experience in real time.

**Key features:**

- **MediaPipe Face Mesh Fitting Room** — real-time facial landmark detection (468 points per frame) enabling virtual try-on of CBK-inspired accessories: oval sunglasses, a tortoiseshell headband, and a Mood Lighting filter that reads your environment's ambient brightness and overlays a corresponding color palette on your face
- **Scroll Velocity Detection** — fast scrolling compresses the editorial layout; slow scrolling expands it. The site literally breathes with the user
- **Mood-Adaptive System** — four editorial moods (Minimal, Bold, Dreamy, Power) transform the site's entire color palette per mood
- **Web Audio API Sound Design** — each mood has its own sonic identity, switching instantly on user selection
- **Live HCI Feedback Panel** — a persistent overlay displaying scroll velocity, scroll mode, face mesh status, current mood, and audio state — making the system's inner workings visible to the user
- **Floating Compliments** — the Fitting Room surfaces elegant editorial affirmations ("Looking chic.", "Wear the moment.") that cycle continuously while the camera detects a face

---

## Target Audience

Wearable is designed for fashion-forward digital natives, people who consume fashion media online and are interested in the intersection of technology, identity, and self-expression.

**Context of use:**
- Personal exploration of fashion identity through interactive digital media
- Educational demonstrations of novel HCI principles in creative technology contexts
- Digital fashion editorial experiences at the intersection of media design and embodied computing

---

## Motivation

This project was motivated by three intersecting interests: a passion for fashion and digital storytelling, a curiosity about how interactive design influences emotional engagement, and an interest in pursuing a career in marketing and brand experience.

**Problems being addressed:**
- Fashion media is almost entirely passive: users scroll and consume without any meaningful interaction
- Digital magazines fail to leverage the camera, microphone, and motion capabilities of modern devices
- There is a gap between the emotional resonance of physical fashion experiences and the flatness of digital ones

**Research questions explored:**
- How can human-centered design and cybernetic systems transform passive fashion media consumption into an adaptive, emotionally resonant interaction?
- How does scroll behavior, environmental light, and physical presence change the way a user experiences editorial content?
- Can a website feel like it is *reading* the user — and does that change how the user feels about themselves?

---

## Human-Centered Design Analysis

### Affordances
- The large *Wearable.* masthead signals an editorial experience, not a utility interface
- The "Allow Camera" button in the Fitting Room affords webcam-based interaction
- Mood buttons afford palette and audio switching across four distinct emotional registers
- Scroll affords navigation and invisibly, real-time layout and sound modulation

### Anti-Affordances
- There is no traditional navigation bar during the editorial experience. the absence communicates that linear browsing is not the intended mode
- The Fitting Room has no "capture photo" button, it is a mirror, not a camera. The experience is ephemeral by design
- No volume control is shown, the audio is intentionally subtle and ambient, not the focus

### Intentional Constraints
- Audio requires a user click to unlock (browser security constraint, reframed as a moment of intentional engagement with the site)
- Camera access requires explicit permission — privacy is protected by design, and the prompt communicates that no data is recorded or uploaded
- The Fitting Room is positioned deep in the page — users must scroll through the editorial content to reach it, requiring physical and temporal commitment

### Signifiers
- The live HCI panel in the bottom right corner makes system state continuously legible — users can see scroll velocity, layout mode, face mesh status, current mood, and audio state at all times
- The animated green pulsing dot on "Face Detected" communicates successful detection
- The blue pulsing dot on "Initializing face mesh" communicates loading state
- Mood buttons use emotional words (Minimal, Bold, Dreamy, Power) rather than technical descriptions — communicating feel, not function
- The "CBK — WEARABLE" watermark on the camera feed signals the editorial frame of the fitting room
- Brightness readout text on the Mood Lighting filter ("BRIGHTNESS: 142 / 255") makes the system's environmental sensing legible

### Visual, Spatial, Auditory, and Interactive Cues
- **Visual**: Cormorant Garamond italic typography signals editorial luxury; cream palette signals calm; black palette signals drama
- **Spatial**: The page is structured as a vertical editorial journey — hero → article → fitting room → accessories edit
- **Auditory**: Each mood plays a distinct ambient track; the shift is immediate on button click
- **Interactive**: Floating italic compliments ("Effortlessly you.") appear during camera interaction, creating a sense of the site responding personally to the user

### System Response to User Input
| User Input | System Response |
|---|---|
| Slow scroll | Layout expands, cards grow taller |
| Fast scroll | Layout compresses, cards shrink |
| Click mood button | Palette transforms, audio track switches |
| Camera detected | Face mesh dots appear, filter activates |
| Bright environment | Mood Lighting shows Minimal overlay |
| Dark environment | Mood Lighting shows Bold overlay |
| Face present | Compliments cycle every 7.5 seconds |

### Forms of Feedback
- **Visual feedback**: Layout compression, palette transformation, face mesh dot overlay, brightness readout, mood label on camera feed
- **Auditory feedback**: Ambient track switches per mood selection
- **Linguistic feedback**: Floating editorial compliments; status text in the HCI panel and fitting room controls
- **Structural feedback**: The HCI overlay panel provides continuous real-time system state

### Feedback Loops
1. **Scroll loop**: User scrolls → velocity detected → layout compresses or expands → user intuitively adjusts scroll speed in response
2. **Mood loop**: User selects mood → palette and audio shift → emotional state is influenced → user may re-select or stay
3. **Brightness loop**: Environment brightness → Mood Lighting filter samples pixel data → overlay color and label shift → user may move to adjust their lighting
4. **Face detection loop**: User positions face → landmarks detected → filter tracks and overlays → compliments appear → user engages longer

---

## Installation

### Prerequisites
- Node.js v18 or higher
- npm

### Setup

```bash
git clone https://github.com/lilymartinez/wearable-magazine
cd wearable-magazine
npm install
```

### Run locally

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

> **Note**: Camera features require a secure context (HTTPS or localhost). Allow camera access when prompted by the browser. No video data is recorded or transmitted.

---

## Usage

1. **Enter the site** — the *Wearable.* masthead fades as you begin to scroll
2. **Scroll slowly** — feel the layout breathe and expand
3. **Scroll quickly** — watch the layout compress in real time via the HCI panel
4. **Click anywhere** to unlock ambient audio
5. **Click a mood** from the strip at the bottom of the page — Minimal, Bold, Dreamy, or Power — to shift the palette and soundtrack
6. **Scroll to The Fitting Room** and click "Allow Camera"
7. **Select a filter** — CBK Shades tracks your eyes, Mood Lighting reads your environment, Silk Headband tracks your crown
8. **Try Mood Lighting** by covering and uncovering your camera — watch the brightness reading and overlay shift in real time
9. **Stay still** — compliments will begin to appear as the system recognizes your presence

> Screenshots and a demo video are available in the `/docs` folder of this repository.

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Acknowledgments

### Technologies & Languages
- [SvelteKit](https://kit.svelte.dev/) — web framework
- [MediaPipe Face Mesh](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) — real-time facial landmark detection (468 landmarks)
- [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) — ambient sound layer
- HTML5 Canvas API — real-time filter rendering
- JavaScript / Svelte 5 Runes — reactive state management

### Design & Typography
- [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) — display typeface
- [Jost](https://fonts.google.com/specimen/Jost) — body typeface

### Sources of Inspiration
- Carolyn Bessette-Kennedy — the aesthetic and editorial foundation of the project
- [Because Recollection](http://www.because-recollection.com/) — immersive web interaction reference
- System Magazine, i-D Magazine — editorial layout and typography references
- Don Norman, *The Design of Everyday Things* — HCD framework and vocabulary
- Norbert Wiener, *Cybernetics* — feedback loop theoretical foundation

### Audio
- Pixabay royalty-free ambient music (CC0 license)

---

## Roadmap

### Next steps
- Add remaining brand campaign sections (Alo Yoga, Lululemon, Zara x Ludovic de Saint Sernin)
- Add red carpet looks section with real editorial images
- Push to GitHub Pages for public deployment

### Planned features
- Mobile gesture support using device accelerometer data
- "Export your mood" — download your current Wearable palette as an image card
- Scroll-triggered reveal animations between editorial sections
- Pearl earring filter using MediaPipe ear landmark detection

### Future improvements
- Persistent mood memory across sessions using localStorage
- User mood history visualization — which moods you've visited most
- Expand Fitting Room with a full accessory library
- Sound design expansion — layered generative audio that evolves the longer you stay in each mood