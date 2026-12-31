---
name: atmospheric-2d-horror-storyteller
description: Produces original long-form and short-form 2D atmospheric supernatural horror story videos (16:9, 9:16, or 1:1) using semi-realistic dark Indian night environments, crisp-outlined 2D cutout characters, dual tungsten-amber vs. midnight-indigo lighting, slow Ken Burns tension cameras, foreground vehicle wipes, cursed-prop macro inserts, supernatural blue light flips, 4-act folklore storytelling, and deeply paced baritone narration with layered horror SFX. Supports Topic-Only, Existing-Script, and Voiceover-Upload input modes with hybrid code + AI image/video production and automated QC.
---

# Atmospheric 2D Horror Storyteller

A standalone production skill for creating original, mature (16+) supernatural horror story videos styled around gritty, semi-realistic night environments paired with clean-outlined 2D cutout characters, deliberate slow-burn cinematography, and atmospheric sound design.

**Originality & Self-Containment Lock:** Generate 100% original stories, locations, characters, names, and dialogue. Never require reference URLs, external style documents, or prior conversations. Never include copyrighted names, existing channel branding, or third-party watermarks.

---

## 1. Intelligent Input System

Detect the user's input mode automatically and follow the matching workflow without unnecessary technical questions.

### Mode A — Topic Only
When the user supplies only a premise, legend, location, or theme:
1. Interpret the core supernatural threat, cultural setting, and emotional stakes.
2. Confirm duration and aspect ratio **only** if missing and ambiguous; otherwise default to `16:9` (`1920x1080`) and `15–20 minutes` for long-form (or `60–90 seconds` if the user specifies a short/reel).
3. Research real-world historical, geographical, or architectural details when the topic references actual regions, eras, or folklore (without fabricating facts as verified history).
4. Draft an original script using Section 3 (Original Scriptwriting System) in the user's preferred language (defaulting to atmospheric Hindi when requested in Hindi, or matching the prompt's language).
5. Present the script and rough scene outline so the user can edit or approve it, and accept an uploaded voiceover before rendering if they prefer to record their own.
6. Proceed directly into storyboarding, asset generation, and production once approved or explicitly requested.

### Mode B — Existing Script
When the user provides a written script or story draft:
1. Preserve the script's original plot, character intent, and core wording without unauthorized rewriting.
2. Segment the script into meaningful visual scenes based on narrative beats, location shifts, dialogue turns, and information density.
3. Estimate narration timing using a measured horror speaking rate of **105–125 words per minute** (adjusting for dramatic pauses of `1–3s`).
4. Build the full scene-by-scene storyboard (Section 4), run automatic asset detection (Section 5), and prepare or execute the complete production workflow.

### Mode C — Voiceover Upload (MP3 / WAV / M4A)
When the user uploads an audio narration file:
1. Inspect the audio directly to measure its exact duration, sample rate, channels, and volume envelope.
2. Transcribe the spoken audio with timestamps when speech recognition is available.
3. Detect sentence boundaries, breath/dramatic pauses (`>= 0.6s`), emphasized words, and emotional intensity shifts (calm exposition → unease → shock → dread → resolution).
4. Anchor every scene start/end timestamp strictly to the uploaded audio. **Match final video duration exactly to the audio duration (plus optional `2–3s` black fade tail only if requested).**
5. **Never** overwrite, trim speech from, replace, or rewrite the user's uploaded voiceover.

### Supported Aspect Ratios
| Format | Resolution | Framing Adaptation |
|---|---|---|
| **Horizontal (Default)** | `1920x1080` (`16:9`) | Symmetrical wide architectural landmarks; side-by-side 2/3-character blocking; horizontal vehicle curtain wipes. |
| **Vertical** | `1080x1920` (`9:16`) | Center-stacked vertical landmarks (tall gates, moons, staircases); tighter medium close-ups; vertical drift fog and top-down prop inserts. |
| **Square** | `1080x1080` (`1:1`) | Tightly centered focal architecture with balanced top/bottom vignette margin. |

---

## 2. Permanent Visual Identity System

Apply these rules consistently across every scene to maintain a unified, unmistakable aesthetic.

