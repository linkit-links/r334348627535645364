# RP Writing Rules

## Workflow

1. **Present chapter options** — 5 options, each with a 3-4 line short description
2. **User picks one** — then write the full chapter in JSON format (see `the_neighbor/en.json` for structure)
3. **Present image prompt options** — at least 2 scenes per chapter, 5 options per scene
4. **User picks an image prompt** — add it to the JSON node and start generation right away
5. **Never block on generation** — don't wait for images to finish; go straight to the next chapter's 5 options
6. **Repeat** — user picks the chapter, then its image prompts, and those generations start too

## Image Generation

- **Max 2 generations in parallel.** If more are pending, add them to a queue and start the next one
  as soon as a slot frees up.
- **Save path:** `./rp/<rp_name>/ch<chapter>_<n>`, numbered per scene within the chapter —
  e.g. `ch1_1`, `ch1_2`, `ch2_1`.

## JSON Structure

Each story uses a single `en.json` file with:
- `id`, `title`, `emoji`, `subtitle`, `video`, `start`
- `nodes` array with node objects containing:
  - `id` — unique node ID (e.g., CH01_N1, CH01_SCENE, CH01_CHOICE)
  - `chapterStart` — optional, marks chapter beginning
  - `chapterTitle` — optional, chapter title
  - `speaker` — "narrator" or character name
  - `lines` — array of text lines
  - `imagePrompt` — optional, image prompt for this scene
  - `choices` — optional array of `{label, next}` for choice nodes
  - `next` — next node ID or null

## Tone

- Flirty, sexy, naughty, bold
- She teases, provokes, owns the room
- Never sanitize — if a line can be hotter, make it hotter
- Simple day-to-day language, short sentences
- No complex grammar, no literary words

## Structure

- Stories are always linear. No branching, ever.
- Choices only change her immediate reply, then the story continues on the same path
- One still per chapter → one `.mkv` generated from that still
- All media is 9:16 vertical
- Male player character's face never visible

## 18+ Content

- Bold, revealing, clothed but sexy
- Fade at the line — nothing that would block a store listing
- All characters are adults
