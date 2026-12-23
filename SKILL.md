---
name: film-from-idea
description: Turns any idea, topic or script into a finished, high-retention animated film made in code, in rich 3D or 2.5D comic style, with full worlds, humans, animals, 60 fps motion, voice-over, word-synced captions, sound design, and SDR plus HDR export. Use when the user asks for an animated explainer, Reel, Short, TikTok, motion graphic, product story or "make a video about X". Includes tested render, voice and sound tools and a full breakdown of a reference reel.
---

# Film from idea

Give this skill one idea. It returns a finished film: script, voice, picture, captions, sound and a checked MP4.

**Contents**

1. [The contract](#1-the-contract)
2. [Quick start](#2-quick-start)
3. [Story: make people stay](#3-story-make-people-stay)
4. [Look: choose one, do not default](#4-look-choose-one-do-not-default)
5. [Modelling, worlds, animals and people](#5-modelling-worlds-animals-and-people)
6. [Motion](#6-motion)
7. [Camera and transitions](#7-camera-and-transitions)
8. [Captions and labels](#8-captions-and-labels)
9. [Voice and sound](#9-voice-and-sound)
10. [Workflow and quality gates](#10-workflow-and-quality-gates)
11. [Export and HDR](#11-export-and-hdr)
12. [Tools worth knowing](#12-tools-worth-knowing)
13. [Problems and fixes](#13-problems-and-fixes)
14. [Worked example: the ballpoint pen reel](#14-worked-example-the-ballpoint-pen-reel)
15. [The code](#15-the-code)

---

## 1. The contract

**Input.** One idea is enough. Use these defaults unless the user says otherwise, and say which ones you used:

| Setting | Default |
|---|---|
| Format | 1080×1920, 60 fps |
| Length | 30–60 s; up to 150 s when the idea has 10 or more real steps |
| Language | the user's |
| Voice | one narrator, brisk and friendly |
| Look | you choose it from the idea (section 4) |
| Delivery | `film.mp4` (SDR), plus `film_hdr.mp4` if asked or if the look has strong highlights |

Ask a question only when a wrong guess would waste the whole film, such as a missing product name. Otherwise decide and continue.

**Rules that never bend**

1. **Every frame is a pure function of time.** `update(t)` sets everything from `t`. No `Math.random`, no clock, no `+=` between frames. This is what makes 60 fps smooth, renders resumable and fixes local.
2. **The voice is the clock.** Record it first. Actions, labels and sounds read their times from the spoken word, never from typed seconds.
3. **Show the thing the sentence names, on the word that names it.**
4. **You must look at your own frames.** Code that runs is not proof that a shot works.
5. **Facts are checked.** Search for every number and claim. If two sources disagree, soften the line or cut it.
6. **A new idea gets a new film.** See below.
7. **No empty stages.** Never ship a black, blank, plain-gradient or grid background, stick figures, bare icons, floating text cards or flat clip-art, unless the user asks for that. Every shot has a real place around the subject, and every living thing is a finished character. Section 4 has the quality floor.

**You are free to use anything.** This kit is a head start, not a fence. Use the internet, every resource in your environment, any library, renderer, model, font, texture, sound or external code that makes the film better, and install what you need. Check licences before using other people's work. If another engine suits the idea more, switch and keep the rules above.

**Where the final render runs is your choice.** Render here when the machine can do it. If it is too weak for full HD or 4K, deliver a good smaller film, plus the project or a browser player so the user can export at full quality on their own graphics card (section 11). That is a fallback, not a requirement.

**Variety is part of quality.** The pen reel in section 14 and the honey demo in section 15 and the two short scenes show the *level* to reach. They are not templates. Before building, write down six choices: look, palette, world, main character or object, camera style, story shape. If more than two match an example in this file or your last film, change them. Never bring a cream notebook, pine trees, a checked tablecloth, googly eyes or a red barn into an idea that did not ask for them. The kit is there to save plumbing, so extend or replace any part of it when the idea wants something else.

---

## 2. Quick start

Needs Node 20+, Python 3.10+ and ffmpeg with libx264 and libx265. Set `SKILL` to where this file is, then unpack the code into a new project:

```bash
SKILL=~/.claude/skills/film-from-idea/SKILL.md     # or any path to this file
mkdir -p my-film && cd my-film
python3 - "$SKILL" <<'PY'
import re, sys, pathlib
text = open(sys.argv[1], encoding="utf8").read()
for name, body in re.findall(r"^```\w+ file=(\S+)\n(.*?)^```$", text, re.M | re.S):
    p = pathlib.Path(name); p.parent.mkdir(parents=True, exist_ok=True); p.write_text(body, encoding="utf8"); print(name)
PY
npm install && npx playwright install chromium      # on Linux without libraries: npx playwright install --with-deps chromium
pip install numpy scipy edge-tts                    # plus faster-whisper to use your own recording
```

No ffmpeg? `pip install imageio-ffmpeg`, then `export FFMPEG=$(python3 -c "import imageio_ffmpeg as f; print(f.get_ffmpeg_exe())")`.

Prove the machine works with the included 11-second demo before writing anything:

```bash
python3 voice.py                         # script.txt -> audio/voice.wav + audio/words.json
node render.mjs stills 0.5 3.9 6.2       # out/stills.png. Open it and look.
```

Then for a real film:

| Step | Command | Result |
|---|---|---|
| Voice | `python3 voice.py` | words with start and end times |
| Look at moments | `node render.mjs stills 1.2 4 7.5` | full-size PNGs and one sheet |
| Look at motion | `node render.mjs sheet 12 --from 4 --to 6` | 12 frames per second, 24 per sheet |
| Check | `node render.mjs check` | same-frame test, frozen stretches, jumps, text problems |
| Sound | `python3 sound.py` | `audio/mix.wav` at −14 LUFS. Run after any `render.mjs` command, which writes the cue list |
| Draft | `node render.mjs video --fps 30 --w 540 --h 960` | fast full film |
| Final | `node render.mjs video` | `out/film.mp4`, 1080×1920 at 60 fps |
| HDR | `node render.mjs video --hdr` | `out/film_hdr.mp4`, 10-bit HLG |
| Preview | `node render.mjs stills --serve` | open port 8080, click to play, drag to scrub, export |
| Browser player | `node render.mjs page` | optional `out/player.html`, one file that plays and exports the film |

Useful flags: `--gpu` uses a real graphics card (try it first on a normal computer), `--jobs 3` renders in parallel, `--look clay` tries another look, `--film other.js` picks another film file, `--lowmem` for small machines, `--blur 4` adds motion blur. A stopped render continues from where it was when you run the same command again.

**Speed.** Without a GPU, expect about 1 second per frame at 540×960 for a comic scene. At 720×1280, a two-core machine took 1.4 s per frame for `example_wire.js` and 8.3 s for `example_hen.js`, because real grass and feathers cost the most. Full HD also works on a 2 GB machine with `--lowmem --ss 1.5`; full-HD HDR needs more, so plan on 4 GB or render HDR on another computer. Work small, and render full size once. Measure the rate from the printed log before promising a time.

---

## 3. Story: make people stay

### The engine: every answer breaks something

Most explainers are lists, and people leave lists. The reel in section 14 holds 150 seconds because each fix *causes* the next problem:

> problem → fix → that fix creates a new problem → fix → … → the payoff

Join two beats with "so" or "but", never "and then" or "also". If you can swap two beats and nothing breaks, the chain is weak.

### Pick a shape that suits the idea

| Shape | Use for | Skeleton |
|---|---|---|
| **Problem chain** | inventions, products, systems | crude version → fails → fix → fails … → the thing you know |
| **Tiny mystery** | odd details in daily life | strange detail → wrong guess → clue → clue → real reason |
| **Journey** | processes, food, parcels, blood, data | follow one small hero through every station |
| **Countdown to disaster** | safety, space, history, bodies | the clock starts → each second something gives → saved or not |
| **Shrink or grow** | science, scale | same object at 10× steps, a surprise at each size |
| **What if** | speculation | change one rule → first effect → bigger effect → limit |
| **Duel** | comparisons | two characters, same test, three rounds, twist winner |
| **Reverse** | finished objects | start with the finished thing, take it apart, end on the part nobody noticed |

### Write the script

- **First sentence: 6–14 words, already in the middle of the action.** No greeting, no "today we will". Put the viewer in it ("You dip a stick in ink…") or break a belief ("Honey almost never goes bad. And it's not because it's clean.").
- **The first frame must work muted and without its caption**: one big, odd, readable object, already moving.
- Say **you**. Present tense. Average 6–10 words per sentence, one idea in each. Follow two medium lines with a very short one: "The stick is dry."
- One picture per sentence. If you cannot draw a sentence, rewrite it.
- Name a part only **after** the viewer has seen why it is needed. Then stamp the name on screen. That is the reward.
- **Open a new question every 10–15 s**, and never have more than two or three open.
- Put the best fact at about 75–85 % of the runtime, introduced with a line that raises curiosity ("And here's the part almost nobody knows").
- **Quiet moment.** One beat near the end where music, particles and camera calm down. It makes the ending land.
- **End on a payoff:** run the finished system once at speed, bring the first object back beside the final one, then a short proud last line. No "in conclusion", no begging for follows. A last frame that flows into the first one earns replays.
- Speech runs at about 2.5–3.2 words a second: 30 s ≈ 85 words, 60 s ≈ 170, 150 s ≈ 450.

These numbers are working guidance from creators and from the reference reel, not platform rules.

### Attention map

| When | What the viewer needs |
|---|---|
| 0–1 s | Movement, contrast, one clear subject |
| 1–3 s | A problem or a contradiction |
| every sentence | A visible change on the key word |
| every 2–4 s | A new angle, distance, object or state |
| every 10–15 s | A new question |
| every 25–40 s | A big wipe or change of place that resets the eyes |
| 75–85 % | The fact they will repeat to a friend |
| last 5 s | Everything together, then one emotional or funny beat |

**Test before building.** Read only the first words of each beat: does the chain still make sense? Then cover the script and read only the picture column: does a silent viewer follow it? Then cut the weakest 15 %.

### Beat sheet

Write this as `BEATS.md`. It is the plan you build and check against.

```
| # | Spoken line | Key word | What CHANGES on that word | Camera | Label | Sound | Leaves behind |
```

"Leaves behind" matters: stains, drawn lines, dents and pieces that stay make the world feel real.

---

## 4. Look: choose one, do not default

Pick the look from the **feeling and material of the idea**, not from habit. `LOOKS` in `kit/look.js` has eight starting points, and each is only data:

| Look | Feels like | Good for |
|---|---|---|
| `inkToon` | bright toy world, thin ink lines, soft two-step shadow | how things work, inventions, food, kids |
| `cinema` | rich family-film 3D: real grass, feathers, fur, soft sun, shallow focus | animals, people, places, stories, "make it 3D" |
| `comic` | 2.5D: bold ink lines and flat colour over real 3D space | humans, humour, news, explainers with hosts |
| `clay` | soft, warm, handmade, no lines | health, feelings, animals, family |
| `studio` | glossy product render, soft reflections | tech, brands, design objects |
| `paper` | matte cut paper, gentle grain | history, geography, stories, nature |
| `night` | dark, rim light, real glow | space, ocean, cities, energy, music |
| `riso` | two-tone print, dots, heavy line | culture, economics, sport, opinion |

Outdoor scenes suit `cinema`, `comic`, `inkToon`, `clay` and `paper`. `studio` is for products on a sweep. `night` needs darker ground colours than day.

Or invent one. Useful directions: blueprint lines on deep blue, watercolour with bleeding edges, enamel and brass, felt and thread, frosted glass, chalk on slate, pixel voxels, woodblock print, thermal camera, porcelain with gold cracks, embroidered cloth, x-ray, stained glass, matchbox-label print, miniature set with shallow focus. Copy an entry, then change bands, light direction, line, grain, bloom and backdrop. For a flat 2D idea, skip 3D and draw on a canvas or SVG with the same `update(t)` rule, motion functions, captions, voice and sound.

### The quality floor

Check every still against this list. One "no" means the shot is not finished.

| Must be true | How |
|---|---|
| The subject is in a **place** | `meadow`, `street`, `room`, `seabed`, or a world you build. Ground, middle and far distance, and sky or walls |
| The place **fits the idea** | A film about banks is not in a meadow. Change colours, props, weather and time of day |
| The hero is **detailed at close range** | Feathers, fur, folds, seams, buttons, wet eyes, lids, eyebrows |
| Living things are **alive** | Breathing, blinking, looking at the action, reacting within 0.3 s |
| It is **not cluttered** | One hero, one action, at most three supporting things. Keep a calm area behind the action and the caption. Detail belongs *on* the subject and in the soft background, not scattered between them |
| Light has a **direction** | A clear sun or lamp, contact shadows under everything, no flat grey light |

**Rich 3D or 2.5D?** Use rich 3D when the subject is beautiful or physical: animals, food, products, nature. Use 2.5D comic when people talk, react or joke, and when speed matters. Do not mix both render styles for objects in one shot. The exception is a drawn host at the bottom edge, which reads as a commentator.

### What makes it look expensive

1. **Few colours, clear roles.** One dominant (about 60 %), one support (30 %), one accent used *only* on what matters now. The hero's colour should appear nowhere in the background.
2. **Shadows are coloured.** Shadow = same hue, slightly cooler, 65–80 % as bright. Never grey or black over a colour.
3. **Lit colours land on the hex you typed.** The kit's lights add up to 1, and there is no filmic tone mapping to wash them out.
4. **Highlights have a shape.** Crisp white ovals or dashes for toon. Long soft reflections for studio.
5. **Line weight is steady on screen.** About 2–3 px at 1080 wide, thinner and paler far away, warm dark brown or navy, not pure black.
6. **Three depths.** Something near, the hero, something far. Background softly blurred, hero always sharp.
7. **Every object has a second level of detail.** A rim, a seam, a label, a bolt, a grain line, a thickness you can see. Bare spheres and boxes are what reads as cheap.
8. **Rounded edges.** Real edges catch light. Give every box and cut-out a bevel.
9. **Exaggerated proportions.** Fat handles, thick walls, big heads. The part that matters is 1.5–2× too big.
10. **Grain, bloom and vignette in tiny amounts, or none.** Effects do not rescue weak shapes.

### Palette method

Choose a mood word, then a background that contrasts with the hero in both **brightness** and **hue**. Convert a still to greyscale: the hero should still stand out. Examples to start from, not to reuse blindly:

- Fresh morning: `#fdffe9 #59cb2b #2a64f6 #ef5241 #f3d421`
- Warm kitchen: `#ffb48a #fff8e6 #40b6a4 #f8a81c #e2572b`
- Deep sea: `#06182e #0d4f6e #1fb6a6 #ffd9a0 #ff6b57`
- Workshop: `#2b2f3a #c9a26a #f4ede0 #d8482f #6fa3a8`
- Candy lab: `#ffe3ef #ff7eb0 #7a5cff #38d6c4 #fff7c9`
- Old atlas: `#f1dfb8 #7b9c86 #c65b3a #2e4a5c #e8b04a`

---

## 5. Modelling, worlds, animals and people

Everything below is built in code, so films need no downloaded models, but you may load models (glTF), textures or HDR environments when they are better. Match their style to the look.

### Worlds: `kit/world.js`

```js
const w = meadow(stage, { avoid: [[0, 0, 1.2]] });   // keep grass off a circle: x, z, radius
stage.scene.add(w.group); hen.position.y = w.y(0, 0); // ground height at x, z
// in update(t): w.update(t)                          // wind, clouds, drifting things
```

| Whole places | `meadow` (barn, fence, trees, hills), `street` (shops, pavement, lamps, trees), `room` (window, curtains, shelves, rug), `seabed` (coral, plants, rocks) |
|---|---|
| Pieces | `ground grass flowers tree bush cloud rock fence building windowUnit haybale lamp lump` |
| Sky | `stage.sky(top, horizon, haze)` |

Every place takes colour options, so two films need never share a world. For a new place such as a lab, kitchen, space station or temple, copy the shape of `room` or `street`: big planes first, then 5–8 recognisable props, then one light idea.

### Animals: `kit/creatures.js`

`bird(stage, {...})` and `beast(stage, kind, {...})` with `cow dog cat horse pig sheep fox`. In the soft looks (`cinema`, `clay`, `studio`) birds get layered feathers, and dog, cat and fox get fur. In line looks they become clean comic shapes.

```js
hen.userData.pose({ t, peck: 0, look: .3, talk: 0, flap: 0, walk: null });
cow.userData.pose({ t, head: 0, look: 0, talk: 0, sit: 0, wag: 1, walk: null });   // head 1 = grazing
```

They face **+x** with feet on y = 0. For another species, change the numbers in the `BEASTS` table (body length, neck, legs, ears, tail, coat). For something very different, such as a fish, octopus or insect, use `sweep` (a skin through moving rings), `coat` (feathers, scales, fur, petals in rows), `ik`, `step` and `eye`.

### People: `kit/people.js`

```js
const maya = person(stage, { hair: 'long', fem: true, skin: '#b9774a', hairColor: '#2a1712', outfit: 'hoodie', top: '#e8a02c' });
maya.userData.pose({ t, mood: 'happy', look: [.3, 0], handL: [.4, 2.2, .5], curl: [0, .3], mouth: speaking(words, t) });
```

| Option | Values |
|---|---|
| `hair` | `short side curly bob long bun bald none` |
| `outfit` | `tee shirt suit coat overall hoodie dress apron` |
| Extras | `glasses beard moustache hat` (`cap straw hard chef`) `kid fem age build accent` |
| `mood` | `calm happy sad angry shock think proud scared`; mix two with `blendMood(a, b, u)` |
| Pose | `look tilt lean twist sit walk handL handR curl point`. Left is the person's +x side. `curl` and `point` are `[right, left]` |

They face **+z**. Hands are targets in the person's own space, and the elbow solves itself. Put a hand **on** the thing it uses.

### 2.5D hosts: `kit/presenter.js`

Drawn half-body people on the caption layer: a host, an expert, a doubter. Call them from the film's `paint` function.

```js
paint(g, t, { w, h, words }) {
  presenter(g, w * .3, h, 340, { hair: 'grey', glasses: true, outfit: 'coat', badge: true }, { t, mood: 'think', look: [.6, .5], mouth: speaking(words, t) });
}
```

Hair: `side short long bob curly afro bun grey bald`. Outfit: `jacket suit coat hoodie tee`. Use one or two hosts, small, at the bottom edge. They must **look at the action** and change mood when it happens. Give the mouth only to the person who is speaking. The very bottom can be covered by app buttons, so nothing essential goes there.

### Walking without sliding

`walk` is distance ÷ stride, never time:

```js
const x = -3 + 1.3 * t; dog.position.x = x; dog.userData.pose({ t, walk: (x + 3) / dog.userData.stride });
```

If you scale the character, multiply the stride by the same number. Ease the speed at the start and the end.

### Acting

1. **Eyes first, then head, then body**, 2–4 frames apart.
2. One clear feeling per shot. Exaggerate it, hold it, then change it on a word.
3. A reaction is often funnier than the action. Cut the wire, *then* let the cow look up.
4. Vary the cast: age, skin, build, hair, clothes. Give each person one memorable feature.

### Props: `kit/props.js`

`pile` (glitter, petals, coins), `sparkles`, `scissors`, `cable` (hangs, then snaps and swings), `pole`. Use them as patterns for your own.

### Objects from scratch: `kit/parts.js`

- **Turned objects** (bottles, cups, wheels, pens, planets, jars): `lathe([[radius, y], …])`, listed **bottom to top**. Corners are rounded for you.
- **Flat shapes with thickness** (signs, leaves, hands, stars, gears, letters): `extrude(points, depth, bevel)`.
- **Boxes:** `box(w, h, d, r)`, always with a radius.
- **Cables, strings, limbs, liquids:** `softTube(material)` then `.userData.set(points, radius)` each frame. The radius can vary along the length.
- **Cut-aways:** `cutaway(outline, gap, bodyMaterial, cutMaterial)` gives a shell with visible wall thickness and bright cut faces. **An open shell explains better than a see-through one.**
- **Drawn lines:** `stroke(points, r, material)`, `grow(line, u)`, and `tipAt(line, u)` to put the pen exactly at the end of the line.
- **Liquids:** `pour(material)` for a falling stream, `puddle(material, size, seed)` for stains.
- **Bursts and falling pieces:** `burst(…)`, `flutter(…)`.
- **Page turn or curtain:** `flipSheet(w, d, material)`. It bends without stretching.
- **Printed labels and patterns:** `tex(w, h, draw)` makes a texture from a canvas.
- **Object characters:** a simple body plus `eyes(stage, r, gap)`, for a jar or a coin that has feelings.
- **Many copies:** `scatter(geometry, material, items)` draws thousands cheaply. `merge` joins shapes into one, and `at3` places a shape.
- **Materials:** `mat(color, { surface, skin, metal, glass, rough, thin, wind, pattern })`. `surface` is `clay paper wood felt stone` or `bark`. All options are listed in `look.js`.

Building rules:

- **Pivot = contact point.** Scale and rotation then happen from where the object touches the world.
- Parts must **touch or overlap on purpose**. Hidden overlap of 1–3 % at joints prevents gaps. Accidental intersections look broken.
- Put a ball or collar at every joint that moves.
- Check a new hero object alone, from three angles, before animating it.
- Two surfaces at nearly the same depth will flicker. Separate them by at least 0.02 units.
- Clear objects: low `opacity` (0.04–0.1). The toon material brightens their edges by itself. Put a solid rim on glass.
- Count parts. A hero under about 8 parts usually looks unfinished; 12–30 is a good range.

---

## 6. Motion

**Default recipe for any arrival:** small wind-up the other way (3–6 frames) → fast travel → contact → squash → settle (12–25 frames) → never fully still.

| Need | Use | Typical values |
|---|---|---|
| Move A to B | `seg(t, start, dur, ease.inOut)` | 0.5–0.9 s |
| Leave the scene | `ease.inBack` | 0.35–0.5 s |
| Pop into being | `show(t, in, out)` | about 0.3 s, 10–15 % overshoot |
| Heavy landing | `drop(t, landTime, height, floor, {bounce: .15})` | lands **on** the word |
| Impact wobble | `kick(t, t0, amp, freq, decay)` | amp .05–.3, freq 4–5 |
| Squash | `obj.scale.set(...squash(1 - amount))` | volume is preserved |
| Spring | `spring(t - t0, freq, damping)` | toy 3.5/.4, solid 3/.55, heavy 2/.8 |
| Throw | `arc(a, b, height, u)` | constant sideways speed, real curve |
| Several stops | `keys(t, [[t, value, ease], …])` | |
| Living hold | `noise(t * .5, seed) * small` | about 1° or 1 % |

**What makes it smooth**

- `ease.inOut` here has zero speed and zero acceleration at both ends, so there is no visible start or stop.
- **Overlap.** Start the next move before the last one has settled. Offset parts of one object by 2–4 frames: body, then arm, then hat.
- **Mass must read.** Small things are quick and springy. Big things start slowly, move with less overshoot and shake their surroundings.
- **Rolling = distance ÷ radius.** Put marks on anything round, or nobody can see it turn.
- **Contact is exact.** Feet do not slide. Pens touch the paper. Liquid begins at the spout.
- Falling liquid narrows as it speeds up. Drops neck, detach, then splash with 8–16 pieces that are gone within 0.6 s.
- Change **shape, colour or state** as well as position. That is what an explainer is about.
- **No hold longer than about 1 s without movement.** A slow push, a drip or a blink is enough.
- **One big action at a time.** The rest supports it.
- Do not fade things in and out. They arrive, grow, unfold, pour or get knocked away.
- Put the **visible hit on the first sound of the word**. A sound may lead by one or two frames. Late feels wrong and early feels sharp.

At 60 fps, crisp toon motion usually needs no motion blur. For very fast moves or 30 fps delivery, use `--blur 4`.

---

## 7. Camera and transitions

The camera is a chain of orbit moves, which you write as data:

```js
{ t: at('lid') - .4, d: .8, look: [0, 2, 0], az: 10, el: 12, dist: 13, fov: 30, push: .4 }
```

`az` turns around the subject, `el` raises the camera, `dist` moves closer, `push` creeps in while waiting. New moves blend into running ones. `d: 0` is a cut.

- **Start the move about 0.3–0.5 s before the key word**, so it has arrived when the action happens.
- Long lens (`fov` 25–35) for a clean, expensive look. Wide (45–60) for scale and drama.
- Frame with maths, not by eye: `fitDist(width, height, fov, aspect, fill)`.
- Vertical framing: the action sits between 28 % and 72 % of the height. Captions live above it, labels below.
- When the subject changes, change the angle by at least 30° or the distance by at least 1.5×.
- A swing over 40° needs a second or more, or it feels like a whip. `check` reports these as jumps.
- Go very close for small causes and very wide for consequences.

**Reset the eyes every 25–40 s with a transition that belongs to the world:**

- a page, leaf, curtain, door or wave passes the lens and leaves a clean set
- the set slides away while the hero stays as the anchor
- dive into the object and come out in the next place
- a prop falls close to the lens and covers the frame
- the ground tilts and everything slides off
- lights go out, and one lamp finds the next subject
- match shape to shape: wheel → sun → coin

One unbroken take feels premium when the whole story is about one object. Hard cuts on the word are better for comedy, comparisons and many places. **Choose on purpose, then stay consistent.**

---

## 8. Captions and labels

The kit draws both, and lays out each caption page in full before the first word shows, so words never jump.

- **Captions:** 3–6 words a page, at most two lines, one clean rounded sans. The current word is bold and the rest lighter. Draw them about 18 % from the top in vertical films; in 16:9 set `caption: { y: .86 }`.
- **Big single words:** `caption: { style: 'pop', y: .75, hot: { cuts: '#ffd84a' } }` gives fat white words with a dark edge that pop one or two at a time. Best for comedy and rich backgrounds.
- **Emphasis:** put a box on one key word every few pages with `boxWords`. Restyle it to match the film: underline, highlighter, paper tag, neon outline, stamp.
- **Labels ("stickers"):** 1–3 words, only for names, numbers and rewards. Pop on the word, leave within about 1.5 s, and do not cover the action.
- Contrast is not optional. Use a tight dark shadow or outline, not a large grey smudge.
- **Vertical safe area:** Meta's ad guidance is to keep text out of the top 14 %, bottom 35 % and 6 % at each side. Interface buttons also cover the lower right. Short labels down to about 80 % of the height are usually visible on organic posts, but nothing essential should live only there.
- Fonts must be bundled and loaded before frame 0. For other scripts, install a matching `@fontsource` font, change the font name in `main.js` and the overlay, and adapt the word-matching patterns in `overlay.js` and `voice.py`, which only keep `a–z` and `0–9`.

---

## 9. Voice and sound

**Voice first.** One sentence per line in `script.txt`. `voice.py` trims each line, sets the gap, and writes exact word times.

- `VOICE=en-US-AndrewNeural RATE=+6% GAP=0.18 python3 voice.py`. List voices with `edge-tts --list-voices`. It needs the internet and uses an unofficial route to an online service, so check the terms before commercial use.
- **For publishing**, prefer a real recording, a licensed voice, or the open Kokoro model (Apache-2.0). Run `python3 voice.py recording.wav`, and the words are timed with faster-whisper. If it is not in English, change the `small.en` model name.
- Spell for the ear when a word is misread, and listen to every line. Never slow or speed the audio to fit the picture. Move the picture.
- Tone: talk to one person. Slightly amused. Slower on the quiet moment.

In code, use `at('honey')`, `at('honey', 2)` for the second time it is said, or `at('lid', 1, 'e')` for its end.

**Sound effects** are half of what makes motion feel real. `sound.py` contains synthesised ones: `pop tick click snap thud clunk whoosh swish paper drip splat pour scratch roll squeak chime riser boom`. Put your own `audio/sfx/pop.wav` in place to replace one.

- Every contact, pop, pour and exit gets a sound. Shape and size set the pitch: small = high.
- Layer big moments: `clunk` + `thud` for a lid, `whoosh` just before.
- Vary repeats. The mixer does this slightly on its own.
- Keep effects clearly under the voice, and pan them toward where they happen.
- **Silence is a tool.** Drop everything for half a second before the best line.
- Music is optional. The reference reel seems to use none. If you add `audio/music.wav`, it is mixed low and dips under speech. Use only music you have rights to.
- Target −14 LUFS with true peak at −1 dB or below. The script does this.

---

## 10. Workflow and quality gates

Do these in order. Keep a short `PROGRESS.md` so work can continue after a stop.

1. **Research.** Collect 5–10 checked facts. Find the surprising one.
2. **Three story angles**, one line each. Pick the one with the strongest first sentence and chain.
3. **Six choices** (look, palette, world, hero, camera, shape), checked against the variety rule.
4. **Script, then `BEATS.md`.** Read it aloud. Cut 15 %.
5. **Voice.** From here, timing is real.
6. **Look test.** Build the world and hero. Render the first frame, the hardest frame and the last frame at full size. *Gate: would you stop scrolling for the first frame? Fix the look before animating.*
7. **Hardest beat first.** Animate the most difficult 2–3 seconds, and view it with `sheet 12`. *Gate: does it have weight?*
8. **Block the whole film** with simple moves, all beats on their words. View `sheet 2`. *Gate: is the story clear with no sound?*
9. **Detail pass:** wind-ups, settles, marks left behind, secondary motion, sounds.
10. **`check`, then a review pass.** Look at every sheet and list the ten worst problems with times. Fix them all. Repeat until a pass finds nothing serious: at least two passes for a short film, three for a long one.
11. **Final render**, then inspect the actual MP4: first frame, last frame, five random frames, duration, sound.

If the user wants to approve early, show the stills from step 6. Otherwise keep going.

### Review list

**Story**
- [ ] The first 3 s contain a problem, and the first frame is strong when muted
- [ ] Every beat follows from the last by "so" or "but"
- [ ] Every claim was checked

**Picture**
- [ ] Every still passes the quality floor in section 4: a real place, a finished subject, no clutter
- [ ] The hero is obvious in every still, even at thumbnail size and in greyscale
- [ ] No accidental intersections, floating objects, flicker, bare primitives or cut-off subjects
- [ ] Captions are readable over **every** background they cross
- [ ] Labels never cover faces, the action or each other

**Motion**
- [ ] Nothing important moves at constant speed or stops dead
- [ ] Key hits land within 2 frames of their word
- [ ] No long frozen stretch, no unplanned camera whip
- [ ] Objects enter and leave for a physical reason

**Sound and file**
- [ ] Every visible contact has a sound, and every word is clear on a phone speaker
- [ ] Right size, frame rate and length; about −14 LUFS; plays from start to end

**Variety**
- [ ] A stranger would not guess it came from the same kit as the examples

**Be honest in the final message.** Give the file path, the choices made, what was checked, and the weakest moments. Do not say it is finished if you did not look at the final file.

### Useful correction prompts

- *Look:* "List the five things in these stills that look cheapest. Fix those only."
- *Motion:* "Show 12 frames per second around 14.2 s. Find where weight is missing, then fix it."
- *Sync:* "Print each key word's time beside its action's hit time. Fix anything over 2 frames."
- *One beat:* "At 21.4 s the lid lands too softly. Make it heavier. Change nothing else."

---

## 11. Export and HDR

| | SDR master | HDR version |
|---|---|---|
| Command | `video` | `video --hdr` |
| Format | H.264 High, 8-bit, BT.709 | HEVC Main10, 10-bit, BT.2020, **HLG** |
| Use | everywhere; always deliver this | platforms and phones that support HDR |

**How HDR works here.** The scene is lit in floating point. Ordinary colours stay at normal white (203 nits) and only highlights, glows and sparks go above it, up to 1,000 nits. So HDR adds real sparkle and does not turn the whole picture bright. It comes from the original render, not from stretching an SDR video.

- Get HDR punch from `spec` in a look and `glow` in `mat(color, { glow: 3 })`. Keep bright areas small.
- Judge HDR only on an HDR screen. Other screens, and many players, will show it pale or wrong.
- **Always upload-test HDR privately.** Sources disagree on how consistently Instagram supports it. If it looks wrong, use the SDR file. Turn on "Upload at highest quality" in Instagram.
- Upload 1080×1920 for Reels. For a 4K master elsewhere: `--w 2160 --h 3840 --ss 1`, on a GPU.
- 60 fps suits smooth object motion. 30 is fine for quieter pieces and halves the render time.

### Optional: export on the user's computer

If this environment is too weak for the size the user wants, run `node render.mjs page` and also give them `out/player.html`. It opens in a current Chrome or Edge, plays the film, and its **Export MP4** button records every frame, not the live playback, at 720p to 4K with the sound. It uses the user's graphics card and gives an SDR file. HDR still needs `render.mjs video --hdr`, which they can run from the project with `--gpu`. Large sizes need plenty of memory; if 4K stops, use 1440p.

---

## 12. Tools worth knowing

The included kit is three.js + headless Chromium + ffmpeg. Switch when another tool suits the idea better:

| Tool | Use it when |
|---|---|
| [three.js](https://threejs.org) | 3D in code, any look; what this kit uses |
| Canvas 2D / SVG | flat, hand-drawn, typographic or map films |
| [Remotion](https://www.remotion.dev) | React projects, data-driven batches. Check its company licence |
| [Motion Canvas](https://motioncanvas.io) | clean 2D diagrams and code explainers |
| [Manim](https://www.manim.community) | maths |
| [Blender](https://www.blender.org) with Python | realistic light, fluid, cloth, hair, or complex models |
| [GSAP](https://gsap.com) | browser timelines; drive it with `timeline.seek(t)` to keep frames exact |
| [Rapier](https://rapier.rs) | real physics; simulate first, store the result, then read it by time |
| [Kokoro](https://github.com/hexgrad/kokoro) | open voice model |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | word times from any recording |

Projects studied for this skill, good for more ideas:

- [toon-studio](https://github.com/arpityadav-bst/toon-studio): Remotion + three.js toon Shorts; parts arrive on the word that names them
- [cel-story](https://github.com/haiderfarooq3/cel-story): three-band cel shading, voice as the clock, automatic text and repeat-frame checks
- [javascript-animation-skills](https://github.com/iart-ai/javascript-animation-skills): 2D canvas films, storyboard stored as data
- [cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles): hundreds of rendering styles; "test the hardest beat first"
- [Explainer skill comparison](https://getkeyframes.com/blogs/guides/claude-explainer-video-skills): a graded list of about 30

**With agents that cannot watch video,** `sheet` images are your eyes: 2 frames per second for story, 12 for motion.

---

## 13. Problems and fixes

| You see | Cause and fix |
|---|---|
| Whole picture blurred | Focus is off the hero. `look` must sit on it, or set `focus` in the shot; lower `dof` |
| Washed-out colours | Tone mapping is on, or light adds up to more than 1. Lower `gain` |
| Outline missing between two parts | Same depth and same direction. Add a small step or gap, or a darker seam |
| Dirty lines all over a surface | Mesh too dense or bumpy. Use smooth normals or `noInk` |
| Dashed or flickering edges | Two surfaces nearly touch. Move them apart |
| Blocky or missing shadows | Shadow box is too big or too small. Set `lightAt(x, y, z, size)` around the action |
| Objects blur strangely against the sky | They are `noInk` or transparent, so they have no depth. Make them solid |
| Person or animal looks lifeless | No `t` passed to `pose`, eyes looking at nothing, or no reaction. See "Acting" |
| Feet slide | `walk` was driven by time. Use distance ÷ stride |
| Grass grows through an object | Add its circle to `avoid` |
| Background fights the subject | Lower background contrast, raise `dof`, or remove props |
| Motion looks cheap | No wind-up, no settle, constant speed, everything starting together |
| Motion judders | Something uses state from an earlier frame, or times rounded to frames. Use only `t` |
| Label or action is late | You typed seconds. Use `at('word')` |
| `No spoken word …` | Spelling differs from `script.txt`, or that word is not said that many times |
| Everything looks the same as last time | You began from an example. Begin from the six choices |
| Render crashes or stalls | Not enough memory. Use `--lowmem`, `--jobs 1`, `--ss 1`, or a smaller size, then run again to continue |
| `Cannot start Chromium` | Run `npx playwright install chromium`, or set `CHROME=/path/to/chrome` |
| Long render slows down and dies | Some tool is keeping every frame in memory. This kit starts a fresh browser per chunk and never sends frames through Playwright, so keep it that way if you rewrite the renderer |
| `--gpu` fails | Leave it out. Software rendering is slower but works |

---

## 14. Worked example: the ballpoint pen reel

A real reel, studied frame by frame, to show how the ideas above work together. **Learn the reasons. Do not copy its script, drawings or world.**

- **Source:** "Why is there a hole in your pen cap?" by The World Decoded (@decodedtheworld), `instagram.com/p/DhQA3-iol7m`
- **File:** 150.7 s, 1080×1920, 60 fps, SDR, about −14.3 LUFS, 484 spoken words (3.2 per second)
- **Shape:** problem chain. It hides a tiny mystery, the hole in the cap, until about 80 % of the runtime

### Why it holds attention

1. It opens mid-action, with "you" and a stick in ink. The first failure comes at 3.4 s.
2. About 15 problems, each caused by the previous fix. There is always one unanswered question.
3. You **invent** the pen, so you feel clever each time a part gets its name.
4. It has no visible cuts. One camera travels through one world, and nobody is given a natural place to leave.
5. The picture lands on the word that names it.
6. The world remembers: loops, blots, dashes and bite marks stay until the page turns.
7. The most surprising and human fact (the hole can save a life) comes late and is shown quietly.
8. The first object returns in the last scene beside the finished one.

### Look

- 3D toon: thin dark outlines, two or three soft shade bands, white oval highlights, long beige shadows, blurred background. No bloom, grain or vignette.
- World: open spiral notebook on cream tiles; behind it a bright lawn, bushes, layered pines, blue sky. The pen stands like a building.
- Palette: paper `#fdffe9`, desk `#f9f3dd`, shadow on paper `#d2cbbb`, lawn `#59cb2b–#80e63a`, pines `#268833`, ink `#2a64f6` (shade `#1e48b2`, thick `#1c338d`), jar `#80d8f0`, yellow `#f3d421`, orange `#f39f18`, barrel `#ce523d`, cover `#ef5241`, cap `#387af5`, grease `#fcf48f`, sky `#baeaf7`.
- Role of colour: blue is always ink. Yellow is air or metal. Red is the shell and warnings.
- The pen is a **half cut-away for almost the whole film**, so the ink level, ball and grease are always visible. The ball is half blue with specks, so its spin can be seen.

### Beat by beat

| Time | The story step | What you see | Label |
|---|---|---|---|
| 0–7 | Stick in ink; the line dies after two letters | Splash on "dip"; "de" is written and fades; push in on the dry point | |
| 8–13 | Store ink in a tube | Tube fills, flies over, drops onto the stick; one long swoosh | |
| 14–18 | Runny ink blots the page | Drops swell, neck, fall; the puddle eats the letters | |
| 19–23 | Mix in oil to thicken it | Red can pours gold into blue; the hanging bead is pulled back up | |
| 23–27 | Now nothing comes out | Hard scribbling, only pale dents | |
| 27–37 | Swap the tip for a spinning ball | Old tip pops off; ball snaps in; ink wraps round as it turns; clean line | |
| 38–41 | The name is earned | Two words shrink to dots, then join | BALL + POINT → BALLPOINT |
| 41–45 | The ball falls out on a curve | It hops out and rolls to camera, leaving dashes | |
| 46–52 | Hold it in a metal cup | Ball hops in, rim folds over, cup flips onto the pen | THE POINT |
| 52–57 | The gap is thinner than a hair | Shell slides open; a hair stands beside it like a tree trunk; beads pass, a drop does not | |
| 57–63 | Friction wears steel down | Sparks, chips, torn paper | |
| **64** | **Page turns over the camera** | Clean set | |
| 64–70 | Make the ball from carbide | Drill bores stone; star glint; loops race over the page | TUNGSTEN CARBIDE, ALMOST 2 MILES |
| 71–78 | Falling ink leaves a vacuum | Plug seals the top; red arrows pull up; the line skips | VACUUM |
| 78–82 | Open the back | Plug flies off; yellow air arrows push down | THE VENT |
| 83–86 | Now it leaks and dries | Pen tips over; puddle darkens and cracks | |
| 87–94 | Seal it with grease that moves | Yellow capsule rides on the ink | THE FOLLOWER |
| 95–100 | Gravity does the work | Giant red arrows fall; pen swings upside down against a paper ceiling and dies | GRAVITY |
| 101–105 | The tube is too thin | It bends like rubber, then rolls off the desk | |
| 106–111 | A six-sided shell | Slides on from above, one full turn, falls flat and stays | 6 SIDES, THE BARREL |
| 112–118 | A bare point stains shirts | A shirt pocket slides in; the stain grows; the cap snaps on | |
| 119–125 | Children swallow caps | Slow push on the cap; wind-up teeth chew it; it sticks in a pink cut-away throat | |
| 125–132 | **A hole lets air through** | A disc pops out of the top; the same arrows now pass; quiet push into the hole | THE HOLE |
| **133** | **Second page turn** | Clean set | |
| 133–142 | Everything together | Travel down inside the pen: air, grease, ink, ball, then a name is written | |
| 143–151 | First and last side by side | Ink jar, cap and pen together; confetti; still composition | #1 IN THE WORLD, BALLPOINT PEN |

### Its details, and what you could do instead

| It does this | The principle | Same principle, other ideas |
|---|---|---|
| Notebook page wipes the frame | A reset that belongs to the world | Volcano: ash cloud. Sushi: a chef's cloth. Sleep: an eyelid |
| Giant hair beside a tiny gap | Show scale with a familiar thing | Chip: a grain of salt. Black hole: a city |
| Wind-up teeth for chewing | Turn a dark fact into a toy | Virus: burr stuck to a jumper. Debt: snowball with eyes |
| Shirt hangs in the landscape | Bring the place to the hero, not the hero to the place | A kitchen folds out of a suitcase |
| Two words merge into the name | The label tells the story | "BREAK" + "FAST" slide together |
| Same arrows blocked, then passing | Prove the fix by repeating the failed test | Same wave hits the new bridge |

**Captions:** white rounded sans, about 18 % from the top. Words blur in as they are spoken, the current one bold; a chosen key word gets a navy box with a blue border and two small round handles, like a selection in a design app. Labels: fat capitals, slight tilt, thick dark outline, a springy pop.

**Sound:** one low, brisk voice in the second person, small foley on every contact, and near silence between lines. No music bed is evident.

**Its weak points, which you should beat:** a heavy grey smudge behind captions on bright sky; the cap cuts through the toy gums at about 121 s; captions lose contrast where they cross the pen.

### Same method, very different films

- *"Why do cats always land on their feet?"* Countdown to disaster. One second stretched to forty. `night` look, moonlit rooftop, camera falling with the cat, body shown as two linked barrels.
- *"How does UPI move money in two seconds?"* Journey. A coin with a backpack runs through a papercut city of banks, each gate asking for a different stamp.
- *"What if the Moon vanished?"* What if. `riso` print look, hard cuts, tides drawn as repeating patterns that go wrong one by one.
- *"Our new water bottle"* Reverse. `studio` look, the bottle comes apart in the air, and the ending is the one seal nobody notices.

---

## 15. The code

Unpack with the script in section 2. Do not retype it. `film.js` is a small demo, and `example_hen.js` (rich 3D) and `example_wire.js` (2.5D comic with hosts) are short scenes to study: try `node render.mjs stills .9 2.4 --film example_hen.js`. **Replace `film.js`** for a real film and keep only its shape:

```js
export default { look: 'clay', build({ stage, at, words, width, height }) {
  // build objects once: stage.scene.add(...), stage.mat('#hex', { glow, opacity, spec })
  return {
    duration: 42,
    camera: t => cameraAt(t, shots),        // or return { pos, look, fov, focus, fade } yourself
    caption: { boxWords: ['moon'] },        // see C in overlay.js for all settings
    stickers: [{ text: 'NO TIDES', t: at('tides'), out: at('tides') + 1.4, color: '#ffd23c', x: .5, y: .77 }],
    paint(g, t, { w, h, words }) {},        // optional 2D drawing under the captions, such as hosts
    cues: [{ t: at('gone'), s: 'whoosh', v: .7, p: 1, x: 0 }],
    update(t) { /* set EVERYTHING from t, including visible */ },
  };
} };
```

`look` can be a name from `LOOKS` or your own object: `{ ...LOOKS.inkToon, bg: ['#123', '#456'], keyDir: [3, 8, 2] }`. Split large films into one file per scene. For long films, hide (`visible = false`) everything that is not in the current scene.

### `package.json`

Dependencies.

```json file=package.json
{"name":"film","private":true,"type":"module","dependencies":{"@fontsource-variable/figtree":"^5.0.0","esbuild":"^0.25.0","mediabunny":"^1.66.8","mediabunny": "^1.66.0", "playwright":"^1.55.0","three":"^0.188.0"}}
```

### `script.txt`

Demo script, one spoken line per row.

```text file=script.txt
Honey almost never goes bad.
And it's not because it's clean.
It's because it's thirsty.
A germ lands in it, and honey drinks it dry.
So keep the lid on.
Leave it open, and it drinks the air instead.
```

### `voice.py`

Voice and word times.

```python file=voice.py
"""python voice.py            read script.txt (one spoken line per row) -> audio/voice.wav + audio/words.json
   python voice.py my.wav     use your own recording; script.txt fixes the spelling
   VOICE=en-US-AndrewNeural RATE=+8% GAP=0.18 are optional environment settings"""
import asyncio, difflib, json, os, re, subprocess, sys
import numpy as np
from scipy.io import wavfile
SR, FF = 48000, os.environ.get("FFMPEG", "ffmpeg")
GAP = float(os.environ.get("GAP", "0.18"))
lines = [l.strip() for l in open("script.txt", encoding="utf8") if l.strip() and not l.startswith("#")]
os.makedirs("audio", exist_ok=True)

def load(path):
    raw = subprocess.run([FF, "-v", "error", "-i", path, "-ac", "1", "-ar", str(SR), "-f", "f32le", "-"], capture_output=True, check=True).stdout
    return np.frombuffer(raw, np.float32).copy()

def whisper(x):  # word times from any audio
    from faster_whisper import WhisperModel
    y = x[: len(x) // 3 * 3].reshape(-1, 3).mean(1)
    segs, _ = WhisperModel("small.en", compute_type="int8").transcribe(y, word_timestamps=True)
    return [(w.word.strip(), w.start, w.end) for s in segs for w in s.words]

norm = lambda s: re.sub(r"[^a-z0-9]", "", s.lower())
def align(script, heard):  # keep the script's spelling, take the times from what was heard
    out = [None] * len(script)
    for a, b, n in difflib.SequenceMatcher(None, [norm(w) for w in script], [norm(h[0]) for h in heard], False).get_matching_blocks():
        for i in range(n): out[a + i] = [heard[b + i][1], heard[b + i][2]]
    i = 0
    while i < len(out):  # spread the few unmatched words between their neighbours
        if out[i]: i += 1; continue
        j = i
        while j < len(out) and not out[j]: j += 1
        s = out[i - 1][1] if i else 0.0
        e = out[j][0] if j < len(out) else (heard[-1][2] if heard else s + .3 * (j - i))
        for k in range(i, j): out[k] = [s + (e - s) * (k - i) / (j - i), s + (e - s) * (k - i + 1) / (j - i)]
        i = j
    return [{"w": w, "s": round(float(t[0]), 3), "e": round(float(t[1]), 3)} for w, t in zip(script, out)]

async def edge(text, path):
    import edge_tts
    c, got = edge_tts.Communicate(text, os.environ.get("VOICE", "en-US-AndrewNeural"), rate=os.environ.get("RATE", "+6%"), boundary="WordBoundary"), []
    with open(path, "wb") as f:
        async for m in c.stream():
            if m["type"] == "audio": f.write(m["data"])
            elif m["type"] == "WordBoundary": got.append((m["text"], m["offset"] / 1e7, (m["offset"] + m["duration"]) / 1e7))
    return got

if len(sys.argv) > 1:
    voice = load(sys.argv[1]); words = align(" ".join(lines).split(), whisper(voice))
else:
    voice, words, t = [np.zeros(int(.05 * SR), np.float32)], [], .05
    for i, l in enumerate(lines):
        p = f"audio/line_{i:02d}.mp3"; heard = asyncio.run(edge(l, p)); x = load(p)
        loud = np.where(np.abs(x) > .01)[0]; a = max(0, loud[0] - int(.02 * SR)); b = min(len(x), loud[-1] + int(.06 * SR)); x = x[a:b]
        for w in align(l.split(), [(h, max(0, s - a / SR), e - a / SR) for h, s, e in heard]):
            words.append({"w": w["w"], "s": round(w["s"] + t, 3), "e": round(w["e"] + t, 3)})
        x[:240] *= np.linspace(0, 1, 240); x[-480:] *= np.linspace(1, 0, 480)
        voice += [x, np.zeros(int(GAP * SR), np.float32)]; t += len(x) / SR + int(GAP * SR) / SR
    voice = np.concatenate(voice)
wavfile.write("audio/voice.wav", SR, (np.clip(voice, -1, 1) * 32767).astype(np.int16))
json.dump(words, open("audio/words.json", "w"), indent=0)
print(f"{len(words)} words, {len(voice) / SR:.2f} s")
for w in words: print(f"{w['s']:7.2f}  {w['w']}")
```

### `sound.py`

Sound effects, mix and loudness.

```python file=sound.py
"""python sound.py   audio/voice.wav + audio/cues.json -> audio/mix.wav at -14 LUFS.
   A cue is {"t": seconds, "s": "pop", "v": 0.8, "p": 1.0, "x": -0.3}: v volume, p pitch, x left/right.
   To use recorded sounds, put name.wav in audio/sfx/ and it replaces the synth of that name. Optional: audio/music.wav"""
import json, os, subprocess
import numpy as np
from scipy.io import wavfile
from scipy.signal import butter, sosfilt
SR, FF = 48000, os.environ.get("FFMPEG", "ffmpeg")
T = lambda d: np.arange(int(d * SR)) / SR
def noise(d, lo, hi, seed=1):
    return sosfilt(butter(2, [lo, hi], "band", fs=SR, output="sos"), np.random.default_rng(seed).standard_normal(int(d * SR)))
def tone(f, d, k): t = T(d); return np.sin(2 * np.pi * np.cumsum(f(t) if callable(f) else np.full(len(t), f)) / SR) * np.exp(-k * t)
def pad(*xs): n = max(map(len, xs)); return sum(np.pad(x, (0, n - len(x))) for x in xs)
def late(x, s): return np.concatenate([np.zeros(int(s * SR)), x])
def bell(x, a=.35): u = np.linspace(0, 1, len(x)); return x * np.where(u < a, (u / a) ** 2, ((1 - u) / (1 - a)) ** 1.5)
S = {  # p = pitch
 "pop":    lambda p: pad(tone(lambda t: p * (300 + 900 * np.exp(-t * 60)), .14, 34), .25 * noise(.02, 1500, 9000)),
 "tick":   lambda p: pad(tone(2300 * p, .04, 130), .3 * noise(.012, 3000, 12000)),
 "click":  lambda p: pad(tone(1500 * p, .05, 110), .5 * noise(.018, 2000, 9000), late(tone(1100 * p, .05, 110), .035)),
 "snap":   lambda p: pad(1.2 * noise(.03, 900, 9000), tone(420 * p, .09, 50), late(noise(.02, 2500, 11000), .02)),
 "thud":   lambda p: pad(1.3 * tone(lambda t: p * (70 + 110 * np.exp(-t * 40)), .28, 17), .35 * noise(.05, 150, 1400)),
 "clunk":  lambda p: pad(tone(210 * p, .16, 28), .6 * tone(530 * p, .1, 45), .4 * noise(.03, 500, 4000)),
 "whoosh": lambda p: bell(noise(.42, 350 * p, 2600 * p)),
 "swish":  lambda p: bell(noise(.2, 1200 * p, 7000 * p), .3),
 "paper":  lambda p: bell(noise(.5, 1800, 9500), .5) * (1 + .7 * np.sign(np.sin(2 * np.pi * 31 * T(.5)))) * .6,
 "drip":   lambda p: tone(lambda t: p * (520 + 1500 * np.clip(t / .07, 0, 1) ** 2), .1, 30),
 "splat":  lambda p: pad(noise(.13, 250, 3200) * np.exp(-T(.13) * 30), .8 * tone(lambda t: p * (240 - 700 * t), .13, 26), late(.4 * S["drip"](1.3 * p), .06)),
 "pour":   lambda p: bell(noise(.9, 260 * p, 1300 * p), .15) * (1 + .5 * np.sin(2 * np.pi * (9 * T(.9) + 2 * np.sin(5 * T(.9))))),
 "scratch":lambda p: bell(noise(.25, 2200 * p, 8000), .3) * (.6 + .4 * np.sin(2 * np.pi * 27 * T(.25))),
 "roll":   lambda p: bell(noise(.7, 120, 900 * p), .3) * (.6 + .4 * np.sin(2 * np.pi * 17 * T(.7))),
 "squeak": lambda p: bell(np.sin(2 * np.pi * np.cumsum(p * (700 + 500 * np.sin(np.pi * T(.18) / .18))) / SR), .4) * .5,
 "chime":  lambda p: pad(*[late(.5 * tone(f * p, .9, 5.5), i * .06) for i, f in enumerate([1046.5, 1318.5, 1568, 2093])]),
 "riser":  lambda p: noise(.8, 500, 6000) * np.linspace(0, 1, int(.8 * SR)) ** 3,
 "boom":   lambda p: pad(1.5 * tone(lambda t: p * (38 + 60 * np.exp(-t * 12)), .9, 5), .2 * noise(.1, 80, 700)),
}
rd = lambda p: (lambda r, x: x.astype(np.float32) / (32768 if x.dtype == np.int16 else 1))(*wavfile.read(p))
def db(x): return 20 * np.log10(np.sqrt((x ** 2).mean()) + 1e-9)
voice = rd("audio/voice.wav"); cues = json.load(open("audio/cues.json"))
n = max(len(voice), int((max([c["t"] for c in cues], default=0) + 1.5) * SR)); out = np.zeros((n, 2)); used = {}
speech = voice[np.abs(voice) > .02]; vg = 10 ** ((-20 - db(speech)) / 20) if len(speech) else 1
out[: len(voice)] += (voice * vg)[:, None]
for c in cues:
    k = c["s"]; f = f"audio/sfx/{k}.wav"; used[k] = used.get(k, 0) + 1
    p = c.get("p", 1) * (1 + .07 * np.sin(used[k] * 2.4)); x = rd(f) if os.path.exists(f) else S[k](p); x = x.mean(1) if x.ndim > 1 else x
    x = x / (np.abs(x).max() + 1e-9) * .2 * c.get("v", .8); i = int(max(0, c["t"]) * SR); x = x[: n - i]; a = (c.get("x", 0) + 1) * np.pi / 4
    out[i: i + len(x)] += x[:, None] * np.array([np.cos(a), np.sin(a)]) * 1.414
if os.path.exists("audio/music.wav"):  # music sits 18 dB under the voice and dips further while someone speaks
    m = rd("audio/music.wav"); m = m if m.ndim > 1 else np.stack([m, m], 1); m = np.resize(m, (n, 2)); m *= 10 ** ((-36 - db(m)) / 20)
    env = np.convolve(np.pad(np.abs(voice), (0, n - len(voice))), np.ones(9600) / 9600, "same"); out += m * (1 - .5 * np.clip(env / .03, 0, 1))[:, None]
wavfile.write("audio/raw.wav", SR, out.astype(np.float32))
f = "loudnorm=I=-14:TP=-1.5:LRA=7"  # two passes: measure, then one clean linear gain where possible
r = subprocess.run([FF, "-hide_banner", "-i", "audio/raw.wav", "-af", f + ":print_format=json", "-f", "null", "-"], capture_output=True, text=True).stderr
j = json.loads(r[r.rindex("{"): r.rindex("}") + 1])
f += f":measured_I={j['input_i']}:measured_TP={j['input_tp']}:measured_LRA={j['input_lra']}:measured_thresh={j['input_thresh']}:offset={j['target_offset']}:linear=true"
subprocess.run([FF, "-v", "error", "-y", "-i", "audio/raw.wav", "-af", f, "-ar", str(SR), "-c:a", "pcm_s16le", "audio/mix.wav"], check=True)
print("audio/mix.wav", len(cues), "sounds,", round(n / SR, 2), "s")
```

### `render.mjs`

Stills, sheets, checks and video.

```js file=render.mjs
// node render.mjs stills 1.2 3 5.5     full-quality PNGs + out/stills.png sheet
// node render.mjs sheet 2              contact sheets, 2 frames per second (add --from 4 --to 6)
// node render.mjs check                same frame twice, frozen stretches, jumps, text problems
// node render.mjs video --fps 60       out/film.mp4 (resumes if stopped). --hdr gives out/film_hdr.mp4
// node render.mjs page                 out/player.html: one file that plays and exports the film in a browser (optional)
// options: --w 1080 --h 1920 --ss 2 --look clay --blur 4 --jobs 2 --from 0 --to 9 --crf 15 --lowmem --gpu --serve
import { chromium } from 'playwright'; import esbuild from 'esbuild'; import http from 'http'; import fs from 'fs'; import { spawn, spawnSync } from 'child_process'; import crypto from 'crypto'; import path from 'path'; import os from 'os'; import v8 from 'v8'; import vm from 'vm';
const [cmd = 'check', ...rest] = process.argv.slice(2), o = {}, pos = [];
for (let i = 0; i < rest.length; i++) if (rest[i].startsWith('--')) o[rest[i].slice(2)] = rest[i + 1] && !rest[i + 1].startsWith('--') ? rest[++i] : '1'; else pos.push(rest[i]);
const small = cmd === 'sheet' || cmd === 'check', W = +(o.w || (small ? 360 : 1080)), H = +(o.h || (small ? 640 : 1920)), ss = +(o.ss || 2), fps = +(o.fps || 60), hdr = !!o.hdr, FF = process.env.FFMPEG || 'ffmpeg';
fs.mkdirSync('out', { recursive: true });
await esbuild.build({ entryPoints: ['main.js'], bundle: true, format: 'esm', alias: { 'the-film': path.resolve(o.film || 'film.js') }, outfile: 'out/app/main.js', loader: { '.woff2': 'dataurl' }, logLevel: 'error' });
await esbuild.stop();
if (cmd === 'page') { const js = fs.readFileSync('out/app/main.js', 'utf8').replace(/<\/script/g, '<\\/script'), css = fs.existsSync('out/app/main.css') ? fs.readFileSync('out/app/main.css', 'utf8') : '', au = fs.existsSync('audio/mix.wav') && !o.mute ? `window.AUDIO='data:audio/wav;base64,${fs.readFileSync('audio/mix.wav').toString('base64')}'` : '';
  fs.writeFileSync('out/player.html', `<!doctype html><meta charset=utf8><meta name=viewport content="width=device-width"><title>Film</title><style>${css}</style><body><script>${au}</script><script type=module>${js}</script>`); console.log('out/player.html', (fs.statSync('out/player.html').size / 1e6).toFixed(1) + ' MB'); process.exit(0); }
const pages_ = new Map(), srv = http.createServer((rq, rs) => {
  if (rq.method === 'POST') { const b = []; rq.on('data', d => b.push(d)); rq.on('end', () => { rs.end(); const [, kind, k] = rq.url.split('/'), p = pages_.get(k), d = Buffer.concat(b); if (!p) return; if (kind === 'frame') p.got(d); else if (kind === 'hello') p.ready(JSON.parse(d)); else if (kind === 'lost') p.lost(); else { console.error('PAGE', String(d).slice(0, 600)); if (kind === 'fail') { browsers.forEach(q => q.kill()); process.exit(1); } } }); return; }
  if (rq.url.startsWith('/next/')) { const p = pages_.get(rq.url.slice(6)), go = () => { p.idle = null; rs.end(JSON.stringify(p.jobs.shift())); }; if (!p) return rs.end('null'); if (p.jobs.length) go(); else p.idle = go; return; }
  const p = rq.url.split('?')[0]; if (p === '/') { rs.setHeader('content-type', 'text/html'); return rs.end('<!doctype html><link rel=stylesheet href=/main.css><body style="margin:0;background:#222"><script>{const k=new URLSearchParams(location.search).get("render");if(k){const p=(a,m)=>fetch("/"+a+"/"+k,{method:"POST",body:String(m)});addEventListener("error",e=>p("fail",e.error&&e.error.stack||e.message));addEventListener("unhandledrejection",e=>p("fail",e.reason&&e.reason.stack||e.reason));const c=console.error;console.error=(...a)=>{p("log",a.join(" "));c(...a);};}}</script><script type=module src=/main.js></script>'); }
  const f = p.startsWith('/audio/') ? '.' + p : 'out/app' + p; if (p.includes('..') || !fs.existsSync(f)) { rs.statusCode = 404; return rs.end(); }
  rs.setHeader('content-type', f.endsWith('.js') ? 'text/javascript' : f.endsWith('.css') ? 'text/css' : 'audio/wav'); fs.createReadStream(f).pipe(rs); }).listen(o.serve ? 8080 : 0, o.serve ? '0.0.0.0' : '127.0.0.1');
await new Promise(r => srv.once('listening', r)); const port = srv.address().port;
if (o.serve) { console.log('preview on http://localhost:' + port); await new Promise(() => {}); }
const args = o.gpu ? ['--ignore-gpu-blocklist', '--enable-gpu', ...(process.platform === 'darwin' ? ['--use-angle=metal'] : process.platform === 'win32' ? ['--use-angle=d3d11'] : ['--use-angle=vulkan', '--enable-features=Vulkan'])]
  : ['--use-angle=swiftshader', '--enable-unsafe-swiftshader', '--ignore-gpu-blocklist'];
v8.setFlagsFromString('--expose_gc'); globalThis.gc = vm.runInNewContext('gc'); const browsers = []; let nid = 0;
// Chromium runs on its own and the page asks for its jobs. (Driving it through Playwright keeps a copy of every frame in memory and crashes long or large renders.)
async function open() { const k = String(nid++), dir = fs.mkdtempSync(path.join(os.tmpdir(), 'film-')), p = { jobs: [], idle: null }; pages_.set(k, p); const ready = new Promise((ok, no) => { p.ready = ok; p.fail = no; });
  const url = `http://127.0.0.1:${port}/?render=${k}&w=${W}&h=${H}&ss=${ss}&hdr=${hdr ? 1 : 0}${o.look ? '&look=' + o.look : ''}${o.q ? '&' + o.q : ''}`;
  const c = spawn(process.env.CHROME || chromium.executablePath(), ['--headless=new', '--no-sandbox', '--no-first-run', '--disable-dev-shm-usage', '--disable-extensions', '--disable-background-networking', '--disable-background-timer-throttling', '--disable-renderer-backgrounding', '--hide-scrollbars', '--mute-audio', '--user-data-dir=' + dir, ...args, url], { stdio: 'ignore', detached: process.platform !== 'win32' });
  p.kill = () => { if (p.dead) return; p.dead = true; pages_.delete(k); try { process.platform === 'win32' ? spawnSync('taskkill', ['/pid', String(c.pid), '/t', '/f']) : process.kill(-c.pid, 'SIGKILL'); } catch {} try { fs.rmSync(dir, { recursive: true, force: true, maxRetries: 5, retryDelay: 100 }); } catch {} };
  const die = m => { if (p.dead) return; console.error(m); browsers.forEach(q => q.kill()); process.exit(1); }; c.on('error', e => die('Cannot start Chromium: ' + e.message)); c.on('exit', () => die('Chromium stopped. Usually not enough memory: try --ss 1 or a smaller size, then run again to continue.')); browsers.push(p);
  const timer = setTimeout(() => die('The page did not start within 3 minutes.'), 180000); p.info = await ready; clearTimeout(timer);
  p.grab = (t, sub = 1) => new Promise(r => { p.got = r; p.jobs.push({ t, sub, dt: .5 / fps }); p.idle?.(); });
  p.lost = () => die('The graphics context was lost. Use --ss 1 or a smaller size, then run again to continue.'); return p; }
const raw = hdr ? 'rgb48le' : 'rgba', png = (buf, file) => { const r = spawnSync(FF, ['-v', 'error', '-y', '-f', 'rawvideo', '-pix_fmt', raw, '-s', `${W}x${H}`, '-i', '-', '-vf', 'vflip', '-frames:v', '1', file], { input: buf, maxBuffer: 1e9 }); if (r.status) throw new Error(String(r.stderr)); };
for (const g of ['SIGINT', 'SIGTERM']) process.on(g, () => { browsers.forEach(q => q.kill()); process.exit(1); });
const page = await open(), info = page.info; fs.writeFileSync('audio/cues.json', JSON.stringify(info.cues, null, 1));
const from = +(o.from || 0), to = Math.min(+(o.to || info.duration), info.duration);
if (cmd === 'stills') { const n = pos.length; for (let i = 0; i < n; i++) png(await page.grab(+pos[i]), `out/s_${i}.png`);
  spawnSync(FF, ['-v', 'error', '-y', '-i', 'out/s_%d.png', '-vf', `scale=480:-2,tile=${Math.min(n, 4)}x${Math.ceil(n / 4)}:padding=6`, '-frames:v', '1', 'out/stills.png']); console.log('out/stills.png and out/s_N.png');
} else if (cmd === 'sheet') { const rate = +(pos[0] || 2), T = []; for (let t = from; t < to - 1e-6; t += 1 / rate) T.push(t); fs.rmSync('out/sheet', { recursive: true, force: true }); fs.mkdirSync('out/sheet', { recursive: true });
  for (let i = 0; i < T.length; i++) png(await page.grab(T[i]), `out/sheet/${String(i).padStart(4, '0')}.png`);
  spawnSync(FF, ['-v', 'error', '-y', '-i', 'out/sheet/%04d.png', '-vf', 'scale=240:-2,tile=8x3:padding=4', 'out/sheet_%02d.png']); console.log(`out/sheet_NN.png: ${T.length} frames, 24 per sheet, row by row, ${(1 / rate).toFixed(3)} s apart from ${from}s`);
} else if (cmd === 'check') { const bad = [...info.report], hash = b => crypto.createHash('md5').update(b).digest('hex');
  for (const u of [.13, .5, .87]) { const t = u * to, a = hash(await page.grab(t)); await page.grab(0); await page.grab(to * .7); if (hash(await page.grab(t)) !== a) bad.push(`not deterministic at ${t.toFixed(2)}s`); }
  let prev, still = 0; const step = 1 / 10; for (let t = from; t < to; t += step) { const b = await page.grab(t); if (prev) { let d = 0, n = 0, dark = 0; for (let i = 0; i < b.length; i += 68) { d += Math.abs(b[i] - prev[i]); dark += b[i]; n++; } d /= n;
      if (dark / n < 3) bad.push(`black frame at ${t.toFixed(1)}s`); still = d < .25 ? still + step : 0; if (Math.abs(still - .8) < step / 2) bad.push(`almost frozen for .8 s before ${t.toFixed(1)}s`); if (d > 40) bad.push(`big jump at ${t.toFixed(1)}s (fine if it is a planned cut or wipe)`); } prev = b; }
  console.log(bad.length ? bad.join('\n') : 'all checks passed');
} else if (cmd === 'video') { const base = (hdr ? 'film_hdr' : 'film'), dir = `out/${base}_${W}_${fps}${o.look ? '_' + o.look : ''}`, code = crypto.createHash('md5').update(fs.readFileSync('out/app/main.js')).update(JSON.stringify([ss, o.blur, o.crf, from, to])).digest('hex');
  if (!fs.existsSync(dir + '/key') || fs.readFileSync(dir + '/key', 'utf8') !== code) { fs.rmSync(dir, { recursive: true, force: true }); fs.mkdirSync(dir, { recursive: true }); fs.writeFileSync(dir + '/key', code); }
  const total = Math.round((to - from) * fps), size = o.lowmem || W * H > 1e6 ? 30 : fps * 2, jobs = []; for (let i = 0; i < total; i += size) jobs.push([i, Math.min(total, i + size)]);
  const enc = hdr ? ['-vf', 'vflip,scale=out_color_matrix=bt2020nc:out_range=tv,format=yuv420p10le', '-c:v', 'libx265', '-preset', 'medium', '-crf', o.crf || '16', '-tag:v', 'hvc1', '-x265-params', `log-level=error${o.lowmem ? ':pools=1:frame-threads=1:rc-lookahead=10:bframes=2:ref=2' : ''}:colorprim=bt2020:transfer=arib-std-b67:colormatrix=bt2020nc:range=limited:keyint=${fps / 2}:min-keyint=${fps / 2}:open-gop=0`, '-color_primaries', 'bt2020', '-color_trc', 'arib-std-b67', '-colorspace', 'bt2020nc']
    : ['-vf', 'vflip,scale=out_color_matrix=bt709:out_range=tv,format=yuv420p', '-c:v', 'libx264', '-preset', o.lowmem ? 'medium' : 'slow', ...(o.lowmem ? ['-threads', '1', '-x264-params', 'rc-lookahead=10:sync-lookahead=0'] : []), '-profile:v', 'high', '-crf', o.crf || '15', '-maxrate', '25M', '-bufsize', '50M', '-g', String(fps / 2), '-flags', '+cgop', '-color_primaries', 'bt709', '-color_trc', 'bt709', '-colorspace', 'bt709'];
  const t0 = Date.now(); let done = 0; const next = () => jobs.shift();
  const work = async p => { let used = 0; for (let j; (j = next());) { const f = `${dir}/${String(j[0]).padStart(6, '0')}.mp4`; if (fs.existsSync(f)) continue;
      if (used++) { p.kill(); globalThis.gc?.(); p = await open(); } // a fresh browser per chunk keeps memory flat
      const ff = spawn(FF, ['-v', 'error', '-y', '-f', 'rawvideo', '-pix_fmt', raw, '-s', `${W}x${H}`, '-r', String(fps), '-i', '-', ...enc, '-an', f + '.part.mp4'], { stdio: ['pipe', 'inherit', 'inherit'] }), end = new Promise((ok, no) => ff.on('close', c => c ? no(new Error('ffmpeg ' + c)) : ok()));
      for (let i = j[0]; i < j[1]; i++) { const b = await p.grab(from + i / fps, +(o.blur || 1)); if (!ff.stdin.write(b)) await new Promise(r => ff.stdin.once('drain', r)); if (++done % fps === 0) console.log(`${done} frames, ${((Date.now() - t0) / done / 1000).toFixed(2)} s each`); }
      ff.stdin.end(); await end; fs.renameSync(f + '.part.mp4', f); } };
  const pages = [page]; for (let i = 1; i < +(o.jobs || 1); i++) pages.push(await open()); await Promise.all(pages.map(work));
  const parts = fs.readdirSync(dir).filter(f => /^\d+\.mp4$/.test(f)).sort(); fs.writeFileSync(dir + '/list.txt', parts.map(f => `file '${f}'`).join('\n'));
  const mix = fs.existsSync('audio/mix.wav'), out = `out/${base}.mp4`;
  const r = spawnSync(FF, ['-v', 'error', '-y', '-f', 'concat', '-safe', '0', '-i', dir + '/list.txt', ...(mix ? ['-ss', String(from), '-i', 'audio/mix.wav', '-map', '0:v', '-map', '1:a', '-c:a', 'aac', '-b:a', '256k', '-ar', '48000'] : []), '-c:v', 'copy', ...(hdr ? ['-tag:v', 'hvc1'] : []), '-t', String(total / fps), '-movflags', '+faststart', out]); if (r.status) throw new Error(String(r.stderr)); console.log(out, parts.length, 'parts,', total, 'frames'); }
browsers.forEach(q => q.kill()); srv.close(); process.exit(0);
```

### `main.js`

Page that joins everything, plus live preview.

```js file=main.js
import words from './audio/words.json';
import '@fontsource-variable/figtree/index.css';
import { createStage } from './kit/look.js';
import { createOverlay, cueFinder } from './kit/overlay.js';
import { cameraAt } from './kit/motion.js';
import film from 'the-film'; // --film picks the file, default film.js
const q = new URLSearchParams(location.search), num = (k, d) => +(q.get(k) || d);
const width = num('w', 540), height = num('h', 960);
await document.fonts.load('800 40px "Figtree Variable"'); await document.fonts.load('650 40px "Figtree Variable"'); await document.fonts.ready;
const spoken = film.words || words, at = cueFinder(spoken);
const stage = createStage({ width, height, look: q.get('look') || film.look, ss: num('ss', 2), hdr: q.get('hdr') === '1' });
const f = film.build({ stage, at, words: spoken, width, height });
const over = createOverlay(width, height, spoken, { caption: f.caption, stickers: f.stickers, font: f.font, paint: f.paint });
const renderAt = t => { f.update(t); const cam = f.camera(t) ; stage.render(cam, over.draw(t), t); };
window.film = { duration: f.duration, cues: f.cues || [], report: over.report, renderAt, cameraAt,
  async send(id, t, sub = 1, dt = 0) { // sub > 1 = motion blur made from several moments inside the shutter
    let out; if (sub === 1) { renderAt(t); out = stage.read(); }
    else { let acc; for (let i = 0; i < sub; i++) { renderAt(t + dt * i / sub); const b = stage.read(), v = q.get('hdr') === '1' ? new Uint16Array(b.buffer) : b; acc ||= new Uint32Array(v.length); for (let j = 0; j < v.length; j++) acc[j] += v[j]; }
      const v = q.get('hdr') === '1' ? new Uint16Array(acc.length) : new Uint8Array(acc.length); for (let j = 0; j < v.length; j++) v[j] = acc[j] / sub; out = new Uint8Array(v.buffer); }
    await fetch('/frame/' + id, { method: 'POST', body: out }); } };
if (q.get('render')) { const id = q.get('render'), post = (k, b) => fetch(`/${k}/${id}`, { method: 'POST', body: b }); stage.canvas.addEventListener('webglcontextlost', () => post('lost', ''));
  (async () => { try { await post('hello', JSON.stringify({ duration: f.duration, cues: f.cues || [], report: over.report })); for (;;) { const j = await (await fetch('/next/' + id)).json(); if (!j) break; await window.film.send(id, j.t, j.sub, j.dt); } } catch (e) { post('fail', e.stack || String(e)); } })(); }
window.gl = stage.renderer; window.ready = true;
if (!q.get('render')) (await import('./kit/player.js')).player({ stage, renderAt, duration: f.duration, q, width, height });
```

### `kit/motion.js`

Time functions and camera.

```js file=kit/motion.js
// Pure functions of time. No state, no Math.random, no clock.
export const clamp = (x, a = 0, b = 1) => Math.min(b, Math.max(a, x));
export const lerp = (a, b, u) => Array.isArray(a) ? a.map((v, i) => v + (b[i] - v) * u) : a + (b - a) * u;
export const ease = {
  linear: u => u,
  in: u => u * u * u,
  out: u => 1 - (1 - u) ** 3,
  inOut: u => u * u * u * (u * (u * 6 - 15) + 10),          // zero speed AND zero acceleration at both ends
  outExpo: u => u >= 1 ? 1 : 1 - 2 ** (-10 * u),
  outBack: u => 1 + 2.4 * (u - 1) ** 3 + 1.4 * (u - 1) ** 2, // about 8 % overshoot
  inBack: u => 2.4 * u ** 3 - 1.4 * u * u,                   // dips the other way first: anticipation
};
// 0 to 1 starting at t0, lasting d seconds
export const seg = (t, t0, d, e = ease.inOut) => e(clamp((t - t0) / d));
// Closed-form spring from 0 to 1. f = bounces per second, z = damping (.35 toy, .55 solid, .8 heavy)
export const spring = (t, f = 3, z = 0.5) => {
  if (t <= 0) return 0;
  const w = 2 * Math.PI * f, d = w * Math.sqrt(1 - z * z);
  return 1 - Math.exp(-z * w * t) * (Math.cos(d * t) + z / Math.sqrt(1 - z * z) * Math.sin(d * t));
};
// Scale of something that pops in at a and shrinks away at b
export const show = (t, a, b = Infinity, f = 3.2, z = 0.5) =>
  t >= b ? 1 - seg(t, b, 0.16, ease.in) : Math.max(0, spring(t - a, f, z));
// Wobble after an impact at t0. 0 before it, fades by itself.
export const kick = (t, t0, amp = 1, f = 4, decay = 6) =>
  t < t0 ? 0 : amp * Math.exp(-decay * (t - t0)) * Math.sin(2 * Math.PI * f * (t - t0));
// Height of a dropped object that LANDS at tLand, then bounces n times
export const drop = (t, tLand, h, floor = 0, { fall = 0.38, bounce = 0.28, n = 2 } = {}) => {
  const u = (t - (tLand - fall)) / fall;
  if (u <= 0) return floor + h;
  if (u < 1) return floor + h * (1 - u * u);
  let s = t - tLand, H = h * bounce * bounce, D = 2 * fall * bounce;
  for (let i = 0; i < n; i++, H *= bounce * bounce, D *= bounce) {
    if (s < D) return floor + 4 * H * (s / D) * (1 - s / D);
    s -= D;
  }
  return floor;
};
// Volume-preserving squash: s < 1 flat and wide, s > 1 tall and thin
export const squash = s => [1 / Math.sqrt(s), s, 1 / Math.sqrt(s)];
export const arc = (a, b, h, u) => { const p = lerp(a, b, u); p[1] += 4 * h * u * (1 - u); return p; };
// keys(t, [[0, v0], [1.2, v1, ease.out], ...]) numbers or arrays
export const keys = (t, k) => {
  if (t <= k[0][0]) return k[0][1];
  for (let i = 1; i < k.length; i++) if (t < k[i][0])
    return lerp(k[i - 1][1], k[i][1], (k[i][2] || ease.inOut)((t - k[i - 1][0]) / (k[i][0] - k[i - 1][0])));
  return k[k.length - 1][1];
};
export const rng = seed => () => { // mulberry32
  seed = (seed + 0x6D2B79F5) | 0; let x = Math.imul(seed ^ (seed >>> 15), 1 | seed);
  x = (x + Math.imul(x ^ (x >>> 7), 61 | x)) ^ x; return ((x ^ (x >>> 14)) >>> 0) / 4294967296;
};
export const hash = n => { const s = Math.sin(n * 127.1 + 311.7) * 43758.5453; return s - Math.floor(s); };
export const noise = (x, seed = 0) => { // smooth, -1 to 1
  const i = Math.floor(x), f = x - i;
  return lerp(hash(i + seed * 57), hash(i + 1 + seed * 57), ease.inOut(f)) * 2 - 1;
};
// Distance at which a w x h object fills `fill` of a frame (vertical fov in degrees)
export const fitDist = (w, h, fov, aspect, fill = 0.6) => {
  const k = 2 * Math.tan(fov * Math.PI / 360) * fill; return Math.max(h / k, w / (k * aspect));
};
// Camera as a chain of moves in orbit terms. Each shot: {t, d, look:[x,y,z], az, el, dist, fov, push, focus}
// Moves blend into each other, so a new move may start before the last one ends. d:0 is a hard cut.
export const cameraAt = (t, shots, drift = 1) => {
  const at = s => { const a = Math.max(0, t - s.t);
    return [...s.look, s.az, s.el, Math.log(s.dist * (1 - 0.08 * (1 - Math.exp(-a * (s.push ?? 0.25) / 0.6)))), s.fov ?? 30, s.focus ?? 0]; };
  let c = at(shots[0]);
  for (const s of shots.slice(1)) if (t >= s.t) c = lerp(c, at(s), s.d ? seg(t, s.t, s.d) : 1);
  const [x, y, z, az0, el0, ld, fov, focus] = c, r = Math.PI / 180, dist = Math.exp(ld);
  const az = (az0 + drift * 1.1 * noise(t * 0.32, 1)) * r, el = (el0 + drift * 0.6 * noise(t * 0.27, 2)) * r;
  return { pos: [x + dist * Math.sin(az) * Math.cos(el), y + dist * Math.sin(el), z + dist * Math.cos(az) * Math.cos(el)],
    look: [x, y, z], fov, focus: dist + focus };
};
```

### `kit/look.js`

Looks, materials, outlines, depth of field, bloom, SDR and HDR output.

```js file=kit/look.js
import * as THREE from 'three';
// A look is data. Copy one, change it, or write a new one: do not ship the same look for every idea.
// amb = brightness of the shadow side (0-1). Lit side always lands on the hex colour you typed.
// sky: true makes the backdrop follow the camera tilt. ao = contact shadow. haze = [colour, start, full] in world units.
const base = { mat: 'toon', bands: [0, .55, 1], amb: .6, gain: 1, shade: '#ffffff', key: '#ffffff', keyDir: [-4, 7, 5], shadowSoft: 5, env: 0, flat: false, surface: null,
  spec: 3, rim: 0, ink: null, ao: .35, aoTint: '#3a2348', dof: .5, bloom: 0, grain: 0, dots: 0, sat: 1, contrast: 1, sky: true, haze: null, dark: false, bg: ['#5db4ec', '#e4f6fb'], floor: '#8aa06a' };
const L = o => ({ ...base, ...o });
export const LOOKS = {
  // Rich 3D cartoon film: soft sun, sky light, contact shadows, light through leaves and skin
  cinema:  L({ mat: 'soft', amb: .1, gain: .97, env: .62, key: '#fff0d2', keyDir: [-5, 8, 6], shadowSoft: 4, spec: 0, ao: 1, aoTint: '#1c2340', dof: .7, bloom: .12, sat: 1.12, contrast: 1.06, haze: ['#cfe9f7', 30, 190], bg: ['#2f7fd0', '#cdeafa'], floor: '#6f9a3c' }),
  // 2.5D comic: simple faceted shapes, thick even outlines, calm flat colour
  comic:   L({ bands: [0, .75, 1], amb: .78, keyDir: [-4, 7, 8], shade: '#eef0ff', spec: 0, flat: true, ink: { color: '#22201f', px: 4.4, alpha: 1 }, ao: 0, dof: 0, shadowSoft: 2, haze: ['#d5ecf6', 26, 120], bg: ['#7fbdf2', '#e3f3fc'] }),
  inkToon: L({ ink: { color: '#2a1d16', px: 2.6, alpha: 1 }, shade: '#f3ecff' }),
  clay:    L({ mat: 'clay', surface: 'clay', amb: .3, gain: .95, env: .42, key: '#fff0dc', shadowSoft: 8, spec: 0, ao: .9, aoTint: '#5a2a3c', dof: .8, bg: ['#ffd9c2', '#fff1e4'], floor: '#e8b79a', sky: false }),
  studio:  L({ mat: 'gloss', amb: .12, gain: .8, env: .75, spec: 0, shadowSoft: 9, ao: .8, aoTint: '#20253a', dof: 1, bloom: .1, contrast: 1.1, bg: ['#aab4c8', '#eceff5'], floor: '#d5d9e2', sky: false }),
  paper:   L({ mat: 'matte', surface: 'paper', amb: .62, shade: '#efeaff', keyDir: [-5, 7, 8], shadowSoft: 3, spec: 0, ao: .75, aoTint: '#4a3560', dof: .15, bg: ['#f7d9b8', '#fff3dc'], floor: '#efd9b4', sky: false }),
  night:   L({ bands: [0, .4, 1], amb: .34, shade: '#7a86ff', key: '#c4d8ff', rim: 1.1, bloom: .5, ao: .6, aoTint: '#070a26', dof: .8, haze: ['#2b2f6e', 20, 110], dark: true, bg: ['#0b1238', '#4a3f8f'], floor: '#1a2350' }),
  riso:    L({ bands: [0, 1], amb: .5, ink: { color: '#23306b', px: 3.4, alpha: .95 }, spec: 0, ao: 0, dots: 1, grain: .04, dof: 0, sat: .95, bg: ['#ffcf5c', '#fff4d6'], sky: false }),
};
export const col = c => new THREE.Color(c);

const WIND = w => w ? `
  #ifdef USE_INSTANCING
  { vec2 q = instanceMatrix[3].xz; float k = transformed.y * transformed.y * ${Number(w).toFixed(3)}; transformed.x += k * (sin(uT * 1.6 + q.x * .55 + q.y * .35) + .35 * sin(uT * 3.7 + q.x * 2.1)); transformed.z += k * .5 * sin(uT * 1.2 + q.y * .8); }
  #endif` : '';

export function createStage({ width, height, look, ss = 2, hdr = false }) {
  const S = typeof look === 'string' ? LOOKS[look] : look;
  const canvas = document.createElement('canvas');
  const renderer = new THREE.WebGLRenderer({ canvas, antialias: false, preserveDrawingBuffer: true });
  renderer.setSize(width, height, false);
  renderer.shadowMap.enabled = true; renderer.shadowMap.type = THREE.PCFShadowMap;
  renderer.toneMapping = THREE.NoToneMapping;
  const scene = new THREE.Scene(), camera = new THREE.PerspectiveCamera(30, width / height, .1, 400);

  // Light: ambient + key add up to exactly 1, so colours land on their hex values.
  const hemi = new THREE.HemisphereLight(col(S.shade), col(S.shade).lerp(col('#fff'), .3), Math.PI * S.amb * S.gain);
  const key = new THREE.DirectionalLight(col(S.key), Math.PI * (1 - S.amb) * S.gain);
  key.castShadow = true; key.shadow.mapSize.set(2048, 2048); key.shadow.radius = S.shadowSoft;
  key.shadow.bias = -.0004; key.shadow.normalBias = .03;
  // Fit the shadow box to what the camera sees. Too big a box gives blurry, blocky shadows.
  const lightAt = (x, y, z, size) => {
    key.position.set(x + S.keyDir[0], y + S.keyDir[1], z + S.keyDir[2]); key.target.position.set(x, y, z);
    const c = key.shadow.camera, k = Math.hypot(...S.keyDir); key.position.sub(key.target.position).multiplyScalar(size * 2 / k).add(key.target.position);
    Object.assign(c, { left: -size, right: size, top: size, bottom: -size, near: .01, far: size * 5 }); c.updateProjectionMatrix();
  };
  lightAt(0, 0, 0, 8); scene.add(hemi, key, key.target);
  const uT = { value: 0 }; // shared time for wind and water
  if (S.env) { // light from all around, built from the look's own colours, so objects sit in their world
    const es = new THREE.Scene(), g = new THREE.SphereGeometry(20, 32, 24), c = [], P = g.attributes.position, top = col(S.bg[0]), hor = col(S.bg[1]), flo = col(S.floor);
    for (let i = 0; i < P.count; i++) { const y = P.getY(i) / 20, k = y > 0 ? hor.clone().lerp(top, Math.pow(y, .6)) : hor.clone().lerp(flo, Math.min(1, -y * 4)); const l = k.r * .3 + k.g * .5 + k.b * .2; k.lerp(new THREE.Color(l, l, l), .45); if (S.mat === 'gloss') k.multiplyScalar(.5); c.push(k.r, k.g, k.b); }
    g.setAttribute('color', new THREE.Float32BufferAttribute(c, 3)); es.add(new THREE.Mesh(g, new THREE.MeshBasicMaterial({ vertexColors: true, side: THREE.BackSide })));
    if (S.mat === 'gloss') for (const [x, y, z, w, h, i] of [[-9, 5, 6, 5, 11, 7], [9, 4, 3, 2.5, 12, 5], [0, 13, 0, 12, 5, 5], [2, 3, -12, 14, 2, 3]]) { const m = new THREE.Mesh(new THREE.PlaneGeometry(w, h), new THREE.MeshBasicMaterial({ color: new THREE.Color(i, i, i), side: THREE.DoubleSide })); m.position.set(x, y, z); m.lookAt(0, 0, 0); es.add(m); }
    scene.environment = new THREE.PMREMGenerator(renderer).fromScene(es, .02).texture; scene.environmentIntensity = S.env;
  }
  const grad = new THREE.DataTexture(new Uint8Array(S.bands.flatMap(b => [b * 255, b * 255, b * 255, 255])), S.bands.length, 1);
  grad.minFilter = grad.magFilter = THREE.NearestFilter; grad.needsUpdate = true;

  const cache = new Map();
  const NOISE = `float h3(vec3 p){ p = fract(p * .3183099 + .1); p *= 17.; return fract(p.x * p.y * p.z * (p.x + p.y + p.z)); }
    float n3(vec3 x){ vec3 i = floor(x), f = fract(x); f = f * f * (3. - 2. * f); return mix(mix(mix(h3(i), h3(i + vec3(1,0,0)), f.x), mix(h3(i + vec3(0,1,0)), h3(i + vec3(1,1,0)), f.x), f.y), mix(mix(h3(i + vec3(0,0,1)), h3(i + vec3(1,0,1)), f.x), mix(h3(i + vec3(0,1,1)), h3(i + vec3(1,1,1)), f.x), f.y), f.z); }`;
  const HEIGHT = { // tiny surface relief in world units
    clay: '(n3(p * 3.1) * .05 + n3(p * 8.) * .012 + smoothstep(.45, .75, n3(p * 1.7 + 9.)) * sin((length(p.xy + n3(p * 2.) * .5) + p.z) * 90.) * .0016)',
    paper: '(n3(p * vec3(60., 18., 60.)) * .004 + n3(p * 9.) * .006)', wood: '(sin((p.x + n3(p * vec3(1.5, .4, 1.5)) * 1.6) * 26.) * .006)',
    felt: '(n3(p * 55.) * .016 + n3(p * 21.) * .012)', stone: '(n3(p * 4.) * .06 + n3(p * 14.) * .02)', bark: '(n3(p * vec3(9., 1.6, 9.)) * .07)' };
  // Options: glow, opacity, glass, spec, rim, rough, metal, double, map, vc (vertex colours), flat, surface ('clay' 'paper' 'wood' 'felt' 'stone' 'bark'),
  // skin (0-1, warm light under the surface), thin (0-1, light through leaves, ears, petals), wind (instanced plants),
  // pattern: { type: 'spots' | 'stripes' | 'belly', color, scale, cut, seed }
  function mat(color, o = {}) {
    const id = o.map ? null : color + JSON.stringify(o); if (id && cache.has(id)) return cache.get(id);
    if (o.glass) o = { opacity: S.mat === 'gloss' ? .16 : .05, rough: .03, ...o };
    const clear = o.opacity != null && o.opacity < 1, flat = !!o.flat && S.flat;
    const c = { color: col(color), side: o.double ? THREE.DoubleSide : THREE.FrontSide, map: o.map || null, vertexColors: !!o.vc,
      transparent: clear, opacity: o.opacity ?? 1, depthWrite: !clear };
    if (o.glow) { c.emissive = col(color); c.emissiveIntensity = o.glow; }
    let m;
    if (S.mat === 'gloss') m = new THREE.MeshPhysicalMaterial({ ...c, roughness: o.rough ?? .3, metalness: o.metal ?? 0, clearcoat: o.metal ? 0 : .6, clearcoatRoughness: .08 });
    else if (S.mat === 'soft') m = new THREE.MeshPhysicalMaterial({ ...c, roughness: o.rough ?? .58, metalness: o.metal ?? 0, sheen: o.metal || o.rough < .4 ? 0 : .25, sheenRoughness: .5, sheenColor: col(color).lerp(col('#fff'), .4) });
    else if (S.mat === 'clay') m = new THREE.MeshPhysicalMaterial({ ...c, roughness: o.rough ?? .72, sheen: .4, sheenRoughness: .6, sheenColor: col(color).lerp(col('#fff'), .5) });
    else if (S.mat === 'matte') m = new THREE.MeshLambertMaterial(c);
    else m = new THREE.MeshToonMaterial({ ...c, gradientMap: grad });
    if (flat) m.flatShading = true;
    const toon = S.mat === 'toon', spec = o.spec ?? S.spec, rim = o.rim ?? S.rim, surf = clear ? null : HEIGHT[o.surface || S.surface], pt = o.pattern, f = v => Number(v).toFixed(4), v3 = q => { const k = col(q); return `vec3(${f(k.r)}, ${f(k.g)}, ${f(k.b)})`; };
    const mask = pt && { spots: `aas(n3(vO * ${f(pt.scale ?? 1.6)} + ${f((pt.seed ?? 1) * 7.3)}) - ${f(pt.cut ?? .54)})`,
      stripes: `aas(-.15 + sin(vO.x * ${f(pt.scale ?? 9)} + n3(vO * 2.) * 4.) - ${f(pt.cut ?? 0)}) * smoothstep(-.6, .1, vO.y - ${f(pt.y ?? 0)})`,
      belly: `aas(${f(pt.y ?? 0)} - vO.y - n3(vO * 5.) * .12)` }[pt.type];
    m.onBeforeCompile = s => { s.uniforms.uT = uT;
      s.vertexShader = s.vertexShader.replace('#include <common>', `#include <common>\nvarying vec3 vO; uniform float uT; ${pt ? 'attribute vec3 rest;' : ''}`)
        .replace('#include <begin_vertex>', `#include <begin_vertex>\n vO = ${pt ? 'rest' : 'position'}; ${WIND(o.wind)}`);
      s.fragmentShader = s.fragmentShader.replace('#include <common>', `#include <common>\nvarying vec3 vO; ${surf || pt ? NOISE : ''} float aas(float v){ float w = fwidth(v) * .8 + 1e-4; return smoothstep(-w, w, v); }`)
        .replace('#include <color_fragment>', `#include <color_fragment>\n ${pt ? `diffuseColor.rgb = mix(diffuseColor.rgb, ${v3(pt.color)}, ${mask});` : ''} ${surf && (o.surface || S.surface) === 'paper' ? 'diffuseColor.rgb *= .94 + .1 * n3(vO * vec3(70., 14., 70.));' : ''}`)
        .replace('#include <normal_fragment_maps>', `#include <normal_fragment_maps>\n ${surf ? `{ vec3 p = vO; float hh = ${surf}; vec3 dx = dFdx(-vViewPosition), dy = dFdy(-vViewPosition), r1 = cross(dy, normal), r2 = cross(normal, dx); float dt = dot(dx, r1);
            normal = normalize(abs(dt) * normal - sign(dt) * (dFdx(hh) * r1 + dFdy(hh) * r2)); }` : ''}`)
        .replace('#include <opaque_fragment>', `
          #if NUM_DIR_LIGHTS > 0
          { vec3 vd = normalize(vViewPosition), ld = directionalLights[0].direction, hv = normalize(ld + vd); float nl = dot(normal, ld), nv = clamp(dot(normal, vd), 0., 1.);
          ${toon ? `outgoingLight += vec3(smoothstep(.972, .98, dot(normal, hv)) * ${f(spec)}) + diffuseColor.rgb * smoothstep(.62, .72, 1. - nv) * ${f(rim)};` : ''}
          ${o.thin ? `outgoingLight += diffuseColor.rgb * ${f(o.thin)} * clamp(-nl * .8 + .2, 0., 1.) * directionalLights[0].color * .3183;` : ''}
          ${o.skin && !toon ? `outgoingLight += diffuseColor.rgb * vec3(1., .32, .2) * ${f(o.skin * .3)} * smoothstep(-.55, .1, nl) * (1. - smoothstep(.1, .55, nl));` : ''}
          ${S.mat === 'soft' ? 'outgoingLight += mix(diffuseColor.rgb, vec3(1.), .35) * pow(1. - nv, 4.) * .22;' : ''}
          ${clear && !o.plain ? `float ed = smoothstep(.5, .85, 1. - nv); diffuseColor.a = max(diffuseColor.a, ed * .75 + smoothstep(.985, .992, dot(normal, hv)) * .55); outgoingLight = mix(outgoingLight, vec3(.93, .98, 1.), ed * .6) + vec3(smoothstep(.985, .992, dot(normal, hv)) * .8);` : ''} }
          #endif
          #include <opaque_fragment>`); };
    m.customProgramCacheKey = () => JSON.stringify([S.mat, S.surface, o, spec, rim]); m.userData.wind = o.wind;
    if (id) cache.set(id, m); return m;
  }

  // ---------- passes ----------
  const W = width * ss, H = height * ss, half = { type: THREE.HalfFloatType, minFilter: THREE.LinearFilter, magFilter: THREE.LinearFilter };
  const rtC = new THREE.WebGLRenderTarget(W, H, half), rtI = new THREE.WebGLRenderTarget(W, H, { ...half, depthBuffer: false });
  const rtN = new THREE.WebGLRenderTarget(W, H, { type: THREE.HalfFloatType, minFilter: THREE.NearestFilter, magFilter: THREE.NearestFilter });
  const rtA = new THREE.WebGLRenderTarget(width, height, { depthBuffer: false, minFilter: THREE.LinearFilter, magFilter: THREE.LinearFilter });
  const rtB = new THREE.WebGLRenderTarget(512, Math.round(512 * height / width), { ...half, depthBuffer: false, generateMipmaps: true, minFilter: THREE.LinearMipmapLinearFilter });
  const rtOut = new THREE.WebGLRenderTarget(width, height, { type: hdr ? THREE.FloatType : THREE.UnsignedByteType, depthBuffer: false });
  const ndFor = {}, ndMat = (wind, flat) => ndFor[wind + '_' + flat] ||= (() => { const m = new THREE.MeshNormalMaterial({ side: THREE.DoubleSide, flatShading: !!flat });
    m.onBeforeCompile = s => { s.uniforms.uT = uT; s.vertexShader = s.vertexShader.replace('#include <common>', '#include <common>\nuniform float uT;').replace('#include <begin_vertex>', '#include <begin_vertex>\n' + WIND(wind));
      s.fragmentShader = s.fragmentShader.replace(/gl_FragColor = .*?;/, '').replace(/#ifdef OPAQUE[\s\S]*?#endif/, '').replace(/}\s*$/, 'gl_FragColor = vec4(normalize(normal), gl_FragCoord.w); }'); }; // alpha = 1/depth
    m.customProgramCacheKey = () => 'nd' + wind + flat; return m; })();
  const quad = new THREE.Mesh(new THREE.PlaneGeometry(2, 2)); quad.frustumCulled = false;
  const qs = new THREE.Scene().add(quad), qc = new THREE.Camera();
  const pass = (frag, uniforms) => new THREE.ShaderMaterial({ glslVersion: THREE.GLSL3, depthTest: false, depthWrite: false, uniforms,
    vertexShader: 'out vec2 uv0; void main(){ uv0 = uv; gl_Position = vec4(position.xy, 0., 1.); }',
    fragmentShader: 'precision highp float; in vec2 uv0; out vec4 o;\n' + frag });
  const U = v => ({ value: v });
  const mAO = pass(`uniform sampler2D N; uniform float tanF, asp, R; vec3 P(vec2 u, float w){ return vec3((u * 2. - 1.) * vec2(tanF * asp, tanF), -1.) / w; }
    void main(){ vec4 n = texture(N, uv0); if (n.a <= 0.) { o = vec4(1.); return; } vec3 p = P(uv0, n.a), nn = normalize(n.xyz); float rp = R * n.a / tanF * .5, s = 0.;
      float ph = fract(52.9829189 * fract(dot(gl_FragCoord.xy, vec2(.06711056, .00583715)))) * 6.2832;
      for (int i = 0; i < 16; i++) { float a = ph + float(i) * 2.39996, r = sqrt((float(i) + .5) / 16.) * rp; vec2 u = uv0 + vec2(cos(a) / asp, sin(a)) * r; float w = texture(N, u).a; if (w <= 0.) continue;
        vec3 v = P(u, w) - p; float d2 = dot(v, v); s += max(0., dot(v, nn) - .012 * R - .002 / n.a) / (d2 + .02 * R * R) * max(0., 1. - d2 / (R * R)); }
      o = vec4(clamp(1. - s * R * .11, 0., 1.)); }`, { N: U(rtN.texture), tanF: U(1), asp: U(width / height), R: U(.5) });
  const mInk = pass(`uniform sampler2D A; uniform vec3 aoT, hz; uniform vec2 pxA, hzR; uniform float ao, tilt, fovV; uniform bool sky; uniform sampler2D C, N; uniform vec2 px; uniform vec3 ink, bg0, bg1; uniform float r, a, far;
    void main(){ vec4 c = texture(C, uv0), n = texture(N, uv0); float el = sky ? tilt + (uv0.y - .5) * fovV : uv0.y * .75 - .19; vec3 bg = mix(bg1, bg0, smoothstep(-.03, .5, el));
      vec3 k = mix(bg, c.rgb, clamp(c.a, 0., 1.)); // clear alpha is 0, so empty pixels take the backdrop
      if (ao > 0. && n.a > 0.) { float q = 0.; for (int i = 0; i < 16; i++) q += texture(A, uv0 + (vec2(i % 4, i / 4) - 1.5) * pxA).r; q /= 16.; k *= mix(vec3(1.), mix(aoT, vec3(1.), q), ao); }
      if (n.a > 0.) k = mix(k, hz, hzR.y > 0. ? clamp((1. / n.a - hzR.x) / (hzR.y - hzR.x), 0., 1.) * .85 : 0.);
      if (a > 0.) { float e = 0.;
        // 1/z is linear across a flat face, so this second difference is zero on floors at any angle: no false lines.
        for (int i = 0; i < 4; i++) { float th = float(i) * .7854; vec2 d = vec2(cos(th), sin(th)) * px * r;
          vec4 p = texture(N, uv0 + d), q = texture(N, uv0 - d); float m = max(n.a, max(p.a, q.a));
          e = max(e, smoothstep(.02, .05, abs(p.a + q.a - 2. * n.a) / max(m, 1e-5)));
          if (p.a > 0. && q.a > 0.) e = max(e, smoothstep(.35, .6, 1. - dot(p.xyz, q.xyz)) ); }
        float near = max(n.a, max(texture(N, uv0 + px * r).a, texture(N, uv0 - px * r).a));
        k = mix(k, ink, e * a * mix(.25, 1., smoothstep(0., 1., near * far))); }
      o = vec4(k, 1.); }`,
    { A: U(rtA.texture), aoT: U(col(S.aoTint)), hz: U(col(S.haze?.[0] || '#fff')), hzR: U(new THREE.Vector2(S.haze?.[1] || 0, S.haze?.[2] || 0)), pxA: U(new THREE.Vector2(1 / width, 1 / height)), ao: U(S.ao), tilt: U(0), fovV: U(.5), sky: U(S.sky),
      C: U(rtC.texture), N: U(rtN.texture), px: U(new THREE.Vector2(1 / W, 1 / H)), ink: U(col(S.ink?.color || '#000')), bg0: U(col(S.bg[0])), bg1: U(col(S.bg[1])),
      r: U((S.ink?.px || 0) * ss * Math.min(width, height) / 1080 / 2), a: U(S.ink ? S.ink.alpha : 0), far: U(20) });
  const mBright = pass(`uniform sampler2D C; void main(){ vec3 c = min(texture(C, uv0).rgb, vec3(12.)); o = vec4(max(c - 1., 0.) , 1.); }`, { C: U(rtI.texture) });
  const mOut = pass(`uniform sampler2D C, N, B, T; uniform vec2 res; uniform float dof, focus, bloom, grain, dots, seed, sat, con, fade; uniform bool hdr;
    float h(vec2 p){ return fract(sin(dot(p, vec2(12.9898, 78.233)) + seed) * 43758.5453); }
    float coc(vec2 u){ float w = texture(N, u).a; return min(abs(w - 1. / focus) * focus * dof * res.y * .012, res.y * .011); }
    void main(){ vec2 px = 1. / res; vec3 c = texture(C, uv0).rgb; float r = dof > 0. ? coc(uv0) : 0.;
      if (r > .6) { vec3 s = c; float ws = 1.; float w0 = texture(N, uv0).a;
        for (int i = 1; i < 40; i++) { float f = float(i), d = sqrt(f / 40.) * r; vec2 u = uv0 + vec2(cos(f * 2.39996), sin(f * 2.39996)) * d * px;
          float k = coc(u) >= d * .7 ? 1. : 0.; s += min(texture(C, u).rgb, vec3(6.)) * k; ws += k; } c = s / ws; }
      if (bloom > 0.) { vec3 b = vec3(0.); for (int l = 1; l < 7; l++) for (int j = 0; j < 8; j++) { float a = float(j) * .7854 + float(l);
        b += textureLod(B, uv0 + vec2(cos(a), sin(a)) * exp2(float(l)) * .75 / vec2(textureSize(B, 0)), float(l)).rgb / 48.; } c += b * bloom * 3.; }
      float y = dot(c, vec3(.2126, .7152, .0722)); c = max(mix(vec3(y), c, sat), 0.);
      c = pow(c / .4, vec3(con)) * .4;
      if (dots > 0.) { vec2 g = mat2(.866, -.5, .5, .866) * gl_FragCoord.xy * 1080. / min(res.x, res.y) / 9.; float d = length(fract(g) - .5);
        float tone = 1. - clamp(y * 1.15, 0., 1.); c = mix(c, c * vec3(.45, .5, .85), dots * .75 * smoothstep(.06, -.06, d - tone * .62)); }
      c *= 1. + grain * (h(floor(gl_FragCoord.xy * 1080. / min(res.x, res.y) / 1.5)) - .5) * 2.;
      vec4 t = texture(T, uv0); if (t.a > 0.) { vec3 tc = t.rgb / t.a; tc = mix(tc / 12.92, pow((tc + .055) / 1.055, vec3(2.4)), step(.04045, tc)); c = mix(c, tc, t.a); }
      c *= fade;
      if (hdr) { // BT.709 linear, 1.0 = 203 nits -> BT.2020 HLG for a 1000-nit display (BT.2408 / BT.2100)
        c = mat3(.6274, .0691, .0164, .3293, .9195, .0880, .0433, .0114, .8956) * c * .203;
        c = c / (1. + max(max(c.r, max(c.g, c.b)) - .6, 0.) * .9); c = clamp(c, 0., 1.);
        float Y = max(dot(c, vec3(.2627, .6780, .0593)), 1e-6); c *= pow(Y, -1. / 6.);
        c = mix(sqrt(3. * c), .17883277 * log(max(12. * c - .28466892, 1e-6)) + .55991073, step(1. / 12., c));
        o = vec4(c, 1.);
      } else { // soft shoulder only above .85, so normal colours are untouched
        c = mix(c, .85 + .15 * (1. - exp(-(c - .85) / .15)), step(.85, c)); c = clamp(c, 0., 1.);
        c = mix(c * 12.92, 1.055 * pow(c, vec3(1. / 2.4)) - .055, step(.0031308, c));
        o = vec4(c + (h(gl_FragCoord.xy) - .5) / 255., 1.); } }`,
    { C: U(rtI.texture), N: U(rtN.texture), B: U(rtB.texture), T: U(null), res: U(new THREE.Vector2(width, height)), dof: U(S.dof), focus: U(10), bloom: U(S.bloom),
      grain: U(S.grain), dots: U(S.dots), seed: U(0), sat: U(S.sat), con: U(S.contrast), fade: U(1), hdr: U(hdr) });
  const mCopy = pass('uniform sampler2D C; void main(){ o = texture(C, uv0); }', { C: U(rtOut.texture) });
  const draw = (m, rt) => { quad.material = m; renderer.setRenderTarget(rt); renderer.render(qs, qc); };

  // Change the backdrop for a place: top colour, horizon colour, haze [colour, start, full]
  function sky(top, horizon, haze) { const u = mInk.uniforms; u.bg0.value.set(top); u.bg1.value.set(horizon); if (haze) { u.hz.value.set(haze[0]); u.hzR.value.set(haze[1], haze[2]); } }
  function render(cam, overlayTexture, t) {
    uT.value = t;
    camera.position.set(...cam.pos); camera.fov = cam.fov; camera.updateProjectionMatrix(); camera.lookAt(...cam.look);
    mOut.uniforms.focus.value = cam.focus; mInk.uniforms.far.value = cam.focus * 1.1; mOut.uniforms.T.value = overlayTexture;
    mOut.uniforms.seed.value = Math.floor(t * 12) % 97 * 1.37; mOut.uniforms.fade.value = cam.fade ?? 1;
    renderer.setClearColor(0, 0); renderer.setRenderTarget(rtC); renderer.clear(); renderer.render(scene, camera);
    const hidden = [], swap = []; scene.traverseVisible(o => { if (!o.isMesh) return; const m = Array.isArray(o.material) ? o.material[0] : o.material;
      if (o.userData.noInk || m.transparent) hidden.push(o); else { swap.push([o, o.material]); o.material = ndMat(m.userData.wind || 0, m.flatShading); } });
    hidden.forEach(o => { o.layers.mask = 0; }); const env = scene.environment; scene.environment = null;
    renderer.shadowMap.autoUpdate = false;
    renderer.setRenderTarget(rtN); renderer.clear(); renderer.render(scene, camera);
    renderer.shadowMap.autoUpdate = true; scene.environment = env; hidden.forEach(o => { o.layers.mask = 1; }); swap.forEach(([o, m]) => { o.material = m; });
    const tanF = Math.tan(cam.fov * Math.PI / 360); mInk.uniforms.fovV.value = cam.fov * Math.PI / 180; mInk.uniforms.tilt.value = Math.atan2(cam.look[1] - cam.pos[1], Math.hypot(cam.look[0] - cam.pos[0], cam.look[2] - cam.pos[2]));
    if (S.ao) { mAO.uniforms.tanF.value = tanF; mAO.uniforms.R.value = cam.focus * tanF * .13; draw(mAO, rtA); }
    draw(mInk, rtI); if (S.bloom) draw(mBright, rtB); draw(mOut, rtOut);
    if (!hdr) draw(mCopy, null); // live preview canvas
  }
  const n = width * height * 4, b = new Uint8Array(hdr ? 0 : n), f = new Float32Array(hdr ? n : 0), u = new Uint16Array(hdr ? width * height * 3 : 0); // reused: no garbage per frame
  function read() {
    if (!hdr) { renderer.readRenderTargetPixels(rtOut, 0, 0, width, height, b); return b; }
    renderer.readRenderTargetPixels(rtOut, 0, 0, width, height, f);
    for (let i = 0, j = 0; i < n; i += 4) { u[j++] = f[i] * 65535; u[j++] = f[i + 1] * 65535; u[j++] = f[i + 2] * 65535; }
    return new Uint8Array(u.buffer);
  }
  return { S, scene, camera, renderer, canvas, mat, lightAt, sky, render, read, width, height };
}
```

### `kit/parts.js`

Shapes and effects.

```js file=kit/parts.js
import * as THREE from 'three';
import { RoundedBoxGeometry } from 'three/examples/jsm/geometries/RoundedBoxGeometry.js';
import { mergeGeometries } from 'three/examples/jsm/utils/BufferGeometryUtils.js';
import { clamp, ease, hash, rng, seg } from './motion.js';
// Every helper returns an Object3D. Pivot = the contact point (bottom centre), so scaling grows it from where it touches.
export const V = p => new THREE.Vector3(...p);
export const group = (...c) => { const g = new THREE.Group(); if (c.length) g.add(...c); return g; };
export const mesh = (geo, material, pos) => { const m = new THREE.Mesh(geo, material); m.castShadow = m.receiveShadow = !material.transparent; if (pos) m.position.set(...pos); return m; };
// Skips outlines. Also skips depth, so it gets the blur of whatever is behind it: use for glints and details stuck on a surface.
export const noInk = o => { o.traverse(m => { m.userData.noInk = true; }); return o; };
export const noShadow = o => { o.traverse(m => { m.castShadow = false; }); return o; };
export const box = (w, h, d, r = .08) => new RoundedBoxGeometry(w, h, d, 5, Math.min(r, w / 2, h / 2, d / 2) * .999).translate(0, h / 2, 0);
export const ball = (r = 1, s = 48) => new THREE.SphereGeometry(r, s, s >> 1);
// Turned object from a side profile [[radius, y], ...] listed bottom to top. `round` softens every corner.
export const profile = (pts, round = .06) => {
  const out = []; pts.forEach((p, i) => {
    const a = pts[i - 1], b = pts[i + 1]; if (!a || !b || !round) return out.push(new THREE.Vector2(...p));
    const la = Math.hypot(a[0] - p[0], a[1] - p[1]), lb = Math.hypot(b[0] - p[0], b[1] - p[1]), r = Math.min(round, la / 2, lb / 2);
    const s = [p[0] + (a[0] - p[0]) / la * r, p[1] + (a[1] - p[1]) / la * r], e = [p[0] + (b[0] - p[0]) / lb * r, p[1] + (b[1] - p[1]) / lb * r];
    for (let k = 0; k <= 5; k++) { const u = k / 5, v = 1 - u; out.push(new THREE.Vector2(v * v * s[0] + 2 * v * u * p[0] + u * u * e[0], v * v * s[1] + 2 * v * u * p[1] + u * u * e[1])); }
  }); return out;
};
export const lathe = (pts, round = .06, segs = 72) => new THREE.LatheGeometry(profile(pts, round), segs);
// Cut-away solid. pts = CLOSED wall outline (outer side up, then inner side down). gap = opening in radians, facing +z.
export const cutaway = (pts, gap, matBody, matCut) => {
  const p = pts.map(q => new THREE.Vector2(...q)), loop = [...p, p[0]];
  const body = mesh(new THREE.LatheGeometry(loop, 72, gap / 2, Math.PI * 2 - gap), matBody); body.material.side = THREE.DoubleSide;
  const face = new THREE.ShapeGeometry(new THREE.Shape(p)), g = group(body);
  for (const a of [gap / 2, -gap / 2]) { const f = mesh(face, matCut); f.material.side = THREE.DoubleSide; f.rotation.y = a - Math.PI / 2; g.add(f); }
  return g;
};
export const extrude = (pts, depth = .2, bevel = .04) => new THREE.ExtrudeGeometry(new THREE.Shape(pts.map(p => new THREE.Vector2(...p))),
  { depth, bevelSize: bevel, bevelThickness: bevel, bevelSegments: 4, curveSegments: 24 }).translate(0, 0, -depth / 2);
export const arrow = (len = 1.4, w = .34) => extrude([[-w / 2, 0], [w / 2, 0], [w / 2, len * .55], [w, len * .55], [0, len], [-w, len * .55], [-w / 2, len * .55]], w * .5, w * .1);
export const star = (r = 1, n = 4, inner = .28) => extrude(Array.from({ length: n * 2 }, (_, i) => { const a = i * Math.PI / n + Math.PI / 2, k = i % 2 ? r * inner : r; return [Math.cos(a) * k, Math.sin(a) * k]; }), r * .16, r * .03);
export const curve = pts => new THREE.CatmullRomCurve3(pts.map(V), false, 'centripetal');
// A line that is really drawn: grow(line, u). tipAt(line, u) gives the pen position for the same u.
export const stroke = (pts, r, material, segs = 240) => { const c = curve(pts), m = mesh(new THREE.TubeGeometry(c, segs, r, 10), material); m.add(mesh(ball(r, 12), material, pts[0])); m.userData = { curve: c, segs }; return m; };
export const grow = (m, u) => { m.visible = u > 0; m.geometry.setDrawRange(0, Math.round(clamp(u) * m.userData.segs) * 60); };
export const tipAt = (m, u) => m.userData.curve.getPointAt(clamp(u)).toArray();
// Tube whose points move every frame: strings, cables, bending bodies, liquid. radius may be a function of 0-1.
export const softTube = (material, segs = 48, rad = 14) => {
  const m = mesh(new THREE.BufferGeometry(), material); m.frustumCulled = false;
  m.userData.set = (pts, radius) => {
    const c = curve(pts), fr = c.computeFrenetFrames(segs), pos = [], nor = [], idx = [], R = typeof radius === 'function' ? radius : () => radius;
    for (let i = 0; i <= segs; i++) { const p = c.getPointAt(i / segs), r = R(i / segs);
      for (let j = 0; j <= rad; j++) { const a = j / rad * Math.PI * 2, n = fr.normals[i].clone().multiplyScalar(Math.cos(a)).addScaledVector(fr.binormals[i], Math.sin(a));
        pos.push(p.x + n.x * r, p.y + n.y * r, p.z + n.z * r); nor.push(n.x, n.y, n.z);
        if (i < segs && j < rad) { const k = i * (rad + 1) + j; idx.push(k, k + 1, k + rad + 1, k + 1, k + rad + 2, k + rad + 1); } } }
    for (const e of [0, 1]) { const n = pos.length / 3, p = c.getPointAt(e), v = c.getTangentAt(e).multiplyScalar(e ? 1 : -1), r0 = e * segs * (rad + 1); // closed ends
      pos.push(p.x, p.y, p.z); nor.push(v.x, v.y, v.z); for (let j = 0; j < rad; j++) idx.push(n, e ? r0 + j : r0 + j + 1, e ? r0 + j + 1 : r0 + j); }
    m.geometry.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3)); m.geometry.setAttribute('normal', new THREE.Float32BufferAttribute(nor, 3)); m.geometry.setIndex(idx);
  }; return m;
};
// Falling stream. from/to in world space; on = 0-1 how far it reaches; off = 0-1 how much of the top has let go.
export const pour = material => { const m = softTube(material, 40); m.userData.pour = (from, to, on, off, r, t) => {
  m.visible = on > .01 && off < .99; if (!m.visible) return; const a = from[1] + (to[1] - from[1]) * off, b = from[1] + (to[1] - from[1]) * on;
  if (a - b < .02) { m.visible = false; return; }
  const n = 8, pts = Array.from({ length: n + 1 }, (_, i) => { const u = i / n, k = off + (on - off) * u, s = k * k; return [from[0] + (to[0] - from[0]) * s + Math.sin(k * 9 - t * 7) * r * .12, a + (b - a) * u, from[2] + (to[2] - from[2]) * s]; });
  m.userData.set(pts, u => r * (1.25 - .5 * u) * Math.min(1, Math.sqrt(Math.max(1e-4, 1 - u)) * 6 + (on >= 1 ? 1 : 0)) * (off > 0 ? Math.min(1, u * 8 + .05) : 1)); }; return m; };
// Organic puddle / stain on the ground, wobbly edge, thick rim. set(size 0-1, t)
export const puddle = (material, r = 1, seed = 1, thick = .07) => {
  const g = new THREE.SphereGeometry(1, 96, 24, 0, Math.PI * 2, 0, Math.PI / 2), p0 = g.attributes.position.array.slice(), m = mesh(g, material);
  m.userData.set = (s, t = 0) => { m.visible = s > .001; const p = g.attributes.position.array;
    for (let i = 0; i < p.length; i += 3) { const a = Math.atan2(p0[i + 2], p0[i]), q = Math.hypot(p0[i], p0[i + 2]);
      const w = 1 + .13 * Math.sin(a * 3 + seed * 2.1) + .08 * Math.sin(a * 5 + seed * 5.3) + .04 * Math.sin(a * 9 + seed + t * .8) * s;
      p[i] = p0[i] * r * s * w; p[i + 2] = p0[i + 2] * r * s * w; p[i + 1] = thick * Math.min(1, s * 3) * Math.pow(Math.max(0, 1 - q ** 6), .5) * (1 - .25 * (1 - q)); }
    g.attributes.position.needsUpdate = true; g.computeVertexNormals(); }; return m; };
// One-shot burst with real ballistics. set(t, t0). 8-16 pieces is plenty.
export const burst = (geo, material, { n = 12, speed = 3, up = 4, g = 14, life = .7, size = .1, seed = 1, floor = -Infinity, spin = 6 } = {}) => {
  const m = new THREE.InstancedMesh(geo, material, n), d = new THREE.Object3D(), r = rng(seed); m.frustumCulled = false; m.castShadow = true;
  const P = Array.from({ length: n }, (_, i) => ({ a: (i + r() * .8) / n * Math.PI * 2, v: speed * (.55 + r() * .6), u: up * (.6 + r() * .6), s: size * (.5 + r() * .8), q: r() * 6, l: life * (.75 + r() * .25) }));
  m.userData.set = (t, t0) => { const s = t - t0; m.visible = s > 0 && s < life; if (!m.visible) return;
    P.forEach((p, i) => { const k = clamp(s / p.l); d.position.set(Math.cos(p.a) * p.v * s, Math.max(floor, p.u * s - g * s * s / 2), Math.sin(p.a) * p.v * s);
      d.rotation.set(p.q + s * spin, p.q * 2 + s * spin * .7, 0); d.scale.setScalar(p.s * Math.min(1, s * 30) * (1 - k ** 4)); d.updateMatrix(); m.setMatrixAt(i, d.matrix); }); m.instanceMatrix.needsUpdate = true; };
  return m; };
// Confetti / leaves / snow: n pieces falling with flutter, never two alike.
export const flutter = (geo, mats, { n = 60, w = 6, top = 6, fall = 1.6, size = .12, seed = 3 } = {}) => {
  const g = group(), r = rng(seed), P = Array.from({ length: n }, (_, i) => { const o = mesh(geo, mats[i % mats.length]); g.add(o); return { o, x: (r() - .5) * w, z: (r() - .5) * w, v: fall * (.7 + r() * .6), d: r() * .5, q: r() * 6, s: size * (.6 + r() * .7) }; });
  g.userData.set = (t, t0, floor = 0) => P.forEach(p => { const s = t - t0 - p.d; p.o.visible = s > 0; if (s <= 0) return; const y = Math.max(floor + .02, top - p.v * s), k = y > floor + .03 ? s : (top - floor) / p.v;
    p.o.position.set(p.x + Math.sin(k * 2.2 + p.q) * .3, y, p.z + Math.cos(k * 1.7 + p.q) * .2); p.o.rotation.set(k * 3 + p.q, k * 2.1, k * 1.3); p.o.scale.setScalar(p.s * Math.min(1, s * 8)); }); return g; };
// Page / curtain / leaf that peels over: set(u) 0 flat, 1 fully turned. Lies in xz, hinge along z = -d (far edge).
export const flipSheet = (w, d, material) => { const g = new THREE.PlaneGeometry(w, d, 1, 60).rotateX(-Math.PI / 2), p0 = g.attributes.position.array.slice(), m = mesh(g, material); material.side = THREE.DoubleSide; m.frustumCulled = false;
  m.userData.set = u => { m.visible = u < .999; const p = g.attributes.position.array, th = u * Math.PI, bend = Math.sin(u * Math.PI) * 1.5;
    for (let i = 0; i < p.length; i += 3) { const s = p0[i + 2] + d / 2; let y = 0, z = 0; const N = 12, h = s / N; // integrate along the sheet: length never stretches
      for (let k = 0; k < N; k++) { const a = th + bend * (.35 - (k + .5) * h / d); z += Math.cos(a) * h; y += Math.sin(a) * h; } p[i] = p0[i]; p[i + 1] = y; p[i + 2] = z - d / 2; }
    g.attributes.position.needsUpdate = true; g.computeVertexNormals(); }; return m; };
// Two eyes that look and blink. Put on the +z side of a body. set({x, y, open, t})
export const eyes = (stage, r = .2, gap = .24) => { const g = group(), E = [-1, 1].map(s => { const e = group(mesh(ball(r, 32), stage.mat('#ffffff', { spec: 0 })), noInk(mesh(ball(r * .52, 24), stage.mat('#1d1a22', { spec: 0 })))); e.position.x = s * gap; g.add(e); return e; });
  g.userData.set = ({ x = 0, y = 0, open = 1, t = 0 } = {}) => { const b = (t % 2.7) > 2.58 ? .08 : 1; for (const e of E) { e.scale.y = Math.max(.08, open * b); const k = r * .62; e.children[1].position.set(x * k * .7, y * k * .7, k * Math.sqrt(1 - .3 * Math.min(1, x * x + y * y))); } }; g.userData.set(); return g; };
// Merge many small meshes that share one material into one object: far faster, and outlines stay clean.
export const merge = (geos, material) => mesh(mergeGeometries(geos.map(g => { const q = g.index ? g.toNonIndexed() : g; for (const k of Object.keys(q.attributes)) if (!['position', 'normal', 'color'].includes(k)) q.deleteAttribute(k); return q; })), material);
export const at3 = (geo, x = 0, y = 0, z = 0, s = 1, rx = 0, ry = 0, rz = 0) => geo.applyMatrix4(new THREE.Matrix4().compose(new THREE.Vector3(x, y, z), new THREE.Quaternion().setFromEuler(new THREE.Euler(rx, ry, rz)), Array.isArray(s) ? new THREE.Vector3(...s) : new THREE.Vector3(s, s, s)));
// Many copies in one draw call. items: [{p:[x,y,z], r:[x,y,z], s:number|[x,y,z], c:'#hex'}]
export const scatter = (geo, material, items) => { const m = new THREE.InstancedMesh(geo, material, items.length), d = new THREE.Object3D(), c = new THREE.Color(); m.frustumCulled = false; m.castShadow = m.receiveShadow = true;
  items.forEach((q, i) => { d.position.set(...q.p); d.rotation.set(...(q.r || [0, 0, 0])); Array.isArray(q.s) ? d.scale.set(...q.s) : d.scale.setScalar(q.s ?? 1); d.updateMatrix(); m.setMatrixAt(i, d.matrix); if (q.c) m.setColorAt(i, c.set(q.c)); }); return m; };
// Canvas texture for labels printed on objects: tex(512, 256, (ctx, w, h) => {...})
export const tex = (w, h, fn) => { const c = document.createElement('canvas'); c.width = w; c.height = h; fn(c.getContext('2d'), w, h); const t = new THREE.CanvasTexture(c); t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = 8; return t; };
export { THREE, clamp, ease, hash, seg };
```

### `kit/overlay.js`

Captions and labels.

```js file=kit/overlay.js
import * as THREE from 'three';
import { clamp, ease, seg, spring } from './motion.js';
// words: [{w, s, e}]. Pages are laid out in full before anything shows, so words never jump.
export function makePages(words, max = 6) {
  const pages = []; let p = [];
  words.forEach((w, i) => { p.push(w); const n = words[i + 1];
    if (!n || /[.!?,:]$/.test(w.w) || p.length >= max || n.s - w.e > .35) { pages.push({ words: p, s: p[0].s, e: Math.max(w.e + .1, Math.min(n ? n.s : Infinity, w.e + .6)) }); p = []; } });
  return pages;
}
export function createOverlay(width, height, words, { paint, font = 'Figtree Variable, Figtree, sans-serif', caption = {}, stickers = [] } = {}) {
  const C = { y: .185, size: 74, maxW: 760, max: 6, color: '#ffffff', now: 800, then: 650, shadow: 'rgba(24,16,34,.8)', box: '#3b82f6', boxWords: [], ...(caption.style === 'pop' ? { y: .74, size: 104, max: 2, now: 900, then: 900, edge: '#17151a', box: null } : {}), ...caption };
  const c = document.createElement('canvas'); c.width = width; c.height = height; const g = c.getContext('2d'), k = Math.min(width, height) / 1080, cx = width / k / 2;
  const tx = new THREE.CanvasTexture(c); tx.premultiplyAlpha = true; tx.generateMipmaps = false; tx.minFilter = THREE.LinearFilter;
  const setFont = (wt, s) => { g.font = `${wt} ${s}px ${font}`; };
  const pages = makePages(words, C.max), clean = s => s.toLowerCase().replace(/[^a-z0-9']/g, ''), report = [];
  setFont(C.now, C.size); const sp = C.size * (C.style === 'pop' ? .42 : .25);
  for (const p of pages) { const L = [[]]; let x = 0;
    for (const w of p.words) { const W = g.measureText(w.w).width; if (x && x + W > C.maxW) { L.push([]); x = 0; } L[L.length - 1].push({ ...w, x, W }); x += W + sp; }
    p.lines = L.map(l => ({ l, W: l[l.length - 1].x + l[l.length - 1].W })); if (L.length > 2) report.push(`caption over 2 lines at ${p.s.toFixed(2)}s`);
    if (p.lines.some(l => l.W > 920)) report.push(`caption too wide at ${p.s.toFixed(2)}s`); }
  for (const s of stickers) { s.size ??= 128; setFont(900, s.size); const W = g.measureText(s.text).width; s.size *= Math.min(1, 900 / W); s.y ??= .77; s.x ??= .5; if (s.y > .8 || s.y < .14) report.push(`sticker "${s.text}" is outside the safe area`); }
  function draw(t) {
    g.setTransform(1, 0, 0, 1, 0, 0); g.clearRect(0, 0, width, height); g.scale(k, k); g.textBaseline = 'middle'; g.lineJoin = 'round';
    if (paint) { g.save(); paint(g, t, { w: width / k, h: height / k, words }); g.restore(); }
    const p = pages.find(q => t >= q.s - .02 && t < q.e);
    if (p) { const lh = C.size * 1.14, y0 = height / k * C.y - (p.lines.length - 1) * lh / 2;
      p.lines.forEach(({ l, W }, i) => { const pv = C.style === 'pop' ? l.reduce((m, w) => { const a = seg(t, w.s - .05, .12, ease.out); return m + (w.x + w.W - m) * a; }, 0) : W, x0 = cx - pv / 2, y = y0 + i * lh;
        for (const w of l) { const a = seg(t, w.s - .03, .13, ease.out); if (a <= 0) continue; const now = t < w.e + .05, x = x0 + w.x;
          if (C.boxWords.includes(clean(w.w))) { const b = spring(t - w.s - .08, 4, .7); if (b > 0) { g.save(); g.globalAlpha = clamp(b); g.fillStyle = 'rgba(16,24,58,.72)'; g.strokeStyle = C.box; g.lineWidth = 3.5;
              const X = x - 14, Y = y - C.size * .56, w2 = (w.W + 28) * (.85 + .15 * b), h2 = C.size * 1.1; g.beginPath(); g.roundRect(X, Y, w2, h2, 7); g.fill(); g.stroke();
              for (const [hx, hy] of [[X, Y], [X + w2, Y + h2]]) { g.beginPath(); g.arc(hx, hy, 9, 0, 7); g.fillStyle = C.box; g.fill(); g.strokeStyle = '#fff'; g.stroke(); } g.restore(); } }
          if (C.style === 'pop') { const z = .7 + .3 * spring(t - w.s + .04, 4.5, .55); g.save(); g.translate(x + w.W / 2, y); g.scale(z, z); g.textAlign = 'center'; setFont(900, C.size); g.strokeStyle = C.edge; g.lineWidth = C.size * .2; g.strokeText(w.w, 0, C.size * .035); g.strokeText(w.w, 0, 0); g.fillStyle = (C.hot || {})[clean(w.w)] || C.color; g.fillText(w.w, 0, 0); g.restore(); continue; }
          g.save(); g.globalAlpha = a * (now ? 1 : .88); g.filter = a < 1 ? `blur(${(1 - a) * 8 * k}px)` : 'none'; setFont(now ? C.now : C.then, C.size); g.shadowColor = C.shadow; g.shadowOffsetY = 2 * k; g.fillStyle = C.color; for (const b of [30, 12, 5]) { g.shadowBlur = b * k; g.fillText(w.w, x, y); } g.restore(); } }); }
    for (const s of stickers) { const z = t >= s.out ? 1 - seg(t, s.out, .15, ease.in) : spring(t - s.t, 3.6, .5); if (t < s.t || z <= .01) continue;
      g.save(); g.translate(2 * cx * s.x, height / k * s.y); g.rotate(((s.rot ?? -2.5) + 5 * (1 - Math.min(1, z))) * Math.PI / 180); g.scale(z, z); g.textAlign = 'center'; setFont(900, s.size);
      g.fillStyle = g.strokeStyle = s.edge || '#231c12'; g.lineWidth = s.size * .24; g.strokeText(s.text, 0, s.size * .05); g.lineWidth = s.size * .2; g.strokeText(s.text, 0, 0); g.fillStyle = s.color || '#ffd23c'; g.fillText(s.text, 0, 0); g.restore(); }
    tx.needsUpdate = true; return tx;
  }
  return { draw, pages, report, canvas: c };
}
// Look up spoken moments instead of typing seconds: at('honey'), at('honey', 2) = second time it is said, at('lid', 1, 'e') = end
export const cueFinder = words => (word, nth = 1, edge = 's') => { const m = words.filter(w => w.w.toLowerCase().replace(/[^a-z0-9']/g, '') === word.toLowerCase()); if (!m[nth - 1]) throw new Error(`No spoken word "${word}" #${nth}`); return m[nth - 1][edge]; };
```

### `kit/world.js`

Places: meadow, street, room, seabed, and their pieces.

```js file=kit/world.js
import { THREE, V, at3, ball, box, curve, extrude, group, hash, lathe, merge, mesh, noShadow, scatter, tex } from './parts.js';
import { ease, lerp, noise, rng } from './motion.js';
// A film never plays in front of an empty backdrop. Build a place from these pieces, then add what only THIS idea needs.
// Each piece follows the look: 'cinema' gets blades, leaves and planks; faceted looks get simple bold shapes.
const rich = st => st.S.mat === 'soft' || st.S.mat === 'gloss' || st.S.mat === 'clay';
const mix = (a, b, u) => '#' + new THREE.Color(a).lerp(new THREE.Color(b), u).getHexString();
export const lump = (r = 1, seed = 1, amt = .22, detail = 12, freq = 1.7) => { // organic blob: rocks, bushes, tree crowns, clouds, food
  const g = new THREE.IcosahedronGeometry(r, detail), p = g.attributes.position, v = new THREE.Vector3();
  for (let i = 0; i < p.count; i++) { v.fromBufferAttribute(p, i); const q = v.clone().multiplyScalar(freq / r), n = Math.sin(q.x * 1.9 + seed) * Math.sin(q.y * 2.3 + seed * 2.7) + Math.sin(q.z * 2.1 + seed * 1.3) * .7 + .35 * Math.sin(q.x * 4.7 + q.y * 3.9 + seed) * Math.sin(q.z * 4.3); v.multiplyScalar(1 + amt * n * .6); p.setXYZ(i, v.x, v.y, v.z); }
  if (detail < 5) { g.computeVertexNormals(); return g; }
  g.deleteAttribute('normal'); g.deleteAttribute('uv'); const w = new Map(), idx = [], P = []; // weld for smooth shading
  for (let i = 0; i < p.count; i++) { const k = [p.getX(i), p.getY(i), p.getZ(i)].map(a => a.toFixed(4)).join(); if (!w.has(k)) { w.set(k, P.length / 3); P.push(p.getX(i), p.getY(i), p.getZ(i)); } idx.push(w.get(k)); }
  const o = new THREE.BufferGeometry(); o.setAttribute('position', new THREE.Float32BufferAttribute(P, 3)); o.setIndex(idx); o.computeVertexNormals(); return o; };
// Rolling land. Flat inside `flat` units, hills further out. Returns the mesh plus y(x, z) for placing things on it.
export function ground(st, { color = '#6fbe3a', color2 = '#4f9a2c', size = 160, flat = 14, hills = 6, seed = 1 } = {}) {
  const y = (x, z) => { const d = Math.hypot(x, z + 4), k = ease.inOut(Math.min(1, Math.max(0, (d - flat) / 45))); return k * hills * (.55 + .45 * Math.sin(x * .055 + seed) * Math.cos(z * .047 + seed * 2)) + k * hills * .25 * Math.sin(x * .13 + seed * 3) * Math.sin(z * .11); };
  const g = new THREE.PlaneGeometry(size * 2, size * 2, 160, 160).rotateX(-Math.PI / 2), p = g.attributes.position, c = [], a = new THREE.Color(color), b = new THREE.Color(color2), q = new THREE.Color();
  for (let i = 0; i < p.count; i++) { const f = v => Math.sign(v) * Math.pow(Math.abs(v) / size, 1.7) * size, x = f(p.getX(i)), z = f(p.getZ(i)); p.setXYZ(i, x, y(x, z), z); q.copy(a).lerp(b, .5 + .5 * Math.sin(x * .5 + seed) * Math.sin(z * .43)); c.push(q.r, q.g, q.b); }
  g.setAttribute('color', new THREE.Float32BufferAttribute(c, 3)); g.computeVertexNormals(); const m = mesh(g, st.mat('#ffffff', { vc: true, spec: 0, rough: .95 })); m.castShadow = false; m.userData.y = y; return m; }
// Real blades, thick near the action and sparse far away. avoid: [[x, z, radius], ...] keeps feet and props clear.
export function grass(st, land, { n = 26000, near = 12, far = 46, h = .42, colors = ['#3f9a24', '#63b935', '#8fd44a', '#2f7f22'], avoid = [], center = [0, 0], seed = 4 } = {}) {
  const fancy = rich(st), r = rng(seed), y = land.userData.y, g = new THREE.BufferGeometry(), P = [], N = [], C = [], I = [], S = 4; if (!fancy) { n = Math.round(n / 40); h *= .7; }
  const blades = fancy ? [[0, 0, 0]] : [[-.07, .35, -.35], [0, 0, 0], [.07, -.35, .35]];
  for (const [bx, , lean] of blades) { const b0 = P.length / 3; for (let i = 0; i <= S; i++) { const u = i / S, w = .05 * (1 - u ** 1.6) + .002, z = u * u * .3; for (const s of [-1, 1]) { P.push(bx + s * w + lean * u * .6, u, z); N.push(s * .35, .8, .45); const k = .42 + .75 * u; C.push(k, k, k); } if (i < S) { const k = b0 + i * 2; I.push(k, k + 1, k + 2, k + 1, k + 3, k + 2); } } }
  g.setAttribute('position', new THREE.Float32BufferAttribute(P, 3)); g.setAttribute('normal', new THREE.Float32BufferAttribute(N, 3)); g.setAttribute('color', new THREE.Float32BufferAttribute(C, 3)); g.setIndex(I);
  const items = []; let guard = 0; while (items.length < n && guard++ < n * 4) { const near01 = r() < .72, R = near01 ? near * Math.sqrt(r()) : near + (far - near) * r(), a = r() * 6.2832, x = center[0] + Math.cos(a) * R, z = center[1] + Math.sin(a) * R; if (avoid.some(q => Math.hypot(x - q[0], z - q[1]) < q[2])) continue;
    const patch = .5 + .5 * Math.sin(x * .8 + 1) * Math.sin(z * .7), s = h * (.55 + r() * .7) * (.8 + patch * .45) * (near01 ? 1 : 1.25); items.push({ p: [x, y(x, z) - .02, z], r: [0, r() * 6.28, (r() - .5) * .3], s: [s * (near01 ? 1.5 : 3), s, s * 1.4], c: colors[Math.floor(Math.min(.999, r() * .6 + patch * .4) * colors.length)] }); }
  const m = scatter(g, st.mat('#ffffff', { vc: true, double: true, thin: .5, wind: .1, spec: 0, rim: 0, rough: .8 }), items); m.castShadow = false; m.userData.noInk = !fancy; return m; }
export function flowers(st, land, { n = 60, area = 10, colors = ['#ffffff', '#ffd84a', '#ff86b0'], avoid = [], h = .34, seed = 9 } = {}) {
  const r = rng(seed), pet = [], stem = []; for (let i = 0; i < n; i++) { const a = r() * 6.28, R = area * Math.sqrt(r()), x = Math.cos(a) * R, z = Math.sin(a) * R; if (avoid.some(q => Math.hypot(x - q[0], z - q[1]) < q[2])) continue; const c = colors[i % colors.length], y = land.userData.y(x, z), H = h * (.7 + r() * .6); stem.push({ p: [x, y, z], s: [1, H, 1] });
    for (let k = 0; k < 6; k++) pet.push({ p: [x + Math.cos(k * 1.047) * .055, y + H, z + Math.sin(k * 1.047) * .055], r: [0, -k * 1.047, .35], s: [1, .35, .62], c }); pet.push({ p: [x, y + H + .015, z], s: .72, c: '#f5b21c' }); }
  const g = group(scatter(new THREE.SphereGeometry(.055, 10, 7), st.mat('#ffffff', { spec: 0 }), pet), scatter(new THREE.CylinderGeometry(.01, .014, 1, 5).translate(0, .5, 0), st.mat('#4c9a2e', { spec: 0 }), stem)); g.children.forEach(c => { c.userData.noInk = !rich(st); }); return g; }
// kind: 'round' | 'pine' | 'palm' | 'birch' | 'autumn'
export function tree(st, { kind = 'round', h = 5, color, seed = 1 } = {}) {
  const r = rng(seed * 77 + 5), fancy = rich(st), g = group(), bark = kind === 'birch' ? '#e9e4d8' : '#7a4a2a', main = color || { round: '#57a52f', pine: '#2c7a45', palm: '#4fae4a', birch: '#8cc63f', autumn: '#e8862e' }[kind];
  const barkM = st.mat(bark, { spec: 0, surface: st.S.mat === 'toon' ? undefined : 'bark', rough: .9 }), leafM = st.mat('#ffffff', { spec: 0, thin: .5, flat: true, rough: .8, vc: false, tree: 1 });
  const limb = (a, b, r0, r1, bend = .1) => { const c = curve([a, lerp(a, b, .5).map((v, i) => v + (i === 1 ? 0 : (r() - .5) * bend * h)), b]), q = new THREE.TubeGeometry(c, 10, 1, 9), p = q.attributes.position; for (let i = 0; i <= 10; i++) { const o = c.getPointAt(i / 10), u = i / 10, R = lerp(r0, r1, u) + (a[1] === 0 ? r0 * .9 * Math.exp(-u * 11) : 0); for (let j = 0; j < 10; j++) { const k = i * 10 + j; p.setXYZ(k, o.x + (p.getX(k) - o.x) * R, o.y + (p.getY(k) - o.y) * R, o.z + (p.getZ(k) - o.z) * R); } } q.computeVertexNormals(); return q; };
  if (kind === 'pine') { g.add(merge([limb([0, 0, 0], [0, h * .5, 0], h * .035, h * .02, .02)], barkM)); const n = 5, it = [];
    for (let i = 0; i < n; i++) { const u = i / (n - 1), R = h * (.26 - .19 * u), y = h * (.2 + .62 * u), H = h * .3 * (1 - u * .3), q = new THREE.ConeGeometry(R, H, fancy ? 40 : 9, 5), p = q.attributes.position; for (let k = 0; k < p.count; k++) { const a = Math.atan2(p.getZ(k), p.getX(k)), low = .5 - p.getY(k) / H; const w = 1 + low * .12 * Math.sin(a * 9 + i * 2); p.setX(k, p.getX(k) * w); p.setZ(k, p.getZ(k) * w); p.setY(k, p.getY(k) - low * low * .06 * h * (.5 + .5 * Math.sin(a * 9 + i * 2))); } q.computeVertexNormals(); g.add(mesh(q, st.mat(mix(main, '#bfe07a', u * .22), { spec: 0, flat: true, rough: .85 }), [0, y + H / 2 - h * .06, 0])); }
    return g; }
  if (kind === 'palm') { const top = [h * .12, h, 0]; g.add(merge([limb([0, 0, 0], top, h * .03, h * .022, .06)], barkM)); const fr = []; for (let i = 0; i < 11; i++) { const a = i / 11 * 6.28 + r() * .3, L = h * (.42 + r() * .1), dr = .25 + r() * .5, q = new THREE.PlaneGeometry(L, h * .11, 14, 2).translate(L / 2, 0, 0).rotateX(-Math.PI / 2), p = q.attributes.position; for (let k = 0; k < p.count; k++) { const u = p.getX(k) / L, s = p.getZ(k); p.setZ(k, s * Math.sin(Math.PI * Math.min(1, u * .9 + .12)) * (k % 2 ? 1 : .8)); p.setY(k, L * (.35 * u - (.5 + dr * .6) * u * u) - Math.abs(s) * .35); } q.computeVertexNormals(); fr.push(at3(q, ...top, 1, 0, a, 0)); } g.add(merge(fr, st.mat(main, { double: true, thin: .5, spec: 0 }))); return g; }
  const y0 = h * .42, br = [limb([0, 0, 0], [(r() - .5) * h * .08, h * .62, 0], h * .042, h * .022)], cl = [[0, h * .74, 0, h * .24]];
  for (let i = 0; i < 6; i++) { const a = i / 6 * 6.28 + r(), R = h * (.17 + r() * .06), y = h * (.52 + r() * .22), p = [Math.cos(a) * R, y, Math.sin(a) * R]; br.push(limb([0, y0 + r() * h * .08, 0], p, h * .02, h * .009, .04)); cl.push([...p, h * (.13 + r() * .05)]); }
  g.add(merge(br, barkM));
  if (!fancy) { const cr = cl.map(([x, y, z, R], i) => at3(lump(R * 1.18, seed + i, .2, st.S.flat ? 2 : 6), x, y, z)); g.add(merge(cr, st.mat(main, { spec: 0, flat: true }))); return g; }
  const inner = cl.map(([x, y, z, R], i) => at3(lump(R * .86, seed + i, .14, 7), x, y, z)); g.add(merge(inner, st.mat(mix(main, '#16381a', .45), { spec: 0, rough: .95 })));
  const leaf = new THREE.PlaneGeometry(1, 1.5, 2, 2), lp = leaf.attributes.position; for (let i = 0; i < 9; i++) { const y = lp.getY(i), x = lp.getX(i); lp.setX(i, x * (Math.abs(y) > .7 ? .25 : 1)); lp.setZ(i, Math.abs(x) * .4 - y * y * .15); } leaf.computeVertexNormals();
  const it = [], d = new THREE.Vector3(), e = new THREE.Euler(), qn = new THREE.Quaternion(), qr = new THREE.Quaternion(), Z = new THREE.Vector3(0, 0, 1);
  for (const [x, y, z, R] of cl) for (let i = 0, n = Math.round(R / h * 2600); i < n; i++) { const v = 1 - 2 * (i + .5) / n, a = i * 2.39996, q = Math.sqrt(1 - v * v); d.set(Math.cos(a) * q, v, Math.sin(a) * q); qn.setFromUnitVectors(Z, d.clone().add(new THREE.Vector3((r() - .5) * .9, .5 + (r() - .5) * .5, (r() - .5) * .9)).normalize()); qr.setFromAxisAngle(Z, r() * 6.28); e.setFromQuaternion(qn.multiply(qr)); const k = R * (.9 + r() * .2), up = .5 + .5 * v; it.push({ p: [x + d.x * k, y + d.y * k, z + d.z * k], r: [e.x, e.y, e.z], s: h * .021 * (.8 + r() * .6), c: mix(mix(main, '#1f5a22', .4 * (1 - up)), '#d9ee7a', up * r() * .45) }); }
  g.add(scatter(leaf, st.mat('#ffffff', { double: true, thin: .7, spec: 0, rough: .7 }), it)); return g; }
export const bush = (st, { r = .8, color = '#4d9c33', seed = 1 } = {}) => { const g = tree(st, { h: r * 5, color, seed }); g.children[0].visible = false; const w = group(g); g.position.y = -r * 2.55; g.scale.set(1.15, 1, 1.1); return w; };
export const cloud = (st, { w = 6, seed = 1 } = {}) => { const r = rng(seed * 31), gs = []; for (let i = 0; i < 7; i++) { const u = i / 6 * 2 - 1, R = w * (.13 + .13 * (1 - u * u)) * (.8 + r() * .4); gs.push(at3(lump(R, seed + i, st.S.flat ? .1 : .14, st.S.flat ? 2 : 8), u * w * .4, R * .55, (r() - .5) * w * .12, [1, .8, .9])); }
  const m = noShadow(mesh(merge(gs, st.mat('#ffffff')).geometry, st.mat('#ffffff', { spec: 0, flat: true, rough: 1, glow: st.S.dark ? .05 : .28 }))); m.receiveShadow = false; return m; };
export const rock = (st, { r = .5, color = '#9a978f', seed = 1 } = {}) => { const m = mesh(lump(r, seed, .3, rich(st) ? 10 : 2, 1.3), st.mat(color, { spec: 0, flat: true, surface: st.S.mat === 'toon' ? undefined : 'stone' })); m.scale.y = .7; m.position.y = r * .4; return group(m); };
export function fence(st, { from = [-8, 0], to = [8, 0], color = '#9a5b34', kind = 'rail', h = 1.15, gap = 2 } = {}) {
  const L = Math.hypot(to[0] - from[0], to[1] - from[1]), n = Math.max(1, Math.round(L / (kind === 'picket' ? .42 : gap))), G = [], o = group(), W = (seed, len, a, b, r) => { const g = box(a, len, b, r); return g; };
  for (let i = 0; i <= n; i++) { const x = L * i / n; if (kind === 'picket') G.push(at3(extrude([[-.13, 0], [.13, 0], [.13, h * .85], [0, h], [-.13, h * .85]], .08, .02), x, 0, 0, 1, 0, 0, (hash(i) - .5) * .05)); else { G.push(at3(W(i, h * 1.08, .2, .2, .04), x, 0, 0, 1, (hash(i + 4) - .5) * .06, hash(i) * .2, (hash(i) - .5) * .07)); G.push(at3(box(.26, .07, .26, .03), x, h * 1.07, 0)); } }
  for (const y of kind === 'picket' ? [.3, .7] : [.38, .8]) if (kind === 'picket') G.push(at3(box(L, .1, .07, .02), L / 2, h * y - .05, -.07)); else for (let i = 0; i < n; i++) G.push(at3(box(L / n + .1, .15, .09, .03), L * (i + .5) / n, h * y, .1, 1, 0, 0, (hash(i * 3 + y) - .5) * .035));
  o.add(merge(G, st.mat(color, { spec: 0, surface: st.S.mat === 'soft' ? 'wood' : undefined }))); o.position.set(from[0], 0, from[1]); o.rotation.y = -Math.atan2(to[1] - from[1], to[0] - from[0]); return o; }
export function windowUnit(st, { w = 1.1, h = 1.4, frame = '#fbf6ea', glass = '#35454f', lit = false, cross = true } = {}) { const t = .11, G = [at3(box(w + t * 2, t, .2, .02), 0, 0, 0), at3(box(w + t * 2, t, .2, .02), 0, h - t, 0), at3(box(t, h, .2, .02), -w / 2 - t / 2, 0, 0), at3(box(t, h, .2, .02), w / 2 + t / 2, 0, 0), at3(box(w + t * 4, .07, .34, .02), 0, -.06, .06)]; if (cross) G.push(at3(box(.06, h - t, .1, .01), 0, 0, 0), at3(box(w, .06, .1, .01), 0, h * .5, 0));
  return group(merge(G, st.mat(frame, { spec: 0 })), mesh(new THREE.PlaneGeometry(w, h), st.mat(lit ? '#ffd98a' : glass, lit ? { glow: st.S.dark ? 1.6 : .25, spec: 0 } : { rough: .08, spec: 0 }), [0, h / 2, -.03])); }
// kind: 'house' | 'barn' | 'shop' | 'tower'. Front faces +z, origin at the ground centre.
export function building(st, { kind = 'house', w = 6, d = 5, h = 3.4, wall, roof, trim = '#fbf6ea', floors = 1, seed = 1, lit = false, sign = null } = {}) {
  const g = group(); wall ||= { house: '#f0d9ac', barn: '#c62f2b', shop: '#e8c7a0', tower: '#c9b7a6' }[kind]; roof ||= { house: '#c4492a', barn: '#7c8fae', shop: '#6b7a8a', tower: '#7b6a63' }[kind]; const W = st.mat(wall, { spec: 0 }), T = st.mat(trim, { spec: 0 }), R = st.mat(roof, { spec: 0 }), H = h * floors;
  const prof = kind === 'barn' ? [[-w / 2, H], [-w * .39, H + w * .23], [0, H + w * .37], [w * .39, H + w * .23], [w / 2, H]] : kind === 'house' ? [[-w / 2, H], [0, H + w * .36], [w / 2, H]] : [[-w / 2, H], [w / 2, H]];
  g.add(mesh(extrude([[-w / 2, 0], ...prof, [w / 2, 0]].reverse(), d, .02), W));
  if (prof.length > 2) { const up = [], n = prof.length - 1, ov = .32; prof.forEach((p, i) => { up.push([p[0] + (i === 0 ? -ov : i === n ? ov : 0), p[1] + (i === 0 || i === n ? -ov * .75 : 0)]); }); g.add(mesh(extrude([...up.map(p => [p[0], p[1] + .2]), ...up.slice().reverse().map(p => [p[0], p[1] + .01])], d + .8, .03), R)); // roof slab plus white edge boards
    g.add(mesh(extrude([...up.map(p => [p[0] * .995, p[1] + .02]), ...up.slice().reverse().map(p => [p[0] * .97, p[1] - .17])], d + .5, .01), T)); }
  else g.add(mesh(box(w + .3, .35, d + .3, .05), R, [0, H, 0]), mesh(box(w + .12, .16, d + .12, .03), T, [0, H - .3, 0]));
  if (kind === 'barn') { const L = []; for (let x = -w / 2 + .3; x < w / 2; x += .42) L.push(at3(box(.035, H - .1, .03, .01), x, .05, d / 2 + .025)); for (let z = -d / 2 + .3; z < d / 2; z += .42) for (const s of [-1, 1]) L.push(at3(box(.03, H - .1, .035, .01), s * (w / 2 + .025), .05, z)); g.add(merge(L, st.mat(mix(wall, '#3a0a0a', .3), { spec: 0 })));
    const D = [], dw = w * .36, dh = H * .82, z = d / 2 + .08; for (const [x, y, a, b] of [[0, 0, dw, .14], [0, dh - .14, dw, .14], [-dw / 2 + .07, 0, .14, dh], [dw / 2 - .07, 0, .14, dh], [0, 0, .12, dh]]) D.push(at3(box(a, b, .1, .02), x, y, z)); const di = Math.hypot(dw / 2, dh), an = Math.atan2(dh, dw / 2); for (const s of [-1, 1]) D.push(at3(box(di * .94, .12, .08, .02).translate(0, -.06, 0), s * dw / 4, dh / 2, z, 1, 0, 0, s * an)); for (const x of [-w / 2, w / 2]) D.push(at3(box(.2, H, .2, .03), x, 0, d / 2)); g.add(merge(D, T));
    const lo = windowUnit(st, { w: w * .15, h: w * .14 }); lo.position.set(0, H + w * .08, d / 2 + .06); g.add(lo); for (const s of [-1, 1]) for (let i = 0, n = Math.max(1, Math.floor(d / 2.6)); i < n; i++) { const q = windowUnit(st, { w: .8, h: 1.1 }); q.position.set(s * (w / 2 + .06), H * .36, -d / 2 + d * (i + .5) / n); q.rotation.y = s * Math.PI / 2; g.add(q); } return g; }
  const cols = Math.max(2, Math.round(w / 1.9)), door = Math.floor(cols / 2); for (let f = 0; f < floors; f++) for (let c = 0; c < cols; c++) { const x = -w / 2 + w * (c + .5) / cols; if (f === 0 && (c === door || kind === 'shop')) continue; const q = windowUnit(st, { w: Math.min(1.1, w / cols * .52), h: h * .42, lit: lit && hash(seed * 9 + f * 5 + c) > .45 }); q.position.set(x, f * h + h * .32, d / 2 + .06); g.add(q); }
  const dx = kind === 'shop' ? w * .32 : -w / 2 + w * (door + .5) / cols, dm = ['#2f6f7a', '#8a3b2a', '#3e5c86', '#c98a2b'][seed % 4]; g.add(mesh(box(1.15, h * .68, .1, .03), T, [dx, 0, d / 2 + .02]), mesh(box(.95, h * .64, .12, .03), st.mat(dm, { spec: 0 }), [dx, 0, d / 2 + .05]), mesh(ball(.05, 12), st.mat('#e8c34a', { metal: 1, rough: .3 }), [dx + .34, h * .32, d / 2 + .16]), mesh(box(1.5, .14, .7, .03), st.mat('#b9b3a8', { spec: 0 }), [dx, 0, d / 2 + .35]));
  if (kind === 'shop') { const q = windowUnit(st, { w: w * .5, h: h * .52, lit, cross: false }); q.position.set(-w * .16, h * .16, d / 2 + .06); g.add(q); const n = 9, aw = w * .96; for (let i = 0; i < n; i++) { const s = mesh(box(aw / n, .06, 1.1, .02).translate(0, 0, .5), st.mat(i % 2 ? '#ffffff' : dm, { spec: 0 }), [-aw / 2 + aw * (i + .5) / n, h * .84, d / 2]); s.rotation.x = .42; g.add(s); } }
  if (sign) { const s = mesh(box(w * .8, .62, .14, .06), st.mat('#ffffff', { spec: 0, map: tex(1024, 128, (c, a, b) => { c.fillStyle = dm; c.fillRect(0, 0, a, b); c.fillStyle = '#fff8e6'; c.font = '800 92px "Figtree Variable"'; c.textAlign = 'center'; c.textBaseline = 'middle'; c.fillText(sign, a / 2, b / 2 + 6); }) }), [0, h * .98, d / 2 + .1]); s.geometry = new THREE.BoxGeometry(w * .8, .62, .14).translate(0, .31, 0); g.add(s); }
  if (kind === 'house') g.add(mesh(box(.6, w * .3, .6, .04), st.mat('#a4553d', { spec: 0 }), [w * .27, H + w * .1, -d * .2]), mesh(box(.74, .12, .74, .03), T, [w * .27, H + w * .4, -d * .2])); return g; }
export const haybale = (st, r = .75) => { const g = group(mesh(new THREE.CylinderGeometry(r, r, r * 1.5, 40).rotateZ(Math.PI / 2), st.mat('#dcae3f', { spec: 0, surface: st.S.mat === 'toon' ? undefined : 'felt' }), [0, r, 0])); for (const s of [-1, 1]) for (const k of [.3, .55, .8]) { const t = mesh(new THREE.TorusGeometry(r * k, .022, 6, 40).rotateY(Math.PI / 2), st.mat('#b98524', { spec: 0 }), [s * r * .752, r, 0]); g.add(t); } return g; };
export const lamp = (st, { h = 4.4, on = true } = {}) => group(mesh(lathe([[0, 0], [.26, 0], [.26, .16], [.12, .4], [.07, .6], [.06, h], [0, h]], .04), st.mat('#2f3a44', { spec: 0 })), mesh(lathe([[0, 0], [.12, 0], [.28, .55], [0, .55]], .03), st.mat('#ffe6a6', { glow: on ? 1.8 : .1, spec: 0 }), [0, h, 0]), mesh(lathe([[0, 0], [.36, 0], [.08, .24], [0, .26]], .03), st.mat('#2f3a44', { spec: 0 }), [0, h + .55, 0]));

// ---------- whole places. Each takes a seed and colours so two films never share a set. ----------
export function meadow(st, { seed = 1, avoid = [], barn = true, trees = 9, grassN = 26000, land = {}, wood = '#9a5b34' } = {}) {
  const g = group(), L = ground(st, { seed, ...land }), y = L.userData.y, r = rng(seed * 13), put = (o, x, z, ry = 0) => { o.position.set(x, y(x, z), z); o.rotation.y = ry; g.add(o); return o; }; g.add(L, grass(st, L, { n: grassN, avoid, seed }), flowers(st, L, { avoid, seed: seed + 3 }));
  if (barn) put(building(st, { kind: 'barn', w: 9, d: 13, h: 4 }), -6, -17, .95); g.add(fence(st, { from: [-16, -6.5], to: [18, -6.5], color: wood }));
  for (let i = 0; i < trees; i++) { const a = -1.15 + 2.3 * i / (trees - 1) + (r() - .5) * .12, R = 21 + r() * 20, x = Math.sin(a) * R, z = -Math.cos(a) * R; if (barn && Math.hypot(x + 6, z + 17) < 10) continue; put(tree(st, { h: 6 + r() * 4, seed: seed + i, kind: i % 4 === 3 ? 'pine' : 'round' }), x, z, r() * 6); }
  const cs = [0, 1, 2, 3].map(i => { const c = cloud(st, { w: 13 + r() * 9, seed: seed + i }); c.position.set(-46 + i * 30 + r() * 8, 20 + r() * 12, -85); g.add(c); return c; }); for (let i = 0; i < 6; i++) put(rock(st, { r: .16 + r() * .2, seed: i }), (r() - .5) * 14, -5.4 + r() * 1.2);
  return { group: g, y, update: t => cs.forEach((c, i) => { c.position.x += 0; c.position.x = -46 + i * 30 + t * .35; }) }; }
export function street(st, { seed = 1, lit = st.S.dark, walls = ['#e9b98a', '#a9c6c0', '#e6d6ae', '#d98f78', '#b8b1d6'], signs = ['BAKERY', 'BOOKS', 'CAFE'] } = {}) {
  const g = group(), r = rng(seed * 7), road = mesh(new THREE.PlaneGeometry(120, 9).rotateX(-Math.PI / 2), st.mat('#5d6472', { spec: 0, rough: .9 }), [0, 0, 6]); road.castShadow = false; const walk = mesh(box(120, .22, 5, .04), st.mat('#cfc6b6', { spec: 0 }), [0, 0, -1]); g.add(road, walk, mesh(box(120, .24, .3, .03), st.mat('#a79f92', { spec: 0 }), [0, 0, 1.6]));
  const seams = []; for (let x = -40; x < 40; x += 1.6) seams.push(at3(new THREE.BoxGeometry(.035, .01, 4.6), x, .222, -1)); seams.push(at3(new THREE.BoxGeometry(90, .01, .035), 0, .222, -1)); g.add(merge(seams, st.mat('#a79f92', { spec: 0 }))); const dash = []; for (let x = -40; x < 40; x += 3.2) dash.push(at3(new THREE.BoxGeometry(1.6, .02, .16), x, .01, 6)); g.add(merge(dash, st.mat('#f4efe0', { spec: 0 })));
  let x = -21; for (let i = 0; i < 7; i++) { const w = 5 + Math.round(r() * 3), shop = i % 2 === 0, f = 2 + Math.floor(r() * 2), b = building(st, { kind: 'tower', w, d: 6, h: 3.1, floors: f + (shop ? 0 : 0), wall: walls[(i + seed) % walls.length], seed: seed + i, lit }); b.position.set(x + w / 2, .2, -6.6); if (shop) { const s = building(st, { kind: 'shop', w: w - .3, d: 1, h: 3.1, wall: mix(walls[(i + seed) % walls.length], '#5a3a2a', .25), seed: seed + i, lit, sign: signs[(i / 2 | 0) % signs.length] }); s.position.set(x + w / 2, .21, -3.9); g.add(s); } g.add(b); x += w + .15; }
  for (let i = -2; i <= 2; i++) { const l = lamp(st, { on: lit }); l.position.set(i * 8 + 3.6, .2, .9); g.add(l); const t = tree(st, { h: 4.2, seed: seed + i + 5 }); t.position.set(i * 12 + 6, .2, .7); g.add(t, mesh(box(1.1, .26, 1.1, .05), st.mat('#8d8474', { spec: 0 }), [i * 12 + 6, .1, .7])); }
  for (let i = 0; i < 4; i++) { const c = cloud(st, { w: 14, seed: seed + i }); c.position.set(-40 + i * 27, 26 + r() * 8, -70); g.add(c); } return { group: g, y: () => .22, update() {} }; }
export function room(st, { seed = 1, wall = '#86b3a8', floor = '#b97f4c', rug = '#e8d3a8', accent = '#d9643f', view = '#9fdcf5' } = {}) {
  const g = group(), r = rng(seed), W = st.mat(wall, { spec: 0 }), T = st.mat('#fbf4e4', { spec: 0 }), planks = []; for (let i = 0; i < 26; i++) for (let k = 0; k < 4; k++) planks.push({ p: [-9.4 + i * .75, -.1, -5 + k * 4.4 + (i % 2) * 1.6 - 1], s: 1, c: mix(floor, i % 3 ? '#5e3518' : '#f0c48c', r() * .28) }); g.add(scatter(box(.73, .1, 4.38, .02), st.mat('#ffffff', { spec: 0, surface: st.S.mat === 'soft' ? 'wood' : undefined }), planks));
  g.add(mesh(new THREE.PlaneGeometry(30, 12), W, [0, 6, -6]), mesh(box(30, .5, .16, .03), T, [0, 0, -5.9]), mesh(box(30, .12, .14, .03), T, [0, 2.3, -5.92])); const pan = []; for (let x = -9; x <= 9; x += 1.5) pan.push(at3(box(.1, 1.75, .06, .02), x, .5, -5.95)); g.add(merge(pan, T));
  const win = windowUnit(st, { w: 3, h: 3.4, glass: view }); win.position.set(-2.8, 2.9, -5.85); g.add(win); for (const s of [-1, 1]) { const c = []; for (let i = 0; i < 6; i++) c.push(at3(new THREE.CylinderGeometry(.14, .17, 4.3, 14), -2.8 + s * (1.75 + i * .17), 4.6, -5.6 + (i % 2) * .08)); g.add(merge(c, st.mat(accent, { spec: 0, thin: .3 }))); } g.add(mesh(new THREE.CylinderGeometry(.06, .06, 6, 12).rotateZ(Math.PI / 2), st.mat('#8a5a33'), [-2.8, 6.8, -5.55]));
  const sh = group(); for (let k = 0; k < 3; k++) { sh.add(mesh(box(3.4, .12, .8, .03), st.mat('#8a5a33', { spec: 0 }), [0, k * 1.25, 0])); let x = -1.5; while (x < 1.25) { const w = .16 + r() * .16, q = mesh(box(w, .7 + r() * .3, .55, .02), st.mat(['#d9643f', '#2f6f7a', '#f0c14b', '#4a5d8a', '#a9c08f', '#f3e6cf'][Math.floor(r() * 6)], { spec: 0 }), [x + w / 2, k * 1.25 + .12, 0]); if (r() < .12) q.rotation.z = -.14; sh.add(q); x += w + .02 + (r() < .15 ? .35 : 0); } } sh.position.set(3.2, 2.9, -5.4); g.add(sh);
  g.add(mesh(new THREE.CylinderGeometry(3.6, 3.6, .06, 72), st.mat(rug, { spec: 0, surface: st.S.mat === 'toon' ? undefined : 'felt' }), [0, .03, 0]), mesh(new THREE.TorusGeometry(3.3, .07, 8, 80).rotateX(Math.PI / 2), st.mat(accent, { spec: 0 }), [0, .05, 0]));
  const pl = group(mesh(lathe([[0, 0], [.42, 0], [.55, .8], [.6, .8], [.6, .95], [0, .95]]), st.mat('#f3e9d8'))); for (let i = 0; i < 9; i++) { const l = mesh(extrude([[0, 0], [.2, .5], [.16, 1.1], [0, 1.6], [-.16, 1.1], [-.2, .5]], .03, .01), st.mat('#4d9a4a', { spec: 0, thin: .4 }), [0, .85, 0]); l.rotation.set(.35 + r() * .35, i * .7, 0, 'YXZ'); pl.add(l); } pl.position.set(5.6, 0, -4.4); g.add(pl); return { group: g, y: () => 0, update() {} }; }
export function seabed(st, { seed = 1, sand = '#e7cf9a', water = '#1289b8', plants = ['#e4577a', '#f29a3c', '#5cc08a', '#8a6fe0'] } = {}) {
  st.sky(water, mix(water, '#ffffff', .45), [mix(water, '#ffffff', .22), 9, 42]); const g = group(), L = ground(st, { color: sand, color2: mix(sand, '#9c7a4a', .3), hills: 7, flat: 9, seed }), y = L.userData.y, r = rng(seed * 3); g.add(L); const weeds = [];
  for (let i = 0; i < 90; i++) { const a = r() * 6.28, R = 4.2 + r() * 17, x = Math.cos(a) * R, z = Math.sin(a) * R - 5, c = plants[i % plants.length]; if (z > 1.5) continue; const o = group(); if (i % 3 === 0) for (let k = 0; k < 7; k++) { const q = mesh(new THREE.CapsuleGeometry(.09 + r() * .05, .7 + r() * .9, 8, 14).translate(0, .6, 0), st.mat(c)); q.rotation.set((r() - .5) * 1.1, 0, (r() - .5) * 1.1); o.add(q); } else if (i % 3 === 1) { o.add(rock(st, { r: .5 + r() * .7, color: mix('#7a8aa0', c, .25), seed: i }), mesh(lump(.35, i, .3, 6, 3), st.mat(c), [.4, .5, .3])); } else for (let k = 0; k < 6; k++) { const q = mesh(extrude([[-.1, 0], [.1, 0], [.14, 1], [.03, 2.2], [-.12, 1.1]], .03, .01), st.mat(mix('#2f9a6a', c, .15), { thin: .5, spec: 0 }), [(r() - .5) * .7, 0, (r() - .5) * .5]); q.scale.y = .7 + r() * .9; q.userData.q = r() * 6; weeds.push(q); o.add(q); } o.position.set(x, y(x, z), z); g.add(o); }
  const bub = Array.from({ length: 26 }, (_, i) => { const b = mesh(ball(.05 + r() * .12, 18), st.mat('#dff8ff', { opacity: .1 }), [0, 0, 0]); b.userData = { x: (r() - .5) * 12, z: -r() * 8, q: r() * 9, v: .6 + r() * .8 }; g.add(b); return b; });
  return { group: g, y, update: t => { weeds.forEach(w => { w.rotation.z = .16 * Math.sin(t * 1.3 + w.userData.q); }); bub.forEach(({ position: p, userData: u }) => p.set(u.x + .2 * Math.sin(t * 2 + u.q), (u.q + t * u.v) % 9, u.z)); } }; }
```

### `kit/creatures.js`

Animals, feathers, fur, eyes, legs, mouth shapes.

```js file=kit/creatures.js
import { THREE, V, at3, ball, box, curve, extrude, group, hash, lathe, merge, mesh, noInk, softTube, tex } from './parts.js';
import { clamp, ease, lerp, noise, rng } from './motion.js';
// Living things that are built and posed in code. Animals face +x, people face +z, feet on y = 0. Call .pose({...}) every frame.
const rich = st => st.S.mat === 'soft' || st.S.mat === 'gloss' || st.S.mat === 'clay', X = new THREE.Vector3(0, 0, 1);
const mixc = (a, b, u) => '#' + new THREE.Color(a).lerp(new THREE.Color(b), u).getHexString();
// A body made of oval rings along a bent line. rings: [[x, y, halfWidth, halfHeight, z?], ...]. set(rings) re-poses it, at(u, a) gives a point on the skin.
export function sweep(material, { segs = 72, rad = 48 } = {}) {
  const m = mesh(new THREE.BufferGeometry(), material); m.frustumCulled = false; const n = (segs + 1) * (rad + 1), P = new Float32Array(n * 3), idx = []; let F = [], first = true;
  for (let i = 0; i < segs; i++) for (let j = 0; j < rad; j++) { const k = i * (rad + 1) + j; idx.push(k, k + 1, k + rad + 1, k + 1, k + rad + 2, k + rad + 1); }
  m.geometry.setAttribute('position', new THREE.BufferAttribute(P, 3)); m.geometry.setIndex(idx);
  const frame = u => { const f = clamp(u) * segs, i = Math.min(segs - 1, Math.floor(f)), k = f - i, A = F[i], B = F[i + 1]; return { c: A.c.clone().lerp(B.c, k), t: A.t.clone().lerp(B.t, k).normalize(), s: A.s, n: A.n.clone().lerp(B.n, k).normalize(), w: lerp(A.w, B.w, k), h: lerp(A.h, B.h, k) }; };
  m.userData.set = rings => { const c = curve(rings.map(r => [r[0], r[1], r[4] || 0])), w = rings.map(r => r[2]), h = rings.map(r => r[3]), N = rings.length - 1; F = [];
    const cr = (a, u) => { const f = u * N, i = Math.min(N - 1, Math.floor(f)), k = f - i, p = j => a[Math.max(0, Math.min(N, j))]; const [p0, p1, p2, p3] = [p(i - 1), p(i), p(i + 1), p(i + 2)]; return Math.max(.0005, .5 * (2 * p1 + (p2 - p0) * k + (2 * p0 - 5 * p1 + 4 * p2 - p3) * k * k + (3 * p1 - p0 - 3 * p2 + p3) * k * k * k)); };
    for (let i = 0; i <= segs; i++) { const u = .5 - .5 * Math.cos(Math.PI * i / segs), uu = lerp(i / segs, u, .7), t = c.getTangent(uu), s = X.clone().addScaledVector(t, -X.dot(t)).normalize(); F.push({ c: c.getPoint(uu), t, s, n: new THREE.Vector3().crossVectors(s, t), w: cr(w, uu), h: cr(h, uu) });
      for (let j = 0; j <= rad; j++) { const a = j / rad * Math.PI * 2, f = F[i], q = f.c.clone().addScaledVector(f.s, Math.cos(a) * f.w).addScaledVector(f.n, Math.sin(a) * f.h); P.set([q.x, q.y, q.z], (i * (rad + 1) + j) * 3); } }
    m.geometry.attributes.position.needsUpdate = true; m.geometry.computeVertexNormals(); const nm = m.geometry.attributes.normal; for (let i = 0; i <= segs; i++) { const a = i * (rad + 1), b = a + rad, x = nm.getX(a) + nm.getX(b), y = nm.getY(a) + nm.getY(b), z = nm.getZ(a) + nm.getZ(b), l = Math.hypot(x, y, z) || 1; nm.setXYZ(a, x / l, y / l, z / l); nm.setXYZ(b, x / l, y / l, z / l); }
    if (first) { m.geometry.setAttribute('rest', new THREE.BufferAttribute(P.slice(), 3)); first = false; } };
  m.userData.at = (u, a, lift = 0) => { const f = frame(u), nr = f.s.clone().multiplyScalar(Math.cos(a) / f.w).addScaledVector(f.n, Math.sin(a) / f.h).normalize(); return { p: f.c.clone().addScaledVector(f.s, Math.cos(a) * f.w).addScaledVector(f.n, Math.sin(a) * f.h).addScaledVector(nr, lift), n: nr, t: f.t, f }; };
  return m; }
// Overlapping rows of feathers, scales or fur that follow a sweep. rows run from the free end to the root so each row covers the next.
export function coat(sw, geo, material, { from = 0, to = 1, rows = 20, per = 22, size = .2, width = 1, lift = .35, color, arc = [0, Math.PI * 2], seed = 1, dir = -1 } = {}) {
  const it = [], r = rng(seed); for (let i = 0; i < rows; i++) for (let j = 0; j < per; j++) { const u = lerp(from, to, (i + .5) / rows + (r() - .5) * .35 / rows), full = arc[1] - arc[0] > 6.2, a = lerp(arc[0], arc[1], (j + (i % 2) * .5 + (r() - .5) * .3) / (full ? per : per - .5)); it.push({ u, a, q: r(), z: r() }); }
  const m = new THREE.InstancedMesh(geo, material, it.length), M = new THREE.Matrix4(), B = new THREE.Matrix4(), S = new THREE.Vector3(), c = new THREE.Color(); m.castShadow = m.receiveShadow = true; m.frustumCulled = false; it.forEach((q, i) => m.setColorAt(i, c.set(color ? color(q.u, q.a, q.q) : '#ffffff')));
  m.userData.set = () => { const F = typeof size === 'function' ? size : () => size; it.forEach((q, i) => { const s = sw.userData.at(q.u, q.a, .004), L = F(q.u, q.a) * (.88 + q.z * .24), y = s.t.clone().multiplyScalar(dir).addScaledVector(s.n, lift + (q.q - .5) * .12); y.addScaledVector(s.n, 0).normalize(); const x = new THREE.Vector3().crossVectors(y, s.n).normalize(), z = new THREE.Vector3().crossVectors(x, y); M.makeBasis(x, y, z).setPosition(s.p); B.makeScale(L * width, L, L); m.setMatrixAt(i, M.multiply(B)); }); m.instanceMatrix.needsUpdate = true; };
  return m; }
// One feather, root at 0, tip at y = 1. tone(u, side) returns brightness or colour for painting edges and centres.
export const feather = ({ w = .34, tip = 1.4, bend = .18, tone = () => '#ffffff', rows = 8, cols = 4 } = {}) => { const P = [], C = [], I = [], c = new THREE.Color(); for (let i = 0; i <= rows; i++) for (let j = -cols; j <= cols; j++) { const u = i / rows, s = j / cols, W = w * Math.pow(Math.sin(Math.PI * Math.min(1, u * .86 + .14)), 1 / tip) * (u > .98 ? .12 : 1); P.push(s * W, u, bend * u * u * -.6 + .1 * (1 - s * s) * Math.sin(Math.PI * u)); c.set(tone(u, Math.abs(s))); C.push(c.r, c.g, c.b); if (i < rows && j < cols) { const k = i * (2 * cols + 1) + j + cols; I.push(k, k + 1, k + 2 * cols + 1, k + 1, k + 2 * cols + 2, k + 2 * cols + 1); } }
  const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.Float32BufferAttribute(P, 3)); g.setAttribute('color', new THREE.Float32BufferAttribute(C, 3)); g.setIndex(I); g.computeVertexNormals(); return g; };
// Knee or elbow position for two bones. pole says which way it bends.
export const ik = (a, b, l1, l2, pole) => { const A = V(a), B = V(b), d = B.clone().sub(A), L = clamp(d.length(), .001, (l1 + l2) * .999), x = (l1 * l1 - l2 * l2 + L * L) / (2 * L), h = Math.sqrt(Math.max(0, l1 * l1 - x * x)), n = d.normalize(), p = V(pole).addScaledVector(n, -V(pole).dot(n)).normalize(); return A.addScaledVector(n, x).addScaledVector(p, h).toArray(); };
// Foot path for a walk: phase 0-1. Returns [forward, lift]. duty = share of time on the ground, where it moves back exactly with the body.
export const step = (ph, stride = 1, lift = .3, duty = .6) => { const p = ph - Math.floor(ph); if (p < duty) return [stride * (.5 - p / duty), 0]; const u = (p - duty) / (1 - duty); return [stride * (ease.inOut(u) - .5), lift * Math.sin(Math.PI * u) ** 1.2]; };
// Detailed eye looking along +z: white, coloured iris with dark ring, pupil, wet glint, lids that blink.
export function eye(st, { r = .12, iris = '#4a86c5', white = '#fdfbf6', lid = '#e8b48f', pupil = .5, size = .62, slit = false, lash = false } = {}) {
  const T = tex(256, 256, (g, w) => { const h = w / 2, gr = g.createRadialGradient(h, h, h * .15, h, h, h); gr.addColorStop(0, mixc(iris, '#ffffff', .35)); gr.addColorStop(.55, iris); gr.addColorStop(.85, mixc(iris, '#000000', .5)); gr.addColorStop(1, '#120d12'); g.fillStyle = gr; g.beginPath(); g.arc(h, h, h, 0, 7); g.fill(); if (st.S.mat !== 'toon') { g.globalAlpha = .28; for (let i = 0; i < 70; i++) { const a = i / 70 * 6.283; g.strokeStyle = i % 2 ? '#ffffff' : '#000000'; g.lineWidth = 1.6; g.beginPath(); g.moveTo(h + Math.cos(a) * h * .45, h + Math.sin(a) * h * .45); g.lineTo(h + Math.cos(a) * h * (.7 + hash(i) * .2), h + Math.sin(a) * h * (.7 + hash(i) * .2)); g.stroke(); } g.globalAlpha = 1; } g.fillStyle = '#0c090d'; g.beginPath(); g.ellipse(h, h, h * pupil * (slit ? .3 : 1), h * pupil * (slit ? 1.5 : 1), 0, 0, 7); g.fill(); g.fillStyle = '#fff'; g.beginPath(); g.arc(h * .72, h * .66, h * .17, 0, 7); g.fill(); g.globalAlpha = .6; g.beginPath(); g.arc(h * 1.3, h * 1.36, h * .08, 0, 7); g.fill(); });
  const cap = new THREE.SphereGeometry(r * 1.012, 40, 20, 0, Math.PI * 2, 0, Math.asin(size)).rotateX(Math.PI / 2), p = cap.attributes.position, uv = cap.attributes.uv; for (let i = 0; i < p.count; i++) uv.setXY(i, .5 + p.getX(i) / (r * size * 2.03), .5 + p.getY(i) / (r * size * 2.03));
  const look = group(noInk(mesh(cap, st.mat('#ffffff', { map: T, spec: 0, rim: 0, rough: .12, plain: 1 })))), shell = q => new THREE.SphereGeometry(r * q, 36, 18, 0, Math.PI * 2, 0, Math.PI / 2), up = mesh(shell(1.07), st.mat(lid, { spec: 0, double: true, skin: .8 })), dn = mesh(shell(1.055), st.mat(lid, { spec: 0, double: true, skin: .8 })), g = group(mesh(ball(r, 36), st.mat(white, { spec: 0, rough: .15 })), look, up, dn);
  if (lash) { const l = []; for (let i = -3; i <= 3; i++) l.push(at3(new THREE.ConeGeometry(r * .05, r * .5, 6).translate(0, r * .25, 0).rotateX(1.2), Math.sin(i * .32) * r * 1.05, 0, Math.cos(i * .32) * r * 1.05, 1, 0, i * .32, 0)); up.add(noInk(merge(l, st.mat('#2a1c1c', { spec: 0 })))); }
  g.userData.set = ({ x = 0, y = 0, open = 1, squint = 0 } = {}) => { look.rotation.set(-y * .5, x * .55, 0); up.rotation.x = lerp(.16, -.72 - y * .2, clamp(open)); dn.rotation.x = Math.PI + lerp(-.1, .82, clamp(open - squint)); }; g.userData.set(); return g; }
const blink = (t, s = 0) => { const p = (t + s) % 3.4; return p > 3.24 ? Math.abs((p - 3.32) / .08) : 1; };
// Mouth shape for each letter that is being spoken: { open, wide }. Drives both 3D and 2.5D faces.
export function speaking(words, t) { const w = words.find(q => t >= q.s - .02 && t < q.e + .03); if (!w) return { open: 0, wide: 0 }; const L = w.w.toLowerCase().replace(/[^a-z]/g, '') || 'a', V1 = { a: [.95, .25], e: [.55, .7], i: [.5, .8], o: [.8, -.6], u: [.42, -.8], y: [.35, .6], w: [.25, -.9], r: [.3, -.3], m: [0, 0], b: [0, 0], p: [0, 0], f: [.1, .2], v: [.1, .2] }, f = clamp((t - w.s) / Math.max(.05, w.e - w.s)) * (L.length - .01), g = i => V1[L[clamp(i, 0, L.length - 1)]] || [.24, .25], i = Math.floor(f), k = ease.inOut(f - i), a = g(i), b = g(i + 1), e = clamp((t - w.s + .04) / .05) * clamp((w.e + .03 - t) / .05); return { open: lerp(a[0], b[0], k) * e, wide: lerp(a[1], b[1], k) * e }; }

// ---------- birds ----------
export function bird(st, { body = '#f4f3ee', hackle = ['#1d2433', '#f7f5ef'], wing = '#e9e8e4', tail = '#1f2838', legs = '#f0a02c', beak = '#f3b23c', comb = '#d9212b', iris = '#f08a1e', seed = 1 } = {}) {
  const g = group(), fancy = rich(st), sk = sweep(st.mat(fancy ? mixc(body, '#8a8f9c', .3) : body, { spec: 0, flat: false, rough: .9 }), { segs: 64, rad: 36 }), fm = c => st.mat(c, { vc: true, double: true, spec: 0, rough: .62, thin: .12, f: 1 }); g.add(sk);
  const plain = feather({ w: .5, tip: 2.6, tone: (u, s) => mixc('#ffffff', '#9aa3b5', clamp(.75 - u * 1.1) + s * s * .08) }), long = feather({ w: .19, tip: 1.05, cols: 5, tone: (u, s) => s > .55 || u > .93 ? hackle[1] : mixc(hackle[0], '#5a6a86', s < .15 ? .35 : 0) });
  const cs = fancy ? [coat(sk, plain, fm('#ffffff'), { from: .03, to: .54, rows: 18, per: 34, size: .3, lift: .17, color: (u, a, q) => mixc(body, '#c9ced8', q * .3), seed }), coat(sk, long, fm('#ffffff'), { from: .4, to: .82, rows: 17, per: 32, size: u => lerp(.46, .2, (u - .4) / .42), lift: .13, color: (u, a, q) => u < .5 && q > (u - .4) * 9 ? '#f4f3ee' : '#ffffff', seed: seed + 1 }), coat(sk, plain, fm('#ffffff'), { from: .8, to: .985, rows: 11, per: 22, size: .115, lift: .14, color: (u, a, q) => mixc(body, '#d4d8de', q * .3), seed: seed + 2 })] : []; if (cs.length) g.add(...cs);
  const wings = [-1, 1].map(s => { const w = group(), sw = sweep(st.mat(fancy ? mixc(wing, '#8a8f9c', .25) : mixc(wing, '#000000', .06), { spec: 0 }), { segs: 40, rad: 24 }); sw.userData.set([[-.78, -.12, .01, .02], [-.5, -.05, .06, .15], [-.1, .02, .1, .27], [.24, .05, .1, .26], [.42, .06, .03, .1]]); w.add(sw); if (fancy) { const c = coat(sw, feather({ w: .48, tip: 2.2, tone: (u, q) => mixc('#ffffff', '#8d97ab', clamp(.6 - u) + (u > .86 || q > .86 ? .12 : 0)) }), fm('#ffffff'), { from: .06, to: .97, rows: 11, per: 11, size: u => .3 - u * .06, lift: .13, arc: s > 0 ? [-1.35, 1.35] : [Math.PI - 1.35, Math.PI + 1.35], color: (u, a, q) => u < .3 ? mixc(wing, '#33405a', .55 * q + .1) : mixc(wing, '#c4cad6', q * .35), seed: seed + 5 }); c.userData.set(); w.add(c); } g.add(w); w.userData.s = s; return w; });
  const tl = group(), tf = feather({ w: .17, tip: 1.8, bend: .5, tone: (u, s) => mixc(tail, '#6d7f9f', s < .12 ? .35 : u * .2) }); for (let i = 0; i < 15; i++) { const f = mesh(tf, fm('#ffffff')), k = i / 14 * 2 - 1, up = (i * 7 % 15) / 14; f.scale.setScalar(.85 + up * .4); f.rotation.set(0, -Math.PI / 2 + k * .5, 0, 'YXZ'); f.rotateX(-.95 + up * .8); f.position.z = k * .1; f.rotation.y += Math.PI; tl.add(f); } g.add(tl);
  const cm = st.mat(comb, { rough: .5, skin: .9, spec: .6 }), head = group(), cb = []; for (let i = 0; i < 5; i++) cb.push(at3(ball(1, 20), -.17 + i * .085, .2 + Math.sin(i / 4 * 2.6 + .4) * .085, 0, [.062, .1 + .035 * Math.sin(i * 1.1 + .6), .042], 0, 0, .25 - i * .12)); cb.push(at3(ball(1, 20), .01, .165, 0, [.2, .075, .045])); head.add(merge(cb, cm));
  const upB = mesh(new THREE.ConeGeometry(.088, .3, 24, 6).rotateZ(-Math.PI / 2), st.mat(beak, { rough: .35 }), [.31, .015, 0]), p = upB.geometry.attributes.position; for (let i = 0; i < p.count; i++) { const u = (p.getX(i) + .15) / .3; p.setY(i, p.getY(i) * .85 - u * u * .06); p.setZ(i, p.getZ(i) * .8); } upB.geometry.computeVertexNormals(); const loB = mesh(new THREE.ConeGeometry(.06, .2, 20).rotateZ(-Math.PI / 2), st.mat(mixc(beak, '#9a4a10', .25), { rough: .35 }), [.1, 0, 0]), jaw = group(loB); jaw.position.set(.17, -.045, 0); head.add(upB, jaw);
  const wt = [-1, 1].map(s => { const w = mesh(at3(ball(1, 20), 0, -.085, 0, [.05, .1, .032]), cm, [.2, -.08, s * .035]); head.add(w); return w; }), ey = [-1, 1].map(s => { const f = mesh(at3(ball(1, 28), 0, 0, 0, [.115, .125, .05]), cm), e = eye(st, { r: .066, iris, lid: comb, pupil: .48, size: .8 }), q = group(f, e); e.position.z = .04; q.position.set(.08, .04, s * .155); q.rotation.y = s > 0 ? .42 : Math.PI - .42; head.add(q); return e; }); g.add(head);
  const lm = st.mat(legs, { rough: .55, skin: .5, spec: 0 }), th = [-1, 1].map(() => { const s = sweep(st.mat(fancy ? mixc(body, '#8a8f9c', .2) : body, { spec: 0 }), { segs: 20, rad: 20 }), c = fancy ? coat(s, plain, fm('#ffffff'), { from: .05, to: .95, rows: 8, per: 12, size: .17, lift: .2, dir: 1, color: (u, a, q) => mixc(body, '#c9ced8', q * .3), seed: 8 }) : group(); g.add(s, c); return [s, c]; });
  const sh = [-1, 1].map(() => { const s = softTube(lm, 24, 14), f = group(), G = []; for (const [a, l] of [[0, .4], [.55, .36], [-.55, .36], [Math.PI, .2]]) { for (let k = 0; k < 3; k++) G.push(at3(new THREE.CapsuleGeometry(.036 - k * .005, l / 3, 6, 12).rotateZ(Math.PI / 2), Math.cos(a) * l * (.2 + k * .33), .038 - k * .004, Math.sin(a) * l * (.2 + k * .33), 1, 0, -a, 0)); G.push(at3(new THREE.ConeGeometry(.024, .1, 10).rotateZ(-Math.PI / 2 - .3), Math.cos(a) * (l + .07), .022, Math.sin(a) * (l + .07), 1, 0, -a, 0)); } f.add(merge(G, lm)); g.add(s, f); return [s, f]; });
  // peck 0-1 brings the beak to the ground, walk = phase (distance / 0.9), flap 0-1, look -1..1, talk 0-1
  g.userData.stride = .9 / .58;
  g.userData.pose = ({ t = 0, peck = 0, walk = null, flap = 0, look = 0, talk = 0, seed: s0 = 0 } = {}) => { const mv = walk != null, bob = mv ? .05 * Math.sin(walk * 12.566) : .012 * Math.sin(t * 2.2), hb = mv ? .12 * Math.sin(walk * 12.566 + .8) : 0, P = ease.inOut(peck), br = 1 + .015 * Math.sin(t * 2.2), hx = lerp(1.0 + hb, 1.42, P), hy = lerp(2.46 + bob * .4, .3, P), hz = look * .16 * (1 - P);
    const y = 1.34 + bob, nk = [lerp(.86 + hb * .5, 1.05, P), lerp(2.02, .98, P)]; sk.userData.set([[-.98, y + .34 + P * .25, .05, .06], [-.72, y + .16 + P * .18, .26 * br, .28], [-.3, y + .0 + P * .08, .5 * br, .52], [.15, y - .02, .53 * br, .54], [.52, lerp(y + .16, y - .1, P), .43 * br, .45], [lerp(.74, .86, P), lerp(y + .45, y - .16, P), .29, .3, hz * .3], [nk[0], nk[1], .19, .2, hz * .6], [lerp(.95 + hb, 1.24, P), lerp(2.29, .6, P), .165, .18, hz], [hx, hy, .185, .2, hz], [lerp(1.12 + hb, 1.52, P), lerp(2.5 + bob * .4, .16, P), .1, .11, hz]]); cs.forEach(c => c.userData.set());
    head.position.set(hx + .02, hy + .02, hz); head.rotation.set(0, -look * .7, lerp(.02 * Math.sin(t * 1.7), -1.15, P), 'YZX'); jaw.rotation.z = -.5 * talk; wt.forEach((w, i) => { w.rotation.z = .25 * Math.sin(t * 5 + i) * (mv ? 1 : .3) + (P ? P * 1.1 : 0); }); ey.forEach((e, i) => e.userData.set({ open: blink(t, s0), x: look * (i ? 1 : -1) * .3 }));
    wings.forEach(w => { const s = w.userData.s; w.position.set(-.12, y + .08, s * .545 * br); w.rotation.set(s * (-.06 - flap * (1.15 + .55 * Math.sin(t * 26))), 0, .04 + P * -.12); }); tl.position.set(-.86, y + .36 + P * .22, 0); tl.rotation.z = .05 * Math.sin(t * 1.9) - P * .25;
    [-1, 1].forEach((s, i) => { const [fx, fy] = mv ? step(walk + i * .5, .9, .3, .58) : [0, 0], hip = [.0, y - .3, s * .25], ft = [.06 + fx, .1 + fy, s * .24], kn = ik(hip, ft, .44, .6, [-1, 0, 0]); th[i][0].userData.set([[hip[0], hip[1] + .16, .16, .22, hip[2]], [lerp(hip[0], kn[0], .45), lerp(hip[1], kn[1], .45), .16, .19, s * .26], [kn[0], kn[1] + .03, .085, .095, kn[2]], [lerp(kn[0], ft[0], .12), lerp(kn[1], ft[1], .12), .05, .055, kn[2]]]); if (fancy) th[i][1].userData.set(); sh[i][0].userData.set([[...kn], lerp(kn, ft, .5), ft], u => .052 + .014 * (Math.abs(u - .02) < .1 ? 1 : 0) + (st.S.mat === 'toon' ? 0 : .004 * Math.sin(u * 60))); sh[i][1].position.set(ft[0], ft[1] - .1, ft[2]); sh[i][1].rotation.z = mv ? -fy * 1.6 : 0; }); };
  g.userData.pose(); return g; }

// ---------- four legs ----------
export const BEASTS = {
  cow:    { L: 1.5, H: 1.75, W: .56, belly: .66, neck: [.5, .22], headL: .6, headR: .33, legR: .13, coat: '#f7f3ea', pattern: { type: 'spots', color: '#26221f', scale: 1.15, cut: .5, seed: 3 }, muzzle: '#eba9a0', ears: 'side', horns: '#e9dcc0', tail: 'tuft', hoof: '#3b322c', udder: true, iris: '#4a2f1e' },
  dog:    { L: .82, H: 1.05, W: .3, belly: .34, neck: [.3, .36], headL: .3, headR: .31, legR: .09, coat: '#d99a4e', pattern: { type: 'belly', color: '#fbeedb', y: .74 }, muzzle: '#fbeedb', nose: '#2a2020', ears: 'flop', tail: 'up', iris: '#5a3418', fur: .085 },
  cat:    { L: .74, H: .82, W: .24, belly: .27, neck: [.22, .26], headL: .05, headR: .3, legR: .07, coat: '#e8944a', pattern: { type: 'stripes', color: '#b8602a', scale: 17, y: .5 }, muzzle: '#fff3e2', nose: '#e07a7a', ears: 'point', tail: 'long', iris: '#6fae3c', slit: true, fur: .07 },
  horse:  { L: 1.35, H: 2.15, W: .42, belly: .5, neck: [.72, .82], headL: .82, headR: .25, legR: .105, coat: '#9a5a30', muzzle: '#5e3520', ears: 'point', earS: .7, mane: '#2e1c14', tail: 'hair', hoof: '#2b2320', iris: '#3a2214' },
  pig:    { L: 1.05, H: .98, W: .5, belly: .52, neck: [.3, .02], headL: .3, headR: .38, legR: .11, coat: '#f3a9a4', muzzle: '#ea8f8f', snout: true, ears: 'point', earS: 1, tail: 'curl', hoof: '#8c5a50', iris: '#4a7fb0' },
  sheep:  { L: .98, H: 1.12, W: .5, belly: .52, neck: [.34, .3], headL: .4, headR: .2, legR: .075, coat: '#f6f1e6', wool: true, face: '#4a413d', muzzle: '#4a413d', ears: 'side', tail: 'stub', hoof: '#2b2624', iris: '#c89a3a' },
  fox:    { L: .8, H: .86, W: .23, belly: .26, neck: [.28, .26], headL: .32, headR: .28, legR: .066, coat: '#e2702a', pattern: { type: 'belly', color: '#fff4e6', y: .62 }, muzzle: '#fff4e6', nose: '#231a1a', ears: 'point', tail: 'brush', sock: '#33231e', iris: '#d08a1e', slit: true, fur: .085 },
};
export function beast(st, kind = 'cow', over = {}) {
  const B = { ...BEASTS[kind], ...over }, g = group(), fancy = rich(st), base = { spec: 0, rough: .85, ...(B.pattern ? { pattern: B.pattern } : {}), ...(fancy && !B.fur ? { surface: 'felt' } : {}) }, CM = st.mat(B.coat, base), face = B.face || B.coat, hy = B.H, L = B.L, H = B.legR, R = B.headR, HL = B.headL;
  const bd = sweep(CM, { segs: 72, rad: 44 }); g.add(bd); const legM = st.mat(B.face || B.coat, base), LG = [0, 1, 2, 3].map(() => { const s = sweep(legM, { segs: 36, rad: 22 }), f = group(); if (B.hoof) f.add(mesh(lathe([[0, 0], [H * 1.12, 0], [H * .92, H * 1.15], [0, H * 1.15]], .02, 28), st.mat(B.hoof, { spec: 0, rough: .5 }))); else { const c = st.mat(B.sock || (B.pattern?.type === 'belly' ? B.pattern.color : B.coat), { spec: 0, rough: .8 }); f.add(merge([at3(ball(1, 24), H * .35, H * .55, 0, [H * 1.5, H * .75, H * 1.12]), ...[-1, 0, 1].map(k => at3(ball(1, 16), H * 1.45, H * .42, k * H * .62, [H * .52, H * .45, H * .42]))], c)); } g.add(s, f); return [s, f]; });
  // head, built along +x with its origin at the skull
  const hd = group(), hs = sweep(st.mat(face, B.face ? { spec: 0 } : { ...base, ...(B.pattern?.type === 'belly' ? { pattern: { ...B.pattern, y: -R * .28 } } : {}) }), { segs: 40, rad: 32 }); const sn = B.snout ? .95 : 1; hs.userData.set([[-R * .95, 0, .02, .02], [-R * .7, .01, R * .72, R * .72], [0, R * .08, R, R * .98], [R * .7, -R * .04, R * .78, R * .76], [R * .72 + HL * .5, -R * .26, R * .6 * sn, R * .58], [R * .66 + HL, -R * .38, R * .55 * sn, R * .48], [R * .85 + HL, -R * .42, .02, .02]]); hd.add(hs);
  const mz = st.mat(B.muzzle, { spec: 0, rough: .6, skin: .5 }), mx = R * .66 + HL; hd.add(mesh(at3(ball(1, 32), 0, 0, 0, B.nose ? [R * .4, R * .4, R * .52] : [R * .42, R * .53, R * .63]), mz, [mx - R * (B.nose ? .06 : .02), -R * .43, 0])); const jaw = mesh(at3(ball(1, 28), HL * .3, 0, 0, [HL * .48 + R * .22, R * .16, R * .42]), mz, [R * .4 + HL * .2, -R * .72, 0]); hd.add(jaw);
  const nm = st.mat(B.nose || mixc(B.muzzle, '#3a1616', .6), { rough: .25, spec: 1 }); if (B.nose) hd.add(mesh(at3(ball(1, 24), 0, 0, 0, [R * .15, R * .15, R * .21]), nm, [mx + R * .28, -R * .2, 0])); else for (const s of [-1, 1]) hd.add(mesh(at3(ball(1, 16), 0, 0, 0, [R * .05, R * .1, R * .075]), nm, [mx + R * .33, -R * .36, s * R * .2]));
  const ey = [-1, 1].map(s => { const e = eye(st, { r: R * .3, iris: B.iris, lid: mixc(face, '#5a3420', .25), slit: B.slit, size: .82, pupil: .56 }); e.position.set(R * .62, R * .32, s * R * .6); e.rotation.y = Math.PI / 2 - s * .62; hd.add(e); return e; });
  const er = [-1, 1].map(s => { const k = R * (B.earS || 1), e = group(); if (B.ears === 'point') { const G = shape => extrude(shape, k * .1, k * .04); e.add(mesh(G([[-k * .4, 0], [k * .4, 0], [k * .22, k * .55], [0, k * .95], [-k * .22, k * .55]]), st.mat(face, { spec: 0 })), mesh(G([[-k * .24, k * .08], [k * .24, k * .08], [0, k * .72]]), st.mat('#eba9a0', { spec: 0, thin: .4 }), [0, 0, k * .06])); e.position.set(-R * .15, R * .72, s * R * .52); e.rotation.set(0, Math.PI / 2 - s * .25, -s * .28, 'YXZ'); } else if (B.ears === 'flop') { e.add(mesh(at3(ball(1, 24), 0, -k * .5, 0, [k * .33, k * .62, k * .13]), st.mat(mixc(face, '#5a2d10', .35), { spec: 0 }))); e.position.set(-R * .12, R * .55, s * R * .82); e.rotation.set(-s * .25, 0, .1); } else { e.add(mesh(at3(ball(1, 24), 0, 0, k * .62, [k * .28, k * .12, k * .62]), st.mat(face === B.coat && B.pattern?.type === 'spots' ? B.pattern.color : face, { spec: 0 })), mesh(at3(ball(1, 20), k * .06, -k * .05, k * .62, [k * .2, k * .1, k * .48]), st.mat('#eba9a0', { spec: 0 }))); e.scale.z = s; e.position.set(-R * .2, R * .42, s * R * .72); } hd.add(e); e.userData = { s, r: e.rotation.clone() }; return e; });
  if (B.horns) for (const s of [-1, 1]) { const h = softTube(st.mat(B.horns, { rough: .4, spec: 0 }), 20, 14); h.userData.set([[-R * .15, R * .8, s * R * .4], [-R * .12, R * 1.15, s * R * .85], [R * .05, R * 1.55, s * R * .92]], u => R * .13 * (1 - u * .85)); hd.add(h); }
  if (B.mane) { const M = []; for (let i = 0; i < 5; i++) M.push(at3(new THREE.ConeGeometry(R * .2, R * 1.1, 12).rotateX(Math.PI), R * (.25 + .05 * i), R * (.62 - i * .03), (i - 2) * R * .13, 1, 0, 0, .7)); hd.add(merge(M, st.mat(B.mane, { spec: 0 }))); } g.add(hd);
  const nk = sweep(CM, { segs: 40, rad: 34 }), tl = softTube(st.mat(B.tail === 'hair' ? B.mane : B.coat, { spec: 0 }), 36, 16), tt = mesh(at3(ball(1, 24), 0, -.13, 0, [.075, .2, .075]), st.mat(B.pattern?.color && kind === 'cow' ? B.pattern.color : '#fff4e6', { spec: 0 })); g.add(nk, tl, tt); tt.visible = B.tail === 'tuft';
  const mane = B.mane ? sweep(st.mat(B.mane, { spec: 0, surface: fancy ? 'felt' : undefined }), { segs: 30, rad: 16 }) : null; if (mane) g.add(mane); if (B.udder) g.add(mesh(at3(ball(1, 28), 0, 0, 0, [.2, .15, .18]), st.mat('#f0bab0', { spec: 0 }), [-L * .24, hy - B.belly * 1.3, 0]));
  let wool = null; if (B.wool) { const q = []; for (let i = 0; i < 210; i++) q.push([.05 + .92 * (i + .5) / 210, i * 2.39996, .1 + .05 * hash(i + 50)]); wool = new THREE.InstancedMesh(new THREE.IcosahedronGeometry(1, fancy ? 4 : 1), st.mat(B.coat, { spec: 0, flat: true, surface: fancy ? 'felt' : undefined }), q.length); wool.userData.q = q; wool.castShadow = wool.receiveShadow = true; wool.frustumCulled = false; g.add(wool); }
  const fg = feather({ w: .055, tip: 1, bend: .5, rows: 3, cols: 1, tone: u => mixc('#a59a90', '#ffffff', u) }), FM = fancy && B.fur ? st.mat('#ffffff', { vc: true, double: true, spec: 0, thin: .3, rough: .9, fu: 1 }) : null, two = (y, c) => (u, a, q) => mixc(c && Math.sin(a) < y ? c : B.coat, q > .5 ? '#ffffff' : '#5a2a10', Math.abs(q - .5) * .3), bc = B.pattern?.type === 'belly' ? B.pattern.color : null, strip = B.pattern?.type === 'stripes' ? (u, a, q) => mixc(Math.sin(u * 62) > .35 && Math.sin(a) > -.45 ? B.pattern.color : B.coat, '#ffffff', q * .14) : null;
  const furs = FM ? [coat(bd, fg, FM, { from: .02, to: .98, rows: 84, per: 80, size: B.fur, lift: .2, color: strip || two(-.35, bc), seed: 3 }), coat(nk, fg, FM, { from: .02, to: .98, rows: 34, per: 56, size: B.fur, lift: .2, color: strip || two(-.35, bc), seed: 4 })] : []; if (FM) g.add(...furs); if (FM) { const f = coat(hs, fg, FM, { from: .03, to: .7, rows: 34, per: 56, size: B.fur * .7, lift: .16, color: strip || two(-.3, bc), seed: 5 }); f.userData.set(); hd.add(f); }
  // head: 0 up, 1 grazing. walk = phase (distance / stride). look -1..1, talk 0-1, sit 0-1, wag speed
  g.userData.stride = hy * .85; g.userData.pose = ({ t = 0, head = 0, walk = null, look = 0, talk = 0, sit = 0, wag = 1, mood = 0, seed = 0 } = {}) => { const mv = walk != null, bob = mv ? .025 * hy * Math.sin(walk * 12.566) : .008 * hy * Math.sin(t * 2), br = 1 + .012 * Math.sin(t * 2), G = ease.inOut(head), S = ease.inOut(sit), y = hy + bob - B.belly * .2, w = B.W, b = B.belly, rear = -S * (hy - b * .95);
    bd.userData.set([[-L * .8, y + .04 + rear, .03, .03], [-L * .76, y + .02 + rear, w * .6, b * .62], [-L * .5, y + rear * .85, w * .95, b * .94], [-L * .05, y - b * .06 + rear * .45, w * 1.06 * br, b * 1.04 * br], [L * .42, y - b * .02, w * .95, b * .96], [L * .68, y + b * .05, w * .7, b * .72], [L * .8, y + b * .1, .03, .03]]);
    const hx = L * .6 + lerp(B.neck[0], B.neck[0] * 1.5, G), hY = lerp(y + b * .3 + B.neck[1] + bob, R * 1.1 + .1, G), hz = look * R * .7; hd.position.set(hx, hY, hz); hd.rotation.set(0, -look * .75, lerp(-.06 + .03 * Math.sin(t * 1.3), -.75, G), 'YZX'); nk.userData.set([[L * .32, y + b * .05, w * .72, b * .72], [L * .55, y + b * .22, w * .62, b * .6], [lerp(L * .6, hx, .5), lerp(y + b * .35, hY, .55), Math.max(R * .72, w * .4), R * .98, hz * .4], [hx - R * .1, hY, R * .66, R * .74, hz], [hx + R * .1, hY, .03, .03, hz]]);
    if (mane) mane.userData.set([[L * .4, y + b * .8, .02, .03], [L * .5, y + b * .95, .05, .14], [lerp(L * .55, hx, .5) - .12, lerp(y + b * .8, hY + R, .55), .055, .17, hz * .4], [hx - R * .5, hY + R * .72, .05, .12, hz], [hx - R * .1, hY + R * .95, .02, .03, hz]]);
    ey.forEach((e, i) => e.userData.set({ open: blink(t, seed) * (1 - .3 * clamp(-mood)), x: look * (i ? .5 : .5) })); jaw.rotation.z = -.32 * talk - (G > .9 ? .08 * (1 + Math.sin(t * 9)) : 0); er.forEach(e => { e.rotation.copy(e.userData.r); const f = Math.max(0, Math.sin(t * 1.1 + e.userData.s)) ** 30 * Math.sin(t * 30) * .25; e.rotation.x += f; });
    LG.forEach(([s, f], i) => { const fr = i < 2, sd = i % 2 ? 1 : -1, off = [0, .5, .75, .25][i], [fx, fy] = mv ? step(walk + off, g.userData.stride * .64, hy * .12, .64) : [0, 0], x0 = fr ? L * .48 : -L * .56, sx = !fr ? S * L * .38 : 0, hip = [x0, y - b * .25 + (fr ? 0 : rear), sd * w * .56], ft = [x0 + fx + sx, H * 1.05 + fy, sd * (w * .54 + (!fr ? S * w * .35 : 0))], l = (hy - b * .45 - H * 1.05) * .525, kn = ik(hip, ft, l, l, fr ? [-.6, 0, 0] : [1, 0, 0]), hk = lerp(kn, ft, .5); if (!fr && !S) { const k = clamp(1 - fy * 2); hk[0] -= .07 * hy * k; }
      s.userData.set([[hip[0], hip[1] + b * .28, H * 1.5, H * 2.2, hip[2]], [hip[0] * .5 + kn[0] * .5, (hip[1] + kn[1]) / 2, H * 1.35, H * (fr ? 1.55 : 2), (hip[2] + kn[2]) / 2], [kn[0], kn[1], H * 1.02, H * 1.1, kn[2]], [hk[0], hk[1], H * .82, H * .86, hk[2]], [ft[0], ft[1] - H * .3, H * .86, H * .9, ft[2]], [ft[0], ft[1] - H * .6, .02, .02, ft[2]]]); f.position.set(ft[0], ft[1] - H * 1.05, ft[2]); f.rotation.z = -fy * 1.4; });
    const tx = -L * .76, ty = y + b * .35 + rear, sw = Math.sin(t * (2 + wag * 5)) * (.12 + .16 * wag), T = { tuft: [[tx, ty, 0], [tx - .16, ty - .1, sw * .2], [tx - .2, ty - hy * .3, sw * .7], [tx - .16, ty - hy * .52, sw * 1.2]], up: [[tx, ty, 0], [tx - .2, ty + .16, sw * .6], [tx - .3, ty + .42, sw * 1.4], [tx - .2, ty + .58, sw * 1.7]], long: [[tx, ty, 0], [tx - .3, ty - .06, sw * .4], [tx - .52, ty + .22, sw], [tx - .46, ty + .62, sw * 1.3], [tx - .3, ty + .76, sw * 1.5]], hair: [[tx, ty, 0], [tx - .2, ty + .02, 0], [tx - .34, ty - hy * .3, sw * .7], [tx - .3, ty - hy * .62, sw * 1.2]], curl: Array.from({ length: 14 }, (_, i) => [tx - i * .02, ty + .1 * Math.sin(i * .9), .09 * Math.cos(i * .9)]), stub: [[tx, ty, 0], [tx - .08, ty - .06, 0], [tx - .1, ty - .22, sw * .3]], brush: [[tx, ty, 0], [tx - .3, ty - .06, sw * .4], [tx - .66, ty - .02, sw * .9], [tx - .98, ty + .16, sw * 1.3]] }[B.tail] || [];
    const tr = { tuft: () => .035, up: u => .07 * (1 - u * .6), long: u => .05 * (1 - u * .35), hair: u => .1 * Math.sin(Math.PI * (u * .8 + .16)), curl: () => .035, stub: u => .1 * (1 - u * .5), brush: u => .045 + .15 * Math.sin(Math.PI * Math.min(1, u * .92)) ** 1.2 }[B.tail]; tl.userData.set(T, tr); tt.position.set(...T[T.length - 1]); tt.rotation.x = -sw * .6; furs.forEach(f => f.userData.set());
    if (wool) { const D = new THREE.Object3D(); wool.userData.q.forEach(([u, a, r], i) => { const p = bd.userData.at(u, a, 0); D.position.copy(p.p); D.scale.setScalar(r * 1.25); D.rotation.set(i, i * 2, 0); D.updateMatrix(); wool.setMatrixAt(i, D.matrix); }); wool.instanceMatrix.needsUpdate = true; } };
  g.userData.pose(); return g; }
```

### `kit/people.js`

3D people.

```js file=kit/people.js
import { THREE, V, at3, ball, box, extrude, group, hash, lathe, merge, mesh, noInk, softTube, tex } from './parts.js';
import { clamp, ease, lerp, noise, rng } from './motion.js';
import { coat, eye, feather, ik, step, sweep } from './creatures.js';
const mixc = (a, b, u) => '#' + new THREE.Color(a).lerp(new THREE.Color(b), u).getHexString();
// Moods for 3D people and 2.5D presenters. brow = [height, tilt], smile -1..1, open eyes, mouth
export const MOODS = { calm: { b: [0, 0], s: .25, e: 1, m: 0 }, happy: { b: [.35, .1], s: .95, e: .92, m: .22 }, sad: { b: [.2, .75], s: -.6, e: .72, m: 0 }, angry: { b: [-.55, -.85], s: -.5, e: .75, m: .05 }, shock: { b: [1, .25], s: -.15, e: 1.25, m: .75 }, think: { b: [.25, -.3], s: -.1, e: .8, m: 0 }, proud: { b: [.25, -.12], s: .7, e: .6, m: 0 }, scared: { b: [.8, .8], s: -.55, e: 1.2, m: .3 } };
export const blendMood = (a, b, u) => { const A = MOODS[a], B = MOODS[b]; return { b: lerp(A.b, B.b, u), s: lerp(A.s, B.s, u), e: lerp(A.e, B.e, u), m: lerp(A.m, B.m, u) }; };
const blink = (t, s) => { const p = (t + s * 1.7) % 3.7; return p > 3.54 ? Math.abs((p - 3.62) / .08) : 1; };
// A stylised person, about 3.4 units tall, facing +z.
// hair: 'short' 'side' 'curly' 'bob' 'long' 'bun' 'bald' 'none'. outfit: 'tee' 'shirt' 'suit' 'coat' 'overall' 'hoodie' 'dress' 'apron'
// extras: glasses, beard, moustache, hat ('cap' 'straw' 'hard' 'chef'), age 0-1, build .8-1.3, kid true
export function person(st, { skin = '#e9b48c', hair = 'short', hairColor = '#4a2b1a', iris = '#5a7f3e', outfit = 'tee', top = '#2f7f86', bottom = '#3b4a6b', shoes = '#f3efe6', accent = '#d9512f', glasses = false, beard = false, moustache = false, hat = null, age = 0, build = 1, kid = false, fem = false, seed = 1 } = {}) {
  const g = group(), S = group(); g.add(S); S.scale.setScalar(kid ? .72 : 1); const skinM = st.mat(skin, { spec: 0, skin: 1, rough: .55 }), dark = mixc(skin, '#7a2a1e', .35), topM = st.mat(top, { spec: 0, rough: .85 }), botM = st.mat(bottom, { spec: 0, rough: .85 }), w = build;
  // ---- head ----
  const head = group(), R = .5, k = kid ? 1.16 : 1; S.add(head); head.scale.setScalar(k); const jawW = fem ? .7 : .8;
  const skull = new THREE.SphereGeometry(1, 72, 56), p = skull.attributes.position; const face = (x, y, z) => { const lo = clamp(-y), hi = clamp(y), jw = lerp(1, jawW, lo ** 1.5); let X = x * .455 * jw * (1 + .04 * hi), Y = y * (y > 0 ? .53 : .54), Z = z * (z > 0 ? .45 : .5) * lerp(1, .9, lo ** 2); if (z > 0) { const ck = Math.exp(-((Math.abs(x) - .52) ** 2) / .05 - ((y + .3) ** 2) / .06); X += Math.sign(x) * ck * .022; Z += ck * .035; Z += Math.exp(-(x * x) / .06 - ((y + .86) ** 2) / .03) * .05; const so = Math.exp(-((Math.abs(x) - .4) ** 2) / .045 - ((y - .06) ** 2) / .035); Z -= so * .035; } return [X, Y, Z]; };
  for (let i = 0; i < p.count; i++) p.setXYZ(i, ...face(p.getX(i), p.getY(i), p.getZ(i))); skull.computeVertexNormals(); head.add(mesh(skull, skinM)); const surf = (x, y) => { const Y = y / (y > 0 ? .53 : .54), lo = clamp(-Y), jw = lerp(1, jawW, lo ** 1.5), X = x / (.455 * jw), z = Math.sqrt(Math.max(.02, 1 - X * X - Y * Y)); return face(X, Y, z)[2]; };
  for (const s of [-1, 1]) { const e = group(mesh(at3(ball(1, 28), 0, 0, 0, [.05, .12, .085]), skinM), mesh(at3(ball(1, 20), s * .025, .005, .02, [.035, .075, .05]), st.mat(dark, { spec: 0, skin: .5 }))); e.position.set(s * .455, -.02, -.02); e.rotation.set(0, s * -.35, s * -.12); head.add(e); }
  head.add(mesh(merge([at3(ball(1, 28), 0, -.075, .02, [.072, .062, .075]), at3(ball(1, 24), 0, .02, -.035, [.045, .14, .055]), at3(ball(1, 16), .052, -.088, -.005, [.035, .035, .04]), at3(ball(1, 16), -.052, -.088, -.005, [.035, .035, .04])], skinM).geometry, skinM, [0, 0, surf(0, -.06) - .004]));
  const eyes = [-1, 1].map(s => { const e = eye(st, { r: .112, iris, lid: mixc(skin, dark, .22), size: .66, pupil: .46, lash: fem }); e.position.set(s * .172, .055, surf(.172, .055) - .052); e.scale.set(1, 1.08, .8); head.add(e); return e; });
  const browM = st.mat(age > .6 ? '#e6e2da' : mixc(hairColor, '#1a0f0a', .25), { spec: 0 }), brows = [-1, 1].map(() => { const b = softTube(browM, 16, 10); head.add(b); return b; });
  const lipM = st.mat(fem ? mixc(skin, '#c8323a', .55) : mixc(skin, '#a8402f', .38), { spec: 0, skin: .6, rough: .4 }), lip = softTube(lipM, 48, 10), hole = mesh(new THREE.BufferGeometry(), st.mat('#4a1218', { spec: 0, double: true, rough: .9 })), teeth = mesh(new THREE.BufferGeometry(), st.mat('#fffaf0', { spec: 0, double: true, rough: .3 })), tongue = mesh(new THREE.BufferGeometry(), st.mat('#d9606a', { spec: 0, double: true })); [hole, teeth, tongue].forEach(m => { noInk(m); m.castShadow = false; }); head.add(lip, hole, teeth, tongue);
  const flat = (m, up, lo, d) => { const P = [], I = []; up.forEach((u, i) => { P.push(u[0], u[1], surf(u[0], u[1]) + d, lo[i][0], lo[i][1], surf(lo[i][0], lo[i][1]) + d); if (i) { const q = i * 2; I.push(q - 2, q - 1, q, q - 1, q + 1, q); } }); m.geometry.setAttribute('position', new THREE.Float32BufferAttribute(P, 3)); m.geometry.setIndex(I); m.geometry.computeVertexNormals(); };
  const mouth = (open, wide, smile) => { const W = .125 * (1 + .28 * wide + .22 * Math.max(0, smile)) * (1 - .15 * open), y0 = -.255, H = .13 * open, up = [], lo = [], N = 12; for (let i = 0; i <= N; i++) { const x = i / N * 2 - 1, c = smile * .055 * (x * x - .35), q = Math.pow(1 - x * x, .55); up.push([x * W, y0 + c + H * .32 * q]); lo.push([x * W, y0 + c - H * .95 * q]); }
    const loop = [...up, ...lo.slice(1, -1).reverse()].map(([x, y]) => [x, y, surf(x, y) + .008]); lip.userData.set(open > .03 ? [...loop, loop[0]] : up.map(([x, y]) => [x, y, surf(x, y) + .008]), open > .03 ? .0135 : u => .015 * Math.pow(Math.sin(Math.PI * clamp(u, .04, .96)), .5)); hole.visible = teeth.visible = tongue.visible = open > .03; if (open > .03) { flat(hole, up, lo, .004); flat(teeth, up, up.map(([x, y], i) => [x, Math.max(lo[i][1], y - Math.min(.034, H * .4) * Math.pow(1 - (i / N * 2 - 1) ** 2, .3))]), .0075); flat(tongue, lo.map(([x, y], i) => [x * .7, lerp(y, up[i][1], .34 * (1 - (i / N * 2 - 1) ** 2))]), lo.map(([x, y]) => [x * .7, y + .004]), .007); } };
  // ---- hair ----
  const HM = st.mat(hairColor, { spec: 0, rough: .5, ...(st.S.mat === 'soft' ? {} : {}) }), lock = (a, b, c, r, tipR = .15) => { const q = softTube(HM, 14, 10); q.userData.set([a, b, c], u => r * (1 - (1 - tipR) * u * u) * Math.min(1, .55 + u * 3)); return q.geometry; }, HG = [];
  const capHair = (line, r = 1.075) => { const q = new THREE.SphereGeometry(1, 64, 44), h = q.attributes.position; for (let i = 0; i < h.count; i++) { const x = h.getX(i), y = h.getY(i), z = h.getZ(i), lim = line(Math.atan2(x, z)), yy = Math.max(y, lim - .02), rr = y < lim ? .9 : r + .012 * Math.sin(Math.atan2(x, z) * 22 + y * 3); const f = face(x, yy, z); h.setXYZ(i, f[0] * rr, f[1] * rr + .012, f[2] * rr - .012); } q.computeVertexNormals(); return q; }, front = a => Math.abs(a) < 1 ? 1 : 0, r = rng(seed * 5);
  const line = low => a => { const q = Math.abs(a); return q < .95 ? .55 - .06 * Math.cos(q * 3) : q < 1.5 ? lerp(.5, .05, (q - .95) / .55) : lerp(.05, low, clamp((q - 1.5) / .5)); };
  if (['short', 'side', 'bob', 'long', 'bun', 'curly'].includes(hair)) HG.push(capHair(line({ short: -.42, side: -.42, bob: -.62, long: -.7, bun: -.45, curly: -.5 }[hair])));
  if (hair === 'short') for (let i = 0; i < 22; i++) { const a = -1.25 + 2.5 * (i % 11) / 10, row = i < 11 ? 0 : 1, x = Math.sin(a) * .36, z0 = .3 - row * .14 - Math.abs(a) * .06, y = .46 - Math.abs(a) * .05 + row * .05; HG.push(lock([x * .85, y - .02, z0 - .16], [x * 1.0, y + .13 + r() * .05, z0], [x * 1.12 + .05, y + .06 + r() * .06, z0 + .13], .085, .12)); }
  if (hair === 'side') for (let i = 0; i < 13; i++) { const u = i / 12; HG.push(lock([-.24 + u * .1, .5 - u * .02, .22 - u * .42], [.04 + u * .06, .64 - u * .04, .34 - u * .5], [.4, .4 - u * .12, .27 - u * .46], .095, .2)); if (i < 4) HG.push(lock([-.22, .5, .24 - u * .4], [-.36, .46, .22 - u * .4], [-.44, .26, .14 - u * .4], .07, .2)); }
  if (hair === 'curly') for (let i = 0; i < 130; i++) { const y = 1 - 1.35 * (i + .5) / 130, a = i * 2.39996, q = Math.sqrt(Math.max(0, 1 - y * y)), x = Math.cos(a) * q, z = Math.sin(a) * q; if (z > .25 && y < .52) continue; if (y < line(-.5)(Math.atan2(x, z))) continue; const f = face(x, y, z); HG.push(at3(new THREE.TorusGeometry(.062 + r() * .02, .034, 8, 14), f[0] * 1.16, f[1] * 1.16 + .03, f[2] * 1.16 - .02, 1, r() * 6, r() * 6, r() * 6)); }
  if (hair === 'bob' || hair === 'long' || hair === 'bun') { const len = { bob: -.5, long: -1.15, bun: 0 }[hair]; if (len) for (let i = 0; i < 26; i++) { const a = 1.3 + (i / 25) * 3.683, x = Math.sin(a), z = Math.cos(a); HG.push(lock([x * .44, .22, z * .45 - .02], [x * (.5 + r() * .05), -.15 + len * .25 + r() * .1, z * (.47 + r() * .06) - .03], [x * (.49 + (len < -1 ? .06 : -.04)), len + r() * .16, z * .44 - .03], .085, .12)); } for (let i = 0; i < 12; i++) { const u = i / 11, s = u < .42 ? -1 : 1, v = s < 0 ? 1 - u / .42 : (u - .42) / .58; HG.push(lock([-.09, .55, .2 - v * .1], [-.09 + s * (.12 + v * .14), .53 - v * .02, .38 - v * .12], [-.05 + s * (.33 + v * .1), .24 - v * .2, .3 - v * .22], .075, .1)); } if (hair === 'bun') HG.push(at3(ball(.2, 28), 0, .62, -.22), at3(new THREE.TorusGeometry(.13, .035, 10, 30), 0, .5, -.17, 1, 1.2)); }
  if (hair === 'bald') { const q = []; for (let i = 0; i < 40; i++) { const a = 1.35 + (i / 39) * 3.583; for (const y of [-.12, .02, .14]) q.push(at3(ball(.075 + r() * .025, 12), Math.sin(a) * .46, y + r() * .04, Math.cos(a) * .47 - .02)); } HG.push(...q); }
  if (HG.length) head.add(merge(HG, HM)); if (moustache || beard) { const M = []; for (const s of [-1, 1]) for (let i = 0; i < 4; i++) { const a = [s * (.015 + i * .012), -.175 - i * .004], b = [s * (.09 + i * .012), -.2 - i * .008], c = [s * (.15 + i * .008), -.255 - i * .012]; M.push(lock([...a, surf(...a) + .02], [...b, surf(...b) + .03], [...c, surf(...c) + .012], .032, .3)); } if (beard) for (let i = 0; i < 34; i++) { const a = -1.35 + 2.7 * (i % 17) / 16, lo = i > 16 ? 1 : 0, x = Math.sin(a) * .4 * (lo ? .8 : 1), y = -.22 - .22 * Math.cos(a) - lo * .02 + (Math.abs(a) > 1 ? .08 : 0), z = Math.cos(a) * .36 + .02; M.push(lock([x, y + .03, z - .02], [x * 1.06, y - .06, z + .05], [x * .96, y - .17 - .05 * Math.cos(a), z + .02], .07, .2)); } head.add(merge(M, HM)); }
  if (glasses) { const G = [], z = surf(.17, .05) + .085; for (const s of [-1, 1]) { G.push(at3(new THREE.TorusGeometry(.145, .014, 10, 44), s * .176, .04, z, [1.05, .92, 1], 0, s * .12, 0)); G.push(at3(new THREE.CylinderGeometry(.011, .011, .44, 8).rotateX(Math.PI / 2), s * .405, .06, z - .23, 1, 0, s * .36, 0)); } G.push(at3(new THREE.CylinderGeometry(.012, .012, .08, 8).rotateZ(Math.PI / 2), 0, .06, z + .012)); head.add(merge(G, st.mat('#2b2a30', { rough: .25, spec: 0 }))); for (const s of [-1, 1]) { const l = mesh(new THREE.CircleGeometry(.14, 36), st.mat('#e8f6ff', { opacity: .1, plain: 1 }), [s * .176, .04, z]); l.castShadow = false; head.add(l); } }
  if (hat) { const hm = st.mat({ cap: accent, straw: '#e8c878', hard: '#f5b820', chef: '#ffffff' }[hat], { spec: 0, surface: hat === 'straw' && st.S.mat !== 'toon' ? 'felt' : undefined }), t = group(); if (hat === 'straw') t.add(mesh(lathe([[0, .3], [.3, .3], [.4, .22], [.44, .02], [.86, -.05], [.88, -.01], [.46, .06]], .03), hm), mesh(new THREE.CylinderGeometry(.435, .448, .1, 48), st.mat(accent, { spec: 0 }), [0, .075, 0])); else if (hat === 'chef') { t.add(mesh(new THREE.CylinderGeometry(.4, .42, .34, 48), hm, [0, .12, 0])); for (let i = 0; i < 9; i++) t.add(mesh(ball(.2, 24), hm, [Math.sin(i * .698) * .27, .42 + (i % 2) * .05, Math.cos(i * .698) * .27])); t.add(mesh(ball(.3, 24), hm, [0, .5, 0])); } else { t.add(mesh(new THREE.SphereGeometry(.485, 48, 24, 0, 7, 0, Math.PI / 2), hm, [0, -.02, 0])); t.add(mesh(at3(new THREE.CylinderGeometry(.34, .34, .035, 40), 0, 0, .34, [.98, 1, 1.0], .12), hm)); if (hat === 'hard') t.add(mesh(box(.12, .08, .9, .03), hm, [0, .4, 0]), mesh(new THREE.TorusGeometry(.5, .035, 8, 48).rotateX(Math.PI / 2), hm)); else t.add(mesh(ball(.035, 12), hm, [0, .475, 0])); } t.position.set(0, .3, -.03); t.rotation.x = -.09; head.add(t); }
  // ---- body ----
  const neck = sweep(skinM, { segs: 14, rad: 24 }), body = sweep(outfit === 'overall' || outfit === 'apron' ? topM : topM, { segs: 56, rad: 48 }), hips = sweep(outfit === 'dress' ? topM : botM, { segs: 30, rad: 40 }); S.add(neck, body, hips); const extra = group(); S.add(extra);
  const wear = (rs, m, d = 0) => { const s = sweep(m, { segs: 40, rad: 44 }); s.userData.set(rs); return s; }, bz = (x, y, z) => z; // clothing details sit on the chest, which only leans as a whole
  const chest = [[0, 1.5, .33 * w, .24 * w], [0, 1.62, .35 * w, .26 * w], [0, 1.85, .345 * w, .255 * w], [0, 2.08, .385 * w, .26 * w], [0, 2.25, .405 * w, .235 * w], [0, 2.37, .31 * w, .185 * w], [0, 2.46, .13, .125], [0, 2.47, .1, .1]]; if (fem) { chest[1][2] *= .88; chest[2][2] *= .84; chest[3][3] *= 1.06; }
  body.userData.set(chest); const cz = (x, y) => { let i = 0; while (i < chest.length - 2 && chest[i + 1][1] < y) i++; const u = clamp((y - chest[i][1]) / (chest[i + 1][1] - chest[i][1])), a = lerp(chest[i][2], chest[i + 1][2], u), b = lerp(chest[i][3], chest[i + 1][3], u); return b * Math.sqrt(Math.max(.02, 1 - (x / a) ** 2)); };
  const patch = (pts, m, d = .012, th = .02) => { const e = new THREE.ShapeGeometry(new THREE.Shape(pts.map(q => new THREE.Vector2(...q))), 1), f = []; const n = 14, G = new THREE.BufferGeometry(), xs = pts.map(q => q[0]), ys = pts.map(q => q[1]); return { pts, m, d }; };
  const strip = (path, width, m, d = .016) => { const q = softTube(m, 30, 10); q.userData.set(path.map(([x, y]) => [x, y, cz(x, y) + d]), width); return q; }, panel = (x0, x1, y0, y1, m, d = .02, shape = (u, v) => [u, v]) => { const n = 18, P = [], I = []; for (let i = 0; i <= n; i++) for (let j = 0; j <= n; j++) { const [u, v] = shape(i / n, j / n), x = lerp(x0, x1, u), y = lerp(y0, y1, v); P.push(x, y, cz(x, y) + d); if (i < n && j < n) { const q = i * (n + 1) + j; I.push(q, q + n + 1, q + 1, q + n + 1, q + n + 2, q + 1); } } const G = new THREE.BufferGeometry(); G.setAttribute('position', new THREE.Float32BufferAttribute(P, 3)); G.setIndex(I); G.computeVertexNormals(); return mesh(G, m); };
  const collar = (m, c = .13) => { for (const s of [-1, 1]) { const q = mesh(extrude([[0, 0], [.17, .02], [.2, .13], [.02, .1]].map(([a, b]) => [a * s, b]).sort(() => 0), .025, .008), m, [s * .015, 2.36, .165 * w]); q.rotation.set(-.62, s * .35, s * -.18); extra.add(q); } }, white = st.mat('#fdfbf5', { spec: 0 }), acc = st.mat(accent, { spec: 0 }), btn = (x, y, m = white, d = .012) => extra.add(mesh(at3(ball(1, 14), 0, 0, 0, [.024, .024, .012]), m, [x, y, cz(x, y) + d]));
  if (outfit === 'tee') extra.add(strip([[-.115, 2.445], [-.07, 2.385], [0, 2.36], [.07, 2.385], [.115, 2.445]], .017, st.mat(mixc(top, '#ffffff', .35), { spec: 0 }), .004));
  if (outfit === 'shirt') { collar(topM); extra.add(strip([[0, 2.36], [0, 1.9], [0, 1.54]], .011, st.mat(mixc(top, '#000000', .18), { spec: 0 }), .002)); for (let i = 0; i < 5; i++) btn(0, 2.28 - i * .16); extra.add(panel(.11, .25, 1.98, 2.14, st.mat(mixc(top, '#000000', .1), { spec: 0 }), .008)); }
  if (outfit === 'suit' || outfit === 'coat') { extra.add(panel(-.1, .1, 1.55, 2.38, white, .006, (u, v) => [.5 + (u - .5) * lerp(.35, 1.5, v), v])); collar(white); extra.add(panel(-.045, .045, 1.75, 2.33, acc, .02, (u, v) => [.5 + (u - .5) * (v > .9 ? .8 : v < .12 ? v * 8 : 1.15 - v * .4), v])); for (const s of [-1, 1]) extra.add(panel(s * .02, s * .24, 1.78, 2.4, st.mat(mixc(top, '#ffffff', outfit === 'coat' ? .2 : .09), { spec: 0, double: true }), .03, (u, v) => [u * (.25 + .75 * Math.sin(Math.PI * Math.min(1, v * .8 + .02))) + v * .28, v])); btn(.03, 1.68, st.mat('#2b2a30', { spec: 0 }), .03); if (outfit === 'coat') { extra.add(panel(-.27, -.13, 1.98, 2.12, st.mat(mixc(top, '#000000', .08), { spec: 0 }), .014)); extra.add(mesh(box(.026, .16, .02, .01), st.mat('#2f6fd0', { spec: 0 }), [-.17, 2.02, cz(-.17, 2.05) + .02])); } }
  if (outfit === 'overall' || outfit === 'apron') { const m = outfit === 'apron' ? acc : botM; extra.add(panel(-.24, .24, 1.5, 2.12, m, .016)); for (const s of [-1, 1]) { extra.add(strip([[s * .19, 2.1], [s * .2, 2.28], [s * .16, 2.4]], .034, m, .014)); btn(s * .19, 2.08, st.mat('#e8c34a', { metal: st.S.mat === 'soft' ? 1 : 0, rough: .3, spec: 0 }), .03); } extra.add(panel(-.11, .11, 1.8, 1.98, st.mat(mixc(outfit === 'apron' ? accent : bottom, '#ffffff', .14), { spec: 0 }), .026)); collar(topM); }
  if (outfit === 'hoodie') { const h = softTube(topM, 40, 16); h.userData.set([[-.17, 2.42, .1], [-.24, 2.42, -.08], [-.12, 2.42, -.24], [.12, 2.42, -.24], [.24, 2.42, -.08], [.17, 2.42, .1], [.05, 2.36, .2], [-.05, 2.36, .2], [-.17, 2.42, .1]], .075); extra.add(h, panel(-.2, .2, 1.58, 1.84, st.mat(mixc(top, '#000000', .1), { spec: 0 }), .016)); for (const s of [-1, 1]) extra.add(strip([[s * .06, 2.36], [s * .075, 2.24], [s * .07, 2.12]], .011, white, .02)); }
  // ---- limbs ----
  const sleeveLong = !['tee', 'dress', 'overall', 'apron'].includes(outfit), arms = [-1, 1].map(s => { const sk = softTube(sleeveLong ? topM : skinM, 40, 20), sl = softTube(topM, 20, 22), cuff = mesh(new THREE.TorusGeometry(.082 * w, .018, 10, 30), sleeveLong ? (outfit === 'suit' || outfit === 'coat' ? white : topM) : skinM), hand = group(), palm = mesh(at3(ball(1, 28), 0, -.09, 0, [.075, .1, .045]), skinM), F = []; hand.add(palm); for (let i = 0; i < 5; i++) { const f = softTube(skinM, 14, 12); F.push(f); hand.add(f); } S.add(sk, sl, cuff, hand); return { s, sk, sl, cuff, hand, F }; });
  const fingers = (A, curl, point) => { A.F.forEach((f, i) => { if (i === 4) { const c = curl; f.userData.set([[-A.s * .055, -.05, .01], [-A.s * .105, -.095, .025 + c * .02], [-A.s * lerp(.12, .055, c), -.155, .035 + c * .05]], u => .026 * (1 - u * .25)); return; } const x = (i - 1.5) * .037, c = point && i === (A.s > 0 ? 0 : 3) ? 0 : curl, L = [.105, .125, .12, .095][A.s > 0 ? i : 3 - i], a1 = c * 1.5, a2 = c * 2.9, y1 = -.17 - Math.cos(a1) * L * .5, z1 = Math.sin(a1) * L * .5; f.userData.set([[x * .9, -.13, 0], [x, -.17, .003], [x * 1.05, y1, z1], [x * 1.06, y1 - Math.cos(a2) * L * .5, z1 + Math.sin(a2) * L * .5]], u => .0225 * (1 - u * .22)); }); };
  const legs = [-1, 1].map(s => { const l = sweep(outfit === 'dress' ? skinM : botM, { segs: 34, rad: 24 }), f = group(mesh(at3(ball(1, 32), 0, .09, .1, [.115, .1, .22]), st.mat(shoes, { spec: 0 })), mesh(at3(ball(1, 28), 0, .13, -.02, [.1, .12, .12]), st.mat(shoes, { spec: 0 })), mesh(box(.22, .05, .44, .024), st.mat(mixc(shoes, '#2a2422', .75), { spec: 0 }), [0, 0, .09])); for (let i = 0; i < 3; i++) f.add(mesh(new THREE.CapsuleGeometry(.009, .09, 4, 8).rotateZ(Math.PI / 2), white, [0, .165 + (2 - i) * .012 - .005, .1 + i * .05])); S.add(l, f); return { s, l, f }; });
  g.userData.stride = 1.15 / .6 * (kid ? .72 : 1); g.userData.height = 3.5 * (kid ? .74 : 1);
  // handL / handR: [x, y, z] in the person's own space (left = +x). curl 0 open to 1 fist. walk = phase (distance / stride). sit 0-1. mouth: result of speaking(words, t)
  g.userData.pose = ({ t = 0, mood = 'calm', walk = null, look = [0, 0], tilt = 0, handL = null, handR = null, curl = [.35, .35], point = [0, 0], mouth: mo = { open: 0, wide: 0 }, sit = 0, lean = 0, twist = 0, seed: sd = seed } = {}) => {
    const M = typeof mood === 'string' ? MOODS[mood] : mood, mv = walk != null, br = Math.sin(t * 1.9 + sd), Z = ease.inOut(sit), hipY = 1.42 - Z * .6 + (mv ? .035 * Math.cos(walk * 12.566) : 0) - .006 * br, dy = hipY - 1.42, lz = -Z * .1, sway = mv ? .03 * Math.sin(walk * 6.283) : .012 * Math.sin(t * .9 + sd);
    const T = group(); T.position.set(sway, dy, lz); T.rotation.set(lean * .5 + (mv ? .05 : 0), twist * .4 + (mv ? .09 * Math.sin(walk * 6.283) : 0), 0); [body, extra, neck].forEach(o => { o.position.copy(T.position); o.rotation.copy(T.rotation); }); body.scale.set(1, 1, 1 + .012 * br); T.updateMatrix(); const W = q => V(q).applyMatrix4(T.matrix).toArray(), pivot = q => { const o = V(q).sub(new THREE.Vector3(0, 1.5, 0)); return W(o.add(new THREE.Vector3(0, 1.5, 0)).toArray()); };
    neck.userData.set([[0, 2.34, .15, .14, -.02], [0, 2.45, .125, .125, -.01], [0, 2.56, .125, .125, 0], [0, 2.66, .11, .11, 0]]); const hp = pivot([0, 2.47 + .5 * k - .02, .05 + lean * .1]); head.position.set(...hp); head.rotation.set(-look[1] * .4 + lean * .25 + .012 * Math.sin(t * 1.3 + sd), look[0] * .75, tilt * .3 + .015 * Math.sin(t * 1.1 + sd * 2), 'YXZ');
    const gx = clamp(look[0] * .6 + .12 * noise(t * .7, sd), -1, 1), op = M.e * blink(t, sd); eyes.forEach(e => e.userData.set({ x: gx, y: look[1] * .6, open: op, squint: Math.max(0, M.s) * .32 })); brows.forEach((b, i) => { const s = i ? 1 : -1, y = .215 + M.b[0] * .055, tl = M.b[1] * .05; b.userData.set([0, .33, .66, 1].map((u, j) => { const x = s * lerp(.075, .275, u), yy = y + lerp(tl, -tl * .7, u) + .028 * Math.sin(Math.PI * u) - .012 * u; return [x, yy, surf(x, yy) + .014]; }), u => (fem ? .013 : .02) * Math.pow(Math.sin(Math.PI * clamp(u * .8 + .16)), .7)); });
    mouth(clamp(Math.max(M.m, mo.open)), mo.wide, M.s); hips.userData.set(outfit === 'dress' ? [[0, 1.62, .32 * w, .25 * w], [0, 1.4, .36 * w, .29 * w], [0, 1.1, .46 * w, .39 * w], [0, .82, .55 * w, .47 * w], [0, .8, .5 * w, .43 * w], [0, .95, .05, .05]].map(q => [q[0] + sway, q[1] + dy, q[2], q[3], lz]) : [[0, 1.63, .1, .1], [0, 1.62, .335 * w, .25 * w], [0, 1.45, .345 * w, .27 * w], [0, 1.3, .32 * w, .25 * w], [0, 1.2, .15, .15]].map(q => [q[0] + sway, q[1] + dy, q[2], q[3], lz]));
    legs.forEach(({ s, l, f }, i) => { const [fz, fy] = mv ? step(walk + i * .5, 1.15, .22, .6) : [0, 0], hip = [sway + s * .16 * w, hipY - .08, lz], ft = [s * .17 * w, .17 + fy, fz + Z * .62], kn = ik(hip, ft, .6, .62, [s * .12, 0, 1]); l.userData.set([[hip[0] - .0, hip[1] + .06, .135 * w, .15 * w, hip[2]], ...[.5].map(u => [lerp(hip[0], kn[0], u), lerp(hip[1], kn[1], u), .15 * w, .165 * w, lerp(hip[2], kn[2], u)]), [kn[0], kn[1], .115 * w, .125 * w, kn[2]], [lerp(kn[0], ft[0], .5), lerp(kn[1], ft[1], .5), .108 * w, .115 * w, lerp(kn[2], ft[2], .5) - .02], [ft[0], ft[1] + .02, .105 * w, .11 * w, ft[2]], [ft[0], ft[1] - .02, .06, .06, ft[2]]]); f.position.set(ft[0], ft[1] - .17, ft[2]); f.rotation.x = mv ? fy * 1.8 * (fz < 0 ? 1 : -.6) : 0; });
    arms.forEach((A, i) => { const s = A.s, sh = pivot([s * .345 * w, 2.25, 0]), sw = mv ? Math.sin(walk * 6.283 + (i ? 0 : Math.PI)) : 0, tg = (s > 0 ? handL : handR) || pivot([s * (.52 * w + .015 * br), 1.33 + Math.abs(sw) * .1 + Z * .12, .1 + sw * .42 + Z * .4]), el = ik(sh, tg, .52, .5, [s * .75, -.25, -.8]), c = curl[i ? 1 : 0] ?? .35; const E = lerp(sh, el, .9), G = lerp(el, tg, .12); const in0 = pivot([s * .17 * w, 2.235, 0]), sh1 = lerp(sh, el, .1); A.sk.userData.set([in0, sh1, lerp(sh, el, .5), E, G, lerp(el, tg, .55), tg], u => (sleeveLong ? .128 - .038 * u : .088 - .025 * u) * w); A.sl.visible = !sleeveLong; if (!sleeveLong) A.sl.userData.set([in0, sh1, lerp(sh, el, .4), lerp(sh, el, .74)], u => (.125 + .012 * u) * w); const dir = V(tg).sub(V(el)).normalize(); A.cuff.position.set(...tg); A.cuff.quaternion.setFromUnitVectors(new THREE.Vector3(0, 0, 1), dir); A.hand.position.set(...tg); const q = new THREE.Quaternion().setFromUnitVectors(new THREE.Vector3(0, -1, 0), dir); A.hand.quaternion.copy(q); A.hand.rotateY(s * -1.1); A.hand.scale.setScalar(1.18); fingers(A, c, point[i ? 1 : 0]); }); };
  g.userData.hand = i => arms[i].hand; g.userData.head = head; g.userData.pose(); return g; }
```

### `kit/presenter.js`

2.5D drawn hosts.

```js file=kit/presenter.js
import { clamp, ease, lerp, noise } from './motion.js';
import { MOODS } from './people.js';
// 2.5D cut-out people drawn as vector art on the caption layer: hosts, experts, reactions, picture-in-picture.
// presenter(g, x, y, height, design, pose) with x = centre, y = bottom edge, in 1080-wide units. Call it from the film's paint(g, t, { w, h, words }).
const rgb = h => [1, 3, 5].map(i => parseInt(h.slice(i, i + 2), 16)), mixc = (a, b, u) => { const A = rgb(a), B = rgb(b); return '#' + A.map((v, i) => Math.round(v + (B[i] - v) * u).toString(16).padStart(2, '0')).join(''); };
export function presenter(g, x, y, H, D = {}, P = {}) {
  const d = { skin: '#eebd94', hair: 'side', hairColor: '#c07a35', iris: '#3f7a8c', outfit: 'jacket', top: '#3d5a80', shirt: '#e9e2d0', tie: '#2f7a5a', glasses: false, moustache: false, beard: false, fem: false, badge: false, age: 0, ink: '#241d22', line: 4.6, seed: 1, ...D };
  const { t = 0, mood = 'calm', look = [0, 0], mouth = { open: 0, wide: 0 }, tilt = 0, enter = 1 } = P, M = typeof mood === 'string' ? MOODS[mood] : mood, sh = mixc(d.skin, '#9a4a48', .24), hi = mixc(d.skin, '#fff6e8', .4), hs = mixc(d.hairColor, '#160c14', .34), hl = mixc(d.hairColor, '#fff0c8', .3), bob = Math.sin(t * 1.9 + d.seed) * 2 + mouth.open * -3, lx = clamp(look[0], -1, 1), ly = clamp(look[1], -1, 1), op = M.e * ((p => p > 3.4 ? Math.abs((p - 3.5) / .1) : 1)((t + d.seed * 1.3) % 3.6));
  g.save(); g.translate(x, y + (1 - ease.out(clamp(enter))) * H * 1.1); g.scale(H / 420, H / 420); g.lineJoin = g.lineCap = 'round'; g.lineWidth = d.line; g.strokeStyle = d.ink;
  const path = (f, fill, line = true) => { g.beginPath(); f(g); if (fill) { g.fillStyle = fill; g.fill(); } if (line) g.stroke(); }, clip = (f, inner) => { g.save(); g.beginPath(); f(g); g.clip(); inner(); g.restore(); };
  // ---- shoulders and clothes ----
  const wd = d.fem ? .86 : 1, body = c => { c.moveTo(-150 * wd, 6); c.bezierCurveTo(-150 * wd, -70, -138 * wd, -112, -84 * wd, -128); c.quadraticCurveTo(-50, -138, -36, -152); c.lineTo(36, -152); c.quadraticCurveTo(50, -138, 84 * wd, -128); c.bezierCurveTo(138 * wd, -112, 150 * wd, -70, 150 * wd, 6); c.closePath(); };
  const cloth = d.outfit === 'tee' || d.outfit === 'hoodie' ? d.top : d.top; const back = c => { c.moveTo(-86, -262); c.bezierCurveTo(-132, -200, -122, -120, -98, -76); c.lineTo(98, -76); c.bezierCurveTo(122, -120, 132, -200, 86, -262); c.closePath(); }; if (d.hair === 'long') path(back, hs);
  g.translate(0, bob * .4); path(body, cloth); clip(body, () => { g.fillStyle = mixc(cloth, '#120c20', .22); g.beginPath(); g.moveTo(62, -160); g.quadraticCurveTo(84, -70, 70, 10); g.lineTo(170, 10); g.lineTo(170, -160); g.fill(); });
  const neck = c => { c.moveTo(-31, -196); c.lineTo(-33, -140); c.quadraticCurveTo(0, -112, 33, -140); c.lineTo(31, -196); c.closePath(); };
  if (d.outfit === 'jacket' || d.outfit === 'suit' || d.outfit === 'coat') { const sq = c => { c.moveTo(-40, -148); c.lineTo(0, 6); c.lineTo(-52, 6); c.lineTo(52, 6); c.lineTo(40, -148); c.closePath(); }; path(c => { c.moveTo(-42, -148); c.lineTo(-40, 6); c.lineTo(40, 6); c.lineTo(42, -148); c.closePath(); }, d.shirt); path(neck, d.skin); clip(neck, () => { g.fillStyle = sh; g.fillRect(-40, -200, 80, 44); g.beginPath(); g.ellipse(6, -158, 34, 22, 0, 0, 7); g.fill(); });
    if (d.outfit !== 'jacket') { path(c => { c.moveTo(-10, -122); c.lineTo(10, -122); c.lineTo(7, -104); c.lineTo(17, -26); c.lineTo(0, -4); c.lineTo(-17, -26); c.lineTo(-7, -104); c.closePath(); }, d.tie); for (const s of [-1, 1]) path(c => { c.moveTo(s * 34, -150); c.lineTo(s * 3, -122); c.lineTo(s * 27, -100); c.lineTo(s * 44, -138); c.closePath(); }, '#fdfbf4'); }
    else for (const s of [-1, 1]) path(c => { c.moveTo(s * 33, -148); c.quadraticCurveTo(s * 20, -124, s * 4, -120); c.lineTo(s * 24, -98); c.lineTo(s * 42, -138); c.closePath(); }, mixc(d.shirt, '#ffffff', .4));
    for (const s of [-1, 1]) path(c => { c.moveTo(s * 40, -148); c.lineTo(s * 70, -134); c.lineTo(s * 82, -92); c.lineTo(s * 62, -84); c.lineTo(s * 70, -70); c.lineTo(s * 36, 6); c.quadraticCurveTo(s * 34, -80, s * 40, -148); c.closePath(); }, mixc(d.top, d.outfit === 'coat' ? '#c8d2dc' : '#ffffff', .13)); }
  else { if (d.outfit === 'hoodie') path(c => { c.ellipse(0, -140, 74, 34, 0, 0, 7); }, mixc(d.top, '#120c20', .16)); path(neck, d.skin); clip(neck, () => { g.fillStyle = sh; g.fillRect(-40, -200, 80, 46); }); path(c => { c.moveTo(-44, -146); c.quadraticCurveTo(0, -98, 44, -146); }, null); if (d.outfit === 'hoodie') for (const s of [-1, 1]) path(c => { c.moveTo(s * 18, -120); c.quadraticCurveTo(s * 24, -86, s * 19, -58); }, null); }
  if (d.badge) { path(c => c.roundRect(58, -78, 46, 30, 4), '#ffffff'); g.fillStyle = '#3f7fc4'; g.fillRect(62, -74, 38, 8); g.fillStyle = '#9aa4b0'; g.fillRect(62, -61, 24, 3); g.fillRect(62, -55, 30, 3); }
  // ---- head ----
  g.translate(lx * 5, -186 + bob); g.rotate((tilt * 9 + Math.sin(t * 1.1 + d.seed) * 1.1) * Math.PI / 180); const j = d.fem ? .9 : 1, fx = lx * 11, fy = ly * -7;
  for (const s of [-1, 1]) { path(c => c.ellipse(s * 74 - lx * 5, -72, 12, 21, s * -.12, 0, 7), d.skin); g.lineWidth = d.line * .6; path(c => { c.arc(s * 74 - lx * 5, -72, 8, s > 0 ? -1.4 : 1.7, s > 0 ? 1.5 : 4.6); }, null); g.lineWidth = d.line; }
  const hd = c => { c.moveTo(-72, -96); c.bezierCurveTo(-76, -176, 76, -176, 72, -96); c.bezierCurveTo(74, -54, 66 * j, -24, 40 * j, -2); c.quadraticCurveTo(0, 26 - (d.fem ? 3 : 0), -40 * j, -2); c.bezierCurveTo(-66 * j, -24, -74, -54, -72, -96); c.closePath(); };
  path(hd, d.skin, false); clip(hd, () => { g.fillStyle = sh; g.beginPath(); g.moveTo(44, -170); g.bezierCurveTo(66, -120, 60, -56, 34, -18); g.quadraticCurveTo(16, 4, -20, 14); g.lineTo(90, 30); g.lineTo(90, -170); g.fill(); g.fillStyle = hi; g.globalAlpha = .5; g.beginPath(); g.ellipse(-30 + fx * .4, -128, 26, 12, -.3, 0, 7); g.fill(); g.globalAlpha = .28; g.fillStyle = '#e0584a'; for (const s of [-1, 1]) { g.beginPath(); g.ellipse(s * 42 + fx, -44 + fy, 15, 9, 0, 0, 7); g.fill(); } g.globalAlpha = 1; if (d.beard) { g.fillStyle = d.hairColor; g.beginPath(); g.moveTo(-80, -70); g.quadraticCurveTo(-52, -40, -28 + fx, -44 + fy); g.quadraticCurveTo(fx, -56 + fy, 28 + fx, -44 + fy); g.quadraticCurveTo(52, -40, 80, -70); g.lineTo(80, 40); g.lineTo(-80, 40); g.fill(); } }); path(hd, null);
  // eyes
  for (const s of [-1, 1]) { const ex = s * 29 + fx, ey = -76 + fy, ew = 16.5, eh = 13 * clamp(op, .06, 1.3), E = c => { c.moveTo(ex - ew, ey + 2); c.bezierCurveTo(ex - ew * .6, ey - eh * 1.25, ex + ew * .6, ey - eh * 1.25, ex + ew, ey + 1); c.bezierCurveTo(ex + ew * .5, ey + eh * .85, ex - ew * .5, ey + eh * .85, ex - ew, ey + 2); c.closePath(); };
    path(E, '#fffdf8', false); clip(E, () => { const ix = ex + lx * 5.5, iy = ey - 1 - ly * 4; g.fillStyle = d.iris; g.beginPath(); g.arc(ix, iy, 8.6, 0, 7); g.fill(); g.fillStyle = mixc(d.iris, '#0a0810', .55); g.beginPath(); g.arc(ix, iy - 2, 8.6, Math.PI, 0); g.fill(); g.fillStyle = '#0e0b10'; g.beginPath(); g.arc(ix, iy, 4.4, 0, 7); g.fill(); g.fillStyle = '#fff'; g.beginPath(); g.arc(ix - 3, iy - 3.4, 2.5, 0, 7); g.fill(); g.fillStyle = 'rgba(60,20,40,.2)'; g.fillRect(ex - ew, ey - 16, ew * 2, 9); });
    g.lineWidth = d.line * (d.fem ? 1.25 : 1); path(c => { c.moveTo(ex - ew, ey + 2); c.bezierCurveTo(ex - ew * .6, ey - eh * 1.25, ex + ew * .6, ey - eh * 1.25, ex + ew, ey + 1); if (d.fem) c.lineTo(ex + (s > 0 ? ew + 6 : ew), ey + (s > 0 ? -5 : 1)); }, null); g.lineWidth = d.line * .45; path(c => { c.moveTo(ex - ew * .7, ey + eh * .72); c.quadraticCurveTo(ex, ey + eh * 1.05, ex + ew * .7, ey + eh * .68); }, null); g.lineWidth = d.line;
    const by = -103 + fy - M.b[0] * 9, bt = M.b[1] * 9, bw = d.fem ? 3.2 : 5.4; g.fillStyle = d.age > .6 ? '#c9c5be' : hs; g.beginPath(); const X0 = s * 12 + fx, X1 = s * 50 + fx; g.moveTo(X0, by - bt + bw); g.quadraticCurveTo(s * 32 + fx, by - 9 - bw * .4, X1, by + bt * .7 + 3); g.quadraticCurveTo(s * 32 + fx, by - 9 + bw * 1.7, X0, by - bt + bw * 2.1); g.closePath(); g.fill(); }
  if (d.age > .4) { g.lineWidth = d.line * .45; for (const s of [-1, 1]) path(c => { c.moveTo(s * 20 + fx, -46 + fy); c.quadraticCurveTo(s * 34 + fx, -36 + fy, s * 34 + fx, -22 + fy); }, null); path(c => { c.moveTo(-26 + fx, -126); c.quadraticCurveTo(fx, -132, 26 + fx, -126); }, null); g.lineWidth = d.line; }
  // nose
  g.fillStyle = sh; g.beginPath(); g.moveTo(3 + fx * 1.4, -76 + fy); g.quadraticCurveTo(15 + fx * 1.5, -52 + fy, 10 + fx * 1.4, -46 + fy); g.lineTo(-2 + fx * 1.4, -45 + fy); g.fill(); g.lineWidth = d.line * .75; path(c => { c.moveTo(-9 + fx * 1.5, -49 + fy); c.quadraticCurveTo(-4 + fx * 1.5, -42 + fy, 3 + fx * 1.5, -44 + fy); c.quadraticCurveTo(11 + fx * 1.5, -44 + fy, 11 + fx * 1.4, -51 + fy); }, null); g.lineWidth = d.line;
  // mouth
  const o = clamp(Math.max(mouth.open, M.m)), mw = 21 * (1 + .25 * mouth.wide + .2 * Math.max(0, M.s)) * (1 - .12 * o), my = -21 + fy, sm = M.s * 7, mf = c => { c.moveTo(-mw + fx * 1.2, my - sm * .6); c.quadraticCurveTo(fx * 1.2, my + sm * .7 - o * 9, mw + fx * 1.2, my - sm * .6); c.bezierCurveTo(mw * .8 + fx * 1.2, my + sm + o * 26, -mw * .8 + fx * 1.2, my + sm + o * 26, -mw + fx * 1.2, my - sm * .6); c.closePath(); };
  if (o > .05) { path(mf, '#5a141c', false); clip(mf, () => { g.fillStyle = '#fffaf0'; g.fillRect(-40 + fx, my - 16, 80, 10 + 8 * (1 - o) + sm * .4); g.fillStyle = '#dc6670'; g.beginPath(); g.ellipse(fx * 1.2, my + sm * .8 + o * 22, mw * .7, o * 9, 0, 0, 7); g.fill(); }); path(mf, null); } else { path(c => { c.moveTo(-mw + fx * 1.2, my - sm * .5); c.quadraticCurveTo(fx * 1.2, my + sm * 1.1, mw + fx * 1.2, my - sm * .5); }, null); g.lineWidth = d.line * .5; path(c => { c.moveTo(-8 + fx * 1.2, my + 10 + sm * .4); c.quadraticCurveTo(fx * 1.2, my + 13 + sm * .4, 8 + fx * 1.2, my + 10 + sm * .4); }, null); g.lineWidth = d.line; }
  if (d.moustache || d.beard) for (const s of [-1, 1]) path(c => { c.moveTo(fx * 1.3, -39 + fy); c.quadraticCurveTo(s * 18 + fx * 1.3, -45 + fy, s * 32 + fx * 1.2, -24 + fy); c.quadraticCurveTo(s * 14 + fx * 1.3, -30 + fy, fx * 1.3, -30 + fy); c.closePath(); }, d.hairColor);
  // hair
  const H1 = (f, c = d.hairColor) => { path(f, c, false); clip(f, () => { g.fillStyle = hs; g.beginPath(); g.moveTo(34, -190); g.quadraticCurveTo(62, -130, 60, -40); g.lineTo(110, -40); g.lineTo(110, -190); g.fill(); g.strokeStyle = hl; g.lineWidth = 5; g.beginPath(); g.moveTo(-44, -152); g.quadraticCurveTo(-18, -172, 14, -168); g.stroke(); g.strokeStyle = hs; g.lineWidth = 2.6; for (let i = 0; i < 6; i++) { g.beginPath(); g.moveTo(-52 + i * 20, -172); g.quadraticCurveTo(-46 + i * 20, -140, -62 + i * 25, -112); g.stroke(); } g.strokeStyle = d.ink; g.lineWidth = d.line; }); path(f, null); };
  if (d.hair === 'side') H1(c => { c.moveTo(-78, -78); c.bezierCurveTo(-98, -150, -66, -196, -8, -194); c.bezierCurveTo(56, -200, 96, -156, 78, -78); c.quadraticCurveTo(70, -100, 64, -116); c.quadraticCurveTo(48, -118, 38, -138); c.quadraticCurveTo(10, -116, -34, -126); c.quadraticCurveTo(-60, -120, -66, -104); c.closePath(); });
  if (d.hair === 'short') H1(c => { c.moveTo(-76, -80); c.bezierCurveTo(-92, -140, -70, -180, -46, -178); c.lineTo(-34, -194); c.lineTo(-14, -182); c.lineTo(4, -198); c.lineTo(20, -183); c.lineTo(42, -190); c.bezierCurveTo(82, -172, 90, -136, 76, -80); c.lineTo(66, -110); c.lineTo(46, -128); c.lineTo(26, -122); c.lineTo(4, -132); c.lineTo(-20, -122); c.lineTo(-44, -130); c.lineTo(-66, -108); c.closePath(); });
  if (d.hair === 'long' || d.hair === 'bob') H1(c => { const L = d.hair === 'long' ? -8 : -38; c.moveTo(-84, L); c.bezierCurveTo(-108, -110, -88, -196, 0, -194); c.bezierCurveTo(88, -196, 108, -110, 84, L); c.quadraticCurveTo(66, L - 2, 60, L - 14); c.bezierCurveTo(74, -80, 62, -112, 34, -138); c.quadraticCurveTo(4, -116, -40, -118); c.bezierCurveTo(-66, -108, -72, -70, -60, L - 14); c.quadraticCurveTo(-68, L, -84, L); c.closePath(); });
  if (d.hair === 'curly' || d.hair === 'afro') { const R = d.hair === 'afro' ? 32 : 22, q = []; for (let i = 0; i < 17; i++) { const a = Math.PI * (1.0 + (i / 16)) ; q.push([Math.cos(a) * 74, -104 + Math.sin(a) * 66, R]); } for (let i = 0; i < 7; i++) q.push([-48 + i * 16, -146 - (i % 2) * 8, R * .95]); q.push([-76, -92, R * .8], [76, -92, R * .8]); q.forEach(([a, b, r]) => path(c => c.arc(a, b, r, 0, 7), d.hairColor)); g.fillStyle = d.hairColor; q.forEach(([a, b, r]) => { g.beginPath(); g.arc(a, b, r - d.line * .55, 0, 7); g.fill(); }); g.strokeStyle = hl; g.lineWidth = 3; q.forEach(([a, b, r], i) => { if (i % 2) { g.beginPath(); g.arc(a, b, r * .5, 3.4, 5); g.stroke(); } }); g.strokeStyle = d.ink; g.lineWidth = d.line; }
  if (d.hair === 'bald' || d.hair === 'grey') { for (const s of [-1, 1]) path(c => { c.moveTo(s * 70, -112); c.quadraticCurveTo(s * 98, -112, s * 92, -84); c.quadraticCurveTo(s * 98, -60, s * 76, -54); c.quadraticCurveTo(s * 80, -84, s * 68, -92); c.closePath(); }, d.hairColor); if (d.hair === 'grey') H1(c => { c.moveTo(-74, -100); c.bezierCurveTo(-86, -160, -40, -190, 10, -186); c.bezierCurveTo(60, -186, 84, -150, 74, -100); c.quadraticCurveTo(58, -132, 30, -138); c.quadraticCurveTo(-10, -150, -50, -128); c.quadraticCurveTo(-66, -120, -74, -100); c.closePath(); }); }
  if (d.hair === 'bun') { path(c => c.arc(4, -200, 28, 0, 7), d.hairColor); H1(c => { c.moveTo(-77, -72); c.bezierCurveTo(-94, -150, -60, -190, 0, -188); c.bezierCurveTo(60, -190, 94, -150, 77, -72); c.bezierCurveTo(72, -112, 40, -136, 2, -140); c.bezierCurveTo(-40, -136, -72, -112, -77, -72); c.closePath(); }); }
  if (d.glasses) { g.lineWidth = d.line * .95; for (const s of [-1, 1]) { g.fillStyle = 'rgba(225,244,255,.22)'; g.beginPath(); g.roundRect(s * 30 - 22 + fx, -93 + fy, 44, 34, 13); g.fill(); g.stroke(); g.beginPath(); g.moveTo(s * 52 + fx, -80 + fy); g.lineTo(s * 72, -80); g.stroke(); } g.beginPath(); g.moveTo(-8 + fx, -80 + fy); g.quadraticCurveTo(fx, -86 + fy, 8 + fx, -80 + fy); g.stroke(); }
  g.restore();
}
```

### `kit/props.js`

Glitter, sparkles, scissors, cable, pole.

```js file=kit/props.js
import { THREE, V, at3, ball, box, extrude, group, lathe, merge, mesh, noInk, scatter, softTube, star } from './parts.js';
import { clamp, ease, lerp, rng } from './motion.js';
// Heap of flakes: glitter, petals, coins, leaves, crumbs. .userData.set(u, t): u 0-1 grows the heap, flakes glint as t moves
export function pile(st, { r = 1.2, h = .9, n = 3600, size = .05, colors = ['#7a2fd0', '#a93be0', '#39c6e8', '#ff7ac0', '#f4f0ff', '#ffb63d', '#2fd0b0'], stray = .16, seed = 3 } = {}) {
  const g = group(), q = rng(seed), items = [], prof = u => h * Math.pow(Math.cos(clamp(u) * Math.PI / 2), 1.35), core = mesh(new THREE.LatheGeometry(Array.from({ length: 24 }, (_, i) => new THREE.Vector2(r * (1 - i / 23) + 1e-4, prof(1 - i / 23) * .97)), 56), st.mat(colors[0], { spec: 0, double: true })); g.add(core);
  for (let i = 0; i < n; i++) { const out = q() < stray, u = out ? 1 + Math.pow(q(), 2.2) * .85 : Math.sqrt(q()), a = q() * 6.283; items.push({ p: [Math.cos(a) * u * r, (out ? .02 : prof(u)) + q() * .03, Math.sin(a) * u * r], s: size * (.65 + q() * .7), r: [q() * 1.3 - .65, q() * 6.3, q() * 1.3 - .65], c: colors[Math.floor(q() * colors.length)] }); }
  const f = noInk(scatter(new THREE.CylinderGeometry(1, 1, .12, 6), st.mat('#ffffff', { spec: 1 }), items)); f.castShadow = false; g.add(f); g.userData.set = (u = 1) => { g.visible = u > .001; g.scale.set(lerp(.55, 1, ease.out(u)), Math.max(.001, u), lerp(.55, 1, ease.out(u))); }; return g; }
// Four-point glints that wink on and off around a point. .userData.set(t, camera azimuth)
export function sparkles(st, { n = 12, r = 1, h = 1, size = .2, colors = ['#ffffff', '#ffe9a0', '#d8f4ff'], seed = 5 } = {}) { const g = group(), q = rng(seed), S = Array.from({ length: n }, (_, i) => { const m = noInk(mesh(star(1, 4, .12), st.mat(colors[i % colors.length], { glow: 1.8, spec: 0 }))); m.castShadow = m.receiveShadow = false; m.scale.z = .1; const a = q() * 6.283; m.position.set(Math.cos(a) * r * q(), h * q(), Math.sin(a) * r * .5 + r * .5); g.add(m); return { m, o: q() * 2, k: .7 + q() * .6 }; }); g.userData.set = (t, az = 0, amt = 1) => S.forEach(({ m, o, k }) => { const v = Math.max(0, Math.sin((t * k + o) * 3.4)) ** 5 * amt; m.visible = v > .02; m.scale.set(size * v * k, size * v * k, size * .1 * v); m.rotation.set(0, az * Math.PI / 180, v * .25); }); return g; }
// Scissors standing in the XY plane, pivot at the origin, blades down. .userData.open(0-1)
export function scissors(st, { handle = '#e23a26', blade = '#d3d6d8', size = 1 } = {}) { const g = group(), M = st.mat(handle, { spec: st.S.mat === 'toon' ? 0 : 1 }), B = st.mat(blade, { spec: st.S.mat === 'toon' ? 0 : 2, metal: st.S.mat === 'soft' ? 1 : 0, rough: .28 }); const half = s => { const a = group(mesh(extrude([[-.13, .28], [.13, .28], [.15, -.15], [.1 * s + .01, -2.1], [-.0 + .06 * s, -2.22], [-.13, -.2]], .05, .015), B)); const ring = mesh(new THREE.TorusGeometry(.4, .115, 16, 48), M, [s * -.34, 1.12, .03]); ring.scale.set(.86, 1.12, 1); const nk = softTube(M, 14, 14); nk.userData.set([[0, .12, .03], [s * -.05, .42, .03], [s * -.16, .78, .03]], u => .13 + .03 * u); a.add(ring, nk); a.position.z = s * .035; return a; }, L = half(1), R = half(-1); g.add(L, R, mesh(at3(new THREE.CylinderGeometry(.09, .09, .26, 24), 0, 0, .03, 1, Math.PI / 2), st.mat('#7d8288', { spec: 1 }))); g.scale.setScalar(size); g.userData.open = u => { L.rotation.z = lerp(.02, .36, u); R.rotation.z = -lerp(.02, .36, u); }; g.userData.open(1); return g; }
// Hanging cable from a to b. .userData.cut(u, t0, t): before t0 it hangs whole; after, both ends fall and swing from their anchors
export function cable(st, { a, b, sag = .5, r = .07, color = '#26242a' } = {}) { const M = st.mat(color, { spec: 0 }), g = group(), A = softTube(M, 60, 12), B = softTube(M, 60, 12), P = u => { const p = lerp(a, b, u); p[1] -= 4 * sag * u * (1 - u); return p; }; g.add(A, B); g.userData.at = P; g.userData.cut = (u, t0 = Infinity, t = 0) => { const q = Math.max(0, t - t0), k = clamp(q / .55), f = ease.in(k), half = (e0, s0, s1, dir) => Array.from({ length: 9 }, (_, i) => { const v = i / 8, p = P(lerp(s0, s1, v)), len = Math.hypot(...P(s1).map((q, j) => q - e0[j])) * v, sw = Math.exp(-q * 1.4) * Math.sin(q * 6 - v * 1.2) * .3 * v * f; return lerp(p, [e0[0] + dir * .1 * v * len + sw * len, e0[1] - len * .98, e0[2]], f); }); A.userData.set(half(a, 0, u, 1), r); B.userData.set(half(b, 1, u, -1), r); }; g.userData.cut(.5); return g; }
// Wooden pole with an equipment can, for streets and farms
export const pole = (st, { h = 9, wood = '#8a5a30' } = {}) => group(mesh(new THREE.CylinderGeometry(.2, .24, h, 28).translate(0, h / 2, 0), st.mat(wood, { spec: 0, surface: st.S.mat === 'toon' ? undefined : 'wood' })), mesh(lathe([[0, 0], [.42, 0], [.44, .1], [.44, 1.05], [.4, 1.15], [0, 1.18]], .04), st.mat('#8b9197', { spec: 0 }), [.62, h * .72, .05]), mesh(box(3, .16, .16, .03), st.mat(wood, { spec: 0 }), [0, h * .95, 0]));
```

### `kit/player.js`

Optional browser player and exporter.

```js file=kit/player.js
// Optional: play, scrub and export the film in any modern browser, on the viewer's own graphics card.
import { AudioBufferSource, BufferTarget, CanvasSource, Mp4OutputFormat, Output, QUALITY_VERY_HIGH, getFirstEncodableAudioCodec, getFirstEncodableVideoCodec } from 'mediabunny';
export async function player({ stage, renderAt, duration, q, width, height }) {
  const el = (t, p = {}, css = '') => { const e = Object.assign(document.createElement(t), p); e.style.cssText = css; return e; }, src = window.AUDIO || '/audio/mix.wav', has = src.startsWith('data:') || (await fetch(src).catch(() => ({}))).ok, a = has ? new Audio(src) : null;
  document.body.style.cssText = 'margin:0;background:#e9e4da;color:#2b2622;font:600 15px system-ui;display:flex;flex-direction:column;align-items:center;gap:10px;padding:10px 0'; stage.canvas.style.cssText = 'height:min(84vh,170vw);width:auto;border-radius:14px;cursor:pointer;max-width:96vw;object-fit:contain'; document.body.append(stage.canvas);
  const bar = el('input', { type: 'range', min: 0, max: duration, step: .01, value: 0 }, 'width:min(48vh,90vw)'), row = el('div', {}, 'display:flex;gap:8px;flex-wrap:wrap;justify-content:center;align-items:center'), size = el('select', {}, 'font:inherit;padding:8px'), rate = el('select', {}, 'font:inherit;padding:8px'), btn = el('button', { textContent: 'Export MP4' }, 'font:inherit;padding:8px 16px;border:0;border-radius:8px;background:#2b2622;color:#fff;cursor:pointer'), msg = el('span', {}, 'min-width:9em');
  for (const s of [720, 1080, 1440, 2160]) size.append(el('option', { value: s, textContent: s === 2160 ? '4K' : s + 'p', selected: s === 1080 })); for (const s of [60, 30]) rate.append(el('option', { value: s, textContent: s + ' fps' })); row.append(size, rate, btn, msg); document.body.append(bar, row);
  let on = false, t0 = 0, busy = false; const now = () => a ? a.currentTime : performance.now() / 1000 - t0, seek = t => { if (a) a.currentTime = t; else t0 = performance.now() / 1000 - t; bar.value = t; renderAt(t); }; stage.canvas.onclick = () => { if (busy) return; on = !on; if (+bar.value >= duration - .05) seek(0); if (a) on ? a.play() : a.pause(); else t0 = performance.now() / 1000 - bar.value; }; bar.oninput = () => seek(+bar.value);
  (function tick() { if (on && !busy) { const t = Math.min(now(), duration); bar.value = t; renderAt(t); if (t >= duration) on = false; } requestAnimationFrame(tick); })(); renderAt(0);
  btn.onclick = () => { const k = +size.value / Math.min(width, height), p = new URLSearchParams(q); p.set('w', 2 * Math.round(width * k / 2)); p.set('h', 2 * Math.round(height * k / 2)); p.set('ss', +size.value > 1100 ? 1.5 : 2); p.set('export', rate.value); location.search = p; };
  if (!q.get('export')) return; busy = true; const fps = +q.get('export'), n = Math.round(duration * fps); btn.disabled = true;
  try { const codec = await getFirstEncodableVideoCodec(['avc', 'hevc', 'av1', 'vp9'], { width, height }); if (!codec) throw new Error('This browser cannot encode video at this size. Use a current Chrome or Edge.');
    const out = new Output({ format: new Mp4OutputFormat({ fastStart: 'in-memory' }), target: new BufferTarget() }), v = new CanvasSource(stage.canvas, { codec, bitrate: Math.round(width * height * fps * .16), keyFrameInterval: .5, latencyMode: 'quality' }); out.addVideoTrack(v, { frameRate: fps });
    let s; if (has) { const ac = await getFirstEncodableAudioCodec(['aac', 'opus']); s = ac && new AudioBufferSource({ codec: ac, bitrate: 256000 }); if (s) out.addAudioTrack(s); } await out.start(); if (s) { const c = new OfflineAudioContext(2, 48000, 48000); await s.add(await c.decodeAudioData(await (await fetch(src)).arrayBuffer())); s.close(); }
    for (let i = 0; i < n; i++) { renderAt(i / fps); await v.add(i / fps, 1 / fps); if (i % 5 === 0) { msg.textContent = `Exporting ${Math.round(i / n * 100)} %`; bar.value = i / fps; await new Promise(r => setTimeout(r)); } } await out.finalize();
    const url = URL.createObjectURL(new Blob([out.target.buffer], { type: 'video/mp4' })); el('a', { href: url, download: `film_${width}x${height}_${fps}.mp4` }).click(); window.exported = { codec, bytes: out.target.buffer.byteLength, url }; msg.textContent = `Saved (${codec}, ${(out.target.buffer.byteLength / 1e6).toFixed(1)} MB)`; }
  catch (e) { msg.textContent = 'Export failed: ' + e.message; window.exported = { error: e.message }; } busy = false; btn.disabled = false; }
```

### `example_hen.js`

Example scene: rich 3D animal.

```js file=example_hen.js
// Rich 3D animal scene: a hen meets a pile of glitter.
import { cameraAt, clamp, ease, lerp, seg, show } from './kit/motion.js'; import { bird } from './kit/creatures.js'; import { meadow } from './kit/world.js'; import { pile, sparkles } from './kit/props.js'; import { flutter, burst } from './kit/parts.js'; import { THREE } from './kit/parts.js';
export default { look: 'cinema', words: [{ w: 'Give', s: .1, e: .4 }, { w: 'a', s: .4, e: .5 }, { w: 'chicken', s: .5, e: 1 }, { w: 'glitter', s: 1.1, e: 1.7 }], build({ stage }) {
  const w = meadow(stage, { avoid: [[0, 0, 1.0], [2.2, .8, 1.35]] }), hen = bird(stage, {}), heap = pile(stage, { r: 1.15, h: 1.0 }), sp = sparkles(stage, { n: 16, r: 1.1, h: 1.3 }); stage.scene.add(w.group, hen, heap, sp); hen.position.y = w.y(0, 0); heap.position.set(2.2, w.y(2.2, .8), .8); sp.position.copy(heap.position);
  const bits = burst(new THREE.CylinderGeometry(1, 1, .15, 6), stage.mat('#c04be8', { spec: 1 }), { n: 40, speed: 1.5, up: 3.4, size: .05, life: 1.1 }); bits.position.set(2.2, 1, .8); stage.scene.add(bits);
  return { duration: 4, caption: { style: 'pop', y: .75 }, camera: t => cameraAt(t, [{ t: 0, look: [.75, 1.75, .3], az: 14, el: 5, dist: 11.2, fov: 34, push: .5 }]), update(t) { w.update(t); stage.lightAt(1, 1, 0, 5); const p = seg(t, 2.1, .28, ease.in) * (1 - seg(t, 2.6, .5)); hen.userData.pose({ t, peck: p, look: .25 * Math.sin(t) }); heap.userData.set(1); sp.userData.set(t, 14); bits.userData.set(t - 2.4); } }; } };
```

### `example_wire.js`

Example scene: 2.5D comic with two hosts.

```js file=example_wire.js
// 2.5D comic scene: farm, cow, falling cable, two presenters.
import { cameraAt, clamp, ease, lerp, seg, show, spring, kick } from './kit/motion.js'; import { beast, speaking } from './kit/creatures.js'; import { meadow, building } from './kit/world.js'; import { cable, pole, scissors } from './kit/props.js'; import { presenter } from './kit/presenter.js'; import { box, mesh } from './kit/parts.js';
const words = [{ w: 'Someone', s: .1, e: .5 }, { w: 'cuts', s: 1.2, e: 1.55 }, { w: 'the', s: 1.6, e: 1.7 }, { w: 'wire', s: 1.7, e: 2.1 }];
export default { look: 'comic', words, build({ stage }) {
  const w = meadow(stage, { barn: false, avoid: [[0, 0, 2]], wood: '#b87a3c' }), s = stage.scene, cow = beast(stage, 'cow'), home = building(stage, { kind: 'house', wall: '#ecd3a0', roof: '#c4451f', w: 5, d: 5, h: 4.2 }), pl = pole(stage, { h: 11 }), c = cable(stage, { a: [-1.5, 10.1, .4], b: [2.72, 3.9, .6], sag: .7, r: .075 }), sc = scissors(stage, { size: 1.3 }); s.add(w.group, cow, home, pl, c, sc, mesh(box(.42, .42, .34, .04), stage.mat('#8b9197', { spec: 0 }), [2.74, 3.7, .6]));
  cow.position.set(-1.0, w.y(-2, -1.2), -1.3); home.position.set(5.3, 0, -1.6); pl.position.set(-1.6, 0, .4); const T = 1.2, hit = c.userData.at(.52);
  return { duration: 3.6, caption: { style: 'pop', y: .8, size: 112, hot: { cuts: '#ffd84a' } }, camera: t => cameraAt(t, [{ t: 0, look: [.7, 4.6, 0], az: 5, el: 3, dist: 20.5, fov: 34, push: .5 }]),
    paint(g, t, { w: W, h: H }) { const A = speaking(words, t); presenter(g, W * .15, H, 330, { hair: 'grey', hairColor: '#c4c1ba', age: 1, glasses: true, moustache: true, outfit: 'suit', top: '#4a4650', badge: true, seed: 3 }, { t, mood: t > T ? 'shock' : 'think', look: [.6, .5] }); presenter(g, W * .47, H, 340, { hair: 'side', outfit: 'jacket', badge: true, seed: 1 }, { t, mood: t > T ? 'shock' : 'calm', look: [-.1, .8], mouth: A }); },
    update(t) { w.update(t); stage.lightAt(0, 3, 0, 9); cow.userData.pose({ t, head: 1 - seg(t, T + .15, .5) }); const go = ease.out(clamp(t / .6)), op = t < T - .16 ? .85 : lerp(.85, 0, seg(t, T - .16, .16, ease.in)) + .7 * seg(t, T + .35, .5); sc.position.set(hit[0] + .1, hit[1] + 1.5 + 5 * (1 - go) + kick(t, T, .12, 5, 7) + 7 * seg(t, T + 1.3, .6, ease.inBack), 1.0); sc.rotation.z = .12 + .03 * Math.sin(t * 3); sc.userData.open(op); c.userData.cut(.52, T, t); } }; } };
```

### `film.js`

Demo film: why honey does not spoil.

```js file=film.js
// DEMO: proves the kit works. Replace this whole file for a new idea; keep only the shape { look, build() }.
import { THREE, V, arrow, ball, box, burst, clamp, ease, extrude, eyes, group, hash, lathe, mesh, noInk, pour, seg, star, tex } from './kit/parts.js';
import { arc, cameraAt, drop, keys, kick, lerp, noise, show, spring, squash } from './kit/motion.js';
export default { look: 'inkToon', build({ stage, at }) {
  const { scene, mat, lightAt } = stage, put = (o, ...p) => { o.position.set(...p); scene.add(o); return o; };
  // ---- spoken moments ----
  const T = { bad: at('bad'), clean: at('clean'), thirsty: at('thirsty'), lands: at('lands'), drinks: at('drinks'), dry: at('dry'), keep: at('keep'), lid: at('lid'), open: at('open'), air: at('air'), end: 11.3 };
  // ---- set ----
  const cloth = tex(1024, 1024, (g, w) => { g.fillStyle = '#fff8e6'; g.fillRect(0, 0, w, w); g.fillStyle = 'rgba(64,182,164,.5)'; for (let i = 0; i < 16; i += 2) { g.fillRect(i * w / 16, 0, w / 16, w); g.fillRect(0, i * w / 16, w, w / 16); } });
  const table = put(mesh(new THREE.CylinderGeometry(6.4, 6.4, .3, 96), mat('#ffffff', { map: cloth, spec: 0 })), 0, -.15, 0);
  put(mesh(new THREE.PlaneGeometry(40, 30), mat('#ffb48a', { spec: 0 })), 0, 3, -8);
  put(mesh(box(40, .5, .3), mat('#fff1dc', { spec: 0 })), 0, -1.6, -7.8);
  const win = put(group(mesh(extrude([[-2, 0], [2, 0], ...Array.from({ length: 25 }, (_, i) => [2 * Math.cos(i / 24 * Math.PI), 3.2 + 2 * Math.sin(i / 24 * Math.PI)])], .3, .08), mat('#fff6e6', { spec: 0 })),
    mesh(extrude([[-1.7, .3], [1.7, .3], ...Array.from({ length: 25 }, (_, i) => [1.7 * Math.cos(i / 24 * Math.PI), 3.2 + 1.7 * Math.sin(i / 24 * Math.PI)])], .1, .01), mat('#8fdcf5', { spec: 0 }), [0, 0, .24]),
    mesh(box(.14, 4.8, .12), mat('#fff6e6'), [0, .2, .32]), mesh(box(3.4, .14, .12), mat('#fff6e6'), [0, 2.6, .32]), mesh(ball(.55), mat('#ffe27a', { spec: 0 }), [.8, 3.5, .1])), -2.6, 1.6, -7.8);
  const shelf = put(group(mesh(box(4.4, .22, 1), mat('#a8623a'))), 3.4, 3.4, -7.4);
  ['#3d8bd9', '#f2c230', '#e4574c', '#5fb673'].forEach((c, i) => { const b = mesh(box(.34, 1.3 + hash(i) * .5, .8, .04), mat(c), [-1.7 + i * .38, .22, 0]); if (i === 3) b.rotation.z = -.16; shelf.add(b); });
  shelf.add(mesh(lathe([[0, 0], [.4, 0], [.52, .7], [.58, .7], [.58, .85], [0, .85]]), mat('#f7f0e2'), [1, .22, 0])); for (let i = 0; i < 7; i++) { const l = mesh(ball(.3, 20), mat('#4fae5b'), [1 + Math.sin(i * 2.4) * .42, 1.3 + (i % 3) * .28, Math.cos(i * 2.4) * .3]); l.scale.set(1, 1.3, .8); shelf.add(l); }
  // ---- jar ----
  const jar = put(group(), 0, 0, 0), honeyM = mat('#f8a81c', { spec: 3 });
  const honey = mesh(lathe([[0, .12], [.98, .12], [1.08, .3], [1.08, 1.9], [0, 1.9]], .12), honeyM); jar.add(honey);
  const glass = mesh(lathe([[0, 0], [1.08, 0], [1.2, .2], [1.2, 2.1], [.98, 2.42], [.98, 2.6]], .14), mat('#d9f6ff', { opacity: .04, spec: 7 })); jar.add(glass);
  const rim = mesh(new THREE.TorusGeometry(.98, .075, 20, 80).rotateX(Math.PI / 2), mat('#e9fbff'), [0, 2.62, 0]); jar.add(rim);
  const hex = Array.from({ length: 6 }, (_, i) => [Math.sin(i / 6 * 6.2832) * .5, Math.cos(i / 6 * 6.2832) * .5]);
  const label = group(mesh(extrude(hex, .06, .03), mat('#fff3d2', { spec: 0 })), mesh(extrude(hex.map(p => p.map(v => v * .72)), .06, .01), mat('#e2572b', { spec: 0 }), [0, 0, .03])); label.position.set(0, .72, 1.2); jar.add(label);
  const face = eyes(stage, .23, .3); face.position.set(0, 1.62, 1.12); jar.add(face);
  const lid = group(mesh(lathe([[0, 0], [1.12, 0], [1.12, .42], [0, .42]], .08), mat('#e2572b')), mesh(ball(.2), mat('#fff3d2'), [0, .5, 0])); scene.add(lid);
  // ---- props ----
  const dipper = group(mesh(new THREE.CylinderGeometry(.075, .095, 2.6, 24).translate(0, 1.9, 0), mat('#c98648', { spec: 0 }))); for (let i = 0; i < 6; i++) dipper.add(mesh(new THREE.TorusGeometry(.17 + .13 * Math.sin((i + .6) / 6 * 3), .075, 14, 40).rotateX(Math.PI / 2), mat(i % 2 ? '#f8a81c' : '#c98648'), [0, .05 + i * .125, 0])); dipper.add(mesh(ball(.2), honeyM, [0, .02, 0])); scene.add(dipper);
  const strand = pour(honeyM); scene.add(strand);
  const appleM = mat('#e8413c', { apple: 1 }), leafM = mat('#54b04f', { apple: 1, double: true });
  const apple = put(group(mesh(lathe([[0, .1], [.32, 0], [.66, .32], [.72, .75], [.5, 1.08], [.18, 1.02], [0, .88]], .2), appleM), mesh(new THREE.CylinderGeometry(.035, .05, .4, 12), mat('#6b4126'), [0, 1.1, 0])), 2.05, 0, .7);
  const leaf = mesh(ball(.24, 20), leafM, [.2, 1.24, 0]); leaf.scale.set(1.1, .25, .6); leaf.rotation.z = .5; apple.add(leaf);
  const soap = put(group(mesh(box(1.15, .5, .8, .2), mat('#ff9fc0'))), -1.95, 0, 1.0), foam = group(); for (let i = 0; i < 11; i++) foam.add(mesh(ball(.13 + hash(i) * .13, 20), mat('#ffffff', { spec: 0 }), [(hash(i + 9) - .5) * 1, .5 + hash(i + 3) * .14, (hash(i + 5) - .5) * .6])); soap.add(foam);
  const glints = [0, 1, 2].map(i => put(noInk(mesh(star(.32), mat('#ffffff', { glow: 2.5, spec: 0 }))), -2.4 + i * .5, 1.15 + (i % 2) * .4, 1.3));
  // ---- germ ----
  const germ = group(), germM = mat('#79d13c', { germ: 1 }), body = mesh(new THREE.IcosahedronGeometry(.4, 12), germM); germ.add(body); scene.add(germ);
  const P0 = body.geometry.attributes.position.array.slice(); for (let i = 0; i < 16; i++) { const y = 1 - (i + .5) / 8, a = i * 2.4, r = Math.sqrt(1 - y * y), d = [Math.cos(a) * r, y, Math.sin(a) * r]; if (d[2] > .55) continue; const s = mesh(new THREE.CapsuleGeometry(.045, .12, 6, 12), germM, d.map(v => v * .45)); s.quaternion.setFromUnitVectors(V([0, 1, 0]), V(d)); germ.add(s); }
  const gEyes = eyes(stage, .13, .15); gEyes.position.set(0, .1, .33); germ.add(gEyes);
  const water = Array.from({ length: 16 }, (_, i) => { const m = mesh(ball(.085, 20), mat('#58c3ff')); scene.add(m); return m; });
  const splash = burst(ball(1, 16), honeyM, { n: 12, speed: 1.1, up: 2.6, size: .09, life: .5 }); splash.position.set(0, 1.95, .1); scene.add(splash);
  const airA = Array.from({ length: 7 }, () => { const a = mesh(arrow(.62, .17), mat('#54c4f4')); scene.add(a); return a; });
  const red = new THREE.Color('#e8413c'), brown = new THREE.Color('#7d5a35'), green = new THREE.Color('#79d13c'), grey = new THREE.Color('#a9a58c'), leafG = new THREE.Color('#54b04f');
  const shots = [
    { t: 0, look: [.75, 1.95, 0], az: -10, el: 13, dist: 15, push: .5 },
    { t: T.clean - .75, d: .8, look: [-.75, 1.75, .4], az: -8, el: 11, dist: 14.4 },
    { t: T.thirsty - .6, d: .7, look: [0, 2.0, .4], az: 4, el: 7, dist: 10.6, push: .8 },
    { t: T.lands - .75, d: .75, look: [0, 2.3, -.05], az: -14, el: 54, dist: 8.6, push: .8 },
    { t: T.keep - .42, d: 1.15, look: [0, 2.15, 0], az: 10, el: 10, dist: 13.4 },
    { t: T.open - .1, d: .9, look: [0, 2.35, 0], az: -10, el: 19, dist: 13, push: .5 }];
  return { duration: T.end, camera: t => cameraAt(t, shots),
    caption: { boxWords: ['honey', 'clean', 'dry', 'open'] },
    stickers: [{ text: 'THIRSTY', t: T.thirsty, out: T.lands - .55, y: .79 }, { text: 'ZERO WATER', t: T.dry, out: T.keep - .1, color: '#8fe3ff', y: .72 }, { text: 'LID ON', t: at('on'), out: T.open - .25, y: .79 }],
    cues: [{ t: 0.1, s: 'whoosh', v: .4 }, { t: T.bad, s: 'squeak', v: .6, p: .6, x: .4 }, { t: T.clean - .32, s: 'thud', v: .7, x: -.4 }, { t: T.clean + .02, s: 'chime', v: .45 }, { t: T.thirsty, s: 'pop' }, { t: T.lands, s: 'splat' }, { t: T.lands - .4, s: 'swish', v: .4 },
      ...[0, 1, 2, 3, 4].map(i => ({ t: T.drinks + i * .08, s: 'drip', v: .4, p: 1 + i * .1 })), { t: T.dry, s: 'pop', p: .7 }, { t: T.lid, s: 'clunk', v: 1 }, { t: T.lid + .02, s: 'thud', v: .7 }, { t: T.open - .02, s: 'pop', p: 1.4 }, { t: T.open, s: 'whoosh', v: .5 }, { t: T.air - .1, s: 'pour', v: .4, p: 1.6 }],
    update(t) {
      lightAt(0, 1.5, 0, 6.5);
      const wob = kick(t, T.lid, .05, 5, 7) + kick(t, T.lands, .035, 4, 6) - .07 * seg(t, T.thirsty - .22, .16) * (1 - seg(t, T.thirsty - .04, .08)) + kick(t, T.thirsty, .07, 3.5, 6);
      jar.scale.set(...squash(1 - wob)); jar.rotation.z = .02 * noise(t * .8, 4);
      const fill = 1 + .1 * seg(t, T.air - .3, 1.4) ; honey.scale.y = fill;
      // dipper leaves during the first line, trailing honey
      const up = keys(t, [[0, 0], [.9, .32, ease.out], [T.bad + .2, .4], [T.bad + .75, 5, ease.in]]); dipper.position.set(.1, 2.55 + up, 0); dipper.rotation.z = -.16 + .05 * noise(t, 8); dipper.visible = t < T.clean;
      strand.userData.pour([.1, 2.6 + up, 0], [.1, 1.86, .05], 1, seg(t, T.bad - .5, .55, ease.in), .085, t);
      // apple rots on "bad"
      const rot = seg(t, T.bad - .08, .5), gone = seg(t, T.clean - .95, .4, ease.inBack); appleM.color.lerpColors(red, brown, rot); leafM.color.lerpColors(leafG, brown, rot);
      apple.scale.set(1 + .1 * rot, 1 - .3 * rot + kick(t, T.bad, .08, 5, 7), 1 + .1 * rot); apple.position.x = 2.05 + gone * 5; apple.rotation.z = -.14 * rot - gone * 1.4; apple.visible = gone < 1; leaf.rotation.z = .5 - 1.4 * rot;
      // soap
      const land = T.clean - .32, bye = seg(t, T.thirsty - .55, .4, ease.inBack); soap.position.set(-2.2 - bye * 5, drop(t, land, 6), 1); soap.scale.set(...squash(1 - kick(t, land, .22, 5, 8))); soap.rotation.set(0, .3, bye * .8); soap.visible = t > land - .4 && bye < 1;
      foam.children.forEach((f, i) => f.scale.setScalar(show(t, land + .04 + i * .02)));
      glints.forEach((g, i) => { const a = T.clean + i * .1, s = seg(t, a, .14, ease.out) * (1 - seg(t, a + .22, .3)); g.visible = s > 0; g.scale.setScalar(s + .001); g.rotation.z = (t - a) * 1.6; });
      // jar wakes up on "thirsty"
      const look = t < T.lands + .1 ? [.35 * noise(t * .9, 2), t > T.lands - .5 ? 1 : 0] : t < T.lid ? [0, 1] : [0, t > T.open ? .8 : 0]; face.scale.setScalar(show(t, T.thirsty - .02) + .0001); face.userData.set({ x: look[0], y: look[1], t, open: t > T.lid && t < T.lid + .3 ? .15 : 1 });
      // germ falls, lands, dries out
      const dry = seg(t, T.drinks - .05, T.dry - T.drinks + .15), y = drop(t, T.lands, 3.4, 2.14, { bounce: .2 }), sink = seg(t, T.keep - .1, .55, ease.in);
      germ.visible = t > T.lands - .42 && sink < 1; germ.position.set(0, y - .2 * dry - sink * .7, 0); germ.rotation.set(-.25, .15 * noise(t * 1.4, 5), .1 * Math.sin(t * 7) * (1 - dry)); germ.scale.set(...squash(1 - kick(t, T.lands, .3, 4, 7)).map(v => v * lerp(1, .56, dry)));
      germM.color.lerpColors(green, grey, dry); gEyes.userData.set({ x: 0, y: .3 - dry, t, open: 1 - .55 * dry });
      const p = body.geometry.attributes.position; for (let i = 0; i < P0.length; i += 3) { const n = Math.sin(P0[i] * 21) * Math.sin(P0[i + 1] * 23 + 1) * Math.sin(P0[i + 2] * 19 + 2), k = 1 - dry * .26 * Math.abs(n) * 1.6; for (let j = 0; j < 3; j++) p.array[i + j] = P0[i + j] * k; } p.needsUpdate = true; body.geometry.computeVertexNormals();
      splash.userData.set(t, T.lands);
      water.forEach((w, i) => { const a = T.drinks - .08 + i * .026, u = seg(t, a, .42, ease.linear), th = i * 2.4; w.visible = u > 0 && u < 1; const q = arc([Math.cos(th) * .3, 2.15, Math.sin(th) * .3], [Math.cos(th) * .82, 1.88, Math.sin(th) * .82], .35, u); w.position.set(...q); w.scale.setScalar(Math.sin(Math.PI * clamp(u * .92 + .06)) + .01); });
      // lid
      const off = seg(t, T.open - .05, .75, ease.out), ly = t < T.open - .05 ? drop(t, T.lid, 5, 2.6, { bounce: .16, n: 1 }) : 2.6; lid.visible = t > T.lid - .42 && off < 1; lid.position.set(off * 4.5, ly + 5 * off - 1.2 * off * off, 0); lid.rotation.set(0, 0, -off * 3.2);
      // air streams in
      airA.forEach((a, i) => { const u = ((t - (T.air - .75)) * .85 - i * .15), k = u - Math.floor(u), live = t > T.air - .75 + i * .17 && u > 0, th = i * 2.4; a.visible = live; if (!live) return; a.position.set(Math.cos(th) * lerp(1.5, .45, k), 5.0 - 2.6 * k, Math.sin(th) * lerp(.9, .3, k)); a.rotation.set(0, .4 * Math.sin(th), Math.PI + Math.cos(th) * .3 * (1 - k)); a.scale.setScalar(ease.out(clamp(k * 5)) * (1 - ease.in(clamp(k * 4 - 3))) + .001); });
    } };
} };
```


---

*Checked on 2026-12-23 with three.js 0.188, Playwright Chromium, Node 20, Python 3.13 and ffmpeg.*