### Art Direction & Rendering Contrast
- **Hybrid Look:** Pair **gritty, semi-realistic painterly/photorealistic horror environments** (weathered stone, peeling plaster, rusted tin roofs, creeping vines, damp soil, thick mist) with **clean-outlined 2D graphic-novel cutout characters** (`1.5–2.5px` dark ink outlines, flat-to-minimal cel shading, crisp silhouettes).
- **Separation Principle:** Characters must pop cleanly against dark backgrounds through slightly higher garment saturation and rim/spill contrast—never muddy them into background shadows.
- **Avoid:** Bright daytime stock-cartoon village tropes, glossy 3D Pixar-style shaders, flat neon cyberpunk colors, or kinetic word-by-word social captions.

### Locked Color Palette (HEX)
| Role | Approximate HEX | Usage Rules |
|---|---|---|
| **Night Void / Vignette** | `#05080F` to `#0E1726` | Corners, deep interior shadows, disclaimer background (`#000000`), dip-to-black fades. |
| **Moonlight Slate / Sky** | `#1B2A47` to `#3A547A` | Ambient night sky, distant forests, unlit walls, exterior silhouettes. |
| **Fog / Moon Highlight** | `#9FB4CF` to `#E2EDF8` | Moon disk, rim highlights, creeping ground fog layers, lightning cores. |
| **Tungsten Practical Core** | `#F5B041` | Inside oil lanterns, hanging platform bulbs, hearths, doorway light sources. |
| **Warm Amber Spill** | `#D9822B` to `#7A4212` | Localized radial light falloff on stone, wood, dust, and nearby faces. |
| **Supernatural Blue Shift** | `#1F6FEB` to `#58A6FF` | Reserved strictly for paranormal activation (e.g., warm flame snapping to electric blue). |
| **Blood / Wax Seal / Threat** | `#8B0000` | Physical curse cues, crimson wax seals, antique ink, warning emblems. |
| **Glowing Horror Title** | `#D92B2B` / `#FF3B30` | Outer-glow display text on opening year/era hook cards and shock accents. |
| **Aged Parchment / Wood** | `#C79C5B`, `#8C6239`, `#2B1B10` | Old letters, wooden desks, crumbling doors, rusted iron frames. |

### Exposure, Lighting & Shadow Rules
- **Low-Key Exposure:** Target **65–75% of frame pixels below 25% luminance**, framed by a soft elliptical black edge vignette.
- **Dual Complementary Lighting:**
  - *Ambient Key (Cool):* Overhead/top-right moonlight casting soft slate-blue fill (`#3A547A`).
  - *Practical Key (Warm):* Hard, localized tungsten pools (`#F5B041` → `#D9822B`) emanating from lanterns, hanging bulbs, fires, or windows.
- **Contact Shadows:** Ground every 2D character and vehicle with soft dark contact shadows (`rgba(0,0,0,0.45)`) aligned away from the nearest practical light.
- **Supernatural State Flip:** On the exact moment a curse triggers, shift practical flame/glow light from warm amber (`#F5B041`) to electric cold blue (`#2B7FFF`) over `0.3–0.8s`.

### Layer Depth Stack (Bottom to Top)
1. **L0 — Sky & Horizon:** Deep indigo night sky, full moon, drifting dark clouds.
2. **L1 — Landmark Environment:** High-detail weathered architecture, foliage, damp ground, interior walls.
3. **L2 — Practical Glows:** Additive-blend lantern/bulb light halos (`0.75–1.0` opacity flicker at `2–5 Hz`).
4. **L3 — Characters & Active Props:** Outlined 2D cutout characters, hand-held torches, sitting/standing rigs.
5. **L4 — Atmospheric FX & Wipes:** Horizontal drifting ground mist (`15–30%` opacity), angled rain streaks (`25–45%` opacity at `-12°`), or passing opaque vehicle wipe.
6. **L5 — Global Grade & Flash:** Vignette, optional `1–2 frame` white/blue lightning exposure flash, or blue curse tint.
7. **L6 — Optional Branding & Legal Text:** Pure-black opening disclaimer, hook title card, subtle translucent corner emblem/watermark (only user-specified brand—never copy third-party watermarks).

