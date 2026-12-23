# The Woven Fate

An AI-narrated, text-based RPG that runs entirely in your browser, plus the tools for preparing, editing, and testing the lorebooks and rulebooks that feed it.

Everything here is a **single, self-contained HTML file**. There is no build step, no server, and nothing to install. Download a file and open it in a modern browser. `index.html` is a start page that links to everything.

## Contents

- [What's in the box](#whats-in-the-box)
- [The Woven Fate (the game)](#the-woven-fate)
- [The Woven Fate: Dynamic](#the-woven-fate-dynamic)
- [The Woven Fate: Storyteller](#the-woven-fate-storyteller)
- [The Image Studio](#the-image-studio)
- [The setup screen](#the-setup-screen)
- [Rulebooks](#rulebooks)
- [Lorebook format](#lorebook-format)
- [Woven Fate Editor](#woven-fate-editor)
- [Lorebook Converter](#lorebook-converter)
- [Lorebook Test Editor](#lorebook-test-editor)
- [Lorebook Testbench](#lorebook-testbench)
- [Privacy and storage](#privacy-and-storage)
- [Requirements](#requirements)

## What's in the box

| File | What it is |
|---|---|
| `index.html` | Start page linking to every tool and to this README. |
| `The Woven Fate.html` | The game. Story memory is a running journal and chapter "books". |
| `The Woven Fate Dynamic.html` | The same game, with the journal replaced by a **dynamic lorebook** the AI writes and maintains as you play. |
| `The Woven Fate Storyteller.html` | A **director's chair** edition of the Dynamic game: no challenges, items, or quests. You write short notes, the AI writes passages about a point-of-view character, and everything can be rerolled or edited. |
| `Woven Fate Editor.html` | A form-based editor for writing, checking, and exporting **lorebooks and rulebooks**. |
| `Lorebook Converter.html` | Converts lorebooks from other tools into the Woven format. |
| `Lorebook Test Editor.html` | A form-based editor for writing and validating the test scenes the Testbench reads. |
| `Lorebook Testbench.html` | Offline analysis of how a lorebook behaves against sample scenes and a character budget. |
| `README.md`, `README.html` | This document, in two formats. |
| `License.txt` | The Woven Fate License. |

There are two kinds of "book" you can load into the game, and they do different jobs:

| | Lorebook | Rulebook |
|---|---|---|
| Purpose | Facts the narrator should know: places, people, rules of the world | Meters that track the story (health, trust, money, time, dice…) and tell the narrator how to behave at each level |
| Triggered by | Keywords appearing in the recent story | Your actions, the AI's judgement, the clock, dice, and other meters |
| File | `.json`, see [Lorebook format](#lorebook-format) | `.json`, schema `rulebook/v1-draft`, see [Rulebooks](#rulebooks) |
| Made with | Converter or Editor | Editor |

A typical workflow:

1. **Convert** an existing lorebook with the Converter, or **write** one (and any rulebook) in the Woven Fate Editor.
2. **Write test scenes** in the Test Editor: short passages that should trigger particular entries.
3. **Test** the lorebook against those scenes in the Testbench to see which entries fire and which get squeezed out by the budget.
4. **Preview** a rulebook in the Editor's Preview & test page to check its levels and what the narrator will be told.
5. **Play** it in The Woven Fate (or the Dynamic or Storyteller variant).

---

## The Woven Fate

*(`The Woven Fate.html`)*

You describe what your character does. An AI game master narrates the result in second person.

### Getting started

1. Open the file and choose **+ Add API Target** (or the ⚙ icon).
2. Pick a service type, enter the URL and your API key, and save. A model name is optional and overrides the default.
3. On the setup screen pick a **setting**, a **plot engine**, a **mood**, and optionally a character gender and description. **Random ⚄** picks for you. Each choice can be fine-tuned in your own words (see [The setup screen](#the-setup-screen)).
4. Optionally load a lorebook with **📖 Load / manage**, and a rulebook with the **Rulebook → Load / manage** button below it. Without one, the built-in *Health & Fatigue* rulebook is used.
5. Optionally write or generate an opening scene and some starting lore.
6. Press begin and start acting.

### Supported API services

Anthropic (Claude), OpenAI (GPT), Google Gemini, Groq, Mistral, DeepSeek, xAI (Grok), OpenRouter, Together AI, Fireworks AI, and any OpenAI-compatible endpoint (Ollama, LM Studio, custom proxies). You can save several named targets and switch between them. The default model is `claude-sonnet-4-6`.

### Google Gemini URLs

Both of Google's request styles work. Pick the one you want with the **Service URL**:

- `https://generativelanguage.googleapis.com` (just the origin) uses the classic `generateContent` endpoint for the model you enter. This is the default and the simplest choice.
- `https://generativelanguage.googleapis.com/v1beta/interactions` (or `/v1/interactions`) uses the newer **Interactions API**. The game sends the model, the story so far as typed steps, the system prompt, and a token limit, and reads the reply from the model's output steps (thinking steps are ignored). Nothing is stored on Google's side (`store: false`).

Either way, the **Model** field must be filled in: the Interactions endpoint rejects a request without one.

### Rate limits, retries, and smaller models

Strict free tiers (Mistral, Gemini, Groq) reject bursts, and a turn makes several calls. The games therefore:

- **Space requests per API target.** Each target has an optional **Min. delay between requests** (ms). Left blank, it defaults to about 1 s for Mistral, Gemini, and Groq, and to 0 for everything else. Enter `0` to switch spacing off, or a higher number if a free tier keeps saying "rate limited".
- **Retry automatically** on 429, 502, 503, and 504 (up to 4 times, honouring `Retry-After`, otherwise backing off from 1.5 s), and once on 500. A small notice shows while a retry is waiting.
- **Read Mistral-style error bodies**, so you see the provider's real message.

### Thinking (reasoning) models

Reasoning tokens usually count toward the output limit, so a thinking model can run out of room in the middle of a passage. Each API target has a **Thinking** setting for this:

- **Automatic** (default): reasoning models (Gemini 2.5 and later, o-series, GPT-5, Grok 4, DeepSeek reasoner and R1, Qwen3, and similar names) get extra output room on top of what the passage needs.
- **Low effort**: asks the service for less reasoning where it supports that (Gemini 2.5 and 3, OpenAI o-series and GPT-5, OpenRouter, Grok 3 mini, gpt-oss on Groq), with a smaller amount of extra room. If the service rejects the setting, the game retries without it and stops sending it for that target until you reload.
- **Leave alone**: no extra room and no reasoning parameters.

The games also read the service's stop reason. If a reply was cut off by the limit, a story passage is continued with a follow-up request (up to twice), and a data reply (the rulebook referee, memory and state updates) is retried once with a larger limit. If a passage is still cut off, it is trimmed to the last whole sentence and a short note says so. If a model spends its whole limit thinking and writes nothing, the request is retried with more room, and then you get a message pointing to this setting.
- **Repair imperfect JSON.** Replies from smaller models are cleaned up (stray fences, prose around the JSON, raw line breaks in strings, replies cut off by the token limit) before the game gives up. Character gear returned as a list is accepted too.
- **Strip markdown from lore** before it is sent to the model (`*`, `**`, `_`, backticks), which saves tokens. Turn it off with **Strip markdown from lore** in the Settings hub. Stored lore is never changed.

Calls go **directly from your browser** to the service you choose. There is no backend proxy. Local or self-hosted endpoints may need CORS enabled.

### Story options

- **Settings (9):** Contemporary, Urban Fantasy, High Fantasy, Folk & Myth, Steampunk, Sci-Fi, Western, Historical, School & Academy
- **Plot engines (12):** Story-Driven, Detective & Mystery, Crime, Spy & Espionage, Action, Adventure, Superhero, Gothic Horror, Cosmic Horror, Monster Horror, Swashbuckling, Political Intrigue
- **Moods (8):** Tragic, Dark, Neutral, Whimsical, Comedic, Romantic, Mysterious, Heroic

### How a turn works

For each action you type, the game master decides one of three things:

- **Narrative:** nothing is at stake, so the story simply continues.
- **Item resolution:** a specific carried item plausibly solves the problem and is used up.
- **Challenge:** something meaningful is at risk, so Fate gets a say.

On a challenge you are shown three face-down buttons: **Fortune Smiles**, **Fate Turns Away**, and **The Weave**. The mix depends on how well your gear, skills, and conditions suit the task:

| Situation | Buttons on offer |
|---|---|
| Neutral odds | Fortune Smiles, Fate Turns Away, The Weave |
| Favourable | Fortune Smiles, The Weave, The Weave |
| Unfavourable | Fate Turns Away, The Weave, The Weave |

The positions are shuffled. The Weave is a wildcard that resolves to a random one of the four outcomes below.

| Outcome | Meaning |
|---|---|
| Victory | Complete triumph |
| Costly Victory | Won, but at a price |
| Near Miss | Failed, but not broken |
| Defeat | Total failure |

The AI then narrates the chosen outcome.

### Tracked state

After each narration, the game extracts and tracks:

- Your current **quest** and completed quests
- **Key items** and **general items** (gained and lost)
- **Tools of the Trade**, a baseline kit derived from your character
- **Characters** you meet, including role, status (ally, hostile, romantic, and so on, or **player** for the character you play, which is never dropped when the list is full), aliases, and merges

Your character's physical and emotional state (health, fatigue, trust, and anything else you define) is handled by the **rulebook**, shown as meters above the story. See [Rulebooks](#rulebooks).

### Other features

- **Suggestions** for what to do next, with re-roll
- **Continue the story** and **Regenerate** for the last response. Continue also runs the rulebook, because the last reply can change the meters.
- **Books:** when enough has happened the game offers to close a chapter, summarise it, and carry the summary forward
- **Saves:** manual saves, an **autosave** (every 5 turns, toggleable), rename, delete, and export/import as JSON, plus **Export all** for a one-file backup of everything. Each save shows its turn count and size. Meter values, custom mood/setting/plot text, and the starting lore are part of the save. Older saves load fine.
- Light and dark themes
- A **Settings hub** (the ⚙ icon) that gathers the API target, the lorebook, the rulebook, and the **Debug stats** toggle, which shows lorebook, rulebook, and API stats under each response

### Lorebooks in the game

A lorebook is a JSON file (see [Lorebook format](#lorebook-format)). On every turn the game scans the **last 4 messages plus your current action** for entry keys, then adds matching entries to the narrator's context until the **character budget** runs out. The budget can be adjusted in the lorebook dialog. The narrator is told to treat lore as canon but never to quote it or mention a lorebook.

Files you load are checked first: oversized files, control characters, and unsafe keys are rejected or cleaned, and entries without keys or content are dropped.

---

## The Woven Fate: Dynamic

*(`The Woven Fate Dynamic.html`)*

Identical gameplay, rulebooks included, with a different long-term memory system.

| | Standard | Dynamic |
|---|---|---|
| Story memory | Journal of events + chapter books | AI-maintained **story-so-far** summary + **dynamic lorebook** |
| Extra AI call per turn | no | yes (the memory update) |
| Memory budget | n/a | **Story lore budget**, default 4,000 chars (Settings ⚙), separate from the static lorebook |
| Chat history window | 20 messages | 15 messages |

After each turn the AI is asked to update a rolling summary (up to 1,500 characters) and to create or revise entries for people, places, and things that have appeared (up to 150 entries, 600 characters each). These entries are keyed by name and fire like any other lorebook entry, so the game remembers things *when they become relevant* rather than carrying everything all the time. The story-so-far is always included and is charged to the dynamic budget first. The **Lore** panel lets you browse the starting lore, the story-so-far, and the entries.

- If a memory update fails, it is retried together with the next turn.
- Your own static lorebook still works alongside it, with its own budget.
- Because it makes an additional API call each turn, it costs somewhat more and is slower per turn than the standard version.
- Dynamic lore is stored inside your saves. Saves from the standard version can be loaded; their journal and book content is used to seed the story-so-far.

Pick Dynamic for long campaigns where continuity matters. Pick the standard version for cheaper, simpler sessions.

---

## The Woven Fate: Storyteller

*(`The Woven Fate Storyteller.html`)*

The Dynamic engine, turned around: instead of playing a character, you **direct** a story. There are no challenge buttons, items, quests, or suggestions. The AI writes passages about a **point-of-view character**, and you steer, correct, and curate.

### Writing

- **Happens** notes say what occurs next ("Mira finds the letter and hides it"). The narrator works them in as events.
- **Steer** notes say how to write the next passage ("slower, more dread, stay inside her head"). They are never treated as events.
- **Continue ⟳** (or an empty box) lets the story run on by itself.
- **Length** (Short ≈150 words, Medium ≈350, Long ≈700, Chapter ≈1,200), **Person** (third, first, or second), and **Memory** update frequency can be changed at any time, from the bar above the input box.

### The point-of-view character

The character you describe in the setup (with an optional gender) is the character the story follows. If you leave it empty, the storyteller invents one that fits the setting, mood, lore, and any greeting you wrote. **✦ Generate setup** fills the field for you when it is empty, so you can edit it before beginning. The character's name also stands in for `{{user}}` in rulebook notes, and a locked memory entry for them is created at the start.

### Saving the story as text

**Save Story (.md)** in the bar under the story downloads the passages as one Markdown file, in order, separated by blank lines. It leaves out your director notes, the memory, the rulebook, and every other kind of metadata, so the file is just the story as it currently reads (including any edits you made). The button is disabled until there is a passage. This is separate from **Save**, which stores the whole working state (notes, memory, rulebook) in your browser so you can continue later.

### Reroll, undo, and editing

- **⟳ Reroll** (under the latest passage) discards it and writes it again from the same note. It also rewinds the story memory and rulebook state to just before that passage, so nothing from the discarded version leaks into later passages.
- **↶ Undo** removes the latest passage and puts your note back in the box.
- **✎ Edit** (under any passage) opens it for editing in place. Saving also corrects what the narrator sees in its context window. Because the story memory may now disagree with your text, a notice offers **Re-sync memory**, which asks the AI to correct anything that contradicts your edit.
- Reroll and Undo are available only for the most recent passage. If you edited the memory since, you are asked before it is rewound.

### The memory editor

**Memory** (in the bar above the story) opens everything the narrator remembers, all editable: the point-of-view character, the starting lore, the story-so-far summary, the **Characters** list, and every lore entry (name, trigger words, content, importance). Click an entry's name to open or close it. You can add or delete entries, and **Lock** an entry (or the summary) so memory updates never rewrite it. Entries you add by hand are locked automatically. **Update memory now** runs an update on demand.

**Characters** are kept separately from the lore, as in the other two games, but with editable fields. The list tracks up to **12** characters other than the point-of-view character. Each has a name, other names (nicknames, titles, earlier names), a role, a status (point of view character, ally, hostile, neutral, unknown, romantic, deceased, other), an "in the scene now" tick, and three description fields: **Appearance** (up to 300 characters), **Personality** (300) and **Story / events** (500: what has happened to or because of them, their relationship to the point-of-view character, their current situation). Empty fields are ignored: the narrator is only told about the fields that have text, and memory updates leave an empty field empty rather than inventing something. Characters saved with the earlier single description keep that text in Story / events. The narrator is always told about the characters in the scene, plus anyone named in the last two passages or your note.

The **point of view character** status is for a character the story is told from. It is used if the story switches viewpoint, or if you want to mark one yourself. These characters are listed first and are never replaced when the list is full.

The same memory update that refreshes the summary adds and updates characters. Lore entries (still up to 800 characters each, with the same summary and budget limits) now cover places, groups, objects, events, promises and threats. They no longer describe who a character is, but the summary and entries still say what characters *did*, by name. **Lock** a character to stop updates from changing it (characters you add by hand are locked automatically). When the list is full, a new character replaces the oldest unlocked one who is not in the scene. If every character is locked, new ones are not added. For an existing story, **→ Character** on a lore entry moves it into the list. Reroll, Undo and saves cover characters too.

Memory update frequency is a setting: after every passage (default), every 2, 3, or 5 passages (several passages are summarised in one call), or manual only. A failed update is retried with the next one.

### Rulebooks

Rulebooks work as in the other games, as directions to the narrator that depend on state: the passage of time, a mood meter, things that happen at a threshold. They are **optional** here: no rulebook is loaded by default, and the Rulebook dialog has a **Remove** button. The rulebook reads your note (for keyword and AI rules) and the previous passage.

### Differences from the other games

| | Dynamic | Storyteller |
|---|---|---|
| You are | the player character | the director |
| Challenge buttons, items, quests, journal | yes | no |
| Extra AI calls per turn | judge + state extraction + memory | memory only (adjustable) |
| Memory | summary ≤1,500 chars; entries ≤600 | summary ≤4,000 chars; entries ≤800; budget 6,000 |
| Default rulebook | built-in Health & Fatigue | none |
| Saves | shared with the other games | **separate** (`woven_fate_story_save:`), so they don't appear in the other games' lists |

Saves keep the point-of-view character, locks, settings, and the snapshot that makes Reroll and Undo work after reloading. API targets, theme, and lorebook/rulebook files are shared with the other games.

## The Image Studio

All three games have a **🎨 Studio** button in the header (and a small 🎨 under each narrator passage). The Studio is a side tool: it never changes the story. Nothing it makes goes into the history, the memory, the saves or the Reroll/Undo snapshot.

### Drawing

- **Start from** a passage (the latest, or any of the last fifteen), your character, a lore entry, or a blank box. The text is copied into **Scene**, where you can edit it.
- **Write the prompt for me** makes one text call that turns the scene into an image prompt. It uses your character's description and any lore entries whose keys appear in the scene, so recurring characters look similar from one picture to the next. You can also write the **Image prompt** yourself, or leave it empty and let **Generate image** write it first.
- A **style line** from the Settings tab is added to every prompt (for example "ink wash illustration, muted palette").
- Pictures appear in a gallery for this session only. **Download** saves one as a file; on Chrome or Edge you can also pick a folder in Settings, and every new picture is written there too. Closing or reloading the page clears the gallery, so download what you want to keep. Each picture is one paid request, and nothing is drawn unless you click.

### Image services

The Studio reuses the key and URL of one of your API targets; only the model name differs (Settings tab).

| Service | How it draws |
|---|---|
| Google Gemini | `generateContent` with an image model. The default is `gemini-3.1-flash-image`, and you can type any other image model. Needs a key with access to image models. |
| OpenRouter | Chat completions with image output. Enter an image-capable model. |
| OpenAI and OpenAI-compatible services | `/v1/images/generations`. Enter the model name. Model names change often, so none is assumed. |
| Anthropic, Groq, Mistral, DeepSeek | Cannot draw. Pick a different image target. |

The Settings tab also has an optional **image endpoint URL** override for proxies. Refusals and errors show a short note in the panel and never interrupt the story. The usual spacing and retry rules apply.

### References: pictures as context

Open the **References** tab, attach a picture, choose what it shows (location, character, event, object, other), and write a short note saying what matters ("the tavern layout, ignore the people"). **Describe it** sends the picture once to a vision model, which returns a name, a description and trigger words. **You review and edit these before anything is stored.** Then choose:

- **Keep as lore** (the default). In Dynamic and Storyteller this becomes a lore entry (with an optional "always include" pin). In the base game it is added to the loaded lorebook, or to a new one called "My references".
- **Next passage only.** The text is given to the model for the next passage (and for a reroll of it), then drops out. It is not saved with the story.

The picture itself is downscaled for sending and then discarded; only your reviewed text is kept. Adding a reference never adds a turn to the story. The vision call uses the story's active target by default; the Settings tab lets you choose another target or model if yours cannot read images.

---

## The setup screen

*(both game files, version 6.0)*

Everything you choose before the first scene can be tuned, generated, saved, and shared.

### Fine-tune the mood, setting, and plot engine

Each of the three rows has a **Fine-tune** link. Opening it shows the text the narrator is actually told for the option you picked (for example, "a grounded modern-day setting with current-day technology, urban realism…"), and you can edit it freely, up to 400 characters.

- Picking a different preset replaces your text, after asking if you had edited it. **Reset to preset** puts the original back.
- You can skip the chips for a row and just write your own text. A mood and a setting (from a chip or your own text) are required to begin; the plot engine defaults to Story-Driven.
- Customised rows are labelled "(custom)" in the story header and on saved tales, for example "Dark · Folk & Myth (custom)".

### Opening: greeting and starting lore

Under the rulebook section is an optional **Opening** area with three parts.

- **Opening hint:** a short note on what the opening should be about ("arriving at a snowbound inn the night before the festival").
- **Greeting:** the opening scene. If you fill it in, it becomes the first scene exactly as written and the game does not generate an opening when you begin. Leave it empty for the usual generated opening. It uses the same style as the story (second person, **bold** character names, *italic* place names).
- **Starting lore:** permanent background (up to 2,000 characters) that the narrator always has, in addition to any lorebook. It does not use up the lorebook budget. It can include facts you haven't discovered yet, so it is collapsed by default. It is saved with the tale and shown at the top of the **Books** panel (the **Lore** panel in the Dynamic version). In the Dynamic version it is kept separate from the story-so-far and is never rewritten by the AI's memory updates.

**✦ Generate setup** asks the AI to write the starting lore and then a greeting that agrees with it. It uses your mood, setting, and plot engine text, your character, the hint, the lorebook (the highest-priority entries, up to a size limit), and the rulebook's starting levels. Each field also has its own **Reroll** button, which keeps the other field as context. Rerolling asks before replacing text, and a failed generation never overwrites what you have. If you change your choices after generating, a note tells you the text may be out of date; nothing is replaced automatically. Generating costs one extra AI call, and no extra call is made for the opening when you use a greeting.

**Clear** empties the hint, greeting, and starting lore. **Random ⚄** also clears them and any custom text.

### Setup files

**Export setup** saves a `.setup.json` file (schema `woven-setup/v1`) with the mood, setting, and plot engine (including custom text), the character's gender and description, the opening hint, the greeting, the starting lore, and, if you tick the boxes, the loaded **lorebook** and the **rulebook** (only if it came from a file; the built-in one isn't included), plus the rulebook's character name. API targets and keys are never included.

**Import setup…** loads such a file into the setup screen. If it contains a lorebook or rulebook and you already have one loaded, you are asked whether to replace it; choosing Cancel keeps yours and imports the rest. The file is checked like other loaded files: oversized files are refused, unusable parts are skipped with a note, and text is cleaned and length-limited. A file that is actually a lorebook, rulebook, or saved tale is recognised and you're told where to load it instead. The [Woven Fate Editor](#woven-fate-editor) doesn't edit setup files, but it can edit the lorebook and rulebook inside one once you export them from the game or open them separately.

---

## Rulebooks

A **rulebook** is a set of **meters** that track things about the story, plus rules for how they change and what the narrator is told at each level. It replaces the old fixed "conditions" list. One rulebook is active at a time. You can edit one in the [Woven Fate Editor](#woven-fate-editor).

### Loading a rulebook

Open **Rulebook → Load / manage** on the setup screen, or **⚙ Settings → Rulebook** during play. Choose **Load rulebook…** and pick a `.json` file. The game checks it against the schema and tells you what is wrong if it is refused. **Use built-in** returns to *Health & Fatigue* (a Health pip meter and a Fatigue bar).

The same dialog has a **Character name** field. It sets what `{{char}}` means in the rulebook's instructions. Leave it blank and it means the character the scene focuses on. `{{user}}` always means the player (shown as "you" on screen). Changes apply from the next message.

### What happens each turn

After each message you send (and each press of Continue) the rulebook runs in this order:

1. **Dice** set to roll *before the reply* are rolled.
2. **Keyword rules** are checked against your message.
3. **AI checks** (an extra short call) answer the rulebook's yes/no questions about what just happened, and may detect time skips, item changes, and journal events. The check judges your message and the *previous* reply before the next reply is written, so a change shows up in the meters when you take your next step. In the Storyteller your message is the director's note, or nothing when you press Continue. The call gets a generous output budget (models that think before answering would otherwise run out) and is retried once if the answer is unusable. If it still fails, the meters panel shows a warning; keyword rules still apply that turn.
4. **Decay and the clock** step, if nothing else changed a meter.
5. **Dice** set to roll *after the meters* are rolled.
6. **Triggers** run, reacting to the new values.
7. The **narrator** is told the instruction of the level each meter is in, plus any combined rules that apply.

If a call fails or you retry, the game restores the meters to where they were, so a retry doesn't count twice.

### Meter types

| Type | What it is | Typical use |
|---|---|---|
| **Bar** | A value in a range, drawn as a bar | Energy, trust, attraction |
| **Pips** | A small count drawn as icons | Health, lives, charges |
| **Number** | Any number, with optional unit and decimals | Money, score, days |
| **Story clock** | Date and time in the story | Day and night, deadlines, seasons |
| **Dice** | A die (2–1000 sides) rolled on conditions you set | Luck, random events |
| **Select** | One of several states, switched as the story moves | Location, mood, disguise |
| **Collection** | Held items and counted amounts | Inventory, ammunition |
| **Journal** | Events that have happened, remembered by the narrator | Promises made, secrets learned |

Every meter has a name, icon, and colour, and chooses **which text the AI reads** for it (your messages, the character's behaviour, or both). It can be shown to the player or hidden, and in the HUD strip, the panel only, or nowhere. It can list "what raises it" and "what lowers it" for the player, and can **tell the narrator the exact value** instead of just the level.

### Levels

Bars, pips, numbers, dice, and the clock's time-of-day and day-number parts are divided into **levels** (2 to 12). Each level has:

- a **name** and an **upper limit** (the last level may have none),
- an **instruction** for the narrator ("{{char}} is wary and keeps their distance…"),
- a **caption** shown to the player,
- **Shown to the player**, which can hide a level's name and caption until reached,
- **Override**, which makes that level's instruction take priority over what the player asks the character to do. Use it for states like unconsciousness.

### What changes a meter

| Mechanism | How it works |
|---|---|
| **Keyword rules** | Words in *your* message (matched like lorebook keys, `*` wildcard) add to or set the value. |
| **AI checks** | Yes/no questions ("Does {{user}} comfort {{char}}?") that add, set, multiply, divide, or roll a random amount. Each has a cooldown and can be limited to when other meters match. Alternatively the AI **extracts** a signed amount directly. Per-turn limits cap how far one reply can move a meter, and *Negative wins* settles replies that trigger both a rise and a fall. |
| **Decay / per-message change** | A bar drifts after quiet turns; a number can change every message. |
| **Triggers** | On a bar, pips, or number meter: when *other* meters meet conditions, change this one (for example, "when Wallet reaches 0, set Broke to 1"). They fire when the condition becomes true, every turn, every N turns, or once. They never set off each other. |
| **Combined rules** | When several meters' conditions all hold at once, the narrator gets an extra instruction (for example, "trust is high **and** it is night"). |
| **The clock** | Moves a set number of minutes per message and can notice time skips ("the next morning"). |
| **Dice** | Roll every message, every N messages, on keywords, on AI questions, when meters are in a state, or when a meter rises. The result lasts until the next roll or for a set number of messages. |
| **Player editing** | If *Player can edit this* is on, you can change the value yourself: click an option for a Select, or click the value for other types (a calendar picker for dates, numbers for time). |

Conditions can test meter values, the story day or time of day, the weekday or date, which option is selected, how much of an item is held, and how long ago a journal event happened.

### Seeing the meters

The meters appear above the story in three views, switched from the HUD: **Minimal** (small value chips with a hover card), **Expanded** (cards with levels and captions), and the open **Meters panel** with everything. Up to 8 meters show in the strip. There are 86 icons and 28 colours to choose from.

### Limits

| | |
|---|---|
| Meters per rulebook | 15 (only one story clock) |
| Levels per meter | 2–12 |
| Keyword rules / words per rule | 20 / 50 |
| AI questions per meter | 60 |
| Items per Select / Collection / Journal | 20 / 20 / 30 |
| Rules per Collection / Journal | 20 each |
| Combined rules | 30 |
| Triggers per meter | 10 |
| Instruction / caption length | 600 / 120 characters |
| File size | about 1.5 MB |

### Rulebook format

A rulebook file looks like this (shortened):

```json
{
  "schema": "rulebook/v1-draft",
  "exported_at": "2026-11-12T10:00:00.000Z",
  "rulebook": {
    "id": "my-rulebook",
    "name": "My rulebook",
    "description": "What it does.",
    "meters": [
      {
        "id": "trust",
        "type": "bar",
        "label": "Trust",
        "icon": "shield",
        "color": "blue",
        "tracks": "chat",
        "visible": true,
        "min": 0,
        "max": 100,
        "def": 20,
        "keywords": [{ "words": ["promise", "swear"], "delta": 5 }],
        "bands": [
          { "label": "Guarded", "to": 49, "instr": "{{char}} keeps their guard up." },
          { "label": "Open", "to": 100, "instr": "{{char}} speaks freely to {{user}}." }
        ]
      }
    ]
  }
}
```

Meters, rules, and triggers all have their own fields. You rarely need to write them by hand: the [Editor](#woven-fate-editor) builds and checks them. If you use the Rulebook Creator skill to have an AI draft one, open the result in the Editor to verify it. Ids must start with a letter and use only lowercase letters, digits, `-` and `_`.

---

## Lorebook format

The format the game, the Editor, and the Testbench read:

```json
{
  "name": "Atheron",
  "description": "A land of magic, adventure and intrigue.",
  "character_budget": 8000,
  "entries": [
    {
      "name": "Atheron Magical Academy",
      "keys": ["academy", "atheron academy", "magic school"],
      "content": "A centuries-old school of magic perched above the harbour town...",
      "priority": 2
    }
  ]
}
```

| Field | Notes |
|---|---|
| `name`, `description` | Labels only |
| `character_budget` | Maximum characters of entry content added per turn. Falls back to 8,000 if missing. |
| `entries[].name` | Shown as the `[Name]` label in context |
| `entries[].keys` | Words or phrases that trigger the entry. At least one is required. `*` is a wildcard (at most two per key). |
| `entries[].content` | The lore text the narrator sees |
| `entries[].priority` | 1 to 10, where **1 is highest** and is added first when space is tight. Defaults to 5. |

Entries without keys or content are dropped on load.

---

## Woven Fate Editor

*(`Woven Fate Editor.html`)*

A form-based editor for **lorebooks and rulebooks**. It is a separate app on purpose: it never edits a game in progress, so a half-finished rulebook can't break a running story. You build the file here, save it, and load it in the game.

Switch between the **Lorebook** and **Rulebook** tabs at the top. Each keeps its own document, so you can work on both at once.

### Top bar and file handling

- **New** starts a fresh document. **Open…** loads a `.json` file, and the editor detects whether it is a lorebook or a rulebook.
- **Download** saves the file. Rulebooks are saved as `<rulebook id>.json` and lorebooks under the lorebook's name. If there are errors you are asked before saving.
- **JSON** shows the raw file. You can edit it and apply it, which is the way to repair a rulebook that the forms refuse to open.
- **Light / Dark** toggles the theme.
- The status bar shows the number of **errors** and **warnings**. Click it to see the list, and click an item to jump to the place it refers to.
- Your work is kept as a **draft** in the browser while you edit, and the editor offers to restore it next time. Save a file before closing the tab, and the editor warns about unsaved changes.

**Exports match the game's own format exactly.** Opening a file and saving it without changes gives the same file byte for byte (apart from the `exported_at` timestamp, which is refreshed). New fields are placed in the order the rulebook creator uses, and existing ones stay where they were. Only a rulebook that passes the schema check opens in the forms.

### Lorebook tab

- A list of entries with **search** (by name or key) and a **priority filter**, and buttons to add entries or **sort by priority**.
- Per entry: name, priority, keys (one per line), and content, with a character count. Move, copy, or remove entries.
- **Lorebook settings**: name, description, and character budget.
- Warnings that mirror what the game does: entries without keys or content (dropped), unusable keys, over-long content or names, bad priorities, and duplicate names.
- **Try it:** paste some story text to see which entries would trigger, in what priority order, and how much of the budget they use. Entries that don't fit are marked as skipped. (For many scenes and statistics, use the [Testbench](#lorebook-testbench).)

### Rulebook tab

The left side lists the sections; the right side is the form.

- **Details:** name, file id, and description, with counters for meters, HUD-strip meters, and combined rules.
- **Meters:** add (with a chooser that describes each type), reorder, copy, or remove. Each meter shows an error or warning badge when something is wrong.
  - Common settings: name, id, type, what the AI watches, visibility and HUD placement, icon picker, colour swatches, *Player can edit this*, *Tell the narrator the exact value*, and what raises or lowers it.
  - **Changing the id** updates every rule that refers to it, and so does changing an item's id. A new meter's id follows its name until you set it yourself.
  - **Changing the type** keeps the shared settings and asks before removing settings that only belong to the old type.
  - Type-specific forms: levels (name, limit, instruction, caption, shown, override), keyword rules, AI checks (questions, limits, extract mode, optional "only when" conditions), triggers, clock settings (mode, start, step, skips, level sets), dice and their roll conditions, and the item and rule lists for Select, Collection, and Journal.
  - A **condition builder** whose choices follow the meter type, and a **change** editor (adds, sets, multiplies, divides, random amount, keep between) with an optional "× another meter's value".
- **Combined rules:** conditions plus an instruction and caption.
- **Preview & test:** set every meter to any value (sliders, dates and times, dice results, items, events) and see the cards as the player sees them and the exact text the narrator would receive. This uses the game's own code, so it matches play. It never changes your rulebook.

Some checks go beyond the schema, for example: a trigger can't watch the meter it changes (so triggers need a second meter), there can be only one story clock, and references to meters or items that don't exist are errors.

---

## Lorebook Converter

*(`Lorebook Converter.html`)*

Converts lorebooks exported from other tools into the Woven format. Per its interface, it targets SillyTavern, NovelAI, JanitorAI, Agnai, SpicyChat, and similar JSON exports.

**Usage:** drop a `.json` lorebook onto the window (or click to browse), check the preview, and press **Download Converted JSON**. The output is saved as `<original name>.woven.json`.

What it does:

- Detects the shape of the input (object-keyed entries as in SillyTavern, or array-based entries)
- Merges primary and secondary keys into one de-duplicated key list
- Skips entries that are disabled
- Maps the source's priority or insertion order onto the game's **1–10** scale (1 is highest priority). Values already between 1 and 10 pass through unchanged. Larger order-style values (higher means stronger) are rescaled smoothly on a log scale: 100 becomes 5, 200 becomes 3, and anything from about 630 up becomes 1. Entries with no usable priority get **5** in every source format.
- Carries over the name, description, and budget (defaults to **8,000** characters if the source has none)

Things to check after converting:

- **Review the result.** Formats vary a lot between tools, and the converter only reads common field names. The Editor is a good place to tidy it up.
- **Entries need at least one key.** The game discards entries with no keys, so "always-on" or "constant" entries from other tools won't carry over as always-on. Give them keys, or fold them into the story setup.
- **Budget.** A budget found in the source file is carried over as-is (a source `token_budget` is copied as a character count, not converted). Otherwise the converter writes 8,000, matching the game's own default. You can change it in the game's lorebook dialog or the Editor, and the Testbench can help you pick a value.
- **Priorities from other tools.** Rescaled order-style values are approximate, so skim the results and adjust any entries that matter. A source value of exactly 10 or less is assumed to already be a 1-10 priority, so it is not rescaled.
- Conversion runs locally. Your file is not uploaded anywhere.

---

## Lorebook Test Editor

*(`Lorebook Test Editor.html`)*

A simple editor for building the scene files that the Testbench loads, so you don't have to hand-write the Markdown format. Its limits mirror the Testbench's, so a file that passes here should also load there. Like the other tools, it runs entirely offline in your browser.

### Using it

- **New** starts an empty file, **Load…** opens an existing `.md` or `.json` scenes file, and **+ Add scene** inserts a scene after the one you have selected.
- The left-hand list shows each scene's id, title, and "tests" note, with a search box to filter by id, title, setting, cast, or tests. A marker flags scenes with errors or warnings.
- Select a scene to edit its **Id**, **Title**, **Setting**, **Tests** (which entries or behaviours the scene should exercise), **Cast**, and the **scene text** itself. A live character and word count sits above the text.
- Per scene you can **Move up**, **Move down**, **Duplicate**, or **Delete**.
- **Declared length** is optional metadata. **Match text** sets it to the actual text length, and if you leave it at 0 it is filled in when you save.
- **Save .json** and **Save .md** download the file, and Ctrl/Cmd+S saves JSON. **Theme** toggles light and dark, sharing its setting with the other tools.

### Built-in checks

Each scene is validated as you type, and the status bar shows the scene count and total characters against the Testbench's limits (100 scenes, 400,000 characters in total).

| Level | Examples |
|---|---|
| **Error** | Missing or duplicate id, empty scene text, text over 20,000 characters, a single word longer than 100 characters |
| **Warning** | A title, setting, tests, or cast field over 2,000 characters (it would be truncated), an id over 100 characters |
| **Info** | An id that isn't of the form `sceneN`, a declared length that doesn't match the text, a missing "tests" note |

Saving with errors, or with more than 100 scenes, asks for confirmation first, since the Testbench would reject or skip those scenes.

### Things to know

- **Scene ids and Markdown:** the Testbench's Markdown reader only recognises ids shaped like `scene1`, `scene2`, and so on. Other ids are fine in `.json` but are skipped from a `.md` save, and you are warned before saving.
- **No autosave:** nothing is stored between sessions apart from the theme. Save your file before closing the tab. The editor warns you about unsaved changes when you load a file, start a new one, or leave the page.
- **Loading:** files over 2 MB are refused, matching the Testbench. JSON files must be an array of scene objects.

---

## Lorebook Testbench

*(`Lorebook Testbench.html`)*

A deterministic simulator for answering "will my lorebook actually do what I expect?" without spending any API calls. It reproduces the game's keyword matching and budget selection, then shows how entries compete for space. It tests **lorebooks only**; for rulebooks use the Editor's Preview & test page.

It opens with a small embedded sample (the *Atheron* lorebook and one test scene). Use **Reset to embedded data** to return to it.

### Loading your own data

- **Load lorebook (.json):** the Woven format
- **Load test scenes (.md / .json):** pieces of sample text to scan. You can write these by hand or use the [Test Editor](#lorebook-test-editor).

Scene files in Markdown look like this:

```markdown
## scene1: First-years gather in the great hall
*Setting:* Atheron Magical Academy, start of term
*Tests:* Whether academy entries outrank minor lore
*Cast:* Mira, Headmaster Voss
*Length:* 1200
> The scene text goes here, as a blockquote.
> Continue the quote on every line.
```

Each scene starts with a `## sceneN:` heading, optional `*Setting:*`, `*Tests:*`, `*Cast:*`, and `*Length:*` lines, and the text as `>` blockquote lines. A JSON array of `{id, title, setting, tests, cast, text}` objects also works.

### Controls

- **Budget:** characters available for lore, with a live **estimated token range** next to it
- **Simulated turns:** 50, 200, 500, or 1,000 random runs per scene. **Re-run simulation** repeats with the same settings.
- **Theme toggle** (dark and light)

### Tabs

- **Overview:** one row per scene showing how many matched entries made it in, how much of the budget was used, whether everything fit, and counts of *contested* and *never in* entries
- **Scenes:** the scene text with matched keys highlighted, a list of matched entries with their hit keys and inclusion probability, and the assembled context from one simulated turn
- **Lorebook:** every entry with its priority, size, and statistics, sortable and filterable, with a note of which scenes use it

### How selection is modelled

This mirrors the game:

- Keys match as **whole words or phrases**, case-insensitively, with curly quotes normalised. `*` matches any word characters (at most two per key).
- Matched entries are tried in **priority order, 1 first and 10 last**, in random order within a priority level. An entry that doesn't fit the remaining budget is skipped, and the rest are still tried.
- The budget counts **entry content only**. The `[Name]` labels are free.
- An entry is **contested** if it makes the cut in some simulated turns but not others, and **never in** if it matched but practically never fits.

### Limitations

- Each scene is scanned on its own, as if it were a first turn. In the real game the last 4 messages of history are scanned too.
- Token figures are estimates (roughly 3–4.5 characters per token for Latin text, with a separate range for Chinese, Japanese, and Korean). They are not a tokenizer count.
- It tests matching and budgeting only. It does not call any AI, so it cannot tell you how the narrator will *use* the lore.

---

## Privacy and storage

- **Saves and the autosave** are stored in your browser's **IndexedDB**, which has room for hundreds of megabytes (the exact amount is set by the browser; Safari on iOS allows about 1 GB per site). API targets (including **API keys**), theme, and other preferences stay in `localStorage`. None of it leaves your machine except in requests to the API service you configured.
- **Older saves move automatically.** The first time a new version opens, saves that an older version kept in `localStorage` are copied into IndexedDB, checked against the originals, and only then removed. An entry that fails the check stays where it was and keeps working. If IndexedDB can't be used (some private modes, or blocked site storage), the games fall back to `localStorage`, show "Stored in localStorage (fallback)" in the saves list, and the per-save limit drops back to 4.8 MB. Private or incognito windows discard stored data when they close, so don't rely on saves there.
- Safari on iOS may delete a site's stored data after a long period of non-use. Use **Export all** now and then.
- Your lorebooks, rulebooks, starting lore, custom setup text, and story text *are* sent to that service as part of prompts. Rulebooks with AI checks send a short extra request after each message.
- Clearing site data for the page removes your keys and saves. Use **Export** on a save, or **Export all** at the top of the saves list, which downloads every save (autosave included) as one backup file. **Import** accepts either a single save or a whole backup file and adds the saves to your list.
- Individual saves are limited to 50 MB. The saves list shows each save's **turn count** (narrator passages) and **size**, with a total at the top. Saves at 50% of the limit or more also list their biggest parts (story text, model history, lore, memory, and in the Storyteller the reroll snapshot), and sizes in red are above 70%. If a save is getting full, export it, then prune lore, memory, or old story, or start a fresh save.
- The standard and Dynamic games use the same stored saves, so when they are served from the same browser origin they can see each other's saves and API targets. The Storyteller shares API targets and theme, but keeps its saves separate. Browsers treat `file://` pages differently, so if saves don't appear in the other version, use **Export** and **Import**.
- The Studio sends your scene text, prompt, and any attached picture to the image or vision service you chose. Generated pictures are held in memory only and are not written to `localStorage` or saves; the Studio's settings (target, model, style line) are kept in `localStorage`.
- The Editor stores only unsaved drafts and the theme in your browser; nothing is sent anywhere.
- Setup files are plain JSON you save yourself. They contain your lorebook and rulebook text if you include them, but never API keys.

## Requirements

A current desktop or mobile browser (Chrome, Edge, Firefox, Safari) and, for the game, an API key or a reachable local model endpoint. The Editor, Converter, Test Editor, and Testbench need no API access and work offline.
