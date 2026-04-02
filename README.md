# HEARTH
### Home Environment Analog for Remote Terrestrial Habituation

> *A human-centered platform for deep space psychological wellness — built on the insight that home is not a place, but a neurological signature.*

---

## The Problem

Artemis II launched April 1, 2026. Four astronauts are currently 240,000 miles from Earth on humanity's first crewed lunar mission in 53 years.

The psychological challenge of long-duration spaceflight is rarely about boredom or danger. It's about **sensory belonging** — the loss of the ambient texture of home. The specific sound of a refrigerator. The smell of morning coffee. The weight of a familiar mug. The particular quality of afternoon light in a kitchen.

No amount of video calls or digital messages restores that. HEARTH takes a different approach: **presence over communication.**

---

## What It Does

HEARTH is a five-module platform grounded in neuroscience, space psychology research, and human-centered design. Each module addresses a specific dimension of the home-presence deficit experienced in deep space.

### 🏠 Presence — Ambient Home Window
A canvas-rendered home scene that redraws in real time based on the family's actual local time of day. Dawn light, midday brightness, golden afternoon, nighttime lamp glow. Alongside it, an AI inference engine (Claude API) generates present-tense descriptions of what the family is most likely doing right now — not messages, but passive witnessing.

### 🔊 Acoustic — Sound Ecology Engine
Web Audio API synthesizes the ambient acoustic texture of specific home rooms in real time. Living room HVAC hum (300Hz pink noise), refrigerator compressor (60Hz oscillator with harmonics), bedroom near-silence, backyard birdsong. Individual layer mixing with master volume control. Four room profiles.

### 🕐 Temporal — Circadian Synchronization
Dual analog clocks (spacecraft UTC + family local time) rendered on canvas and ticking in real time. A 24-hour circadian phase wheel overlays both sleep/wake cycles. A personalized light therapy prescription anchors the astronaut's biological clock to their family's actual daily rhythm — not abstract "Earth time."

### 🧪 Olfactory — Scent Protocol
An evidence-based olfactory anchoring system. Smell is the only sense that bypasses the thalamus and reaches the limbic system directly. Pre-mission scent profiles (partner's perfume, morning coffee, child's shampoo) are packaged as vials and deployed on a protocol designed to prevent habituation: maximum 2 uses per vial per 72 hours. Includes deployment log, efficacy tracking, and countdown scheduler.

### 📦 Archive — High-Valence Object Registry
A structured catalog of the astronaut's highest-neurological-weight personal objects selected pre-mission. Not souvenirs — functional objects carrying specific proprioceptive and olfactory memory. Each entry documents the sensory vocabulary of the object and its psychological function.

---

## Design Philosophy

HEARTH was built using a **human-centered design** approach informed by empathy-first thinking — the discipline of sitting with what a person *feels* before reaching for what they *need* functionally.

The design challenge was reframed from:
> *"How do we keep astronauts entertained and connected?"*

To:
> *"What does it feel like to watch your daughter wave goodbye from 240,000 miles away — and what can we actually do about it?"*

That reframe changes everything. It moves the solution space from communication infrastructure to **sensory restoration**.

---

## Scientific Foundations

| Module | Research Basis |
|--------|---------------|
| Acoustic | Bregman (1990), Auditory Scene Analysis; acoustic ecology studies in isolated environments |
| Olfactory | Limbic bypass pathway; McLean's triune brain model; NASA analog mission olfactory studies |
| Temporal | Circadian disruption in spaceflight (Strangman et al., 2014); chronobiology of isolation |
| Presence | Attachment theory; passive co-presence research; ISS long-duration mission psychology reports |
| Archive | Proprioceptive memory encoding; object attachment (Winnicott, 1953); pre-mission object selection protocols |

---

## Tech Stack

- **Vanilla HTML/CSS/JS** — single-file, zero dependencies, runs in any browser
- **Canvas API** — home scene rendering, analog clocks, circadian wheel
- **Web Audio API** — real-time generative soundscapes
- **Claude API (Anthropic)** — AI home intelligence inference engine
- **Google Fonts** — Playfair Display, IBM Plex Mono

---

## Inspiration

Built in response to the Artemis II launch (April 1, 2026) and informed by coursework in empathy and human-centered design under **Prof. Vidya Haran**. The question her class kept returning to — *what does the person actually feel?* — is the question HEARTH was built to answer.

---

## Future Development

- Voice memo recording for family to leave ambient audio logs
- Integration with smart home sensors for live family activity detection
- Personalized AI family profile built from pre-mission interviews
- Biometric feedback loop (HRV, cortisol) to trigger appropriate sensory protocols
- Multi-crew support with crew cohesion monitoring

---

## License

MIT — open for research, adaptation, and collaboration.

---

*"The most important design question for deep space isn't how fast data travels between spacecraft and Earth. It's what it feels like to be that far from everything that means safety — and what we can do about it."*