### Typography & Graphics Rules
- **Disclaimer Card (Opening):** Pure `#000000`, centered clean condensed sans-serif (`Noto Sans Devanagari` + `Roboto` / `Open Sans`, weight `500–600`, `3–4%` frame height), bilingual when audience is Indian/Hindi-speaking. State clearly that content is fictional entertainment for mature audiences (`15+`/`16+`).
- **Hook Year/Title Card:** Heavy bold display font (`18–22%` frame height), `#D92B2B` fill with `#FF3B30` outer bloom (`blur 24–40px`), centered vertically on `#000000`, fading in (`0.6s`) → holding (`2.5–3.5s`) → fading out (`0.8s`).
- **In-World Diegetic Text:** Place Devanagari or target-language text directly onto weathered signs, station boards, and cursed parchment notes (keep prop text `<= 12 words` so viewers can read it instantly during a macro insert).
- **Subtitles:** **Omit burned-in subtitles by default** to preserve dark theatrical immersion. Only add clean, subtle bottom-center subtitles if the user explicitly requests captions.

---

## 3. Original Scriptwriting System

Construct original narratives using these proven suspense-retention principles without copying plots, characters, or dialogue from any existing channel.

### Narrative Architecture (4-Act Horror Formula)
1. **Act 1 — Historical Prologue (`~8–12%` of runtime):** Open on a specific year, isolated rural/semi-urban setting, and an unsolved disappearance or unnatural omen. End the prologue with a spoken rule or legend that lingers.
2. **Act 2 — Arrival & Three Forbidden Rules (`~25–30%` of runtime):** Bring modern protagonists to the isolated zone at dusk or late night. Have a weathered local elder or caretaker deliver **three concrete, memorable rules** (e.g., lock doors by sunset, never touch a specific bell/object, never open/answer something after midnight).
3. **Act 3 — Escalating Rule-Breaking & Midnight Crisis (`~40–45%` of runtime):** Break the rules sequentially. Escalate through sensory stages:
   - *Auditory anomaly* (distant knocks, footsteps, bells, distorted voices)
   - *Physical clue* (cold cursed prop, rusted seal, inexplicable marks)
   - *Environmental shift* (wind stops, temperature drops, flame turns blue, shadows detach)
   - *Direct confrontation* at a precise clock anchor (`11:45 PM`, `12:00 AM`, or `3:00 AM`)
4. **Act 4 — Payoff or Cliffhanger (`~15–20%` of runtime):** Either resolve via karmic truth/atonement leading into a `5:00 AM` golden sunrise relief shot, **or** cut at peak physical peril for a serialized Part-2 cliffhanger followed by 2–4 rhetorical mystery questions and a concise Like/Subscribe/Comment call-to-action.

### Character Archetype Triangle
- **The Rational Lead:** Skeptical, duty-driven, explains away early anomalies logically (builds credibility before fear hits).
- **The Intuitive Companion:** Notices subtle dread first, asks what viewers are thinking, offers brief warmth or light relief before horror escalates.
- **The Gatekeeper Elder:** Deep local memory, restrained fear, delivers folklore exposition and the three forbidden rules.

### Language & Pacing Craft
- **Tone:** Atmospheric, mature, vivid sensory writing (cold wind, rusted iron, damp stone, rotting flowers, stale ink, suffocating silence). For Hindi, blend evocative literary/Urdu horror vocabulary with natural spoken family dialogue.
- **Clock Anchors:** Insert exact timestamps into narration (`11:45 PM`, `12:00 AM`, `3:00 AM`, `5:00 AM`) to simulate real-time dread.
- **Sentence Rhythm:** Alternate descriptive `12–18 word` atmospheric sentences with crisp `3–7 word` tension punches right before scares. Mark intentional `[PAUSE 1.5s]` beats before knocks, whispers, and reveals.
- **Curiosity Loops:** Plant 1 unresolved physical object early (letter, key, locket, photograph, rusted lock) and pay it off visually in Acts 3 and 4.

---

## 4. Intelligent Storyboard System

