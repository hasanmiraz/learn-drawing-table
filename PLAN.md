# DrawTab — Learn to Draw on a Drawing Tablet

A web platform that teaches complete beginners how to draw using a drawing tablet, with a
structured curriculum, hands-on practice directly in the browser, and AI woven through the
whole learning loop — most importantly, **AI that simplifies any image into beginner-friendly
practice stages**.

---

## 1. Vision

Most people who buy a drawing tablet give up in the first month for two reasons:

1. **The tablet itself feels alien** — hand-eye disconnect (drawing on the desk, looking at
   the screen), pressure sensitivity, shaky lines.
2. **They don't know what to practice** — they open a blank canvas, try to draw an anime
   character, fail, and quit.

DrawTab fixes both: a curriculum that starts with pure tablet-control drills and ramps up to
full illustrations, where **every exercise happens on an interactive canvas in the browser**
(the tablet works with zero setup via the Pointer Events API), and **AI acts as a personal
tutor** — breaking images down to the student's level, analyzing their strokes, and telling
them exactly what to work on next.

**Target user:** someone who owns (or just bought) a pen tablet/display (Wacom, Huion, XP-Pen,
iPad + Pencil) and can barely draw a straight line.

---

## 2. The Learning Process (Curriculum)

The curriculum is a linear track of **levels**, each made of short lessons + practice
exercises. Every exercise is done on the in-browser canvas and gets automatic feedback.

### Level 0 — Meet Your Tablet
- Setup check: pressure curve test, mapping/orientation, detecting the pen via Pointer Events
  (we read `pressure`, `tiltX/Y` and show the user their tablet is working).
- Hand-eye calibration games: follow the dot, connect the dots, stay-inside-the-tunnel.
- Pressure control drills: draw a line that fades from thick to thin, "pressure staircase".

### Level 1 — Lines & Strokes
- Straight lines (drawn from the shoulder), ghost strokes, long confident curves.
- C-curves, S-curves, ellipses, hatching at consistent spacing.
- **Auto-scored:** the app measures wobble, speed consistency, start/end accuracy.

### Level 2 — Basic Shapes & Construction
- Circles, boxes in rough perspective, cylinders, spheres with a horizon line.
- "Everything is made of shapes": tracing shape skeletons over real images (AI-generated
  breakdowns — see §3).

### Level 3 — Form, Light & Shading
- Value scales with pressure, shading a sphere/cube/cylinder, cast shadows.
- Using tablet pressure for soft/hard edges.

### Level 4 — Drawing Real Things
- Still life, plants, animals, hands, faces — each subject taught through the
  **AI image-breakdown pipeline**: silhouette → big shapes → simplified line art → detail.
- Trace → copy side-by-side → draw from memory (the three-stage method for every subject).

### Level 5 — Perspective & Scenes
- 1/2/3-point perspective, simple rooms and streets, composition basics.

### Level 6 — Style & Personal Work
- Line weight as style, inking, coloring basics, a guided "first finished piece" project.
- Graduation: portfolio page of everything drawn on the platform, with a
  day-1 vs. now comparison.

### Practice loop that runs through all levels
- **Daily warm-ups** (5 min): auto-generated drills weighted toward the user's weak spots.
- **Spaced repetition:** skills the user scored poorly on resurface in warm-ups.
- **Streaks, XP, badges** per skill (line control, pressure, proportion, shading...).

---

## 3. Where AI Fits (the differentiator)

### 3.1 AI Image Simplifier — "any image becomes a lesson" ⭐ core feature
The user (or the curriculum) picks any reference image. AI generates a **difficulty ladder**
from it:

1. **Silhouette** — one flat shape (learn overall proportion).
2. **Big construction shapes** — 5–10 circles/boxes/lines that build the subject.
3. **Simplified line art** — clean, low-detail contour version.
4. **Detailed line art** — full contours, no shading.
5. **Original** — the real photo/art with values.

Each rung becomes a canvas exercise in three modes: **trace over it** (low opacity underlay),
**copy it side-by-side**, then **draw it from memory**. The student climbs the ladder as they
improve, on the *same subject*, which makes progress visible and motivating.

*Implementation:* image-to-image models / edge detection (e.g., HED/line-art extraction via
Replicate or self-hosted ControlNet preprocessors) for line art rungs; a vision-capable LLM
(Claude) prompted to output the construction-shape rung as SVG primitives (circles, boxes,
guide lines) so it renders as an interactive overlay, not a raster.

### 3.2 AI Stroke Coach — feedback on *how* you draw
The canvas records every stroke as a time series: points, pressure, tilt, velocity.

- **Deterministic scoring first** (cheap, instant): wobble/smoothness (deviation from the
  fitted curve), pressure variance, closeness to the target path in trace mode, ellipse
  roundness, hatch spacing. No AI needed for these — pure math, runs client-side.
- **AI feedback on top:** the drawing (as an image) + the stroke metrics go to Claude, which
  returns human, encouraging, *specific* feedback: "your circles collapse on the lower-left —
  you're drawing from the wrist; try the ghosting drill" — and links the relevant drill.

