# AI Game Master — TTS System Design

> **Document scope:** Decisions, logic, and architecture of the text-to-speech subsystem for an AI-driven RPG Game Master. Technology choices are indicative; the design is provider-agnostic by intent. No implementation details.

---

## 1. Context & Requirements

The system converts AI-generated RPG narration into speech in near-real-time, serving a single player in a personal prototype context. The narrator role is handled entirely by the AI; there is no human voice actor.

### Hard requirements

| Requirement | Value |
|---|---|
| Languages | Polish + English (bilingual sessions) |
| Character voices per session | 6–10 distinct voices |
| Acceptable generation latency | 1–2 seconds per scene segment |
| Emotion control | Per-sentence delivery direction |
| Scale | Personal / prototype |

### Derived priorities

- **Expressiveness over speed.** The 1–2 s window eliminates the need for ultra-low-latency models, which tend to sacrifice emotional range.
- **Voice diversity over cloning.** 6–10 distinct voices can be satisfied from existing provider libraries; custom cloning is out of scope for the prototype.
- **Cost awareness.** A typical RPG session generates approximately 30 000 characters of narration text (roughly 30 minutes of actual speech within a 2-hour session).

---

## 2. Provider Selection

### Elimination criteria

Polish language support is a hard filter. Several otherwise strong providers are eliminated on this basis alone.

| Provider | Eliminated reason |
|---|---|
| Deepgram Aura | English-only (7 languages, no Polish) |
| Cartesia Sonic | No confirmed Polish support |
| Inworld TTS | Polish listed as experimental only |
| ElevenLabs Flash | Real-time focus; weaker emotional range |

### Selected providers

Three providers are retained for parallel evaluation and A/B comparison:

| Provider | Primary strength | Cost / 30 K chars | Polish quality |
|---|---|---|---|
| **ElevenLabs v3** | Best-in-class narrator expressiveness; Text to Dialogue API | ~$3.60 | Confirmed, good |
| **OpenAI TTS** | Simplest integration; natural language emotion steering | ~$0.45 | Confirmed, acceptable |
| **Fish Audio S2** | Lowest cost; free-form inline tags; open-source weights | ~$0.45 | Confirmed, acceptable |

All three are maintained simultaneously behind a common interface. The active provider can be swapped at any time without changes to the game engine, enabling direct cost/quality comparison across real sessions.

---

## 3. System Architecture

Scene generation is the single runtime loop. There is no session startup phase — voice identity is resolved entirely from static configuration with no API calls involved.

```mermaid
flowchart TD
    A(LLM Game Master) -->|scene JSON + emotions| B{Structural validation}
    B -->|invalid: error + segment| A
    B -->|valid| C[Active provider adapter]
    D[Static voice config] --> C
    C --> E(Audio output)
```

The active provider is a runtime switch. Changing it mid-session requires no state migration — both the voice config and the scene schema are provider-agnostic at the interface level.

---

## 4. Emotion Vocabulary Design

### Decision: free-form strings, not an enum

A fixed enum of emotion types (e.g. `WHISPER | EXCITED | MENACING`) is explicitly rejected. ElevenLabs v3 and Fish Audio S2 both accept free-form natural-language delivery instructions — an enum discards that capability and collapses a rich expressive space into a handful of states.

The LLM Game Master generates emotion as an unconstrained string per scene segment. The system prompt contains a **curated hint vocabulary** — not a constraint, but a set of illustrative examples that anchor the LLM's understanding of effective tag style:

> *"Emotion is a free-form delivery direction. Examples: `menacing and low`, `fearful but trying to sound brave`, `dry weary narration`, `excited breathless`, `gravelly with restrained anger`. Be specific and descriptive."*

Each adapter translates the emotion string into its provider's own format:

```mermaid
flowchart LR
    A[in LLM narration prompt] --> B[Free-form emotion string]
    B --> C{Active provider}
    C -->|ElevenLabs\Fish Audio| D["[emotion] inline tag"]
    C -->|OpenAI| E["target {emotion} instructions"]
```

### Validation strategy

Server-side validation checks **structural correctness only** — not emotion vocabulary. Checks performed:

- Scene JSON matches expected schema
- Each segment references a known `characterId`
- Emotion field, if present, is a non-empty string within length bounds and contains no characters that break inline tag syntax

On failure, the specific error and offending segment are returned to the LLM for retry. This adds negligible latency in practice.

---

## 5. Voice Configuration

### Static archetype mapping