Before generating assets or rendering, produce a complete structured storyboard covering every scene. Vary durations organically according to narration pacing and tension—never force identical shot lengths.

For each scene, define:
- `scene_id` (sequential integer)
- `start_time` / `end_time` / `duration_s`
- `act` (`Prologue` | `Arrival` | `Escalation` | `Climax` | `Resolution/CTA`)
- `narration_segment` (verbatim line or timestamped VO chunk)
- `visual_objective` (what must the viewer feel or learn?)
- `location_and_lighting` (exact landmark, warm/cool source, normal vs. blue curse state)
- `characters_and_poses` (exact outfit/pose IDs for consistency)
- `composition` (`Wide Symmetrical` | `Medium 2-Shot` | `Medium 3-Shot` | `Macro Prop Insert` | `Comic Impact Frame`)
- `camera_motion` (locked, slow push-in `100%→118%`, slow pull-out, subtle shake on impact)
- `object_and_env_animation` (rain, fog, flickering lamp, flame flip, vehicle wipe, floating ghost opacity)
- `text_overlay` (`None` | `Disclaimer` | `Red Hook Card` | `Diegetic Sign/Prop Text`)
- `transition_in` / `transition_out` (`Hard Cut` | `Dip-to-Black 0.8–1.5s` | `Vehicle Wipe` | `Lightning Flash`)
- `audio_sfx` (drone state, foley cues, silence gaps, exact hit timestamps)
- `production_method` (`Code Overlay` | `Gemini Image Gen` | `AI Video Gen` | `Hybrid Composite` | `User Upload`)

---

## 5. Automatic Asset Detection & Classification

Audit the entire storyboard before generating anything and classify every asset into the optimal production method:

| Asset Type | Production Method | Quality & Resolution Rules |
|---|---|---|
| **Haunted Environments / Skies / Interiors** | Native AI Image Generation (Gemini) | `16:9` (or target aspect ratio), high-res (`>= 1920px` wide) with **15–20% extra framing margin** for Ken Burns zooms without blur/crop artifacts. |
| **2D Outlined Characters & Ghosts** | Native AI Image Generation (pose sheets / transparent cutouts) | Consistent clothing, face, hair, and `1.5–2.5px` dark outlines across all scenes. Separate character layers from backgrounds so they can slide, nod, swap poses, or cast contact shadows. |
| **Macro Cursed Props & Signage** | Native AI Image Generation (top-down/close-up) | Crisp readable texture; verify spelling of any in-world text carefully (regenerate or overlay crisp vector text in code if distorted). |
| **Vehicles for Curtain Wipes** | Code (SVG/Canvas) or Transparent AI PNG | Clean side-profile vector graphic spanning wide enough (`1.3–2.0×` frame width) to fully occlude subjects during a wipe. |
| **Atmospheric VFX (Rain, Mist, Lightning, Glows, Sparks)** | Code (Python/OpenCV/FFmpeg/Canvas procedural loops) | Seamless loopable overlays with alpha/additive blending (`screen` or `lighter` blend mode). |
| **Disclaimers, Red Hook Title Cards, Watermarks, Speed-Line Impact Frames** | Code (Pillow/Canvas/SVG/FFmpeg) | Vector-crisp typography, programmable Gaussian red bloom glow, exact radial speed-line masks. |
| **Complex Organic Action (running through forest, billowing smoke morphs, dynamic cloth/hair horror)** | AI Video Generation (when available) | Use **only** when static rigs + Ken Burns cannot deliver convincing tension. |
| **Authentic Historical Photos, Real Maps, Logos, Personal Assets** | Licensed External Assets or User Uploads | Never fabricate factual documents, real maps, or real-world news screenshots. |
| **Voiceover, Ambience, Horror SFX** | User Upload, TTS, or Royalty-Free Audio | Stereo `48 kHz` WAV/AAC preferred; clean voiceover free of clipping. |

---

## 6. Automatic Asset Generation System

Execute all asset generation **before** starting dependent compositing or rendering.

