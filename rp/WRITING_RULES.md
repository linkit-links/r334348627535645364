# RP Writing Rules

## Workflow

1. **Present chapter options** — 5 options, each with a 3-4 line short description
2. **User picks one** — then write the full chapter in JSON format (see `the_neighbor/en.json` for structure)
3. **Present image prompt options** — at least 2 scenes per chapter, 5 options per scene
4. **User picks** — add the imagePrompt to the JSON node
5. **Generate images** — start image generation immediately, don't wait for completion
6. **Move to next chapter** — present 5 options while images generate in background
7. **Repeat** for each chapter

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

- Linear stories — choices change her immediate reply, then reconverge
- One still per chapter → one `.mkv` generated from that still
- All media is 9:16 vertical
- Male player character's face never visible

## 18+ Content

- Bold, revealing, clothed but sexy
- Fade at the line — nothing that would block a store listing
- All characters are adults