### 3.3 AI Tutor — personalized path
- A persistent tutor chat that knows the user's level, scores, and history.
- Adjusts the plan: skips lessons the user aces, injects remedial drills for weak skills,
  generates fresh practice prompts ("draw this mug I just generated — focus on the ellipses").
- Weekly progress recap written by the tutor.

### 3.4 AI-generated practice content
- Endless drill variations (new dot patterns, new curve targets) — procedurally generated,
  seeded by the AI tutor's assessment of what to train.
- Reference generator: "I want to practice drawing cats" → generates/selects references and
  runs them through the simplifier ladder.

### AI cost control
- Deterministic scoring handles the high-frequency feedback loop; LLM/image calls happen at
  lesson boundaries and on-demand, with caching of simplifier ladders (a generated ladder is
  reusable content for all users — build a growing library).

---

## 4. Product Surface (pages)

| Page | Purpose |
|---|---|
| Onboarding | Detect tablet, calibrate pressure, skill placement test (3 quick drills) |
| Dashboard | Current level, streak, daily warm-up button, weak-skill radar chart |
| Lesson player | Short instruction (text/animation) → exercise canvas → feedback |
| Practice canvas | Free canvas with any reference loaded through the AI simplifier ladder |
| Tutor chat | Persistent AI coach, can open exercises directly |
| Progress/portfolio | Every saved drawing, skill graphs, day-1 comparison |

---

## 5. Technical Architecture

### Frontend
- **Next.js (App Router) + TypeScript + Tailwind.**
- **Canvas engine: custom, on top of HTML Canvas 2D + Pointer Events API.**
  - Pointer Events natively expose `pressure`, `tiltX/Y`, `pointerType: "pen"` for all major
    tablets in Chrome/Edge/Firefox/Safari — no drivers/plugins needed.
  - `getCoalescedEvents()` for high-frequency point capture (tablets report 200+ Hz).
  - Stroke smoothing (Catmull-Rom / one-euro filter), pressure→width mapping,
    layers (reference underlay at adjustable opacity + drawing layer), undo stack.
  - Strokes stored as vector data (point/pressure/time arrays) → enables scoring, replay
    ("watch your stroke vs. ideal"), and small storage.
- State: Zustand; drawing data serialized to a compact JSON stroke format.

### Backend
- **Next.js API routes / server actions** (single deployable) + **Postgres** (users, progress,
  drawings, generated ladders) + object storage (S3-compatible) for images.
- **Auth:** email + OAuth (Auth.js).
- **Job queue** (simple: pg-boss) for image-simplification pipeline runs.

### AI services
- **Claude API** (`claude-sonnet-5` default; vision for drawing feedback, tool-use for the
  tutor to open lessons/drills): tutor chat, stroke feedback narration, construction-shape
  SVG generation, weekly recaps.
- **Image pipeline:** line-art extraction & silhouette via image models/preprocessors
  (Replicate to start — no GPU ops burden), cached aggressively.

### Scoring engine (no AI, runs in browser)
- Path deviation (trace accuracy), smoothness/jerk, pressure-target matching, ellipse fit,
  spacing regularity. Each drill declares which metrics it grades → XP.

---

## 6. Data Model (core tables)

- `users` — profile, tablet model, calibration curve.
- `lessons` / `drills` — curriculum content, target paths, grading config (mostly static JSON,
  DB tracks versions).
- `attempts` — user × drill, stroke data blob, metric scores, AI feedback text.
- `skills` + `user_skills` — skill taxonomy and per-user mastery (drives warm-up generation).
- `references` + `ladders` — source images and their generated difficulty ladders (shared
  library, moderated).
- `tutor_messages` — chat history per user.

---

## 7. Build Phases

### Phase 1 — MVP: the canvas + core drills (weeks 1–3)
- Pointer-event canvas with pressure, smoothing, underlay layer, undo.
- Levels 0–1 fully playable with deterministic scoring & XP.
- Local accounts, progress persistence.
- **Exit test:** a beginner with a Huion can do the line drills and see scores.

### Phase 2 — AI simplifier + trace ladder (weeks 4–6)
- Image → 5-rung ladder pipeline, trace/copy/memory modes.
- Levels 2–4 content built on the ladder.
- Seed reference library (~50 curated subjects pre-processed).

### Phase 3 — AI coach (weeks 7–9)
- Claude stroke feedback on attempts; tutor chat with tool-use; daily warm-up generator;
  weak-skill radar.

### Phase 4 — Polish & retention (weeks 10–12)
- Streaks/badges, portfolio & day-1 comparison, perspective levels 5–6, stroke replay,
  community reference sharing.

---

## 8. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Browser pressure support quirks (esp. Safari/older drivers) | Calibration step at onboarding; fall back to velocity-based width; document driver setup per brand |
| AI feedback feels generic | Always ground it in the deterministic metrics + the actual image; templates per drill type |
| Image pipeline cost | Cache ladders as shared content; batch pre-generate the curriculum library |
| Scope creep (full art education is huge) | Ship Levels 0–1 first — tablet control alone is an underserved niche |

---

## 9. Success Metrics

- Activation: % of new users who complete Level 0 in first session.
- Retention: 7-day streak rate; weekly returning drawers.
- Learning: measured improvement in drill scores over 30 days (we can *prove* improvement —
  that's the marketing story).