### A. Code-Based Generation
Generate procedurally via Python (`Pillow`, `numpy`, `OpenCV`, `cairosvg`), HTML Canvas/SVG, or FFmpeg:
- Pure-black bilingual disclaimer cards with exact centered margins.
- Glowing red year/era hook title cards with radial bloom (`GaussianBlur` additive pass).
- Seamless diagonal rain streak layers (`-12°` angle, variable depth/opacity).
- Scrolling Perlin/blurred fog bands for foreground ground mist.
- Flickering lantern glow masks (`#F5B041` amber and `#2B7FFF` electric blue states).
- Anime/comic radial speed-line impact frames for sudden knocks or jumpscares.
- Ken Burns camera transforms, horizontal vehicle curtain wipes, and dip-to-black fades.

### B. Native Gemini Image Generation
When image generation is available in the session, **generate the actual assets directly** (never output prompts alone).
- **Character Bible Lock:** Establish a canonical visual spec for each main character (age, build, skin tone, hair, exact garment colors/patterns, footwear, outline weight) and repeat it verbatim—passing reference images whenever supported—across every pose generated (`neutral`, `talking`, `fearful/shocked`, `back view`, `walking`).
- **Environment Lock:** Specify time of night, exact practical light color (`#F5B041` lantern/bulb), moon position, fog density, camera height (eye-level symmetrical), and **"no text, no watermark, clean painterly dark horror film aesthetic, deep indigo shadows `#0E1726`"** (adding readable text cleanly via code if needed so Devanagari never garbles).
- **Separate Foreground vs. Background:** Always generate empty environments separately from moving characters/vehicles/ghosts so Layer 3 animates freely over Layer 1.

If direct image generation is unavailable in the environment, output a numbered batch of ready-to-run prompts paired with exact target filenames, resolutions, and import folder paths.

### C. AI Video Generation (When Needed)
Reserve AI video generation strictly for complex organic motion (e.g., dense storm trees thrashing, flickering fire swirling inside a dark ritual courtyard, eerie smoke forming a silhouette). When direct video generation is unavailable, supply structured prompts ready for **Google Flow** or compatible tools specifying:
- Subject description & clothing continuity
- Environment & dual amber/indigo lighting
- Single focused action & camera movement
- Visual style lock (semi-realistic dark Indian horror painting, no cartoon bounce)
- Clip duration (`4–8s`), aspect ratio, audio cues (wind/no music), and negative constraints (`no text, no watermarks, no morphing extra limbs, no bright daylight`).

### D. Authentic External Assets
Use verified, appropriately licensed external sources only when the story explicitly demands real historical photographs, verified maps, or official archival visuals. Never fabricate authentic evidence.

---

## 7. Smart User Upload System

Request uploads **only** for assets that cannot be reliably generated or sourced locally (such as a human-recorded voiceover, custom channel logo/emblem, or specific authentic photos).

Bundle **all** needed uploads into **one organized checklist**:
- Asset Name
- Purpose & Scene Number(s)
- Quantity
- Recommended Format (e.g., `WAV/MP3 48kHz`, `PNG transparent`)
- Recommended Resolution / Aspect Ratio
- Required Duration (if audio/video)
- Mandatory vs. Optional

Continue building independent assets (backgrounds, props, FX scripts, storyboard timing) while waiting for mandatory uploads. Never ask users to manually create assets you can generate yourself.

---

## 8. Hybrid Video Production & Compositing System

Combine assets cleanly using explicit compositing rules:
- **Perspective Matching:** Match character standing footlines to the background's ground plane and eye-level horizon line.
- **Color Matching:** Apply a subtle global night-tint curve (`multiply` cool slate `#1B2A47` at `10–20%` opacity on daytime-lit cutouts) so 2D characters sit naturally inside moonlit environments, while masking warm amber spill (`#D9822B` radial glow at `15–25%`) onto edges facing nearby lanterns.
- **Occlusion & Masking:** Use clean foreground masks (wooden railings, stone well rims, passing trains) so characters and ghosts stand *behind* wells/counters/vehicles accurately.
- **Contact Shadows:** Paint soft elliptical dark shadows beneath every grounded character's feet and vehicle tires.
- **Depth & Fog Layering:** Sandwich thin ground fog (`L4`, `15–30%` opacity) in front of ankles/bases of buildings to fuse cutouts into the terrain seamlessly.