The game engine operates in terms of **archetypes** — provider-agnostic character categories. Voice identity is a static developer-curated mapping from archetype to a concrete voice identifier per provider:

| Archetype | ElevenLabs | OpenAI | Fish Audio |
|---|---|---|---|
| `narrator_dramatic` | `<voice_id>` | `onyx` | `<reference_id>` |
| `villain_dark` | `<voice_id>` | `echo` | `<reference_id>` |
| `wise_elder` | `<voice_id>` | `fable` | `<reference_id>` |
| `hero_young_male` | `<voice_id>` | `ash` | `<reference_id>` |
| … | … | … | … |

A working set of 12–15 archetypes covers the RPG character space: `narrator_dramatic`, `villain_dark`, `hero_young_male`, `hero_young_female`, `wise_elder`, `comic_relief`, `monster_guttural`, `innkeeper_warm`, `soldier_gruff`, `mystic_ethereal`.

### Curation process

Voice selection is a one-time offline task performed by the developer:

1. Browse each provider's voice library, listen to preview samples
2. Select the voice that best fits each archetype
3. Record the voice identifier in the config

No runtime resolution logic is required. The adapter reads `config[archetype][provider]` and uses that identifier directly.

### Voice swapping

Because no session state is involved in voice identity, voices are freely swappable at any time — including mid-session — by changing a config entry. There is nothing to invalidate or re-resolve.

---

## 6. Provider Abstraction Layer

### Responsibility boundary

| Layer | Owns |
|---|---|
| **Interface** | Archetype definitions · Scene segment schema · Structural validation · Provider routing |
| **Adapter** | Emotion translation to provider format · API call · Audio output · Cost tracking |

The interface layer speaks in archetypes and scene segments. It has no knowledge of voice IDs, API parameters, or tag syntax. The adapter layer has no knowledge of archetypes or validation rules. The static voice config is the only shared data crossing the boundary, and it is read-only from the adapter's perspective.

### The irreducible quality difference

One quality difference between providers cannot be abstracted away and should not be hidden:

- **ElevenLabs** processes an entire scene in a **single API call** via the Text to Dialogue endpoint. All character voices within the scene share prosodic context — energy, pacing, and pausing are co-produced. The output is a single cohesive audio file.
- **OpenAI and Fish Audio** have no equivalent multi-speaker endpoint. Each segment is generated as a separate call and the resulting audio chunks are **concatenated**. Transitions between characters are audible cuts; there is no shared prosodic context across segments.

This is a model architecture difference, not a configuration gap. The system exposes it as a known trade-off rather than attempting to paper over it.

---

## 7. Trade-offs Summary

| Dimension | ElevenLabs v3 | OpenAI TTS | Fish Audio S2 |
|---|---|---|---|
| Narrator expressiveness | ★★★★★ | ★★★★☆ | ★★★★☆ |
| Emotion per sentence | Inline tags (native) | Instruction param (translated) | Inline tags (native) |
| Multi-voice cohesion | Single call — cohesive | Concatenated segments | Concatenated segments |
| Polish quality | Good | Acceptable | Acceptable |
| Voice variety for archetypes | 3 000+ to choose from | 13 presets — constrained | Catalog + cloning |
| Cost per session (~30 K chars) | ~$3.60 | ~$0.45 | ~$0.45 |
| Best suited for | Quality benchmark sessions | Budget sessions | Quality/cost balance |

---

## 8. Key Design Decisions

| # | Decision | Rationale |
|---|---|---|
| 1 | Three providers, swappable at runtime | Enables A/B comparison in real sessions without game engine changes |
| 2 | Polish as a hard filter | Eliminates most of the market; non-negotiable for intended sessions |
| 3 | Latency budget: 1–2 s | Frees design from real-time constraints; permits higher-quality models |
| 4 | Free-form emotion strings, not enum | Preserves full expressive range of ElevenLabs v3 and Fish S2 |
| 5 | Hint vocabulary in LLM system prompt | Guides the LLM without constraining it; no vocabulary-level validation |
| 6 | Structural validation + LLM retry | Catches schema errors reliably; negligible latency impact |
| 7 | Static archetype → voice ID config | No runtime resolution, no session state, no API calls; voices freely swappable at any time |
| 8 | Archetypes on the interface side | Game engine speaks in domain terms; providers never see archetype labels |
| 9 | Multi-voice cohesion difference not abstracted | Honest trade-off; hiding it would mask the primary quality distinction between providers |