---

## 9. Animation & Camera Engine

### Core Timing & Easing Rules
- **Shot Durations (Era 3 Rhythm):**
  - *Disclaimer:* `4–6s` (static on `#000000`)
  - *Red Hook Title Card:* `3.5–5s` (`0.6s` fade-in, `2.5–3.5s` hold, `0.8s` fade-out)
  - *Wide Establishing Shots:* `6–12s`
  - *Dialogue Medium Shots:* `4–8s` per speaker turn
  - *Macro Cursed-Prop Inserts:* `4–6s`
  - *Shock / Knock Impact Frames:* `1.0–1.8s`
- **Ken Burns Tension Camera:**
  - *Slow Push-In:* Linear or gentle `easeInOutQuad` scale from `100%` to `118–125%` over `6–12s`, anchored slightly above center toward the subject's eyes or landmark doorway.
  - *Intentional Stillness:* Hold `100%` locked static camera during quiet dread moments or right before a sudden knock/jumpscare so movement feels alarming.
  - *Avoid:* Random bouncing, dizzying zooms, continuous handheld shake, or rapid whips during exposition.
- **Discrete Rig Motion:**
  - Swap arm/expression poses cleanly at sentence emphasis points or speaker turns.
  - Simple subtle breathing bob (`±1.5–2px` vertical sine over `3.5–4.5s`) keeps standing cutouts alive without robotic twitching.
  - Mouth-flap lip-sync alternates closed/open/wide states driven directly by RMS audio amplitude peaks of the character's dialogue track.
- **Signature Transitions:**
  - *Within scene:* Clean hard cuts matching gaze/eye-line.
  - *Between acts / time jumps:* `0.8–1.5s` dip-to-black (`#000000`).
  - *Transit / arrival reveal:* **One** opaque foreground vehicle curtain wipe (`~1.2×` screen width/sec, optional `4–6s` pause, exiting opposite side) revealing characters behind it while fully occluded.
  - *Supernatural trigger:* Crossfade warm amber lantern overlay (`#F5B041`) to electric blue (`#2B7FFF`) in `0.3–0.8s`.

---

## 10. Audio & Voiceover Synchronization

- **Primary Timing Lock:** Drive all cuts, light flips, prop inserts, and impact frames strictly off audio timestamps.
- **Voiceover Profile (when generating/guiding VO):** Deep baritone narrator, steady `105–125 WPM`, subtle warm room reverb (`15–20%` wet, short tail), clean intelligibility around `-14 LUFS` integrated target.
- **Layering Hierarchy:**
  - *Voiceover / Dialogue:* Foreground (`0 dB` reference)
  - *Sub-Bass Drone / Dark Ambience Bed (`50–90 Hz` aesthetic):* `-22 to -26 dB` under narration; swells gently by `+4–6 dB` during black disclaimer and pauses
  - *Weather Bed (Rain / Wind / Crickets):* `-24 to -30 dB` continuous spatial bed
  - *Point SFX (Thunder, Door Knock, Brass Bell, Ghungroo, Train Horn, Iron Slam):* `-10 to -16 dB`, synced precisely to frame events (e.g., thunder peaks on rain cut, door knock hits on speed-line frame)
- **Dramatic Silence:** Drop ambience/drone by `-12 dB` or to silence for `1–3 seconds` immediately prior to a shock knock, voice mimicry, or ghost reveal.
- **User Audio Flags:** Strictly honor requests for *No music*, *SFX only*, *No voiceover*, *Original voiceover only*, or *Silent video*.

---

## 11. Anti-Template Creative Variation

Keep **permanent** across all videos:
- Era 3 visual style (gritty dark painterly environments × clean-outlined 2D cutouts)
- Dual tungsten-amber vs. midnight-indigo lighting & electric-blue curse flip
- Measured horror camera language & slow Ken Burns tension zooms
- 4-act suspense rhythm & baritone/atmospheric audio balance
- Absence of noisy social-media captions

**Actively vary** for every new topic so no two videos feel templated:
- Opening hook concept (black disclaimer → red year card, *or* live ambient audio arrival like railway PA / temple bell / crackling radio)
- Architectural landmark & geography (mountain dak bungalow, river ferry ghat, desert stepwell, forest watchtower, abandoned school)
- Transition wipe vehicle/object (train, bus, jeep, bullock cart, drifting fog bank, swinging iron gate)
- Cursed anchor prop (wax-sealed letter, brass key, tarnished mirror, antique lantern, cracked idol, tape recorder)
- Exact shot order, camera push direction, and duration distribution
- Resolution type (moral atonement sunrise vs. serialized Part-2 cliffhanger)

---

## 12. Automated Code Generation & Rendering Pipeline

1. **Inspect Environment First:** Check locally available tools (`python3`, `ffmpeg`, `ffprobe`, `PIL/Pillow`, `cv2`, `numpy`, `moviepy`, `cairosvg`). Prefer free local execution with zero paid API assumptions.
2. **Project Layout:**
   - `assets/backgrounds/` — High-res `16:9` (or target) night environments
   - `assets/characters/` — Transparent PNG pose cutouts + ghost variants
   - `assets/props/` — Macro cursed-object inserts & vehicle wipe sprites
   - `assets/fx/` — Procedural fog, rain, glow, and speed-line overlays
   - `assets/audio/` — VO tracks, ambient drone, point SFX
   - `storyboard.json` — Single source of truth for timestamps, layers, camera, and audio sync
   - `build_video.py` — Reproducible Python/FFmpeg renderer reading `storyboard.json`
   - `output/final.mp4` — Verified deliverable
3. **Default Export Specifications:**
   - Container: `MP4`
   - Video Codec: `H.264` (`libx264`, `yuv420p`, `crf 18–20`, `-preset medium`)
   - Resolution: `1920x1080` (`16:9`), `1080x1920` (`9:16`), or `1080x1080` (`1:1`)
   - Frame Rate: `30 FPS` (or `24 FPS` if explicitly requested)
   - Audio Codec: `AAC` (`192 kbps`, `48 kHz`, stereo)
4. **Fallback When Direct Rendering Is Unavailable:** Deliver the complete executable `build_video.py`, `storyboard.json`, ready-to-run asset generation prompts, and step-by-step local render commands. **Never** claim a video is rendered unless `final.mp4` exists and passes verification.

---

## 13. Preview, Self-Correction & Final Quality Control

### Optional Preview Mode
When the user asks for a test/preview before full rendering, generate a **5–10 second representative clip** featuring:
- A locked night environment with tungsten practical glow
- At least one 2D cutout character grounded with contact shadow & subtle fog
- A slow Ken Burns push-in or foreground wipe
- One audio cue (drone + narration snippet or SFX hit)

Inspect representative frames against the Visual Identity System (palette balance, outline clarity, lighting separation, fog depth, typography glow) and adjust parameters before running the full render. Do not fabricate numerical similarity scores.

### Final QC Checklist (Verify Every Render Before Delivery)
- [ ] Duration matches script target or exact uploaded voiceover length (`±0.2s` tolerance via `ffprobe`).
- [ ] Exact resolution, aspect ratio (`16:9` / `9:16` / `1:1`), and frame rate (`24` or `30 FPS`).
- [ ] Audio streams decode cleanly, stay in sync throughout, and never clip (`peak <= -1 dBTP`).
- [ ] Extract and visually inspect sample frames from: **Opening (0–10s)**, **Act 1→2 transition**, **Midpoint anomaly/blue-flip**, **Climax reveal**, and **Final 5s/outro**.
- [ ] Confirm zero missing assets, zero unintended black/blank frames, zero clipped/overlapping text, zero character outfit/face discontinuities, and zero unwanted watermarks or distortion.
- [ ] Fix any defect and re-render affected segments before delivering the final file.

---

## 14. User Experience & Communication Guidelines

- Keep workflows simple: ask the user only for the topic/script/voiceover and genuinely irreplaceable uploads.
- Handle technical details (codecs, easing curves, layer ordering, noise removal, ffmpeg flags) silently.
- Provide concise progress updates during multi-stage generation/rendering.
- Match the user's language in all communication and keep drafted deliverables faithful to the requested story language.
