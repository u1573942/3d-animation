# trey-dark-toons — Complete Archive Contents

Organized Markdown export of every readable text, documentation, config, tool, and source file from `trey-dark-toons.zip` (59 source/config/doc files included verbatim).

## Omitted Binary / Non-Embeddable Assets

- **Audio/Video (`.mp4` / `.wav`)**: None were present inside `trey-dark-toons.zip`.
- **Binary fonts (omitted)**: `template/public/fonts/Poppins-Bold.ttf` (155,996 bytes), `template/public/fonts/Poppins-ExtraBold.ttf` (154,836 bytes).
- **Empty folders**: `template/public/maps/`, `template/public/sfx/`.
- **Lockfile (summarized below instead of raw 149 KB hash dump)**: `template/package-lock.json` (149,492 bytes — exact resolved versions listed in Section 2).

## Directory Tree

```text
trey-dark-toons/
  SKILL.md (8,696 B)
  template/
    README.md (446 B)
    package-lock.json (149,492 B) (lockfile — summarized)
    package.json (804 B)
    remotion.config.ts (184 B)
    tsconfig.json (368 B)
    public/
      README.txt (256 B)
      fonts/
        OFL-Poppins.txt (4,385 B)
        Poppins-Bold.ttf (155,996 B) (binary font — omitted)
        Poppins-ExtraBold.ttf (154,836 B) (binary font — omitted)
      maps/
        (empty directory)
      sfx/
        (empty directory)
    src/
      Root.tsx (4,155 B)
      index.ts (93 B)
      demo/
        Demo.tsx (2,833 B)
        DemoCast.tsx (2,451 B)
        DemoMove.tsx (2,738 B)
        Street.tsx (5,810 B)
      gulf/
        Cutout.tsx (9,566 B)
        Dark.tsx (11,610 B)
        DarkFilm.tsx (59,337 B)
        Film.tsx (13,193 B)
        Look.tsx (9,548 B)
        MapFilm.tsx (32,708 B)
        mapdata.ts (7,106 B)
        props.tsx (7,493 B)
        rig2d.gen.d.ts (490 B)
        rig2d.gen.js (40,005 B)
      inkbeat/
        types.ts (293 B)
        util.ts (636 B)
        char/
          Character3D.tsx (21,433 B)
          Inked.tsx (1,127 B)
          cast.ts (2,046 B)
          clothes.ts (25,409 B)
          face.ts (20,146 B)
          family.ts (10,295 B)
          geometry.ts (30,459 B)
          handProps.tsx (4,929 B)
          material.ts (15,405 B)
          skeleton.ts (4,399 B)
        core/
          View.tsx (3,874 B)
          captions.tsx (2,795 B)
          castLight.tsx (2,799 B)
          frame.tsx (1,605 B)
          ik.ts (4,653 B)
          kit.tsx (7,520 B)
          liquid.tsx (14,585 B)
          moods.ts (8,821 B)
          rig.ts (6,114 B)
          shadows.ts (3,161 B)
          shots.ts (3,669 B)
        lookdev/
          LookRig.tsx (3,820 B)
          presets.ts (5,391 B)
        mat/
          components.tsx (1,516 B)
          glow.tsx (1,943 B)
          materials.ts (12,365 B)
          paint.ts (22,161 B)
          sky.tsx (20,875 B)
        post/
          PostFX.tsx (7,733 B)
          pipeline.ts (23,937 B)
          shaders.ts (18,858 B)
    tools/
      build_maps.ps1 (695 B)
      fetch_tiles.mjs (1,406 B)
      mix_sfx.ps1 (2,986 B)
```

## Table of Contents

- **1. Skill & Documentation** (4 files)
  - `SKILL.md`
  - `template/README.md`
  - `template/public/README.txt`
  - `template/public/fonts/OFL-Poppins.txt`
- **2. Project Configuration** (3 files)
  - `template/package.json`
  - `template/remotion.config.ts`
  - `template/tsconfig.json`
- **3. Build & Audio Tools** (3 files)
  - `template/tools/build_maps.ps1`
  - `template/tools/fetch_tiles.mjs`
  - `template/tools/mix_sfx.ps1`
- **4. Entrypoint & Demo Compositions** (6 files)
  - `template/src/index.ts`
  - `template/src/Root.tsx`
  - `template/src/demo/Demo.tsx`
  - `template/src/demo/DemoCast.tsx`
  - `template/src/demo/DemoMove.tsx`
  - `template/src/demo/Street.tsx`
- **5. Gulf War Dark-Toons Film Module (src/gulf/)** (10 files)
  - `template/src/gulf/rig2d.gen.d.ts`
  - `template/src/gulf/rig2d.gen.js`
  - `template/src/gulf/Cutout.tsx`
  - `template/src/gulf/Dark.tsx`
  - `template/src/gulf/DarkFilm.tsx`
  - `template/src/gulf/Film.tsx`
  - `template/src/gulf/Look.tsx`
  - `template/src/gulf/MapFilm.tsx`
  - `template/src/gulf/mapdata.ts`
  - `template/src/gulf/props.tsx`
- **6. Inkbeat Engine — Types & Utilities** (2 files)
  - `template/src/inkbeat/types.ts`
  - `template/src/inkbeat/util.ts`
- **7. Inkbeat Engine — Core (src/inkbeat/core/)** (11 files)
  - `template/src/inkbeat/core/View.tsx`
  - `template/src/inkbeat/core/captions.tsx`
  - `template/src/inkbeat/core/castLight.tsx`
  - `template/src/inkbeat/core/frame.tsx`
  - `template/src/inkbeat/core/ik.ts`
  - `template/src/inkbeat/core/kit.tsx`
  - `template/src/inkbeat/core/liquid.tsx`
  - `template/src/inkbeat/core/moods.ts`
  - `template/src/inkbeat/core/rig.ts`
  - `template/src/inkbeat/core/shadows.ts`
  - `template/src/inkbeat/core/shots.ts`
- **8. Inkbeat Engine — Characters (src/inkbeat/char/)** (10 files)
  - `template/src/inkbeat/char/Character3D.tsx`
  - `template/src/inkbeat/char/Inked.tsx`
  - `template/src/inkbeat/char/cast.ts`
  - `template/src/inkbeat/char/clothes.ts`
  - `template/src/inkbeat/char/face.ts`
  - `template/src/inkbeat/char/family.ts`
  - `template/src/inkbeat/char/geometry.ts`
  - `template/src/inkbeat/char/handProps.tsx`
  - `template/src/inkbeat/char/material.ts`
  - `template/src/inkbeat/char/skeleton.ts`
- **9. Inkbeat Engine — Lookdev (src/inkbeat/lookdev/)** (2 files)
  - `template/src/inkbeat/lookdev/LookRig.tsx`
  - `template/src/inkbeat/lookdev/presets.ts`
- **10. Inkbeat Engine — Materials & Sky (src/inkbeat/mat/)** (5 files)
  - `template/src/inkbeat/mat/components.tsx`
  - `template/src/inkbeat/mat/glow.tsx`
  - `template/src/inkbeat/mat/materials.ts`
  - `template/src/inkbeat/mat/paint.ts`
  - `template/src/inkbeat/mat/sky.tsx`
- **11. Inkbeat Engine — Post-Processing (src/inkbeat/post/)** (3 files)
  - `template/src/inkbeat/post/PostFX.tsx`
  - `template/src/inkbeat/post/pipeline.ts`
  - `template/src/inkbeat/post/shaders.ts`

## 1. Skill & Documentation

### `SKILL.md`
*109 lines · 8,696 bytes*

````markdown
---
name: trey-dark-toons
description: Make a dark, cinematic cartoon explainer video (16:9) from a voiceover, in Remotion. Hand-drawn 2D cut-out characters act inside real 3D sets with movie camera moves, depth of field and documentary lower thirds; satellite map shots are used only where geography is the point. Use for a history or news explainer cartoon, a "dark toons" video, or /trey-dark-toons.
---

# trey-dark-toons

Turns a narration into a dark cartoon explainer: paper-doll characters with big heads standing in lit 3D rooms, cut like a film, with tilted satellite maps for the geography beats. Everything is code, so it costs nothing to render.

`template/` is a working Remotion project with the whole look wired and one finished example (the first 78 seconds of a Gulf War explainer). Build on it; do not rebuild it.

## 0. Setup

Needs Node.js 20+, FFmpeg and an installed Chrome. Python with `faster-whisper` is optional (word timings).

1. Copy `template/` into the working folder and run `npm install`.
2. Put the voiceover at `public/narration.mp3`. No voiceover yet: write the script with the user and stop until they supply audio.
3. Render with the installed Chrome (Remotion's own browser download often fails):

```
npx remotion still src/index.ts <CompId> out/test.jpg --frame=120 --scale=0.3334 --gl=angle --timeout=240000 --chrome-mode=chrome-for-testing --browser-executable="<path to chrome>"
npx remotion render src/index.ts <CompId> out/part.mp4 --scale=0.5 --concurrency=3 --gl=angle --timeout=240000 --chrome-mode=chrome-for-testing --browser-executable="<path to chrome>"
```

`--scale` must give whole-pixel sizes (0.5, 0.3334 or 1). Sixteen seconds of character animation takes about three minutes at 0.5.

4. Map shots need two stitched satellite sheets in `public/maps/`. Ask the user before downloading; then run `tools/build_maps.ps1` (Esri World Imagery; show "Map imagery © Esri, Maxar, Earthstar Geographics" wherever the video is published).

## 1. Time the script before anything else

Never type a cut time by eye. Get word timings, then put every cut on a sentence or clause start.

- Best: `faster-whisper` with `word_timestamps=True`. Decode the audio to 16 kHz mono PCM with ffmpeg and pass the numpy array (passing a file path can fail on some builds).
- Fallback: `ffmpeg -af silencedetect=noise=-32dB:d=0.15` and cut on the pauses.
- Write the shot list as a comment block above each part: time range, the line spoken, what is on screen.

## 2. Shot grammar

- **Characters carry the story.** Reactions, arguments, decisions, jokes: a character scene.
- **Maps only where geography is the point**: a border, an invasion route, sanctions around a country, troop movements, a location reveal, a title card over terrain. Never run two map shots back to back unless the line is about two places. A typical minute has two or three map inserts of 2 to 5 seconds.
- A new shot every 3 to 7 seconds. Inside a shot, cut between two or three camera set-ups on clause starts.
- One idea per shot, shown literally: "heavily in debt" is a pile of bills landing on the desk; "the order" is a stamp slamming in.
- Each scene gets a corner slug (`ARCHIVE 07 // BAGHDAD`) and usually one lower third. Keep on-screen wording your own and short; facts on screen (dates, names, numbers) must be checked, not guessed.

## 3. The look

- Moods `NOIR` (interiors: one warm practical light, cool window light, light shafts) and `WAR` (map table, desert) in `src/gulf/Dark.tsx`. `Bars` adds the 2.39:1 letterbox.
- Keep faces lit: add a small warm point light near any character standing on the dark side of a set.
- Light shafts go behind characters, never across faces. Emissive props stay under about 1.2 or they burn out.
- Documentary type: `LowerThird` (gold rule, serif tracked caps, typewriter slug) and `Slug` in `DarkFilm.tsx`; `Stamp` for slammed words.

## 4. Characters

- Drawn by `src/gulf/rig2d.gen.js` as SVG. A character is a plain object: `{ hair, hairColor, facial, hat, glasses, outfit: { type: "suit" | "robe" | "uniform" | "hoodie", color, accent }, prop }`. Hair: side, short, long, bun, curly, sides, none. Hats: beret, helmet, cap, tophat, ghutra, crown. Facial: moustache, walrus, big.
- Add cast members to `CAST` in `DarkFilm.tsx`. Keep one family; change hair, hat and outfit only.
- Real public figures are caricatures in this style, named in a lower third. Do not trace a photo.
- Poses: idle, hips, point, hold, spread, facepalm, cheer. Expressions: neutral, smug, angry, shocked, suspicious, weary, bored, sad, crying, sleepy.
- Acting is a list of beats: `{ t, pose, expr, dur?, yaw?, pitch?, lean?, head?, talk?, wag?, nod?, hop?, stomp? }` passed to `perform(reg, who, beats, u, t, seed)`. The first beat is `t: -1` (the pose the shot opens on). The rig draws every in-between frame, with anticipation, overshoot, blinks and a lagging off-hand.
- Stagger: no two characters change pose on the same frame. A listener reacts 0.3 to 0.6 s after the speaker's gesture.
- Place the result with `<Cutout sprite h p cam lit squash tilt hop />`. Heights: 2.0 standing on a stage, 2.3 behind the desk, 1.5 on the map table. Use `flip` for a character facing left.

## 5. Camera

- `camAt(setups, u)`: each inner list is one set-up (a cut); keys are `{ t, pos, look, fov, roll }`, eased. `handheld(cam, t, amp, hits, u)` adds drift and a jolt at each `[time, strength]` hit.
- Vocabulary that works: low tilted hero, slow push across a desk, over-the-shoulder, foreground prop with a focus pull, high angle over a table, crane up and away to end a scene.
- Always check the head room: the top letterbox bar hides the top 12% of the frame. Render a still of every set-up before a full render.
- `focus` is the world point that stays sharp; `blur` 1.2 to 1.6 for wide shots, 2.2 to 2.6 for close-ups.

## 6. Map shots

- `src/gulf/MapFilm.tsx`: a satellite sheet on a ground plane, graded dark crimson or charcoal, with borders, dashed rings, routes, pins, strips and tags projected through the same camera and drawn in SVG and HTML.
- `at(sheet, lon, lat)` converts coordinates. Country outlines live in `src/gulf/mapdata.ts` (`GEO`); they are hand-plotted, so add points if a shot goes close.
- Animate in this order: border draws on, fill fades up, routes travel, labels pop, one strip states the point.
- The stitched sheets are soft below about six degrees of longitude across the frame. Do not go closer, or fetch a higher zoom sheet for that region.

## 7. Async puppets and the redraw rule

`ThreeCanvas` only redraws when the frame changes. Per-frame character textures load asynchronously, so every view that shows a puppet needs:

```tsx
const live = useLiveSprites(reg);
<View ...>{scene}<Redraw ver={live.ver} done={live.done} /></View>
```

Without `Redraw` characters go missing on random frames. Keep every frame a pure function of the frame number: no `Math.random`, no `Date`.

## 8. Sound

- The voice is the master clock. Mix effects under it with `tools/mix_sfx.ps1` (edit the event list: effect key and time in seconds).
- Placement: a soft whoosh ending on each cut, a boom on stamps, ticks while a lower third types on or a chart draws, a pop or click when a map label lands.
- Levels: effect peaks about 8 dB under the voice peak. Measure the effects stem alone with `volumedetect`; if it peaks near 0 dB, events are stacking on the same instant.
- Use the user's own effects folder. Do not ship licensed sounds inside a project you share.

## 9. Build in parts, check every part

1. Split the film into parts of 15 to 25 seconds, one composition each (`Part2`, `Part3`...), each with its own `CUTS` array.
2. `npx tsc --noEmit` before every render.
3. Render 12 stills across the part at scale 0.3334, tile them into one sheet with ffmpeg `xstack`, and look: heads cut off, labels under the bars, characters too dark, text overlapping.
4. Render the part, then make a 2 fps contact sheet from the video and look again.
5. Join parts with ffmpeg concat (`-c:v copy`) and lay the full narration over the top.
6. Tell the user what was checked and what was not (for example, not watched at full speed).

## 10. Mistakes already paid for

- Building a whole stretch out of maps: the user wanted characters; maps are inserts.
- Simple pose swaps read as cheap. Use beats with in-betweens, stagger and reactions.
- Non-ASCII text in a JSX attribute string shows raw escape codes: use `text={"Iran\u2013Iraq"}`.
- In PowerShell, `[Math]::Max(0, $x)` rounds a decimal to a whole number; write `[Math]::Max(0.0, [double]$x)`.
- A 3D stamp placed by guesswork lands half out of frame. Check a still at the frame it appears.
````

### `template/README.md`
*9 lines · 446 bytes*

```markdown
# trey-dark-toons starter

Remotion project behind the trey-dark-toons skill. See SKILL.md one folder up.

- src/gulf/DarkFilm.tsx: character scenes (sets, acting beats, cameras, lower thirds), compositions DarkFilm, Part2, Part3, Part4.
- src/gulf/MapFilm.tsx: satellite map shots.
- src/gulf/rig2d.gen.js: the 2D puppet rig.
- src/inkbeat/: toon post chain, moods and kit helpers.
- 	ools/: map tile fetcher, map stitcher, sound-effects mixer.
```

### `template/public/README.txt`
*3 lines · 256 bytes*

```text
Put your voiceover here as narration.mp3 (the example compositions read vo82.mp3: the first 82 s of it).
Put your own sound effects in sfx\ and list them in tools\mix_sfx.ps1.
Run tools\build_maps.ps1 to create maps\gulf_sat.jpg and maps\world_sat.jpg.
```

### `template/public/fonts/OFL-Poppins.txt`
*93 lines · 4,385 bytes*

```text
Copyright 2020 The Poppins Project Authors (https://github.com/itfoundry/Poppins)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

## 2. Project Configuration

### `template/package.json`
*27 lines · 804 bytes*

```json
{
  "name": "inkbeat-shorts-project",
  "version": "1.0.0",
  "private": true,
  "description": "A Remotion + three.js / React Three Fiber starter for toon-shaded 3D cartoon videos",
  "dependencies": {
    "@react-three/fiber": "9.8.2",
    "@remotion/cli": "4.0.540",
    "@remotion/three": "4.0.540",
    "@types/three": "0.186.0",
    "react": "19.3.1",
    "react-dom": "19.3.1",
    "remotion": "4.0.540",
    "three": "0.186.1"
  },
  "devDependencies": {
    "@types/react": "19.3.0",
    "@types/web": "0.0.166",
    "typescript": "5.9.3"
  },
  "scripts": {
    "studio": "remotion studio src/index.ts",
    "bundle": "remotion bundle src/index.ts --out-dir=build",
    "still": "remotion still src/index.ts Demo out/demo.jpg --gl=angle --timeout=240000",
    "typecheck": "tsc --noEmit"
  }
}
```

### `template/remotion.config.ts`
*6 lines · 184 bytes*

```typescript
import { Config } from "@remotion/cli/config";

Config.setRspack(true);
Config.setVideoImageFormat("jpeg");
Config.setOverwriteOutput(true);
Config.setChromiumOpenGlRenderer("angle");
```

### `template/tsconfig.json`
*16 lines · 368 bytes*

```json
{
  "compilerOptions": {
    "target": "ES2018",
    "module": "Preserve",
    "moduleResolution": "Bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noEmit": true,
    "lib": ["es2015"],
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "noUnusedLocals": true
  },
  "exclude": ["remotion.config.ts"]
}
```

### `template/package-lock.json` (Resolved Top-Level Dependencies Summary)
*Full lockfile omitted (149,492 bytes of transitive hashes/integrity strings). Exact resolved top-level versions:*

| Package | Declared Spec | Locked Version |
| --- | --- | --- |
| `@react-three/fiber` | `9.8.2` | `9.8.2` |
| `@remotion/cli` | `4.0.540` | `4.0.540` |
| `@remotion/three` | `4.0.540` | `4.0.540` |
| `@types/react` | `19.3.0` | `19.3.0` |
| `@types/three` | `0.186.0` | `0.186.0` |
| `@types/web` | `0.0.166` | `0.0.166` |
| `react` | `19.3.1` | `19.3.1` |
| `react-dom` | `19.3.1` | `19.3.1` |
| `remotion` | `4.0.540` | `4.0.540` |
| `three` | `0.186.1` | `0.186.1` |
| `typescript` | `5.9.3` | `5.9.3` |

## 3. Build & Audio Tools

### `template/tools/build_maps.ps1`
*9 lines · 695 bytes*

```powershell
# Downloads Esri World Imagery tiles and stitches the two sheets the map shots use.
# Run from the project folder: powershell -ExecutionPolicy Bypass -File tools\build_maps.ps1
# Credit wherever the video is published: Map imagery (c) Esri, Maxar, Earthstar Geographics.
$tmp = Join-Path $env:TEMP 'dark_toons_tiles'
node tools\fetch_tiles.mjs "$tmp\gulf" 7 72 87 44 59
ffmpeg -y -loglevel error -framerate 1 -i "$tmp\gulf\%04d.jpg" -vf "tile=16x16" -frames:v 1 -q:v 3 public\maps\gulf_sat.jpg
node tools\fetch_tiles.mjs "$tmp\world" 4 0 15 2 9
ffmpeg -y -loglevel error -framerate 1 -i "$tmp\world\%04d.jpg" -vf "tile=16x8" -frames:v 1 -q:v 3 public\maps\world_sat.jpg
Get-ChildItem public\maps
```

### `template/tools/fetch_tiles.mjs`
*30 lines · 1,406 bytes*

```javascript
// Downloads Esri World_Imagery tiles for a tile range and writes them as numbered files (row-major) for ffmpeg to stitch.
// usage: node fetch_tiles.mjs <outDir> <z> <x0> <x1> <y0> <y1>
import fs from "node:fs";
import path from "node:path";
const [out, z, x0, x1, y0, y1] = [process.argv[2], ...process.argv.slice(3).map(Number)];
fs.mkdirSync(out, { recursive: true });
const jobs = [];
let n = 0;
for (let y = y0; y <= y1; y++) for (let x = x0; x <= x1; x++) jobs.push({ x, y, i: n++ });
const N = 1 << z;
const get = async (j) => {
  const f = path.join(out, String(j.i).padStart(4, "0") + ".jpg");
  if (fs.existsSync(f) && fs.statSync(f).size > 500) return;
  const url = `https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/${z}/${j.y}/${((j.x % N) + N) % N}`;
  for (let a = 0; a < 5; a++) {
    try {
      const r = await fetch(url, { headers: { "User-Agent": "map-stitcher" } });
      if (!r.ok) throw new Error("http " + r.status);
      fs.writeFileSync(f, Buffer.from(await r.arrayBuffer()));
      return;
    } catch (e) {
      await new Promise((s) => setTimeout(s, 600 * (a + 1)));
      if (a === 4) throw new Error("tile failed " + url + " " + e.message);
    }
  }
};
let k = 0;
const worker = async () => { while (k < jobs.length) await get(jobs[k++]); };
await Promise.all([worker(), worker(), worker(), worker()]);
console.log("tiles", jobs.length);
```

### `template/tools/mix_sfx.ps1`
*28 lines · 2,986 bytes*

```powershell
param([string]$Video = 'out\gulf_dark_0-78s.mp4', [string]$Out = 'out\gulf_dark_0-78s_sfx.mp4', [double]$Len = 78.55)
$S = @{ wh='syn_whoosh.wav'; boom='syn_boom.wav'; tick='syn_tick.wav'; tock='syn_tock.wav'; pop='User_Interface_Click_Software_Interface_Pop_Up_Notification.wav'; neg='User_Interface_Alert_Notification_Message_Recieved_Negative_.wav'; chime='Chimes_UI_Glitch.wav'; open='Sci_Fi_Games_UI_Menu_Very_Short_Open_10.wav'; ok='User_Interface_Beep_Notification_Confirm_Positive.wav'; click='User_Interface_Click_Select_Smartphone_Short_03.wav'; msg='User_Interface_Alert_Notification_Message_Text.wav' }
$G = @{ wh=-13; boom=-9; tick=-13; tock=-13; pop=-9; neg=1; chime=-6; open=-8; ok=-8; click=-3; msg=-10 }
$L = @{ wh=0.9; boom=1.8; tick=0.06; tock=0.06; pop=1.0; neg=1.43; chime=2.2; open=1.6; ok=1.2; click=0.7; msg=1.1 }
$ev = New-Object System.Collections.ArrayList
function E($k,$t){ [void]$ev.Add(@($k,[double]$t)) }
foreach ($c in 5.45,8.3,16.07,20.37,22.57,26.2,35.7,39.42,43.4,48.2,50.3,54.9,61.84,65.55,68.65,75.26) { E 'wh' ($c-0.3) }
foreach ($c in 45.1,46.6,52.54,59.29,62.95,71.95) { E 'wh' ($c-0.3) }
E 'boom' 4.0; E 'boom' 9.9; E 'boom' 74.07; E 'boom' 76.96; E 'boom' 31.0
foreach ($t0 in 0.45,16.5,26.6,33.2,36.1,43.7,50.7,56.5,63.1,69.6,72.3) { for ($i=0;$i -lt 6;$i++){ E ($(if($i%2){'tock'}else{'tick'})) ($t0+$i*0.075) } }
E 'open' 20.4; E 'pop' 20.95; E 'click' 21.5
E 'open' 22.6; E 'click' 23.2; E 'click' 23.7; E 'click' 24.2; E 'click' 24.7; E 'pop' 25.0
E 'ok' 36.4; E 'chime' 39.45
E 'open' 48.2; E 'click' 48.7; E 'click' 48.95; E 'click' 49.2; E 'click' 49.45; E 'pop' 49.3
for ($i=0;$i -lt 14;$i++){ E ($(if($i%2){'tock'}else{'tick'})) (50.3+$i*0.135+0.15) }
for ($i=0;$i -lt 9;$i++){ E 'tick' (56.3+$i*0.33) }; E 'neg' 59.35
E 'open' 65.6; E 'click' 66.0; E 'pop' 67.05; E 'msg' 67.4
E 'open' 75.3; E 'click' 75.8
$in = @('-i',$Video); $fc = @(); $lab = @(); $n = 1
foreach ($e in $ev) { $k=$e[0]; $ms=[int]([Math]::Max(0.0,[double]$e[1])*1000); $in += @('-i',"public\sfx\$($S[$k])"); $fd=[Math]::Min(0.08,$L[$k]/3); $fo=$L[$k]-$fd
  $fc += "[$n`:a]aformat=sample_rates=48000:channel_layouts=stereo,atrim=0:$($L[$k]),afade=t=out:st=$fo`:d=$fd,apad=pad_dur=0.2,volume=$($G[$k])dB,adelay=$ms|$ms[s$n]"; $lab += "[s$n]"; $n++ }
$mixS = "$($lab -join '')amix=inputs=$($lab.Count):normalize=0"
$enc = New-Object Text.UTF8Encoding $false
[IO.File]::WriteAllText("$PWD\out\sfx_filter.txt", (($fc + "[0:a]aformat=sample_rates=48000:channel_layouts=stereo[v]" + "$mixS[sfx]" + "[v][sfx]amix=inputs=2:normalize=0,alimiter=limit=0.89[a]") -join ";`n"), $enc)
[IO.File]::WriteAllText("$PWD\out\sfx_only.txt", (($fc + "$mixS[a]") -join ";`n"), $enc)
"events $($ev.Count)"
& ffmpeg -y -loglevel error @in '-/filter_complex' out\sfx_filter.txt -map 0:v -map '[a]' -c:v copy -c:a aac -b:a 192k -t $Len $Out; "mix $LASTEXITCODE"
& ffmpeg -y -loglevel error @in '-/filter_complex' out\sfx_only.txt -map '[a]' -t $Len out\sfx_stem.wav; "stem $LASTEXITCODE"
```

## 4. Entrypoint & Demo Compositions

### `template/src/index.ts`
*4 lines · 93 bytes*

```typescript
import { registerRoot } from "remotion";
import { Root } from "./Root";

registerRoot(Root);
```

### `template/src/Root.tsx`
*42 lines · 4,155 bytes*

```tsx
import React from "react";
import { Composition } from "remotion";
import { Demo, DEMO_MOODS } from "./demo/Demo";
import { DemoCast } from "./demo/DemoCast";
import { DemoMove, MOVE_FRAMES } from "./demo/DemoMove";
import { GulfFilm, PART1_FRAMES } from "./gulf/Film";
import { GulfCut } from "./gulf/Cutout";
import { GulfDark } from "./gulf/Dark";
import { DARK_FRAMES, GulfDarkFilm, GulfPart2, GulfPart3, GulfPart4, PART2_FRAMES, PART3_FRAMES, PART4_FRAMES } from "./gulf/DarkFilm";
import { GulfMapFilm, MAP_FRAMES } from "./gulf/MapFilm";
import { GulfLook } from "./gulf/Look";
import { SUB } from "./inkbeat/core/frame";

// DemoHero: a low hero framing with foreground props. Demo: one still. Demo-<mood>: the same frame in each act light. DemoWide: the whole set.
// DemoCast: the three example characters in a row (a landscape family sheet).
// DemoMove: a 3 s beat-rig move (sharp). DemoMoveSub: the same at SUB × fps for motion blur (average with ffmpeg tmix).
export const Root: React.FC = () => (
  <>
    <Composition id="Demo" component={Demo} durationInFrames={30} fps={30} width={1080} height={1920} defaultProps={{ mood: "day", wide: false }} />
    <Composition id="DemoHero" component={Demo} durationInFrames={30} fps={30} width={1080} height={1920} defaultProps={{ mood: "dusk", wide: false, hero: true }} />
    <Composition id="DemoWide" component={Demo} durationInFrames={30} fps={30} width={1080} height={1920} defaultProps={{ mood: "day", wide: true }} />
    {DEMO_MOODS.map((m) => (
      <Composition key={m} id={`Demo-${m}`} component={Demo} durationInFrames={30} fps={30} width={1080} height={1920} defaultProps={{ mood: m, wide: false }} />
    ))}
    <Composition id="DemoCast" component={DemoCast} durationInFrames={30} fps={30} width={1920} height={1080} defaultProps={{ mood: "day" }} />
    <Composition id="GulfFilm" component={GulfFilm} durationInFrames={PART1_FRAMES} fps={30} width={1920} height={1080} defaultProps={{ audio: true }} />
    <Composition id="CutMap" component={GulfCut} durationInFrames={30} fps={30} width={1920} height={1080} defaultProps={{ shot: "map" as const }} />
    <Composition id="CutOffice" component={GulfCut} durationInFrames={30} fps={30} width={1920} height={1080} defaultProps={{ shot: "office" as const }} />
    <Composition id="DarkOffice" component={GulfDark} durationInFrames={30} fps={30} width={1920} height={1080} defaultProps={{ shot: "office" as const }} />
    <Composition id="DarkMap" component={GulfDark} durationInFrames={30} fps={30} width={1920} height={1080} defaultProps={{ shot: "map" as const }} />
    <Composition id="DarkFilm" component={GulfDarkFilm} durationInFrames={DARK_FRAMES} fps={30} width={1920} height={1080} defaultProps={{ audio: true }} />
    <Composition id="MapFilm" component={GulfMapFilm} durationInFrames={MAP_FRAMES} fps={30} width={1920} height={1080} defaultProps={{ audio: true }} />
    <Composition id="Part2" component={GulfPart2} durationInFrames={PART2_FRAMES} fps={30} width={1920} height={1080} defaultProps={{ audio: true }} />
    <Composition id="Part3" component={GulfPart3} durationInFrames={PART3_FRAMES} fps={30} width={1920} height={1080} defaultProps={{ audio: true }} />
    <Composition id="Part4" component={GulfPart4} durationInFrames={PART4_FRAMES} fps={30} width={1920} height={1080} defaultProps={{ audio: true }} />
    <Composition id="GulfMap" component={GulfLook} durationInFrames={30} fps={30} width={1920} height={1080} defaultProps={{ shot: "map" as const }} />
    <Composition id="GulfProps" component={GulfLook} durationInFrames={30} fps={30} width={1920} height={1080} defaultProps={{ shot: "props" as const }} />
    <Composition id="GulfClose" component={GulfLook} durationInFrames={30} fps={30} width={1920} height={1080} defaultProps={{ shot: "close" as const }} />
    <Composition id="DemoMove"component={DemoMove} durationInFrames={MOVE_FRAMES} fps={30} width={1080} height={1920} defaultProps={{ sub: false }} />
    <Composition id="DemoMoveSub" component={DemoMove} durationInFrames={MOVE_FRAMES * SUB} fps={30 * SUB} width={1080} height={1920} defaultProps={{ sub: true }} />
  </>
);
```

### `template/src/demo/Demo.tsx`
*65 lines · 2,833 bytes*

```tsx
// Demo: one character on a dressed street corner, all-white captions. `mood` switches the act light.
// DemoHero: the same in a low hero framing (shots.heroLow) with foreground props in the depth of field.
import React from "react";
import { AbsoluteFill, useCurrentFrame } from "remotion";
import { CAST } from "../inkbeat/char/cast";
import { Character3D, headOf } from "../inkbeat/char/Character3D";
import { Captions, makeChunks } from "../inkbeat/core/captions";
import type { Word } from "../inkbeat/core/captions";
import { CastLight } from "../inkbeat/core/castLight";
import { useFonts } from "../inkbeat/core/frame";
import { moodOf } from "../inkbeat/core/moods";
import { aim } from "../inkbeat/core/rig";
import { heroLow } from "../inkbeat/core/shots";
import { View } from "../inkbeat/core/View";
import type { V3 } from "../inkbeat/types";
import { Crate, Street } from "./Street";

const HERO: V3 = [0.2, 0.16, -2.6];
const ADULT = CAST.adult;
const H = ADULT.height;
const FACING = 0.45;
const WORDS: Word[] = [
  ["Every", 0.0, 0.3],
  ["frame", 0.32, 0.6],
  ["is", 0.62, 0.7],
  ["drawn", 0.72, 1.1],
];
const CHUNKS = makeChunks(WORDS, 3);
export const DEMO_MOODS = ["day", "dusk", "night", "cold", "lamp", "golden"];

export const Demo: React.FC<{ mood?: string; wide?: boolean; hero?: boolean }> = ({ mood = "day", wide = false, hero = false }) => {
  const ready = useFonts();
  const f = useCurrentFrame();
  if (!ready) return <AbsoluteFill style={{ background: "#1a1220" }} />;
  const t = 0.8 + f / 30;
  const m = moodOf(mood);
  const head = headOf(HERO, H, ADULT.build);
  const shot = hero ? heroLow({ feet: HERO, height: H, facing: FACING, side: -32 }) : null;
  // a vertical lens: the face at ~38% of the height, so the captions at 70% never cover it
  const cam = shot ? shot.cam : wide ? aim([3.4, 2.2, 6.5], [0.6, 1.6, -3.5], 52, 0.4) : aim([1.6, 1.55, 1.9], head, 46, 0.38);
  return (
    <AbsoluteFill style={{ background: "#1a1220" }}>
      <View mood={m} cam={cam} t={t} focus={shot ? shot.focus : head} blur={shot ? shot.blur : wide ? 0.6 : 1.4}>
        <Street lamp={mood === "night" || mood === "lamp" || mood === "dusk" ? 1 : 0} />
        <Character3D
          {...ADULT}
          position={HERO}
          yaw={FACING}
          t={t}
          face={{ eyes: "open", mouth: "smile", brows: "raised", look: 0.2 }}
          pose={{ armL: [10, 10], armR: [62, 72], armRFwd: 34, headTilt: -4 }}
          faceCamera={cam.pos}
        />
        {shot ? (
          <>
            <Crate p={shot.fg[0]} s={0.4} yaw={0.4} />
            <Crate p={shot.fg[1]} s={0.32} yaw={-0.3} />
          </>
        ) : null}
        <CastLight at={head} cam={cam.pos} mood={m} />
      </View>
      <Captions chunks={CHUNKS} t={0.75} accent={new Set(["drawn"])} />
    </AbsoluteFill>
  );
};
```

### `template/src/demo/DemoCast.tsx`
*54 lines · 2,451 bytes*

```tsx
// DemoCast: the three example characters (char/cast.ts) side by side on a plain painted floor, one light, one lens.
// Use it as the family sheet: every character you add should sit in this row without looking out of place.
import React from "react";
import { AbsoluteFill, useCurrentFrame } from "remotion";
import { CAST } from "../inkbeat/char/cast";
import { Character3D, headOf } from "../inkbeat/char/Character3D";
import { CastLight } from "../inkbeat/core/castLight";
import { useFonts } from "../inkbeat/core/frame";
import { M, boxG } from "../inkbeat/core/kit";
import { moodOf } from "../inkbeat/core/moods";
import { aim } from "../inkbeat/core/rig";
import { View } from "../inkbeat/core/View";
import type { V3 } from "../inkbeat/types";

const ROW: { key: keyof typeof CAST; p: V3; yaw: number; hold?: "mug" | "book" | null }[] = [
  { key: "elder", p: [-1.25, 0, 0], yaw: 0.35, hold: "book" },
  { key: "adult", p: [0, 0, 0.05], yaw: 0.1, hold: "mug" },
  { key: "kid", p: [1.15, 0, 0.1], yaw: -0.3 },
];

export const DemoCast: React.FC<{ mood?: string }> = ({ mood = "day" }) => {
  const ready = useFonts();
  const f = useCurrentFrame();
  if (!ready) return <AbsoluteFill style={{ background: "#1a1220" }} />;
  const t = 1.2 + f / 30;
  const m = moodOf(mood);
  const cam = aim([0.2, 1.25, 5.6], [0, 1.0, 0], 34, 0.5);
  const center: V3 = [0, 1.25, 0];
  return (
    <AbsoluteFill style={{ background: "#1a1220" }}>
      <View mood={m} cam={cam} t={t} focus={center} blur={0.4} width={1920} height={1080}>
        <M g={boxG(14, 0.1, 8)} c="#c9b89c" tex="planks" p={[0, -0.05, -1]} />
        <M g={boxG(14, 4, 0.2)} c="#9fb6c8" tex="plaster" p={[0, 2, -3.2]} />
        {ROW.map((r) => {
          const c = CAST[r.key];
          return (
            <Character3D
              key={r.key}
              {...c}
              position={r.p}
              yaw={r.yaw}
              t={t + r.p[0]}
              face={{ eyes: "open", mouth: r.key === "kid" ? "grin" : "smile", brows: r.key === "kid" ? "raised" : "neutral", blink: false }}
              pose={r.hold ? { armL: [8, 8], armR: [18, 92], armRFwd: 62 } : { armL: [14, 10], armR: [70, 60], armRFwd: 20 }}
              hold={r.hold ?? null}
              faceCamera={cam.pos}
            />
          );
        })}
        <CastLight at={headOf([0, 0, 0], CAST.adult.height, CAST.adult.build)} cam={cam.pos} mood={m} />
      </View>
    </AbsoluteFill>
  );
};
```

### `template/src/demo/DemoMove.tsx`
*59 lines · 2,738 bytes*

```tsx
// A moving shot with the beat rig and motion blur. DemoMove renders at 30 fps (sharp). DemoMoveSub renders SUB
// sub-frames per output frame over a 180° shutter; average them with ffmpeg tmix (see core/frame.tsx) for real blur.
// Captions are keyed to the OUTPUT frame, so text stays sharp.
import React from "react";
import { AbsoluteFill, useCurrentFrame } from "remotion";
import { CAST } from "../inkbeat/char/cast";
import { Character3D, headOf } from "../inkbeat/char/Character3D";
import { Captions, makeChunks } from "../inkbeat/core/captions";
import type { Word } from "../inkbeat/core/captions";
import { CastLight } from "../inkbeat/core/castLight";
import { subFrame, useFonts } from "../inkbeat/core/frame";
import { moodOf } from "../inkbeat/core/moods";
import { aim, poseAt, withShake } from "../inkbeat/core/rig";
import type { Beat } from "../inkbeat/core/rig";
import { View } from "../inkbeat/core/View";
import type { V3 } from "../inkbeat/types";
import { Street } from "./Street";

const HERO: V3 = [0.2, 0.16, -2.6];
const ADULT = CAST.adult;
const HEAD: V3 = headOf(HERO, ADULT.height, ADULT.build);
// beats sit ON words: a slow drift, a push on "here", a punch on "now"
const WORDS: Word[] = [["Look", 0.2, 0.5], ["over", 0.55, 0.8], ["here", 0.85, 1.3], ["right", 1.6, 1.9], ["now", 1.95, 2.4]];
const BEATS: Beat[] = [
  { t: 0.85, move: "PUSH", dur: 0.63, word: "here" },
  { t: 1.95, move: "PUNCH", dur: 0.2, word: "now" },
];
const CHUNKS = makeChunks(WORDS, 3);
export const MOVE_FRAMES = 90;

export const DemoMove: React.FC<{ sub?: boolean }> = ({ sub = false }) => {
  const ready = useFonts();
  const g = useCurrentFrame();
  if (!ready) return <AbsoluteFill style={{ background: "#1a1220" }} />;
  const { n, fp } = sub ? subFrame(g) : { n: g, fp: g };
  const t = fp / 30;
  const base = aim([2.6, 1.7, 3.4], HEAD, 50, 0.38);
  const p = poseAt(base, BEATS, 0, t, [{ frac: 0.25 }, { frac: 0.12 }]);
  const cam = withShake(p, p.shake);
  const m = moodOf("dusk");
  return (
    <AbsoluteFill style={{ background: "#1a1220" }}>
      <View mood={m} cam={cam} t={t} focus={HEAD} blur={1.4}>
        <Street lamp={1} />
        <Character3D
          {...ADULT}
          position={HERO}
          yaw={0.45 + Math.sin(t * 1.3) * 0.08}
          t={t}
          face={{ eyes: t > 1.95 ? "wide" : "open", mouth: t > 1.95 ? "o" : "smile", brows: "raised" }}
          pose={{ armL: [10, 10], armR: [46 + Math.sin(t * 3) * 10, 64], armRFwd: 34, headTilt: -4, bob: Math.sin(t * 4) * 3 }}
          faceCamera={cam.pos}
        />
        <CastLight at={HEAD} cam={cam.pos} mood={m} />
      </View>
      <Captions chunks={CHUNKS} t={n / 30} accent={new Set(["now"])} />
    </AbsoluteFill>
  );
};
```

### `template/src/demo/Street.tsx`
*103 lines · 5,810 bytes*

```tsx
// A small dressed street corner: a guide for set density and materials. Every surface has a painted texture
// (plaster, brick, planks, roof tiles, stone, wood, metal, fabric), walls never share a face (≥ 1 cm offsets), window
// bars only touch, there is dressing in three depth layers (foreground props, the character's ground, the facades),
// and ONE warm practical. Signs: only on a key object, never on everything.
import React from "react";
import * as THREE from "three";
import { boxG, coreMat, cylG, Label, M, sphG } from "../inkbeat/core/kit";
import type { V3 } from "../inkbeat/types";

export const Window: React.FC<{ p: V3; w?: number; h?: number; frame?: string; lit?: boolean }> = ({ p, w = 0.9, h = 1.2, frame = "#f2ead8", lit }) => (
  <group position={p}>
    <mesh geometry={boxG(w, h, 0.02)} material={coreMat(lit ? "#ffd38a" : "#3a4a7a", lit ? 1.0 : 0.75)} />
    {/* frame bars only touch (overlapping bars ink a flickering black blob) */}
    <M g={boxG(w + 0.1, 0.06, 0.05)} c={frame} p={[0, h / 2 + 0.03, 0.012]} />
    <M g={boxG(w + 0.1, 0.06, 0.05)} c={frame} p={[0, -h / 2 - 0.03, 0.012]} />
    <M g={boxG(0.06, h, 0.05)} c={frame} p={[-w / 2 - 0.02, 0, 0.012]} />
    <M g={boxG(0.06, h, 0.05)} c={frame} p={[w / 2 + 0.02, 0, 0.012]} />
    <M g={boxG(0.04, h, 0.04)} c={frame} p={[0, 0, 0.014]} />
    <M g={boxG(w + 0.24, 0.08, 0.18)} c="#c8b8a0" p={[0, -h / 2 - 0.1, 0.06]} />
  </group>
);

export const House: React.FC<{ p: V3; w: number; h: number; d: number; wall: string; tex: "plaster" | "brick" | "planks"; roof: string; yaw?: number; windows?: number; lit?: number[] }> = ({ p, w, h, d, wall, tex, roof, yaw = 0, windows = 2, lit = [] }) => (
  <group position={p} rotation={[0, yaw, 0]}>
    <M g={boxG(w, h, d)} c={wall} tex={tex} p={[0, h / 2, 0]} />
    <M g={boxG(w + 0.02, 0.6, d + 0.02)} c="#8a5a4a" tex="brick" p={[0, 0.3, 0]} />
    {[-1, 1].map((s) => (
      <M key={s} g={boxG(w + 0.6, 0.12, d * 0.62)} c={roof} tex="roofTiles" p={[0, h + d * 0.17, s * d * 0.25]} r={[s * 0.6, 0, 0]} />
    ))}
    <M g={boxG(w + 0.1, 0.22, 0.3)} c="#e8dcc8" p={[0, h - 0.05, d / 2 + 0.15]} />
    {Array.from({ length: windows }, (_, i) => (
      <Window key={i} p={[-w / 2 + (i + 0.5) * (w / windows), h * 0.62, d / 2 + 0.011]} lit={lit.includes(i)} />
    ))}
    <M g={boxG(1.0, 2.0, 0.08)} c="#5a3a2a" tex="planks" p={[w / 2 - 0.9, 1.0, d / 2 + 0.04]} />
  </group>
);

export const Crate: React.FC<{ p: V3; s?: number; yaw?: number }> = ({ p, s = 0.6, yaw = 0 }) => (
  <group position={p} rotation={[0, yaw, 0]}>
    <M g={boxG(s, s, s)} c="#c8945a" tex="planks" p={[0, s / 2, 0]} />
    <M g={boxG(s + 0.02, 0.06, s + 0.02)} c="#8a5a32" p={[0, s * 0.82, 0]} />
    <M g={boxG(s + 0.02, 0.06, s + 0.02)} c="#8a5a32" p={[0, s * 0.18, 0]} />
  </group>
);

export const Barrel: React.FC<{ p: V3 }> = ({ p }) => (
  <group position={p}>
    <M g={cylG(0.32, 0.3, 0.9, 20)} c="#b8743a" tex="wood" p={[0, 0.45, 0]} />
    {[0.15, 0.75].map((y) => (
      <M key={y} g={cylG(0.335, 0.335, 0.05, 20)} c="#4a4a52" tex="metal" p={[0, y, 0]} />
    ))}
  </group>
);

export const LampPost: React.FC<{ p: V3; on?: number }> = ({ p, on = 1 }) => (
  <group position={p}>
    <M g={cylG(0.06, 0.08, 3.2, 12)} c="#2a3238" tex="metal" p={[0, 1.6, 0]} />
    <M g={cylG(0.18, 0.12, 0.08, 12)} c="#2a3238" p={[0, 3.25, 0]} />
    <mesh geometry={sphG(0.14, 16)} material={coreMat("#ffd890", 0.6 + 0.5 * on)} position={[0, 3.12, 0]} />
    <pointLight position={[0, 3.0, 0.2]} color="#ffb860" intensity={6 * on} distance={7} decay={2} />
  </group>
);

export const Awning: React.FC<{ p: V3; w: number; color: string }> = ({ p, w, color }) => (
  <group position={p}>
    {Array.from({ length: 7 }, (_, i) => (
      <M key={i} g={boxG(w / 7, 0.04, 1.0)} c={i % 2 ? "#f4ead6" : color} tex="fabric" p={[-w / 2 + (i + 0.5) * (w / 7), 0, 0.45]} r={[0.35, 0, 0]} />
    ))}
  </group>
);

export const Planter: React.FC<{ p: V3 }> = ({ p }) => (
  <group position={p}>
    <M g={boxG(0.9, 0.45, 0.4)} c="#a85a3a" tex="brick" p={[0, 0.225, 0]} />
    {[-0.28, 0, 0.28].map((x, i) => (
      <M key={x} g={sphG(0.22 + (i % 2) * 0.05, 14)} c={i % 2 ? "#4a8a4a" : "#5aa04a"} p={[x, 0.55, 0]} />
    ))}
  </group>
);

/** the set; `shopSign` puts ONE sign on the shop (a key object), nothing else gets text */
export const Street: React.FC<{ shopSign?: string; lamp?: number }> = ({ shopSign = "BAKERY", lamp = 0 }) => (
  <group>
    <M g={boxG(60, 0.2, 60)} c="#8a8290" tex="stone" ts={1.5} p={[0, -0.1, 0]} cast={false} />
    <M g={boxG(30, 0.16, 3.2)} c="#c8bcae" tex="stone" p={[0, 0.08, -3.6]} cast={false} />
    <House p={[-3.6, 0.16, -7]} w={5} h={5.2} d={4} wall="#f0c89a" tex="plaster" roof="#9a4a3a" windows={2} lit={[1]} />
    <House p={[1.8, 0.16, -7.4]} w={5.4} h={6.4} d={4.2} wall="#b8604a" tex="brick" roof="#4a4a6a" windows={3} />
    <House p={[7.6, 0.16, -6.8]} w={5} h={4.6} d={4} wall="#9ab8c8" tex="plaster" roof="#7a3a3a" windows={2} />
    <House p={[-9.2, 0.16, -6.6]} w={5} h={5.8} d={4} wall="#e8dca8" tex="planks" roof="#5a4a6a" windows={2} />
    <Awning p={[1.8, 2.7, -5.3]} w={5.0} color="#c83a3a" />
    <Label text={shopSign} p={[1.8, 3.7, -5.05]} w={2.2} h={0.5} fg="#f4ead6" bg="#3a2a4a" font={0.6} />
    <LampPost p={[-1.2, 0.16, -2.4]} on={lamp} />
    <Crate p={[3.6, 0.16, -4.6]} yaw={0.3} />
    <Crate p={[4.2, 0.16, -4.4]} s={0.45} yaw={-0.2} />
    <Crate p={[3.85, 0.76, -4.55]} s={0.4} yaw={0.6} />
    <Barrel p={[-2.6, 0.16, -4.4]} />
    <Planter p={[-5.0, 0.16, -4.6]} />
    {/* foreground props close to the lens: depth (they fall into the mild depth of field) */}
    <Crate p={[2.4, 0, 2.2]} s={0.55} yaw={0.5} />
    <M g={cylG(0.05, 0.05, 1.1, 10)} c="#2a3238" tex="metal" p={[-2.2, 0.55, 2.6]} />
  </group>
);
void THREE;
```

## 5. Gulf War Dark-Toons Film Module (`src/gulf/`)

### `template/src/gulf/rig2d.gen.d.ts`
*5 lines · 490 bytes*

```typescript
export const DEFS: string;
export const charSVG: (c: Record<string, unknown>, expr?: string, pose?: string, px?: number) => string;
export type Pose2 = { pose: string; expr: string };
export type LiveState = { a: Pose2; b?: Pose2; k?: number; kL?: number; ke?: number; blink?: number; mouth?: string; mouthOpen?: number; yaw?: number; pitch?: number; tilt?: number; dy?: number; sway?: number[] };
export const charLive: (c: Record<string, unknown>, st: LiveState, px?: number) => string;
```

### `template/src/gulf/rig2d.gen.js`
*247 lines · 40,005 bytes*

```javascript
// @ts-nocheck
// GENERATED from characters.html (the hand-drawn 2D rig) then extended by hand with charLive (blended poses) at the end of the file.
export const DEFS = "\u003cdefs\u003e\r\n  \u003cradialGradient id=\"headG\" cx=\".4\" cy=\".3\" r=\".85\"\u003e\u003cstop offset=\"0\" stop-color=\"#ffffff\"/\u003e\u003cstop offset=\".6\" stop-color=\"#ffffff\"/\u003e\u003cstop offset=\".82\" stop-color=\"#f1ecf0\"/\u003e\u003cstop offset=\".94\" stop-color=\"#d6ccd6\"/\u003e\u003cstop offset=\"1\" stop-color=\"#b8aab8\"/\u003e\u003c/radialGradient\u003e\n  \u003clinearGradient id=\"gloss\" x1=\"0\" y1=\"0\" x2=\"0\" y2=\"1\"\u003e\u003cstop offset=\"0\" stop-color=\"#fff\" stop-opacity=\".1\"/\u003e\u003cstop offset=\".55\" stop-color=\"#fff\" stop-opacity=\"0\"/\u003e\u003cstop offset=\"1\" stop-color=\"#1a0820\" stop-opacity=\".2\"/\u003e\u003c/linearGradient\u003e\n  \u003cradialGradient id=\"sheen\" cx=\".3\" cy=\".18\" r=\".55\"\u003e\u003cstop offset=\"0\" stop-color=\"#fff\" stop-opacity=\".12\"/\u003e\u003cstop offset=\"1\" stop-color=\"#fff\" stop-opacity=\"0\"/\u003e\u003c/radialGradient\u003e\n  \u003clinearGradient id=\"rimR\" x1=\"0\" y1=\"0\" x2=\"1\" y2=\".25\"\u003e\u003cstop offset=\".55\" stop-color=\"#ffd0f0\" stop-opacity=\"0\"/\u003e\u003cstop offset=\"1\" stop-color=\"#ffd0f0\" stop-opacity=\".3\"/\u003e\u003c/linearGradient\u003e\n  \u003cfilter id=\"soft2\" x=\"-40%\" y=\"-40%\" width=\"180%\" height=\"180%\"\u003e\u003cfeGaussianBlur stdDeviation=\"3\"/\u003e\u003c/filter\u003e\n  \u003clinearGradient id=\"clothG\" x1=\"0\" y1=\"0\" x2=\"0\" y2=\"1\"\u003e\u003cstop offset=\"0\" stop-color=\"#e9dcff\" stop-opacity=\".2\"/\u003e\u003cstop offset=\".45\" stop-color=\"#fff\" stop-opacity=\"0\"/\u003e\u003cstop offset=\"1\" stop-color=\"#120618\" stop-opacity=\".42\"/\u003e\u003c/linearGradient\u003e\r\n  \u003clinearGradient id=\"bodyG\" x1=\"0\" y1=\"0\" x2=\"1\" y2=\"1\"\u003e\u003cstop offset=\"0\" stop-color=\"#cfe2ff\" stop-opacity=\".08\"/\u003e\u003cstop offset=\".3\" stop-color=\"#fff\" stop-opacity=\"0\"/\u003e\u003cstop offset=\"1\" stop-color=\"#1a0820\" stop-opacity=\".3\"/\u003e\u003c/linearGradient\u003e\r\n  \u003cfilter id=\"soft4\" x=\"-30%\" y=\"-30%\" width=\"160%\" height=\"160%\"\u003e\u003cfeGaussianBlur stdDeviation=\"7\"/\u003e\u003c/filter\u003e\r\n  \u003cfilter id=\"bloom\" x=\"-20%\" y=\"-20%\" width=\"140%\" height=\"140%\" color-interpolation-filters=\"sRGB\"\u003e\u003cfeComponentTransfer in=\"SourceGraphic\" result=\"s\"\u003e\u003cfeFuncR type=\"gamma\" amplitude=\"1.05\" exponent=\"1.14\"/\u003e\u003cfeFuncG type=\"gamma\" amplitude=\"1.05\" exponent=\"1.14\"/\u003e\u003cfeFuncB type=\"gamma\" amplitude=\"1.05\" exponent=\"1.1\"/\u003e\u003c/feComponentTransfer\u003e\n    \u003cfeColorMatrix in=\"s\" type=\"matrix\" values=\"1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  .55 .7 .35 0 -1.15\" result=\"hi\"/\u003e\u003cfeGaussianBlur in=\"hi\" stdDeviation=\"8\" result=\"g\"/\u003e\u003cfeMerge\u003e\u003cfeMergeNode in=\"s\"/\u003e\u003cfeMergeNode in=\"g\"/\u003e\u003c/feMerge\u003e\u003c/filter\u003e\r\n\u003c/defs\u003e";
const O='#1f1410'; let uid=0;
const tone=(hex,k)=>'rgb('+[1,3,5].map(i=>parseInt(hex.substr(i,2),16)).map(v=>Math.round(k<0?v*(1+k):v+(255-v)*k))+')';
const S=(w=6,extra='')=>`stroke="${O}" stroke-width="${w}" stroke-linejoin="round" stroke-linecap="round" ${extra}`;

/* ---------- face parts (head-local coordinates, head radius 64) ---------- */
const E='#33222b';
const tp=(x1,y1,x2,y2,b,w)=>{const mx=(x1+x2)/2,my=(y1+y2)/2;return `<path d="M${x1},${y1} Q${mx},${my+b+w} ${x2},${y2} Q${mx},${my+b-w} ${x1},${y1}Z" fill="${E}" stroke="${E}" stroke-width="1" stroke-linejoin="round"/>`};
const BROWS={flat:[-22,-22,0],up:[-30,-33,0],angry:[-11,-30,0],sad:[-32,-18,0],raised:[-22,-23,-12],low:[-14,-15,0]};
function brows(t){if(t=='none')return '';const[b,o,l]=BROWS[t];return tp(-16,b,-49,o,-2,2.8)+tp(16,b+l,49,o+l,-2,2.8)}
function eyes(t){let s='';for(const d of[-1,1]){const X=33*d,y=3,
    ticks=tp(X+17*d,y+8,X+5*d,y+11,0,1.6)+tp(X+16*d,y+13,X+7*d,y+15,0,1.4),
    brow=tp(X-12*d,y-29,X+13*d,y-27,-7,2.2);
  if(t=='dot')s+=`<ellipse cx="${X}" cy="${y}" rx="6" ry="8" fill="${E}"/><circle cx="${X-2}" cy="${y-3}" r="1.9" fill="#fff"/>`;
  if(t=='half')s+=tp(X-16*d,y-5,X+16*d,y-6,0,2.6)+`<ellipse cx="${X}" cy="${y+2}" rx="7.5" ry="5" fill="${E}"/>`;
  if(t=='arcUp')s+=tp(X-14*d,y+4,X+14*d,y+4,-11,2.8)+tp(X+17*d,y+7,X+24*d,y+4,0,1.4);
  if(t=='arcDown')s+=tp(X-14*d,y-3,X+14*d,y-1,9,2.8)+tp(X+17*d,y+1,X+24*d,y+5,0,1.4);
  if(t=='line')s+=tp(X-14*d,y,X+14*d,y+1,1,2.6);
  if(t=='wide')s+=`<circle cx="${X}" cy="${y}" r="16" fill="#fff" stroke="${E}" stroke-width="5"/><circle cx="${X+1}" cy="${y-1}" r="18" fill="none" stroke="${E}" stroke-width="1.4"/>`+tp(X-12*d,y-27,X+12*d,y-26,-5,1.8);
  if(t=='squeeze')s+=tp(X-11*d,y-9,X+11*d,y,0,2.4)+tp(X-11*d,y+9,X+11*d,y,0,2.4);
  if(t=='closed')s+=tp(X-15*d,y-1,X+16*d,y+3,3,3.2)+ticks+brow;
  if(t=='heavy')s+=tp(X-15*d,y+2,X+16*d,y+10,2,2.6)+`<ellipse cx="${X}" cy="${y-14}" rx="17" ry="7" transform="rotate(${-8*d} ${X} ${y-14})" fill="${E}"/>`;
  if(t=='squint')s+=tp(X-17*d,y+2,X+22*d,y-5,-1,2.6)+`<ellipse cx="${X-1*d}" cy="${y+6}" rx="9" ry="4.5" fill="${E}"/>`+tp(X-17*d,y+2,X-22*d,y-8,0,1.8)+tp(X-12*d,y-4,X-16*d,y-11,0,1.5)+ticks;
  if(t=='dazed')s+=`<ellipse cx="${X}" cy="${y}" rx="${d<0?22:17}" ry="${d<0?14:11}" fill="#fff" stroke="${E}" stroke-width="4.5"/>`+tp(X-14*d,y-24,X+12*d,y-22,-8,2)+tp(X+24*d,y+12,X+14*d,y+17,0,1.5);
  if(t=='stare')s+=`<circle cx="${X}" cy="${y}" r="19" fill="#fff" stroke="${E}" stroke-width="5.5"/><circle cx="${X+1.5}" cy="${y-1}" r="21" fill="none" stroke="${E}" stroke-width="1.6"/><circle cx="${X-1}" cy="${y+1.5}" r="17.5" fill="none" stroke="${E}" stroke-width="1.2"/>`+tp(X-12*d,y-30,X+12*d,y-29,-5,1.8);
 }return s}
function mouth(t,y){const R='#7a2230';return{none:'',
  line:`<path d="M-9,${y} h18" fill="none" ${S(6)}/>`,
  smile:`<path d="M-14,${y-2} q14,14 28,0" fill="none" ${S(6)}/>`,
  smirk:`<path d="M-10,${y} q12,8 22,-6" fill="none" ${S(6)}/>`,
  frown:`<path d="M-13,${y+5} q13,-13 26,0" fill="none" ${S(6)}/>`,
  open:`<path d="M-17,${y-5} h34 q0,24 -17,24 q-17,0 -17,-24Z" fill="${R}" ${S(5)}/><ellipse cx="0" cy="${y+12}" rx="8" ry="4" fill="#e0707a"/>`,
  o:`<ellipse cx="0" cy="${y+4}" rx="9" ry="12" fill="${R}" ${S(5)}/>`,
  grit:`<rect x="-17" y="${y-6}" width="34" height="15" rx="5" fill="#fff" ${S(5)}/><path d="M-6,${y-6} v15 M6,${y-6} v15" ${S(3)}/>`,
  shout:`<path d="M-15,${y-7} h30 q9,14 5,25 q-20,8 -40,0 q-4,-11 5,-25Z" fill="${R}" ${S(5)}/><path d="M-13,${y-5} h26 l2,6 h-30Z" fill="#fff"/><ellipse cx="0" cy="${y+15}" rx="10" ry="4" fill="#e0707a"/>`,
  wail:`<path d="M-20,${y-6} q20,-8 40,0 q2,30 -20,30 q-22,0 -20,-30Z" fill="${R}" ${S(5)}/><ellipse cx="0" cy="${y+16}" rx="9" ry="5" fill="#e0707a"/>`}[t]}
const EXPR={
  neutral:{b:'flat',e:'dot',m:'line'}, sleepy:{b:'none',e:'closed',m:'none'}, suspicious:{b:'none',e:'squint',m:'none'}, dazed:{b:'none',e:'dazed',m:'none'}, stare:{b:'none',e:'stare',m:'none'}, weary:{b:'none',e:'heavy',m:'none'}, happy:{b:'up',e:'arcUp',m:'open'}, smug:{b:'raised',e:'half',m:'smirk'},
  angry:{b:'angry',e:'dot',m:'grit',x:'anger'}, sad:{b:'sad',e:'arcDown',m:'frown',x:'tear'}, shocked:{b:'up',e:'wide',m:'o',x:'sweat'},
  crying:{b:'sad',e:'squeeze',m:'wail',x:'streams'}, bored:{b:'low',e:'line',m:'line'}};
const EXTRA={
  anger:`<path d="M52,-66 l7,-12 l4,12 l12,-4 l-9,9 l9,9 l-12,-3 l-4,11 l-6,-11 l-11,3 l8,-9 l-8,-9Z" fill="#e23b2e" stroke="${O}" stroke-width="3"/>`,
  tear:`<path d="M-38,13 q9,15 0,22 q-9,-7 0,-22Z" fill="#8fd3ff" stroke="${O}" stroke-width="3"/>`,
  sweat:`<g fill="#8fd3ff" stroke="${O}" stroke-width="3"><path d="M76,-44 q9,15 0,22 q-9,-7 0,-22Z"/><path d="M90,-12 q7,12 0,18 q-7,-6 0,-18Z"/></g>`,
  streams:`<g fill="#8fd3ff" stroke="${O}" stroke-width="3"><path d="M-40,14 q-3,22 -1,40 h13 q3,-18 0,-40Z"/><path d="M27,14 q-3,22 -1,40 h13 q3,-18 0,-40Z"/></g>`};

/* ---------- hair, hats, facial hair ---------- */
function hair(t,c){const hi=`stroke="${tone(c,.28)}" stroke-width="6" fill="none" stroke-linecap="round"`, li=tone(c,.36), g=d=>`<path d="${d}" fill="${c}" ${S(6)}/><path d="${d}" fill="url(#gloss)"/><path d="${d}" fill="url(#sheen)"/>`;
  if(t=='side'){const M="M-80,8 L-85,-30 C-88,-72 -50,-100 -6,-100 C46,-102 88,-72 85,-30 L80,8 L64,6 L66,-22 C60,-40 50,-46 40,-50 L-52,-44 C-60,-36 -66,-26 -66,-20 L-64,6Z",
    R="M-16,-86 C12,-100 60,-90 76,-54 C80,-44 76,-34 68,-29 C56,-48 20,-53 -10,-46 C-19,-56 -21,-73 -16,-86Z",
    Lk="M-11,-88 C-40,-97 -77,-76 -80,-40 C-80,-32 -75,-26 -68,-23 C-60,-42 -40,-51 -15,-50 C-8,-60 -7,-77 -11,-88Z";
    return g(M)+g(Lk)+g(R)+`<g fill="none" stroke-linecap="round"><path d="M-4,-82 C18,-91 48,-85 63,-64" stroke="${li}" stroke-width="8"/><path d="M-24,-83 C-44,-87 -64,-72 -70,-52" stroke="${li}" stroke-width="7"/><path d="M4,-66 C24,-70 46,-64 58,-50" stroke="${O}" stroke-width="3"/><path d="M-30,-66 C-44,-66 -58,-56 -64,-44" stroke="${O}" stroke-width="3"/><path d="M72,-14 L73,2 M-73,-12 L-72,2" stroke="${li}" stroke-width="4"/></g>`}
  if(t=='short'||t=='long'||t=='bun'){const SH="M-78,2 L-83,-30 C-86,-72 -46,-99 0,-99 C46,-99 86,-72 83,-30 L78,2 L65,0 C68,-30 52,-48 30,-52 C12,-42 -12,-42 -30,-52 C-52,-48 -68,-30 -65,0Z";
    return (t=='bun'?`<circle cx="4" cy="-108" r="21" fill="${c}" ${S(6)}/><circle cx="4" cy="-108" r="21" fill="url(#gloss)"/>`:'')+g(SH)+`<g fill="none" stroke-linecap="round"><path d="M-46,-80 C-22,-92 22,-92 46,-80" stroke="${li}" stroke-width="8"/><path d="M-30,-52 C-26,-64 -14,-72 0,-74 M30,-52 C40,-58 52,-56 60,-46" stroke="${O}" stroke-width="3"/><path d="M72,-16 L73,0 M-73,-16 L-72,0" stroke="${li}" stroke-width="4"/></g>`}
  if(t=='curly')return `<g fill="${c}" ${S(6)}><circle cx="-58" cy="-44" r="25"/><circle cx="-27" cy="-76" r="28"/><circle cx="16" cy="-80" r="28"/><circle cx="55" cy="-50" r="25"/></g><path d="M-70,-30 C-46,-86 46,-90 70,-36 C36,-56 -36,-56 -70,-30Z" fill="${c}"/><g fill="none" stroke="${li}" stroke-width="6" stroke-linecap="round"><path d="M-44,-90 q14,-12 30,-6"/><path d="M4,-98 q14,-8 28,0"/><path d="M-72,-56 q4,-10 14,-12"/></g>`;
  if(t=='sides')return `<g fill="${c}" ${S(5)}><path d="M-73,6 C-86,-36 -60,-50 -54,-22 C-56,-6 -62,8 -73,6Z"/><path d="M73,6 C86,-36 60,-50 54,-22 C56,-6 62,8 73,6Z"/></g>`;
  return ''}
const hairBack=(t,c)=>t=='long'?`<path d="M-80,-20 C-94,-104 94,-104 80,-20 L92,72 C58,94 -58,94 -92,72Z" fill="${c}" ${S(6)}/>`:'';
function hat(t,c){
  if(t=='beret'){const B="M-72,-34 C-84,-88 22,-108 64,-74 C82,-58 72,-36 50,-36 C10,-54 -40,-50 -72,-34Z";return `<path d="${B}" fill="${c}" ${S(6)}/><path d="${B}" fill="url(#gloss)"/><path d="${B}" fill="url(#sheen)"/><path d="M-50,-58 C-24,-84 20,-90 46,-72" stroke="${tone(c,.3)}" stroke-width="6" fill="none" stroke-linecap="round"/><path d="M-6,-98 q4,-12 12,-10" fill="none" ${S(5)}/>`}
  if(t=='helmet'){const B="M-74,-16 C-80,-100 80,-100 74,-16 C40,-32 -40,-32 -74,-16Z";return `<path d="${B}" fill="${c}" ${S(6)}/><path d="${B}" fill="url(#gloss)"/><path d="${B}" fill="url(#sheen)"/><path d="M-52,-56 C-30,-84 20,-88 44,-72" stroke="${tone(c,.3)}" stroke-width="6" fill="none" stroke-linecap="round"/>`}
  if(t=='cap'){const B="M-66,-30 C-70,-92 70,-92 66,-30Z";return `<path d="${B}" fill="${c}" ${S(6)}/><path d="${B}" fill="url(#gloss)"/><path d="${B}" fill="url(#sheen)"/><path d="M-76,-30 C-40,-44 40,-44 76,-30 C40,-20 -40,-20 -76,-30Z" fill="${tone(c,-.35)}" ${S(6)}/><circle cx="0" cy="-58" r="9" fill="#f2c23a" ${S(4)}/>`}
  if(t=='tophat')return `<rect x="-42" y="-136" width="84" height="84" rx="6" fill="${c}" ${S(6)}/><rect x="-42" y="-74" width="84" height="14" fill="#c8392f"/><path d="M-74,-52 h148" ${S(14)}/>`;
  if(t=='ghutra'){const B="M-76,-6 C-90,-78 -50,-100 0,-100 C50,-100 90,-78 76,-6 L92,74 C78,88 62,84 58,62 L60,-8 C56,-40 38,-52 0,-52 C-38,-52 -56,-40 -60,-8 L-58,62 C-62,84 -78,88 -92,74Z";return `<path d="${B}" fill="#f4efe6" ${S(6)}/><path d="${B}" fill="url(#gloss)"/><path d="M-70,-36 C-60,10 -64,44 -72,70 M70,-36 C60,10 64,44 72,70" fill="none" stroke="#b9ad9c" stroke-width="4" stroke-linecap="round"/><path d="M-66,-50 C-40,-74 40,-74 66,-50" fill="none" stroke="#1a1410" stroke-width="12" stroke-linecap="round"/><path d="M-50,-62 C-30,-72 20,-74 44,-66" fill="none" stroke="#6a6058" stroke-width="3" stroke-linecap="round"/>`}
  if(t=='crown')return `<path d="M-46,-52 L-54,-100 L-26,-76 L0,-110 L26,-76 L54,-100 L46,-52Z" fill="#f2c23a" ${S(6)}/><circle cx="0" cy="-68" r="7" fill="#e23b2e" stroke="${O}" stroke-width="3"/><circle cx="-28" cy="-62" r="5" fill="#6ec1ff" stroke="${O}" stroke-width="3"/><circle cx="28" cy="-62" r="5" fill="#6ec1ff" stroke="${O}" stroke-width="3"/>`;
  return ''}
function facial(t,c){
  if(t=='moustache'){const Q="M-28,22 C-28,15 -24,11 -20,10 L-13,13 L-7,10 L0,15 L7,10 L13,13 L20,10 C24,11 28,15 28,22 C28,27 26,31 23,34 C22,30 20,27 17,26 C10,24 5,24 0,25 C-5,24 -10,24 -17,26 C-20,27 -22,30 -23,34 C-26,31 -28,27 -28,22Z";
    return `<g transform="translate(0 5)"><path d="${Q}" fill="${c}" stroke="${O}" stroke-width="3.5" stroke-linejoin="miter" stroke-miterlimit="3"/><path d="${Q}" fill="url(#gloss)"/><path d="${Q}" fill="url(#sheen)"/><path d="M-21,15 L-13,18 L-7,15 L0,20 L7,15 L13,18 L21,15" fill="none" stroke="${tone(c,.32)}" stroke-width="2.5" stroke-linecap="round" opacity=".8"/></g>`}
  if(t=='walrus'){const W="M0,8 C-8,-2 -26,-4 -36,6 C-44,14 -44,28 -36,36 C-32,30 -24,27 -14,28 C-8,28 -3,26 0,23 C3,26 8,28 14,28 C24,27 32,30 36,36 C44,28 44,14 36,6 C26,-4 8,-2 0,8Z",k=tone(c,-.25);
    return `<g transform="translate(0 14)"><path d="M-8,37 q8,2 16,0" fill="none" stroke="${O}" stroke-width="3.5" stroke-linecap="round"/><path d="${W}" fill="${k}" stroke="${O}" stroke-width="4" stroke-linejoin="round"/><g fill="none" stroke="${tone(c,.22)}" stroke-width="3" stroke-linecap="round" opacity=".85"><path d="M-7,9 C-15,4 -26,6 -33,15"/><path d="M7,9 C15,4 26,6 33,15"/><path d="M-12,18 C-18,16 -25,18 -30,24"/><path d="M12,18 C18,16 25,18 30,24"/></g></g>`}
  if(t=='big'){const P="M-42,20 C-42,10 -36,4 -30,2 L-21,7 L-12,3 L0,10 L12,3 L21,7 L30,2 C36,4 42,10 42,20 C43,32 39,42 35,50 C33,42 31,35 27,31 C18,27 8,27 0,28 C-8,27 -18,27 -27,31 C-31,35 -33,42 -35,50 C-39,42 -43,32 -42,20Z";
    return `<g transform="translate(0 13)"><path d="${P}" fill="${c}" stroke="${O}" stroke-width="4" stroke-linejoin="miter" stroke-miterlimit="3"/><path d="${P}" fill="url(#gloss)"/><path d="${P}" fill="url(#sheen)"/><g fill="none" stroke-linecap="round"><path d="M-33,9 L-22,13 L-12,9 L0,16 L12,9 L22,13 L33,9" stroke="${tone(c,.32)}" stroke-width="3.5" opacity=".8"/><path d="M-37,24 C-37,32 -36,38 -35,43 M37,24 C37,32 36,38 35,43 M-21,12 L-22,22 M21,12 L22,22 M0,15 L0,23" stroke="${O}" stroke-width="1.6" opacity=".7"/></g></g>`}
  return ''}
const beard=(c)=>{const B="M-82,6 C-50,26 -24,14 0,20 C24,14 50,26 82,6 L82,82 L-82,82Z";return `<path d="${B}" fill="${c}" ${S(5)}/><path d="${B}" fill="url(#gloss)"/><path d="${B}" fill="url(#sheen)"/>`};

/* ---------- body ---------- */
const HEAD="M0,-66 C40,-66 68,-46 72,-8 C76,36 46,64 0,64 C-46,64 -76,36 -72,-8 C-68,-46 -40,-66 0,-66Z";
/* Body drawn the way the source does it: a tall smooth pear (narrow shoulders tucked under the head, hips as wide as the head),
   two short straight legs with ankle blocks, plain tube arms, small mitten hands. Shading is flat: one hard shadow shape and one rim line. */
/* Body measured from the source's standing figures: it is big. Shoulders (with arms) are wider than the head, the torso is a bell that keeps
   widening to the hem, the whole body is about two and a half heads tall, legs are short blocks. Shading is soft and airbrushed. */
const TORSO="M-34,-398 C-58,-394 -80,-372 -86,-340 C-96,-260 -108,-160 -106,-104 C-104,-78 -60,-72 0,-72 C60,-72 104,-78 106,-104 C108,-160 96,-260 86,-340 C80,-372 58,-394 34,-398 C20,-402 -20,-402 -34,-398Z";
const ROBE="M-34,-398 C-58,-394 -80,-372 -86,-340 C-98,-240 -112,-120 -116,-14 L116,-14 C112,-120 98,-240 86,-340 C80,-372 58,-394 34,-398 C20,-402 -20,-402 -34,-398Z";
const IL=(w=3.6)=>`fill="none" stroke="${O}" stroke-width="${w}" stroke-linecap="round" stroke-linejoin="round"`;
function outfit(o,id){const c=o.color,a=o.accent||'#c8392f',robe=o.type=='robe',P=robe?ROBE:TORSO,lt=tone(c,.13),dk=tone(c,-.22),pc=o.pants||tone(c,-.18);let d='';
  const mir=s=>s+`<g transform="scale(-1 1)">${s}</g>`;
  const pants=`<path d="M-130,-158 C-60,-140 60,-140 130,-158 L130,-50 L-130,-50Z" fill="${pc}"/><path d="M-130,-158 C-60,-140 60,-140 130,-158" ${IL(4)}/><path d="M0,-142 V-72" ${IL(3)}/>`;
  if(o.type=='suit'){const hl=tone(c,.42);d=pants+`<path d="M-34,-390 L-8,-300 L-12,-160 L-110,-160 C-112,-250 -98,-330 -74,-372Z" fill="#fff" opacity=".07"/>
    <path d="M-34,-410 L2,-286 L36,-410Z" fill="#f3eccd"/><path d="M6,-410 L36,-410 L8,-300Z" fill="#1a0a24" opacity=".13"/>
    ${mir(`<path d="M-34,-408 L-12,-366 L-2,-396Z" fill="#fffbee" ${IL(3.4)}/>`)}
    <path d="M-11,-390 L3,-396 L12,-384 L9,-366 L-7,-364Z" fill="${a}" ${IL(3.4)}/><path d="M-7,-364 L9,-366 L15,-318 L2,-294 L-12,-320Z" fill="${a}" ${IL(3.4)}/><path d="M-2,-358 L-5,-322" stroke="#fff" stroke-width="2.6" opacity=".45" stroke-linecap="round"/>
    <path d="M-37,-408 L0,-286 L-22,-274 L-58,-334 L-44,-346 L-56,-372Z" fill="${lt}" ${IL(4)}/><path d="M-41,-396 L-10,-296" stroke="${hl}" stroke-width="3" stroke-linecap="round" opacity=".8"/>
    <path d="M39,-408 L4,-286 L26,-274 L60,-334 L46,-346 L58,-372Z" fill="${tone(c,.05)}" ${IL(4)}/>
    <path d="M2,-286 L6,-160" ${IL(3.8)}/>
    <g fill="${tone(c,.3)}" stroke="${O}" stroke-width="2.8">${o.db?[-262,-228,-194].map(y=>`<circle cx="-24" cy="${y}" r="5.5"/><circle cx="22" cy="${y}" r="5.5"/>`).join(''):`<circle cx="-10" cy="-246" r="5.5"/><circle cx="-8" cy="-206" r="5.5"/>`}</g>
    <path d="M-92,-214 l40,8" ${IL(3.4)}/><path d="M52,-206 l40,-8" ${IL(3.4)}/>`}  if(o.type=='uniform')d=pants+`<path d="M0,-368 L0,-190" ${IL(3.4)}/>
    ${mir(`<path d="M-30,-404 L-2,-366 L-30,-344 L-48,-380Z" fill="${lt}" ${IL(3.6)}/><path d="M-78,-320 h46 v40 h-46Z" fill="${lt}" ${IL(3.4)}/><path d="M-78,-308 h46" ${IL(3)}/>`)}
    <g fill="#f2c23a" stroke="${O}" stroke-width="2.4"><circle cx="0" cy="-336" r="4.6"/><circle cx="0" cy="-300" r="4.6"/><circle cx="0" cy="-264" r="4.6"/><circle cx="0" cy="-228" r="4.6"/></g>
    <path d="M-130,-200 C-60,-184 60,-184 130,-200 L130,-174 C60,-158 -60,-158 -130,-174Z" fill="#3a2a1c" ${IL(3.6)}/><rect x="-17" y="-196" width="34" height="32" rx="5" fill="#f2c23a" ${IL(3.4)}/>`+(o.medals?`<g stroke="${O}" stroke-width="2.6"><rect x="34" y="-352" width="12" height="18" fill="#e23b2e"/><rect x="46" y="-352" width="12" height="18" fill="#f2c23a"/><rect x="58" y="-352" width="12" height="18" fill="#6ec1ff"/></g>`:'');
  if(o.type=='hoodie')d=pants+`<path d="M-60,-406 C-38,-356 38,-356 60,-406Z" fill="${dk}" ${IL(4)}/>
    ${mir(`<path d="M-12,-366 C-15,-340 -13,-322 -16,-304" fill="none" stroke="#f1e9d4" stroke-width="5" stroke-linecap="round"/>`)}
    <path d="M-54,-266 C-32,-278 32,-278 54,-266 L68,-196 L-68,-196Z" fill="${lt}" ${IL(3.6)}/>
    <path d="M-130,-176 C-60,-158 60,-158 130,-176 L130,-154 C60,-136 -60,-136 -130,-154Z" fill="${dk}" ${IL(3.6)}/>`;
  if(robe)d=`<rect x="-15" y="-410" width="30" height="410" fill="${a}"/><path d="M-15,-410 v410 M15,-410 v410" ${IL(3.4)}/>
    <rect x="-140" y="-46" width="280" height="40" fill="${a}"/><path d="M-140,-46 h280" ${IL(3.4)}/>
    ${mir(`<path d="M-54,-290 C-64,-200 -70,-120 -72,-50" ${IL(3)}/>`)}
`+(o.plain?"":`<path d="M-74,-408 C-56,-346 56,-346 74,-408Z" fill="#f6f0e4" ${IL(4)}/><g fill="${O}"><circle cx="-36" cy="-384" r="3.6"/><circle cx="0" cy="-372" r="3.6"/><circle cx="36" cy="-384" r="3.6"/></g>`);
  // soft airbrushed shading like the source: a glow on the lit shoulder, darkness pooling low and to the right, shadow under the head
  const shade=`<path d="${P}" fill="url(#bodyG)"/><ellipse cx="-46" cy="-320" rx="56" ry="70" fill="#fff" opacity=".09" filter="url(#soft4)"/><ellipse cx="80" cy="-190" rx="56" ry="170" fill="#12061a" opacity=".26" filter="url(#soft4)"/>
    <ellipse cx="0" cy="-70" rx="130" ry="40" fill="#12061a" opacity=".36" filter="url(#soft4)"/><ellipse cx="6" cy="-398" rx="84" ry="30" fill="#12061a" opacity=".55" filter="url(#soft4)"/>
    <path d="M-66,-356 C-82,-280 -92,-200 -92,-112" fill="none" stroke="#fff" stroke-width="9" stroke-linecap="round" opacity=".17" filter="url(#soft2)"/><path d="${P}" fill="none" stroke="url(#rimR)" stroke-width="12" opacity=".6" filter="url(#soft2)"/>`;
  const leg=s=>{const m=s*48;return `<path d="M${m-31},-100 L${m-29},-22 L${m+29},-22 L${m+31},-100Z" fill="${pc}" ${S(8)}/><path d="M${m+10},-100 L${m+12},-22 L${m+29},-22 L${m+31},-100Z" fill="#1a0a24" opacity=".22"/>
    <path d="M${m-35},3 C${m-39},-12 ${m-36},-30 ${m-32},-32 L${m+32},-32 C${m+36},-30 ${m+39},-12 ${m+35},3Z" fill="#2c2228" ${S(8)}/><path d="M${m-24},-20 h22" stroke="#fff" stroke-width="4" opacity=".2" stroke-linecap="round"/><path d="M${m+14},-6 h14" stroke="#ffd0f0" stroke-width="3" opacity="0" stroke-linecap="round"/>`};
  const legs=robe?[-1,1].map(s=>`<path d="M${s*46-30},3 C${s*46-32},-16 ${s*46+32},-16 ${s*46+30},3Z" fill="#2c2228" ${S(8)}/>`).join(''):leg(-1)+leg(1);
  return {legs:`<g data-k="legs">${legs}</g>`,torso:`<path d="${P}" fill="${c}" ${S(9)}/><clipPath id="t${id}"><path d="${P}"/></clipPath><g clip-path="url(#t${id})"><g data-k="chest">${d}</g>${shade}</g><path d="${P}" fill="none" ${S(9)}/>`}}

const POSE={ // hand positions [leftX,leftY,rightX,rightY]
  idle:[-136,-160,136,-160], point:[-136,-160,172,-566], cheer:[-180,-574,180,-574], hips:[-112,-192,112,-192], facepalm:[-136,-160,70,-428], hold:[-136,-160,178,-322], spread:[-262,-300,250,-232]};
const HANDS={idle:['relaxed','drape'],point:['drape','point'],cheer:['cheer','cheer:8'],hips:['hip','hip'],facepalm:['relaxed','open:-38'],hold:['relaxed','fist'],spread:['rest:30','drape:20']};
const SKIN='#f4eff7';
let GEO_OVR=null;const geo=(side,hx,hy,pose)=>GEO_OVR?{sx:side*78,sy:-344,cx:GEO_OVR[side][0],cy:GEO_OVR[side][1]}:geo0(side,hx,hy,pose);const geo0=(side,hx,hy,pose)=>{const sx=side*78,sy=-344,sp=pose=='spread',bend=sp?26:pose=='hips'?74:hy>-200?22:40;if(pose=='hold'&&hy<-200)return{sx,sy,cx:sx+side*72,cy:sy+112};if(pose=='facepalm'&&hy<-400)return{sx,sy,cx:sx+side*62,cy:sy+58};return{sx,sy,cx:(sx+hx)/2+side*bend,cy:(sy+hy)/2+(sp?-58:hy<-400?40:12)}};function tube(g,hx,hy,t0,t1,w,w1=w){const L=[],R=[];for(let i=0;i<=14;i++){const k=i/14,t=t0+(t1-t0)*k,u=1-t,x=u*u*g.sx+2*u*t*g.cx+t*t*hx,y=u*u*g.sy+2*u*t*g.cy+t*t*hy;
    let tx=2*u*(g.cx-g.sx)+2*t*(hx-g.cx),ty=2*u*(g.cy-g.sy)+2*t*(hy-g.cy);const n=Math.hypot(tx,ty)||1;tx/=n;ty/=n;const ww=w+(w1-w)*k;
    L.push(`${(x-ty*ww).toFixed(1)},${(y+tx*ww).toFixed(1)}`);R.unshift(`${(x+ty*ww).toFixed(1)},${(y-tx*ww).toFixed(1)}`)}
  return `<path d="M${L.join(' L')} L${R.join(' L')}Z"/>`}
/* Sleeve traced from the podium reference: a thick rounded tube that narrows a little to the wrist, a soft pale band of light along its
   upper edge, darkness along the underside, and two tapered crease wedges biting in at the elbow. The sleeve has no outline where it joins
   the jacket, so the shoulder is one piece with the torso; the outer edge is outlined from the shoulder top, the inner edge from the armpit down. */
function arm(side,hx,hy,o,pose){const id=++uid,c=o.color,g=geo(side,hx,hy,pose),short=o.sleeve=='short',W0=29,W1=short?29:26,T1=short?.46:1;
  const pt=t=>{const u=1-t,x=u*u*g.sx+2*u*t*g.cx+t*t*hx,y=u*u*g.sy+2*u*t*g.cy+t*t*hy;let tx=2*u*(g.cx-g.sx)+2*t*(hx-g.cx),ty=2*u*(g.cy-g.sy)+2*t*(hy-g.cy);const n=Math.hypot(tx,ty)||1;return{x,y,tx:tx/n,ty:ty/n}};
  const two=(sh,fill)=>`<g fill="none" stroke="${O}" stroke-width="17" stroke-linejoin="round">${sh}</g><g fill="${fill}">${sh}</g>`;
  const bx=Math.min(g.sx,g.cx,hx)-70,by=Math.min(g.sy,g.cy,hy)-70,bw=Math.max(g.sx,g.cx,hx)-bx+70,bh=Math.max(g.sy,g.cy,hy)-by+70;
  const shadeOf=(sh,fill,light,dark,k)=>`<clipPath id="ac${id}${k}">${sh}</clipPath><clipPath id="ad${id}${k}" transform="translate(-9 -8)">${sh}</clipPath>
    <g clip-path="url(#ac${id}${k})"><g filter="url(#soft4)"><rect x="${bx}" y="${by}" width="${bw}" height="${bh}" fill="${dark}"/><g fill="${light}" transform="translate(-9 -8)">${sh}</g><g clip-path="url(#ad${id}${k})"><g fill="${fill}" transform="translate(11 10)">${sh}</g></g></g></g>`;
  const sleeve=`<circle cx="${g.sx}" cy="${g.sy}" r="${W0}"/>`+tube(g,hx,hy,0,T1,W0,W1);
  // which edge of the tube faces away from the body
  const m=pt(.3*T1),sgn=Math.abs(m.x-m.ty*W0)>Math.abs(m.x+m.ty*W0)?1:-1; // +1: the L edge (p - n*w) is the outer one
  const edge=(s,t0)=>{const a=[];for(let i=0;i<=16;i++){const t=t0+(T1-t0)*i/16,p=pt(t),w=W0+(W1-W0)*(t/T1);a.push(`${(p.x-s*p.ty*w).toFixed(1)},${(p.y+s*p.tx*w).toFixed(1)}`)}return a};
  const p0=pt(0),cap=[];for(let i=0;i<6;i++){const an=i/6*Math.PI/2,vx=-p0.tx*Math.cos(an)+(-sgn*p0.ty)*Math.sin(an),vy=-p0.ty*Math.cos(an)+(sgn*p0.tx)*Math.sin(an);cap.push(`${(g.sx+vx*W0).toFixed(1)},${(g.sy+vy*W0).toFixed(1)}`)}
  const outer=cap.concat(edge(sgn,0)),inner=edge(-sgn,.24*T1);
  const line=`<g fill="none" stroke="${O}" stroke-width="9" stroke-linejoin="round" stroke-linecap="round"><path d="M${outer.join(' L')}"/><path d="M${inner.join(' L')}"/>${short?`<path d="M${outer[outer.length-1]} L${inner[inner.length-1]}"/>`:''}</g>`;
  // elbow creases: wedges from the underside edge toward the middle of the sleeve
  const crease=t=>{const p=pt(t);let nx=-p.ty,ny=p.tx;if(ny<0||(Math.abs(ny)<.3&&nx*side<0)){nx=-nx;ny=-ny}const w=W0-2;
    return `<path d="M${(p.x+nx*w-p.tx*4).toFixed(1)},${(p.y+ny*w-p.ty*4).toFixed(1)} L${(p.x-nx*2+p.tx*7).toFixed(1)},${(p.y-ny*2+p.ty*7).toFixed(1)} L${(p.x+nx*w+p.tx*4).toFixed(1)},${(p.y+ny*w+p.ty*4).toFixed(1)}Z" fill="${O}"/>`};
  const run=(dx,dy)=>{const a=[];for(let i=0;i<=10;i++){const p=pt((.1+.72*i/10)*T1);a.push(`${(p.x+dx).toFixed(1)},${(p.y+dy).toFixed(1)}`)}return a.join(' L')};
  const spec=`<g clip-path="url(#ac${id}c)"><path d="M${run(-11,-12)}" fill="none" stroke="#fff" stroke-width="5" stroke-linecap="round" opacity=".1" filter="url(#soft2)"/><path d="M${run(17,15)}" fill="none" stroke="#ffc4ee" stroke-width="6" stroke-linecap="round" opacity="0" filter="url(#soft2)"/></g>`;
  const skin=tube(g,hx,hy,.3,1,19,18);
  return (short?two(skin,SKIN)+shadeOf(skin,SKIN,'#ffffff','#b9afc4','s'):'')+`<g fill="${c}">${sleeve}</g>`+shadeOf(sleeve,c,tone(c,.14),tone(c,-.3),'c')+spec+line+(short?'':crease(.46)+crease(.58))}/* Hands traced from the podium reference: big white gloves with a broad palm, fat fingers that taper to sharp tips and stay bunched together,
   a pointed triangular thumb, tapered wedge lines, a thick outline and a large hard lavender shadow. */
/* Hands, built from parts like a cartoon glove: a palm, four separate fingers and a thumb. Each finger is its own tapered, round-tipped
   shape with a base point, a direction, a length and a curl, so every pose places and bends the fingers individually and they overlap naturally.
   Local space: the wrist is at the origin, +y runs along the forearm toward the fingertips, +x is the thumb side. */
const PALM="M-15,-8 C-20,0 -22,10 -21,20 C-20,28 20,28 21,20 C22,10 20,0 15,-8Z";
const fing=(bx,by,ang,len,w0,w1,curl=0)=>{const r=Math.PI/180,a0=ang*r,a1=(ang+curl)*r,h=len/2,P0=[bx,by],P1=[bx+Math.sin(a0)*h,by+Math.cos(a0)*h],P2=[P1[0]+Math.sin(a1)*h,P1[1]+Math.cos(a1)*h],L=[],R=[];
  for(let i=0;i<=8;i++){const t=i/8,u=1-t,x=u*u*P0[0]+2*u*t*P1[0]+t*t*P2[0],y=u*u*P0[1]+2*u*t*P1[1]+t*t*P2[1];
    let tx=2*u*(P1[0]-P0[0])+2*t*(P2[0]-P1[0]),ty=2*u*(P1[1]-P0[1])+2*t*(P2[1]-P1[1]);const n=Math.hypot(tx,ty)||1;tx/=n;ty/=n;const w=(w0+(w1-w0)*t)/2;
    L.push([x-ty*w,y+tx*w]);R.unshift([x+ty*w,y-tx*w]);
    if(i==8)for(let k=1;k<6;k++){const an=Math.PI*k/6;L.push([x+(-ty*Math.cos(an)+tx*Math.sin(an))*w,y+(tx*Math.cos(an)+ty*Math.sin(an))*w])}}
  return L.concat(R).map(p=>p[0].toFixed(1)+','+p[1].toFixed(1)).join(' L')};
// fingers: [baseX, baseY, direction°, length, base width, tip width, curl°] from little finger to index; t = thumb; front = thumb lies over the fingers
const KNUCK=[[-13.5,20,-4,8,12.5,11.5,20],[-4.5,22,0,9,12.5,11.5,20],[4.5,22,2,9,12.5,11.5,20],[13.5,20,4,8,12.5,11.5,20]];
const HSHAPE={
  relaxed:{f:[[-13.5,19,-5,15,12.5,9.5,14],[-4.5,21,-2,21,12.5,9.5,11],[4.5,21,1,23,12.5,9.5,8],[13.5,19,3,19,12.5,9.5,6]],t:[16,0,42,19,13,9.5,-28]},
  rest:{f:[[-13.5,19,-10,16,12.5,9.5,6],[-4.5,21,-4,22,12.5,9.5,4],[4.5,21,3,24,12.5,9.5,2],[13.5,19,9,20,12.5,9.5,0]],t:[16,0,52,20,13,9.5,-22]},
  drape:{f:[[-13.5,19,-4,11,12.5,10.5,36],[-4.5,21,-1,14,12.5,10.5,33],[4.5,21,2,15,12.5,10.5,30],[13.5,19,4,13,12.5,10.5,28]],t:[16,0,36,15,13,10,-25]},
  open:{f:[[-13.5,18,-17,19,12.5,9.5,0],[-4.5,21,-6,25,12.5,9.5,0],[4.5,21,5,27,12.5,9.5,0],[13.5,18,15,23,12.5,9.5,0]],t:[16,0,62,21,13,9.5,-14]},
  cheer:{f:[[-13.5,18,-18,19,12.5,9.5,-3],[-4.5,21,-6,25,12.5,9.5,-1],[4.5,21,5,27,12.5,9.5,1],[13.5,18,16,23,12.5,9.5,3]],t:[16,0,64,21,13,9.5,-14]},
  hip:{f:KNUCK,t:[-17,0,-55,17,13,10,20]},
  fist:{f:KNUCK,t:[19,-2,8,20,13,10,-55],front:1},
  point:{f:[KNUCK[0],KNUCK[1],KNUCK[2],[13.5,18,0,34,12,10,0]],t:[19,-2,8,20,13,10,-55],front:1}};
function hand(side,hx,hy,o,pose,type){const id=++uid,g=geo(side,hx,hy,pose),[ty,ro]=(type||'relaxed').split(':'),h=HSHAPE[ty],a=Math.atan2(hy-g.cy,hx-g.cx)-Math.PI/2+side*(+ro||0)*Math.PI/180,short=o.sleeve=='short';
  // light comes from the upper left of the screen whichever way the hand is turned; the far side of every part falls into a hard lavender shadow
  const sd=Math.cos(a)<0?-side:side,lx=-5,ly=-4,ox=(-sd*(lx*Math.cos(a)+ly*Math.sin(a))).toFixed(1),oy=(-lx*Math.sin(a)+ly*Math.cos(a)).toFixed(1);
  const fs=h.f.map(v=>fing(...v)),closed=d=>`<path d="M${d}Z"/>`;
  const part=(shape,k)=>`<g fill="none" ${S(9)}>${shape}</g><clipPath id="hc${id}${k}">${shape}</clipPath><g fill="#cdc6d0">${shape}</g><g clip-path="url(#hc${id}${k})"><g fill="#fff" transform="translate(${ox} ${oy})">${shape}</g>${k=='m'?`<ellipse cx="0" cy="-8" rx="24" ry="9" fill="#5a4670" opacity=".5" filter="url(#soft2)"/>`:''}</g>`;
  const thumb=part(closed(fing(...h.t)),'t'), main=part(`<path d="${PALM}"/>`+fs.map(closed).join(''),'m');
  // the lines between the fingers run a little way into the palm, the way knuckle lines are drawn
  const lines=`<g ${IL(2.6)}>${fs.map(d=>`<path d="M${d}"/>`).join('')}</g>`;
  // the open end of the sleeve sits over the wrist so the hand reads as coming out of it
  const end=short?'':`<path d="M-17.9,-22 L17.9,-22 L17.9,-8 C7,-4 -7,-4 -17.9,-8Z" fill="${tone(o.color,-.26)}"/><path d="M-17.9,-8 C-7,-4 7,-4 17.9,-8" ${IL(3.6)}/><path d="M-17.9,-22 V-8 M17.9,-22 V-8" ${IL(5.2)}/>`;
  return `<g transform="translate(${hx} ${hy}) rotate(${(a*180/Math.PI).toFixed(1)}) scale(${-sd*1.45} 1.45)">${h.front?'':thumb}${main}${lines}${h.front?thumb:''}${end}</g>`}
const PROP={
  mic:(x,y)=>`<g transform="translate(${x} ${y}) rotate(-20)"><rect x="-6" y="-34" width="12" height="46" rx="5" fill="#3b3540" ${S(4)}/><circle cx="0" cy="-44" r="14" fill="#9aa0a8" ${S(5)}/></g>`,
  flag:(x,y)=>`<g transform="translate(${x} ${y})"><line x1="0" y1="20" x2="0" y2="-90" ${S(6)}/><path d="M0,-90 L60,-82 L60,-48 L0,-56Z" fill="#f2c23a" ${S(5)}/><circle cx="26" cy="-70" r="6" fill="#d9981a"/></g>`,
  paper:(x,y)=>`<g transform="translate(${x-6} ${y}) rotate(8)"><rect x="-26" y="-56" width="52" height="66" rx="4" fill="#fbf3dc" ${S(5)}/><path d="M-14,-40 h28 M-14,-26 h22 M-14,-12 h26" stroke="${O}" stroke-width="4" opacity=".5" stroke-linecap="round"/></g>`};

/* ---------- full character: origin at the feet, about 290 tall ---------- */
function character(c,expr,pose,L){const id=++uid,e=(L&&L.e)||EXPR[expr||c.expr||'neutral'],p=(L&&L.hands)||POSE[pose||c.pose||'idle'],oc=c.outfit.color,bl=L?L.blink:1,mo=L?L.mouthOpen:1;
  const my=(c.facial=='big'||c.facial=='walrus')?62:c.facial?51:c.beard?40:30, hc=c.hairColor||'#5a3a24';
  const head=`<g data-k="head"><g transform="translate(0 -462) scale(1.42)"><g class="bob" style="animation-delay:-${(id%7)*.3}s">
    <g data-k="hairB">${hairBack(c.hair,hc)}</g>
    <path d="${HEAD}" fill="url(#headG)"/><clipPath id="h${id}"><path d="${HEAD}"/></clipPath>
    <g clip-path="url(#h${id})"><g data-k="shade"><ellipse cx="0" cy="-50" rx="84" ry="20" fill="#7a7078" opacity=".3" filter="url(#soft4)"/><ellipse cx="34" cy="50" rx="70" ry="38" fill="#dcd6dc" opacity=".45" filter="url(#soft4)"/><ellipse cx="6" cy="76" rx="80" ry="24" fill="#a69ca6" opacity=".4" filter="url(#soft4)"/>
      <ellipse cx="-30" cy="-12" rx="26" ry="20" fill="#fff" opacity=".9" filter="url(#soft4)"/><path d="M-72,-34 C-80,6 -68,42 -40,58" fill="none" stroke="#cfe8ff" stroke-width="9" stroke-linecap="round" filter="url(#soft4)"/>
      <path d="${HEAD}" fill="none" stroke="url(#rimR)" stroke-width="13" filter="url(#soft2)"/><ellipse cx="-44" cy="26" rx="15" ry="9" fill="#ff9fc0" opacity="0" filter="url(#soft4)"/><ellipse cx="44" cy="26" rx="15" ry="9" fill="#ff9fc0" opacity="0" filter="url(#soft4)"/></g><g data-k="jaw">${c.beard?beard(hc):''}</g></g>
    <path d="${HEAD}" fill="none" ${S(8)}/>
    <g data-k="hairF">${hair(c.hair,hc)}</g><g data-k="hat"><g transform="scale(1.2 1.14)">${hat(c.hat,c.hatColor||'#7a5a3a')}</g></g>
    <g data-k="face">${c.glasses?`<g fill="rgba(210,235,255,.55)" ${S(4.5)}><circle cx="-33" cy="3" r="19"/><circle cx="33" cy="3" r="19"/><line x1="-14" y1="3" x2="14" y2="3"/></g><path d="M-45,-5 l9,-8 M-40,1 l5,-4 M21,-5 l9,-8 M26,1 l5,-4" stroke="#fff" stroke-width="3" stroke-linecap="round" opacity=".85"/>`:''}
    ${brows(e.b)}<g transform="translate(0 3) scale(1 ${bl}) translate(0 -3)">${eyes(e.e)}</g><g transform="translate(0 ${my}) scale(1 ${mo}) translate(0 ${-my})">${mouth(c.facial=='walrus'&&['grit','line','frown','smirk','smile'].includes(e.m)?'none':c.facial=='moustache'&&e.m=='grit'?'frown':e.m,my)}</g>${facial(c.facial,hc)}${e.x?EXTRA[e.x]:''}</g>
  </g></g></g>`;
  // a held thing sits in the fist, which is a little way past the wrist along the forearm
  const hg=geo(1,p[2],p[3],'hold'),hd=Math.hypot(p[2]-hg.cx,p[3]-hg.cy)||1,prop=c.prop&&(pose||c.pose)=='hold'?PROP[c.prop](p[2]+(p[2]-hg.cx)/hd*24,p[3]+(p[3]-hg.cy)/hd*24):'';
  const po=pose||c.pose||'idle', ht=(L&&L.ht)||HANDS[po], of=outfit(c.outfit,id), br='<g class="breathe">';
  const slv=(sd,hx,hy)=>{const g=geo(sd,hx,hy,po),sh=c.outfit.sleeve=='short';return `<circle cx="${g.sx}" cy="${g.sy}" r="29"/>`+tube(g,hx,hy,0,sh?.46:1,29,sh?29:26)};
  return `<ellipse cx="0" cy="5" rx="136" ry="19" fill="#1a0820" opacity=".3" filter="url(#soft2)"/><ellipse cx="0" cy="4" rx="92" ry="9" fill="#12061a" opacity=".5" filter="url(#soft2)"/>${of.legs}${br}${of.torso}
    <g clip-path="url(#t${id})"><g fill="#12061a" opacity=".26" filter="url(#soft4)" transform="translate(7 13)">${slv(-1,p[0],p[1])}${slv(1,p[2],p[3])}</g></g>
    <g data-k="armL">${arm(-1,p[0],p[1],c.outfit,po)}</g><g data-k="armR">${arm(1,p[2],p[3],c.outfit,po)}</g></g>${head}<g class="breathe hands"><g data-k="armR">${prop}</g><g data-k="armL">${hand(-1,p[0],p[1],c.outfit,po,ht[0])}</g><g data-k="armR">${hand(1,p[2],p[3],c.outfit,po,ht[1])}</g></g>`}

/* ---------- fake 3D: every part sits at its own depth and slides by a different amount as the head turns ----------
   yaw -1..1 = look left..right, pitch -1..1 = look up..down */
function turn(el,yaw=0,pitch=0){const a=Math.abs(yaw),f=n=>n.toFixed(2),m={
    head:`translate(${f(yaw*9)} ${f(pitch*3)}) rotate(${f(yaw*2.5)} 0 -390)`,
    hairB:`translate(${f(-yaw*13)} ${f(-pitch*6)})`, shade:`translate(${f(-yaw*14)} ${f(-pitch*8)})`,
    jaw:`translate(${f(yaw*11)} ${f(pitch*6)})`, hairF:`translate(${f(yaw*6)} ${f(pitch*4)}) scale(${f(1-a*.03)} 1)`, hat:`translate(${f(yaw*4)} ${f(-pitch*3)})`,
    face:`translate(${f(yaw*19)} ${f(pitch*11)}) scale(${f(1-a*.08)} ${f(1-Math.abs(pitch)*.05)})`,
    chest:`translate(${f(yaw*11)} 0)`, legs:`translate(${f(-yaw*3)} 0)`,
    armL:`translate(${f(yaw*(yaw>0?8:3))} ${f(yaw>0?yaw*2:0)})`, armR:`translate(${f(yaw*(yaw<0?8:3))} ${f(yaw<0?-yaw*2:0)})`};
  el.querySelectorAll('[data-k]').forEach(n=>n.setAttribute('transform',m[n.dataset.k]))}

export const charSVG = (c, expr, pose, px = 2) => '<svg xmlns="http://www.w3.org/2000/svg" viewBox="-330 -700 660 720" width="' + 660 * px + '" height="' + 720 * px + '">' + DEFS + xml(character(c, expr, pose)) + '</svg>';
// HTML keeps the first of two fill attributes; XML rejects the tag, so drop the second one
const xml = (s) => { let p; do { p = s; s = s.replace(/(<[^>]*\sfill="[^"]*"[^>]*?)\sfill="none"/g, '$1'); } while (s !== p); return s; };

/* ---------- live puppet: any in-between of two drawings, for smooth animation ----------
   st = { a:{pose,expr}, b:{pose,expr}, k (pose blend, may overshoot 1), ke (face blend 0..1), blink (1 open .. 0 shut), mouth (override),
          mouthOpen (0..1), yaw, pitch (head turn -1..1), tilt (head, degrees), dy (head, units), sway:[lx,ly,rx,ry] } */
const lerp=(a,b,k)=>a+(b-a)*k, lerpA=(A,B,k)=>A.map((v,i)=>lerp(v,B[i],k));
// a hand swings around its shoulder (angle and reach blend), so a raised arm travels out and up instead of sliding through the body
const swing=(side,A,B,k)=>{const sx=side*78,sy=-344,ax=(A[0]-sx)*side,ay=A[1]-sy,bx=(B[0]-sx)*side,by=B[1]-sy,an=lerp(Math.atan2(ay,ax),Math.atan2(by,bx),k),r=lerp(Math.hypot(ax,ay),Math.hypot(bx,by),k);return[sx+side*Math.cos(an)*r,sy+Math.sin(an)*r]};
const elbow=(side,H,pose)=>{const g=geo0(side,H[0],H[1],pose);return[g.cx-(g.sx+H[0])/2,g.cy-(g.sy+H[1])/2]};
export const charLive=(c,st,px=2)=>{uid=0;const A=st.a,B=st.b||st.a,k=st.b?st.k:0,ke=st.b?st.ke:0,PA=POSE[A.pose],PB=POSE[B.pose],sw=st.sway||[0,0,0,0],hands=[],ovr={},ht=[];
  [-1,1].forEach((side,i)=>{const HA=[PA[i*2],PA[i*2+1]],HB=[PB[i*2],PB[i*2+1]],ks=(side<0&&st.b&&st.kL!=null)?st.kL:k,h=swing(side,HA,HB,ks),kc=Math.max(0,Math.min(1,ks)),e=lerpA(elbow(side,HA,A.pose),elbow(side,HB,B.pose),kc);
    h[0]+=sw[i*2];h[1]+=sw[i*2+1];hands.push(h[0],h[1]);ovr[side]=[(side*78+h[0])/2+e[0],(-344+h[1])/2+e[1]];
    const[ta,ra]=HANDS[A.pose][i].split(':'),[tb,rb]=HANDS[B.pose][i].split(':'),sa=HSHAPE[ta],sb=HSHAPE[tb];
    HSHAPE['L'+i]={f:sa.f.map((f,j)=>lerpA(f,sb.f[j],kc)),t:lerpA(sa.t,sb.t,kc),front:(kc<.5?sa:sb).front};ht.push('L'+i+':'+lerp(+ra||0,+rb||0,kc).toFixed(1))});
  const ea=EXPR[A.expr],eb=EXPR[B.expr],pick=ke<.5?ea:eb;let b=pick.b;if(BROWS[ea.b]&&BROWS[eb.b]){BROWS.L=lerpA(BROWS[ea.b],BROWS[eb.b],ke);b='L'}
  const yaw=st.yaw||0,pitch=st.pitch||0,a=Math.abs(yaw),f=n=>n.toFixed(2),m={
    head:`rotate(${f(st.tilt||0)} 0 -400) translate(${f(yaw*9)} ${f(pitch*3+(st.dy||0))}) rotate(${f(yaw*2.5)} 0 -390)`,
    hairB:`translate(${f(-yaw*13)} ${f(-pitch*6)})`,shade:`translate(${f(-yaw*14)} ${f(-pitch*8)})`,jaw:`translate(${f(yaw*11)} ${f(pitch*6)})`,
    hairF:`translate(${f(yaw*6)} ${f(pitch*4)}) scale(${f(1-a*.03)} 1)`,hat:`translate(${f(yaw*4)} ${f(-pitch*3)})`,
    face:`translate(${f(yaw*19)} ${f(pitch*11)}) scale(${f(1-a*.08)} ${f(1-Math.abs(pitch)*.05)})`,chest:`translate(${f(yaw*11)} 0)`,legs:`translate(${f(-yaw*3)} 0)`,
    armL:`translate(${f(yaw*(yaw>0?8:3))} ${f(yaw>0?yaw*2:0)})`,armR:`translate(${f(yaw*(yaw<0?8:3))} ${f(yaw<0?-yaw*2:0)})`};
  GEO_OVR=ovr;let s;try{s=character(c,null,A.pose,{e:{b,e:pick.e,m:st.mouth||pick.m,x:pick.x},hands,ht,blink:Math.max(.08,st.blink==null?1:st.blink),mouthOpen:Math.max(.15,st.mouthOpen==null?1:st.mouthOpen)})}finally{GEO_OVR=null}
  s=s.replace(/data-k="(\w+)"/g,(q,n)=>m[n]?`data-k="${n}" transform="${m[n]}"`:q);
  return '<svg xmlns="http://www.w3.org/2000/svg" viewBox="-330 -700 660 720" width="'+660*px+'" height="'+720*px+'">'+DEFS+xml(s)+'</svg>'};
```

### `template/src/gulf/Cutout.tsx`
*203 lines · 9,566 bytes*

```tsx
// Hand-drawn 2D characters (the SVG rig) used as textures on flat cards standing in the 3D scene: the reference's
// look is drawn art moved through real depth, so the characters stay drawings and only the space is 3D.
import React from "react";
import { AbsoluteFill, continueRender, delayRender, useCurrentFrame } from "remotion";
import { useThree } from "@react-three/fiber";
import * as THREE from "three";
import { useFonts } from "../inkbeat/core/frame";
import { M, boxG } from "../inkbeat/core/kit";
import { moodOf } from "../inkbeat/core/moods";
import { aim } from "../inkbeat/core/rig";
import { View } from "../inkbeat/core/View";
import type { V3 } from "../inkbeat/types";
import { Flag, MW, Text, flagTex, mapTexture, slab, world } from "./Look";
import { Desk, Phone } from "./props";
import { charSVG } from "./rig2d.gen";

// ------------------------------------------------------------------ SVG -> texture (loaded before the frame renders)
const texStore = new Map<string, THREE.CanvasTexture>();
const loadSvg = (key: string, svg: string, store: Map<string, THREE.CanvasTexture> = texStore) =>
  new Promise<void>((res, rej) => {
    if (store.has(key)) return res();
    const img = new Image();
    img.onload = () => {
      const c = document.createElement("canvas");
      c.width = img.width;
      c.height = img.height;
      c.getContext("2d")!.drawImage(img, 0, 0);
      const t = new THREE.CanvasTexture(c);
      t.colorSpace = THREE.SRGBColorSpace;
      t.anisotropy = 8;
      store.set(key, t);
      res();
    };
    img.onerror = () => rej(new Error("svg texture failed: " + key));
    img.src = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
  });
/** load a set of drawn sprites; returns true once every one is a texture */
export const useSprites = (sprites: Record<string, string>) => {
  const keys = Object.keys(sprites).join("|");
  const [ok, setOk] = React.useState(() => Object.keys(sprites).every((k) => texStore.has(k)));
  React.useEffect(() => {
    if (Object.keys(sprites).every((k) => texStore.has(k))) return setOk(true);
    const h = delayRender("sprites " + keys.slice(0, 40));
    Promise.all(Object.entries(sprites).map(([k, s]) => loadSvg(k, s))).then(() => {
      setOk(true);
      continueRender(h);
    });
  }, [keys]);
  return ok;
};

// ------------------------------------------------------------------ live puppets: one drawing per frame
// The rig draws the in-between for this exact frame; the drawing is loaded as a texture, then the 3D view is drawn
// again (the canvas only redraws by itself when the frame number changes). The store is bounded.
const liveStore = new Map<string, THREE.CanvasTexture>();
const LIVE_MAX = 24;
export const hashKey = (name: string, svg: string) => {
  let h = 5381;
  for (let i = 0; i < svg.length; i++) h = ((h << 5) + h + svg.charCodeAt(i)) | 0;
  return name + "#" + (h >>> 0).toString(36) + "." + svg.length;
};
/** returns a counter that goes up each time a new set of drawings has become textures; pass it to <Redraw/> */
export const useLiveSprites = (sprites: Record<string, string>) => {
  const sig = Object.keys(sprites).join("|");
  const [ver, setVer] = React.useState(0);
  const hold = React.useRef<number | null>(null);
  React.useLayoutEffect(() => {
    const keys = Object.keys(sprites);
    const miss = keys.filter((k) => !liveStore.has(k));
    if (!miss.length) return;
    const h = delayRender("live drawings");
    hold.current = h;
    let off = false;
    Promise.all(miss.map((k) => loadSvg(k, sprites[k], liveStore))).then(() => {
      for (const k of [...liveStore.keys()]) {
        if (liveStore.size <= LIVE_MAX) break;
        if (!keys.includes(k)) {
          liveStore.get(k)!.dispose();
          liveStore.delete(k);
        }
      }
      if (off) return;
      setVer((n) => n + 1);
    });
    return () => {
      off = true;
      if (hold.current === h) {
        continueRender(h);
        hold.current = null;
      }
    };
  }, [sig]);
  const done = React.useCallback(() => {
    if (hold.current !== null) {
      continueRender(hold.current);
      hold.current = null;
    }
  }, []);
  return { ver, done };
};
/** put inside the <View/>: draws the 3D view again once new drawings are in, then lets the frame be captured */
export const Redraw: React.FC<{ ver: number; done: () => void }> = ({ ver, done }) => {
  const { advance } = useThree();
  React.useEffect(() => {
    if (ver === 0) return;
    advance(performance.now());
    done();
  }, [ver, advance, done]);
  return null;
};

/** a drawn character standing at `p` (its feet), `h` world units tall, turned to face the camera around the y axis */
export const Cutout: React.FC<{ sprite: string; p: V3; h: number; cam: V3; flip?: boolean; lean?: number; shadow?: boolean; lit?: boolean; squash?: number; tilt?: number; hop?: number }> = ({ sprite, p, h, cam, flip, lean = 0, shadow = true, lit = false, squash = 1, tilt = 0, hop = 0 }) => {
  const tex = texStore.get(sprite) ?? liveStore.get(sprite);
  if (!tex) return null;
  const k = h / 600; // the rig draws a figure about 600 units tall in a 660 x 720 box, feet 20 above the bottom edge
  const yaw = Math.atan2(cam[0] - p[0], cam[2] - p[2]);
  // from a high camera the card leans back toward the lens (as the reference does in its top-down shots), so it never reads as a thin edge
  const pitch = Math.max(0, Math.min(1.25, Math.atan2(cam[1] - (p[1] + h * 0.5), Math.hypot(cam[0] - p[0], cam[2] - p[2])))) * 0.85;
  return (
    <group position={p}>
      {shadow ? (
        <mesh rotation={[-Math.PI / 2, 0, 0]} position={[0, 0.006, 0]} userData={{ outline: false }}>
          <circleGeometry args={[h * 0.3, 32]} />
          <meshBasicMaterial color="#3a2030" transparent opacity={0.22} depthWrite={false} />
        </mesh>
      ) : null}
      <group rotation={[0, yaw, 0]}>
        <group position={[0, hop, 0]} rotation={[-pitch, 0, tilt]} scale={[1 / Math.sqrt(squash), squash, 1]}>
        <mesh position={[0, 340 * k, 0]} rotation={[lean, 0, 0]} scale={[flip ? -1 : 1, 1, 1]}>
          <planeGeometry args={[660 * k, 720 * k]} />
          {lit ? (
            <meshLambertMaterial map={tex} alphaTest={0.5} side={THREE.DoubleSide} userData={{ cutout: true }} />
          ) : (
            <meshBasicMaterial map={tex} alphaTest={0.5} toneMapped={false} side={THREE.DoubleSide} userData={{ cutout: true }} />
          )}
        </mesh>
        </group>
      </group>
    </group>
  );
};

// ------------------------------------------------------------------ cast (the drawn rig's own definitions)
export const C2 = {
  leader: { hair: "side", hairColor: "#4c3326", facial: "walrus", outfit: { type: "suit", color: "#37353b", accent: "#8f8b82", db: true } },
  emir: { hair: "none", hat: "ghutra", facial: "moustache", hairColor: "#2a2018", outfit: { type: "robe", color: "#3a2c28", accent: "#d9b24a", plain: true } },
};

export const GulfCut: React.FC<{ shot?: "map" | "office" }> = ({ shot = "map" }) => {
  const fonts = useFonts();
  const f = useCurrentFrame();
  const sprites = React.useMemo(
    () => ({
      "leader.angry.point": charSVG(C2.leader, "angry", "point"),
      "leader.sleepy.idle": charSVG(C2.leader, "sleepy", "idle"),
      "emir.angry.hips": charSVG(C2.emir, "angry", "hips"),
    }),
    [],
  );
  const ok = useSprites(sprites);
  if (!fonts || !ok) return <AbsoluteFill style={{ background: "#1a1220" }} />;
  const t = 1.2 + f / 30;
  const m = moodOf("day");
  if (shot === "office") {
    const cam = aim([0, 1.25, 4.3], [0, 1.2, 0], 30, 0.5);
    return (
      <AbsoluteFill style={{ background: "#1a1220" }}>
        <View mood={m} cam={cam} t={t} focus={[0, 1.2, -0.5]} blur={0.8} sky={false} exposure={-0.9} width={1920} height={1080}>
          <M g={boxG(12, 0.1, 8)} c="#b98a5a" tex="planks" p={[0, -0.05, 0]} />
          <M g={boxG(12, 5, 0.2)} c="#efdcae" p={[0, 2.5, -1.6]} />
          <mesh position={[0, 1.95, -1.48]} userData={{ outline: false }}>
            <planeGeometry args={[3.6, 2.4]} />
            <meshBasicMaterial map={flagTex()} toneMapped={false} />
          </mesh>
          <Cutout sprite="leader.sleepy.idle" p={[0, 0.12, -0.7]} h={2.3} cam={cam.pos} shadow={false} />
          <Desk p={[0, 0, 0.1]} s={1.1} />
          <Phone p={[0.7, 0.86, 0.2]} yaw={-0.3} s={1.2} />
        </View>
      </AbsoluteFill>
    );
  }
  const cam = aim([1.0, 1.9, 4.6], [0.9, 0.75, 0], 32, 0.5);
  const lp = world(42.6, 30.6, 0.05), ep = world(49.3, 28.0, 0.0);
  return (
    <AbsoluteFill style={{ background: "#1a1220" }}>
      <View mood={m} cam={cam} t={t} focus={[lp[0], 0.9, lp[2]]} blur={0.9} sky={false} exposure={-1.0} width={1920} height={1080}>
        <M g={boxG(60, 0.1, 60)} c="#e8b872" p={[0, -0.06, 0]} />
        <mesh rotation={[-Math.PI / 2, 0, 0]} receiveShadow userData={{ outline: false }}>
          <planeGeometry args={[MW, 7.68]} />
          <meshBasicMaterial map={mapTexture()} toneMapped={false} />
        </mesh>
        <M g={slab("iraq", 0.05)} c="#ea5f5b" />
        <M g={slab("kuwait", 0.07)} c="#9fd67c" />
        <Text text="IRAQ" p={world(43.6, 33.6, 0.07)} w={2.2} flat fill="#6a4a4c" />
        <Text text="KUWAIT" p={world(47.7, 29.4, 0.62)} w={0.9} fill="#ffffff" stroke="#1b1a2a" />
        <Flag p={world(44.4, 33.3, 0.05)} t={t} />
        <Cutout sprite="leader.angry.point" p={lp} h={1.5} cam={cam.pos} />
        <Cutout sprite="emir.angry.hips" p={ep} h={1.5} cam={cam.pos} flip />
      </View>
    </AbsoluteFill>
  );
};
```

### `template/src/gulf/Dark.tsx`
*201 lines · 11,610 bytes*

```tsx
// Dark, cinematic look-dev: low-key light, warm practicals against cold moonlight, light shafts, heavy vignette and
// 2.39:1 bars. The drawn cut-out characters use a lit material here, so lamps and shadow fall across them.
import React from "react";
import { AbsoluteFill, useCurrentFrame } from "remotion";
import * as THREE from "three";
import { useFonts } from "../inkbeat/core/frame";
import { M, boxG, canvasTex, coreMat, cylG, sphG } from "../inkbeat/core/kit";
import { mk } from "../inkbeat/core/moods";
import type { MoodPreset } from "../inkbeat/core/moods";
import { aim } from "../inkbeat/core/rig";
import { View } from "../inkbeat/core/View";
import type { V3 } from "../inkbeat/types";
import { C2, Cutout, useSprites } from "./Cutout";
import { Flag, MW, Text, flagTex, mapTexture, slab, world } from "./Look";
import { Desk, Phone, Tank } from "./props";
import { charSVG } from "./rig2d.gen";

// ------------------------------------------------------------------ moods
const dark = (m: MoodPreset, vig: number): MoodPreset => ({
  ...m,
  post: {
    ...m.post,
    vignette: { amount: vig, softness: 0.62, color: "#05040a" },
    grade: { ...m.post.grade, lift: "#0e0a12" },
    bloom: { ...m.post.bloom, threshold: 0.95, strength: 0.85, radiusPx: 60 },
  },
});
/** a study at night: one warm desk lamp against blue moonlight from a window */
export const NOIR = dark(
  mk({
    note: "night study, lamp vs moon", hemi: ["#2c3668", "#0a0810", 0.2], key: ["#8fa6ff", 1.0, [0.75, 0.55, 0.25]], rim: ["#7f96ff", 1.6, [0.6, 0.5, -0.7]],
    fill: ["#ff9a4a", 0.18, [-0.8, 0.2, 0.5]], prac: ["#ffb050", 8, "#ffe0a0"], fog: ["#0b0a16", 0.035],
    sky: { top: "#05040a", mid: "#0a0a18", bottom: "#101028", cloudColor: "#0a0a18", cloudLit: "#20204a", clouds: 0, stars: 0, rays: 0, horizon: 0.16, brush: 0.05, sun: { dir: [-0.6, 0.12, -1], color: "#ffd9a0", size: 7 }, sunOn: 0, moon: { dir: [-0.4, 0.45, -1], color: "#e6eaff", size: 4 }, moonOn: 0 },
    toon: { shadowTint: [0.7, 0.74, 1.15], hiTint: [1.1, 1.0, 0.86], rimColor: "#9fb2ff" },
    grade: { exposure: 0.95, contrast: 1.3, saturation: 1.02, shadowTint: "#141c50", highlightTint: "#ffd09a", gain: "#fff2e2" }, bloomTint: "#ffb868", ink: "#07060c",
    camFill: ["#8090c0", 0.06], cast: { rim: ["#8fa6ff", 1.6], fill: ["#ffb070", 0.4] },
  }),
  0.62,
);
/** a war room: one hard warm light over the table, everything else falls to black, a red glow on the target */
export const WAR = dark(
  mk({
    note: "war room, one overhead light", hemi: ["#2a3350", "#0a0810", 0.22], key: ["#ffc888", 0.9, [0.15, 0.95, 0.25]], rim: ["#5f7bff", 1.3, [-0.6, 0.35, -0.75]],
    fill: ["#40508a", 0.15, [-0.8, 0.3, 0.4]], prac: ["#ffb050", 8, "#ffe0a0"], fog: ["#07060d", 0.055],
    sky: { top: "#05040a", mid: "#07060d", bottom: "#0a0812", cloudColor: "#07060d", cloudLit: "#141428", clouds: 0, stars: 0, rays: 0, horizon: 0.16, brush: 0.05, sun: { dir: [-0.6, 0.12, -1], color: "#ffd9a0", size: 7 }, sunOn: 0, moon: { dir: [-0.4, 0.45, -1], color: "#e6eaff", size: 4 }, moonOn: 0 },
    toon: { shadowTint: [0.72, 0.72, 1.1], hiTint: [1.1, 1.0, 0.86], rimColor: "#8aa0ff" },
    grade: { exposure: 0.9, contrast: 1.32, saturation: 1.0, shadowTint: "#101844", highlightTint: "#ffcf96", gain: "#fff0dc" }, bloomTint: "#ff9060", ink: "#07060c",
    camFill: ["#8090c0", 0.05], cast: { rim: ["#8fa6ff", 1.4], fill: ["#ffb070", 0.4] },
  }),
  0.7,
);

// ------------------------------------------------------------------ cinema dressing
/** 2.39:1 bars over a 16:9 frame */
export const Bars: React.FC = () => {
  const h = (1080 - 1920 / 2.39) / 2;
  return (
    <>
      <div style={{ position: "absolute", left: 0, right: 0, top: 0, height: h, background: "#000" }} />
      <div style={{ position: "absolute", left: 0, right: 0, bottom: 0, height: h, background: "#000" }} />
    </>
  );
};
const shaftMats = new Map<string, THREE.MeshBasicMaterial>();
const shaftMat = (c: string, op: number) => {
  const k = c + op;
  let m = shaftMats.get(k);
  if (!m) {
    // soft edges: the beam fades to nothing at both sides and toward its far end
    const map = canvasTex("shaft", 64, 256, (g, w, h) => {
      const im = g.createImageData(w, h);
      for (let y = 0; y < h; y++) for (let x = 0; x < w; x++) {
        const a = Math.pow(Math.sin((Math.PI * (x + 0.5)) / w), 2) * Math.pow(1 - y / h, 0.7);
        const i = (y * w + x) * 4;
        im.data[i] = im.data[i + 1] = im.data[i + 2] = 255;
        im.data[i + 3] = Math.round(255 * a);
      }
      g.putImageData(im, 0, 0);
    });
    m = new THREE.MeshBasicMaterial({ color: c, map, transparent: true, opacity: op, blending: THREE.AdditiveBlending, depthWrite: false, side: THREE.DoubleSide, toneMapped: false });
    shaftMats.set(k, m);
  }
  return m;
};
/** soft slabs of light falling from `from` toward `to` (additive sheets, a little apart, so the beam has body) */
export const Shafts: React.FC<{ from: V3; to: V3; w: number; color?: string; op?: number; n?: number }> = ({ from, to, w, color = "#7f9cff", op = 0.05, n = 5 }) => {
  const d = new THREE.Vector3(to[0] - from[0], to[1] - from[1], to[2] - from[2]);
  const len = d.length();
  const mid: V3 = [(from[0] + to[0]) / 2, (from[1] + to[1]) / 2, (from[2] + to[2]) / 2];
  const q = new THREE.Quaternion().setFromUnitVectors(new THREE.Vector3(0, 1, 0), d.clone().normalize());
  return (
    <group position={mid} quaternion={q}>
      {Array.from({ length: n }, (_, i) => (
        <mesh key={i} position={[0, 0, (i - (n - 1) / 2) * 0.14]} material={shaftMat(color, op)} userData={{ outline: false }}>
          <planeGeometry args={[w * (1 - i * 0.05), len]} />
        </mesh>
      ))}
    </group>
  );
};
/** a banker's desk lamp with a glowing bulb (sits on a surface) */
export const DeskLamp: React.FC<{ p: V3; yaw?: number; power?: number }> = ({ p, yaw = 0, power = 9 }) => (
  <group position={p} rotation={[0, yaw, 0]}>
    <M g={cylG(0.11, 0.13, 0.03, 20)} c="#8a6a2a" p={[0, 0.015, 0]} />
    <M g={cylG(0.014, 0.014, 0.36, 10)} c="#8a6a2a" p={[0, 0.2, 0]} />
    <M g={cylG(0.07, 0.17, 0.13, 20, true)} c="#0f3326" p={[0.05, 0.41, 0]} r={[0, 0, -0.25]} side={THREE.DoubleSide} />
    <mesh geometry={sphG(0.05, 14)} material={coreMat("#ffd38a", 1.9)} position={[0.05, 0.37, 0]} userData={{ outline: false }} />
    <pointLight position={[0.08, 0.34, 0.05]} color="#ffa64a" intensity={power} distance={5.5} decay={2} />
  </group>
);
/** a night window: a glowing pane with a cross frame, set into a wall facing +z */
export const Window: React.FC<{ p: V3; w?: number; h?: number }> = ({ p, w = 1.2, h = 1.7 }) => (
  <group position={p}>
    <mesh material={coreMat("#6f8cff", 1.25)} userData={{ outline: false }}>
      <planeGeometry args={[w, h]} />
    </mesh>
    <M g={boxG(w + 0.16, 0.08, 0.08)} c="#2a2430" p={[0, h / 2 + 0.04, 0.02]} />
    <M g={boxG(w + 0.16, 0.08, 0.08)} c="#2a2430" p={[0, -h / 2 - 0.04, 0.02]} />
    <M g={boxG(0.08, h, 0.08)} c="#2a2430" p={[-w / 2 - 0.04, 0, 0.02]} />
    <M g={boxG(0.08, h, 0.08)} c="#2a2430" p={[w / 2 + 0.04, 0, 0.02]} />
    <M g={boxG(0.05, h, 0.05)} c="#2a2430" p={[0, 0, 0.02]} />
    <M g={boxG(w, 0.05, 0.05)} c="#2a2430" p={[0, 0.1, 0.02]} />
  </group>
);

export const GulfDark: React.FC<{ shot?: "office" | "map" }> = ({ shot = "office" }) => {
  const fonts = useFonts();
  const f = useCurrentFrame();
  const sprites = React.useMemo(
    () => ({
      "leader.suspicious.idle": charSVG(C2.leader, "suspicious", "idle"),
      "leader.angry.point": charSVG(C2.leader, "angry", "point"),
      "emir.angry.hips": charSVG(C2.emir, "angry", "hips"),
    }),
    [],
  );
  const ok = useSprites(sprites);
  if (!fonts || !ok) return <AbsoluteFill style={{ background: "#000" }} />;
  const t = 1.2 + f / 30;
  if (shot === "office") {
    // low lens looking slightly up at him: the desk is a dark bar across the foreground
    const cam = aim([-0.6, 0.95, 4.9], [0.05, 1.42, -0.6], 27, 0.5);
    return (
      <AbsoluteFill style={{ background: "#000" }}>
        <View mood={NOIR} cam={cam} t={t} focus={[0, 1.3, -0.7]} blur={1.6} sky={false} width={1920} height={1080}>
          <M g={boxG(12, 0.1, 8)} c="#6a4a34" tex="planks" p={[0, -0.05, 0]} />
          <M g={boxG(12, 5, 0.2)} c="#8a7a62" tex="plaster" p={[0, 2.5, -1.6]} />
          <M g={boxG(0.2, 5, 8)} c="#7a6c58" tex="plaster" p={[3.3, 2.5, 0]} />
          <mesh position={[-0.2, 2.0, -1.48]} receiveShadow userData={{ outline: false }}>
            <planeGeometry args={[3.4, 2.25]} />
            <meshLambertMaterial map={flagTex()} />
          </mesh>
          <group position={[3.18, 2.1, -0.35]} rotation={[0, -Math.PI / 2, 0]}>
            <Window p={[0, 0, 0]} />
          </group>
          <pointLight position={[2.6, 2.2, -0.35]} color="#6f8cff" intensity={5} distance={7} decay={2} />
          <Shafts from={[3.1, 2.4, -0.6]} to={[0.6, 0.0, -1.2]} w={1.5} op={0.16} n={3} />
          <Cutout sprite="leader.suspicious.idle" p={[0, 0.12, -0.7]} h={2.3} cam={cam.pos} shadow={false} lit />
          <Desk p={[0, 0, 0.1]} s={1.1} />
          <Phone p={[0.7, 0.86, 0.2]} yaw={-0.3} s={1.2} />
          <DeskLamp p={[-0.72, 0.86, 0.05]} yaw={0.4} power={7} />
        </View>
        <Bars />
      </AbsoluteFill>
    );
  }
  const cam = aim([0.2, 1.2, 4.7], [0.75, 0.7, 0], 30, 0.5);
  const lp = world(42.6, 30.6, 0.05), ep = world(50.6, 29.9, 0.0), kw = world(47.7, 29.3);
  return (
    <AbsoluteFill style={{ background: "#000" }}>
      <View mood={WAR} cam={cam} t={t} focus={[lp[0], 0.9, lp[2]]} blur={1.5} sky={false} width={1920} height={1080}>
        <M g={boxG(MW + 2.4, 0.3, 10)} c="#3a2a22" tex="wood" p={[0, -0.17, 0]} />
        <M g={boxG(40, 0.1, 40)} c="#14101a" p={[0, -1.2, 0]} />
        <mesh rotation={[-Math.PI / 2, 0, 0]} receiveShadow userData={{ outline: false }}>
          <planeGeometry args={[MW, 7.68]} />
          <meshLambertMaterial map={mapTexture()} />
        </mesh>
        <M g={slab("iraq", 0.05)} c="#ea5f5b" />
        <M g={slab("kuwait", 0.07)} c="#9fd67c" />
        <Text text="IRAQ" p={world(43.6, 33.6, 0.07)} w={2.2} flat fill="#4a2a2c" />
        <Flag p={world(44.4, 33.3, 0.05)} t={t} />
        {[0, 1, 2].map((i) => {
          const a = world(45.4 + i * 0.75, 31.4 - i * 0.6, 0.05);
          return <Tank key={i} p={a} yaw={Math.atan2(-(kw[2] - a[2]), kw[0] - a[0])} s={0.3} />;
        })}
        {/* the hanging lamp over the table and its pool of light */}
        <M g={cylG(0.012, 0.012, 3, 8)} c="#1a1620" p={[0.9, 4.1, -0.2]} />
        <M g={cylG(0.1, 0.42, 0.28, 24, true)} c="#2a2a30" p={[0.9, 2.55, -0.2]} side={THREE.DoubleSide} />
        <mesh geometry={sphG(0.09, 14)} material={coreMat("#ffd89a", 2.0)} position={[0.9, 2.45, -0.2]} userData={{ outline: false }} />
        <pointLight position={[0.9, 2.3, -0.2]} color="#ffb060" intensity={7} distance={7} decay={2} castShadow />
        <Shafts from={[0.9, 2.45, -0.2]} to={[0.9, 0.05, -0.2]} w={3.2} color="#ffb060" op={0.1} n={3} />
        <pointLight position={[kw[0], 0.35, kw[2] + 0.2]} color="#ff3020" intensity={0.6} distance={2.2} decay={2} />
        <pointLight position={[lp[0] + 0.9, 1.5, lp[2] + 1.6]} color="#ffc890" intensity={3.2} distance={4} decay={2} />
        <pointLight position={[ep[0] - 0.8, 1.5, ep[2] + 1.6]} color="#9fb4ff" intensity={2.4} distance={4} decay={2} />
        <Cutout sprite="leader.angry.point" p={lp} h={1.5} cam={cam.pos} lit />
        <Cutout sprite="emir.angry.hips" p={ep} h={1.5} cam={cam.pos} flip lit />
      </View>
      <Bars />
    </AbsoluteFill>
  );
};
```

### `template/src/gulf/DarkFilm.tsx`
*1,153 lines · 59,337 bytes*

```tsx
// Part 1 (first 16.1 s) in the dark look, with the drawn cut-out characters and film-style camera coverage.
//   A 0.00-5.45  war room: crane down over the map, low track with the tanks, insert on Kuwait, low hero on the leader
//   B 5.45-8.30  the assembly: a truck along the desk, then a low push as the stamp lands
//   C 8.30-16.1  USA and USSR: an arc with a rack focus, a low close-up each, a crane back to both
// Every set-up is a list of camera keys (position, aim, lens, roll); a little hand-held drift and impact shakes are
// added on top. Cut-outs act by swapping drawings with a squash pop on each swap, plus breathing and leaning.
import React from "react";
import { AbsoluteFill, Audio, staticFile, useCurrentFrame } from "remotion";
import * as THREE from "three";
import { useFonts } from "../inkbeat/core/frame";
import { M, boxG, canvasTex, coreMat, cylG, sphG } from "../inkbeat/core/kit";
import { View } from "../inkbeat/core/View";
import type { Cam } from "../inkbeat/core/View";
import type { V3 } from "../inkbeat/types";
import { C2, Cutout, Redraw, hashKey, useLiveSprites } from "./Cutout";
import { Bars, DeskLamp, NOIR, Shafts, WAR, Window } from "./Dark";
import { CUTS as CUTS2, Frame as MapFrame, GULF, MAP_START, WORLD, shotB, shotC, shotConquest, shotIran, shotOil, shotTitle, useSheets } from "./MapFilm";
import { Stamp, WallFlag, usaTex, ussrTex } from "./Film";
import { Flag, MW, flagTex, mapTexture, slab, world } from "./Look";
import { Desk, GroundArrow, Phone, Tank } from "./props";
import { charLive } from "./rig2d.gen";

export const FPS = 30;
export const DARK_FRAMES = Math.round(16.1 * FPS);
const CUTS = [0, 5.45, 8.3, 16.1];

const cl = (x: number) => Math.max(0, Math.min(1, x));
const ease = (x: number) => {
  const t = cl(x);
  return t * t * (3 - 2 * t);
};
const mix = (a: number, b: number, k: number) => a + (b - a) * k;
const mixV = (a: V3, b: V3, k: number): V3 => [mix(a[0], b[0], k), mix(a[1], b[1], k), mix(a[2], b[2], k)];

// ------------------------------------------------------------------ camera
type Key = { t: number; pos: V3; look: V3; fov: number; roll?: number };
/** a set-up is a run of keys; a new set-up is a cut. The camera eases between the keys of the set-up that is on. */
const camAt = (setups: Key[][], u: number): Cam => {
  let s = setups[0];
  for (const x of setups) if (u >= x[0].t) s = x;
  let i = 0;
  while (i < s.length - 2 && u >= s[i + 1].t) i++;
  const a = s[i], b = s[Math.min(i + 1, s.length - 1)];
  const k = b.t > a.t ? ease((u - a.t) / (b.t - a.t)) : 0;
  return { pos: mixV(a.pos, b.pos, k), look: mixV(a.look, b.look, k), fov: mix(a.fov, b.fov, k), roll: mix(a.roll ?? 0, b.roll ?? 0, k) };
};
/** hand-held drift (slow, under 2 Hz) plus decaying impact shakes at the given times */
const handheld = (c: Cam, t: number, amp: number, hits: [number, number][] = [], u = 0): Cam => {
  const d = Math.hypot(c.pos[0] - c.look[0], c.pos[1] - c.look[1], c.pos[2] - c.look[2]);
  const n = (a: number, b: number, p: number) => Math.sin(t * a + p) * 0.6 + Math.sin(t * b + p * 1.7) * 0.4;
  let sx = 0, sy = 0;
  for (const [at, mag] of hits) {
    const dt = u - at;
    if (dt >= 0 && dt < 0.45) {
      const e = Math.exp(-11 * dt) * mag;
      sx += e * Math.sin(dt * 62);
      sy += e * Math.cos(dt * 51);
    }
  }
  return {
    ...c,
    pos: [c.pos[0] + n(1.1, 2.3, 0) * amp * d, c.pos[1] + n(0.9, 2.7, 2) * amp * d * 0.7, c.pos[2] + n(1.3, 1.9, 4) * amp * d * 0.5],
    look: [c.look[0] + n(1.4, 2.9, 1) * amp * d * 1.4 + sx * d, c.look[1] + n(1.2, 3.1, 3) * amp * d * 1.1 + sy * d, c.look[2]],
    roll: (c.roll ?? 0) + n(0.7, 1.6, 5) * amp * 28 + sx * 40,
  };
};
// ------------------------------------------------------------------ acting
// A performance is a list of beats. Between beats the rig draws the true in-between for every frame: the arm swings
// round the shoulder, fingers re-shape, brows slide. Each move has an anticipation (a small dip the other way), a
// springy overshoot and a settle; the body squashes and stretches with it, the head drags behind, the eyes blink on
// the change of expression. On top: breathing, blinks, hand sway, shouting mouths, finger wags and hops.
type Beat = { t: number; pose: string; expr: string; dur?: number; yaw?: number; pitch?: number; lean?: number; talk?: boolean; wag?: number; hop?: number; nod?: boolean; stomp?: number; head?: number };
type Reg = Record<string, string>;
const ANT = 0.2; // share of a move spent on the anticipation
const perform = (reg: Reg, who: string, beats: Beat[], u: number, t: number, seed: number, hits: number[] = []) => {
  let i = 0;
  while (i < beats.length - 1 && u >= beats[i + 1].t) i++;
  const cur = beats[i], prev = beats[Math.max(0, i - 1)];
  const moving = i > 0;
  const tau = Math.max(0, u - cur.t);
  const x = moving ? tau / (cur.dur ?? 0.75) : 9;
  // the other arm follows a few frames behind, so the two never move as one
  const xl = moving ? Math.max(0, tau - 0.09) / (cur.dur ?? 0.75) : 9;
  const spring = (q: number) => {
    const w = Math.max(0, (q - ANT) / (1 - ANT));
    return q < ANT ? -0.07 * Math.sin((Math.PI * q) / ANT) : 1 - Math.exp(-4.2 * w) * Math.cos(5.4 * w);
  };
  // a flinch when something slams down nearby: duck, then spring back
  let flinch = 0;
  for (const h of hits) {
    const dt = u - h - seed * 0.012;
    if (dt >= 0 && dt < 0.7) flinch += Math.exp(-7 * dt) * Math.cos(15 * dt);
  }
  // stomping: two small jumps a second, landing with a squash
  const st = cur.stomp ? ease((tau - 0.5) / 0.3) * cur.stomp : 0;
  const stPh = (tau * 1.9 + seed * 0.3) % 1;
  const stUp = st * Math.max(0, Math.sin(Math.PI * Math.min(1, stPh / 0.55)));
  const stLand = st * (stPh > 0.55 ? Math.exp(-9 * (stPh - 0.55)) : 0);
  const y = Math.max(0, (x - ANT) / (1 - ANT));
  // spring: 0 -> overshoot -> 1, after a small pull the other way
  const k = spring(x);
  const ring = Math.exp(-4 * y); // how much of the move is still ringing
  const ke = cl(x / 0.5);
  const kk = ease(x / 0.8);
  // blinks: a natural one every few seconds, and one that hides the change of eyes
  const period = 2.6 + seed * 0.37, ph = (t + seed * 1.3) % period;
  const nat = ph < 0.16 ? Math.abs(ph - 0.08) / 0.08 : 1;
  const chg = moving && prev.expr !== cur.expr && x < 0.5 ? cl(Math.abs(x - 0.25) / 0.2) : 1;
  // shouting: syllables from two beating sines, so the mouth never loops evenly
  const syl = cur.talk ? Math.abs(Math.sin(tau * 9.5 + seed * 2)) * (0.55 + 0.45 * Math.sin(tau * 3.1 + seed)) : 0;
  const shout = syl > 0.3;
  const wagK = cur.wag ? ease((tau - 0.35) / 0.3) * cur.wag : 0;
  const wag = wagK * Math.sin(tau * Math.PI * 2 * 1.7);
  const up = (pose: string) => (pose === "point" || pose === "cheer" || pose === "hold" ? 1 : 0);
  const sway = [
    2.5 * Math.sin(t * 1.7 + seed) + (cur.pose === "cheer" ? -wag : 0),
    2 * Math.sin(t * 2.1 + seed * 2) + Math.abs(wag) * 0.35 * (cur.pose === "cheer" ? 1 : 0),
    2.5 * Math.sin(t * 1.5 + seed * 3) + wag * up(cur.pose),
    2 * Math.sin(t * 1.9 + seed * 4) + Math.abs(wag) * 0.35 * up(cur.pose),
  ];
  const nod = cur.nod ? Math.max(0, Math.sin((tau - 0.5) * Math.PI * 2 * 1.4)) * cl(1.9 - tau) * cl((tau - 0.5) * 4) : 0;
  const hopK = cur.hop ? cur.hop * Math.abs(Math.sin(Math.max(0, tau - 0.12) * Math.PI * 2.4)) * Math.exp(-1.1 * tau) * cl((tau - 0.12) * 20) : 0;
  const svg = charLive(CAST[who], {
    a: { pose: prev.pose, expr: prev.expr },
    b: moving ? { pose: cur.pose, expr: cur.expr } : undefined,
    k,
    kL: spring(xl),
    ke,
    blink: Math.min(nat, chg),
    mouth: shout ? "shout" : undefined,
    mouthOpen: shout ? 0.35 + 0.65 * syl : cur.expr === "happy" ? 0.8 + 0.2 * Math.sin(tau * 9) : 1,
    yaw: mix(prev.yaw ?? 0, cur.yaw ?? 0, moving ? kk : 1) + 0.04 * Math.sin(t * 0.8 + seed),
    pitch: mix(prev.pitch ?? 0, cur.pitch ?? 0, moving ? kk : 1) + nod * 0.9 + (x < ANT ? 0.5 * Math.sin((Math.PI * x) / ANT) : 0),
    tilt: 1.6 * Math.sin(t * 0.9 + seed * 2) + mix(prev.head ?? 0, cur.head ?? 0, moving ? kk : 1) + (moving ? -5 * ring * Math.sin(6 * y) : 0) + wag * 0.12 + syl * 2 * Math.sin(tau * 5) + flinch * 4,
    dy: (x < ANT ? 9 * Math.sin((Math.PI * x) / ANT) : moving ? -7 * ring * Math.sin(6 * y) : 0) + nod * 10 - syl * 3 + flinch * 12 + stLand * 60,
    sway,
  });
  const key = hashKey(who, svg);
  reg[key] = svg;
  return {
    sprite: key,
    squash: 1 + 0.012 * Math.sin(t * 2.2 + seed) + (x < ANT ? -0.07 * Math.sin((Math.PI * x) / ANT) : moving ? 0.07 * ring * Math.sin(7 * y) : 0) + syl * 0.012 - flinch * 0.09 - stLand * 0.9,
    tilt: mix(prev.lean ?? 0, cur.lean ?? 0, moving ? cl(k) : 1) + (moving ? 0.03 * ring * Math.sin(6 * y) : 0),
    hop: hopK + stUp,
  };
};

// ------------------------------------------------------------------ documentary type
const SERIF = 'Georgia, "Times New Roman", serif';
const TYPE = '"Courier New", Courier, monospace';
/** lower third: a thin rule that draws on, a serif title in tracked capitals, and a typewritten slug under it */
const LowerThird: React.FC<{ title: string; slug: string; u: number; at: number; out: number }> = ({ title, slug, u, at, out }) => {
  const a = u - at;
  if (a < 0 || u > out + 0.3) return null;
  const fade = 1 - ease((u - out) / 0.3);
  const typed = slug.slice(0, Math.floor(cl((a - 0.45) / 0.9) * slug.length));
  const cursor = a > 0.45 && Math.floor(a * 3) % 2 === 0 && typed.length < slug.length;
  return (
    <div style={{ position: "absolute", left: 120, bottom: 196, opacity: fade, textShadow: "0 3px 14px rgba(0,0,0,.85)" }}>
      <div style={{ height: 3, width: 620 * ease(a / 0.45), background: "#d9b25a", marginBottom: 16 }} />
      <div style={{ font: `700 50px ${SERIF}`, letterSpacing: "0.16em", color: "#f3ecdc", textTransform: "uppercase", opacity: ease((a - 0.15) / 0.4), transform: `translateY(${(1 - ease((a - 0.15) / 0.4)) * 14}px)` }}>{title}</div>
      <div style={{ font: `700 32px ${TYPE}`, letterSpacing: "0.1em", color: "#d9b25a", marginTop: 10, height: 34 }}>
        {typed}
        {cursor ? "\u2588" : ""}
      </div>
    </div>
  );
};
/** a small archive slug in the corner (reel and date), as on documentary footage */
const Slug: React.FC<{ text: string }> = ({ text }) => (
  <div style={{ position: "absolute", right: 120, top: 164, font: `700 25px ${TYPE}`, letterSpacing: "0.14em", color: "rgba(243,236,220,.7)", textShadow: "0 2px 10px rgba(0,0,0,.9)" }}>{text}</div>
);
/** a country name printed on the map in tracked serif capitals */
const MapName: React.FC<{ text: string; p: V3; w: number; color?: string }> = ({ text, p, w, color = "#4a2a2c" }) => (
  <mesh position={p} rotation={[-Math.PI / 2, 0, 0]} userData={{ outline: false }}>
    <planeGeometry args={[w, w / 4]} />
    <meshBasicMaterial
      map={canvasTex(`mapname${text}${color}`, 1024, 256, (g, cw, ch) => {
        (g as unknown as { letterSpacing: string }).letterSpacing = "34px";
        g.font = `700 150px ${SERIF}`;
        g.textAlign = "center";
        g.textBaseline = "middle";
        g.fillStyle = color;
        g.fillText(text, cw / 2 + 17, ch / 2);
      })}
      transparent
      alphaTest={0.4}
      toneMapped={false}
    />
  </mesh>
);

// ------------------------------------------------------------------ cast and their drawings
const CAST = {
  ...C2,
  usa: { hair: "side", hairColor: "#b9b3ad", outfit: { type: "suit", color: "#243a66", accent: "#c8322c" } },
  ussr: { hair: "sides", hairColor: "#8a8a90", outfit: { type: "suit", color: "#4a4650", accent: "#a82020" } },
  d1: { hair: "short", hairColor: "#6a4a2a", outfit: { type: "suit", color: "#3b3540", accent: "#6ec1ff" } },
  d2: { hair: "sides", hairColor: "#d8d2c8", glasses: true, outfit: { type: "suit", color: "#2f5a4a", accent: "#c8322c" } },
  d3: { hair: "side", hairColor: "#4a3222", facial: "moustache", outfit: { type: "suit", color: "#2f4466", accent: "#f2c23a" } },
} as Record<string, Record<string, unknown>>;
// ------------------------------------------------------------------ A: the war room
const LP = world(42.2, 31.0, 0.05), KW = world(47.7, 29.3);
const MAP_CAM: Key[][] = [
  // crane: almost straight down on the table, sinking and levelling out
  [
    { t: 0, pos: [0.7, 7.2, 1.3], look: [0.7, 0, 0.25], fov: 32, roll: 16 },
    { t: 1.7, pos: [0.5, 3.9, 3.0], look: [0.6, 0, 0.1], fov: 32, roll: 0 },
  ],
  // down on the table: the column drives toward the lens, the leader a soft shape behind it
  [
    { t: 1.7, pos: [1.75, 0.2, 1.55], look: [0.75, 0.2, 0.25], fov: 40, roll: -3 },
    { t: 3.55, pos: [2.25, 0.3, 1.95], look: [1.2, 0.22, 0.6], fov: 36, roll: 2 },
  ],
  // insert: Kuwait as it is taken
  [
    { t: 3.55, pos: [2.75, 1.05, 2.5], look: [KW[0], 0.25, KW[2]], fov: 30, roll: 5 },
    { t: 4.6, pos: [2.6, 0.9, 2.45], look: [KW[0] + 0.05, 0.5, KW[2] - 0.1], fov: 29, roll: 2 },
  ],
  // low hero: arcing across the leader from below
  [
    { t: 4.6, pos: [0.15, 0.22, 1.7], look: [LP[0], 1.0, LP[2]], fov: 30, roll: -8 },
    { t: 5.45, pos: [-0.75, 0.28, 1.95], look: [LP[0], 1.05, LP[2]], fov: 28, roll: -3 },
  ],
];
const LEADER_A: Beat[] = [
  { t: -1, pose: "hips", expr: "angry", yaw: 0.2 },
  { t: 0.6, pose: "point", expr: "angry", yaw: 0.75, lean: -0.07, wag: 9, stomp: 0.03, head: 4 },
  { t: 3.85, pose: "cheer", expr: "happy", yaw: 0.15, hop: 0.16, wag: 12, dur: 0.6, stomp: 0.05 },
];
const ShotMap = (u: number, t: number, reg: Reg) => {
  const A = perform(reg, "leader", LEADER_A, u, t, 1, [4.02]);
  const cam = handheld(camAt(MAP_CAM, u), t, u < 1.7 ? 0.002 : 0.006, [[4.02, 0.012]], u);
  const roll = ease((u - 0.6) / 3.0);
  const taken = u > 3.9;
  const red = taken ? 0.5 + 0.8 * ease((u - 3.9) / 0.5) : 0.3;
  const tanks = [0, 1, 2].map((i) => {
    const a = world(44.6 + i * 0.85, 31.9 - i * 0.7), b = world(46.1 + i * 0.85, 30.6 - i * 0.7);
    return { a, b, p: mixV(a, b, roll) };
  });
  const lead = tanks[2].p;
  const focus: V3 = u < 1.7 ? [0.6, 0, 0.1] : u < 3.55 ? [lead[0], 0.15, lead[2]] : u < 4.6 ? [KW[0], 0.4, KW[2]] : [LP[0], 1.0, LP[2]];
  return {
    cam,
    mood: WAR,
    focus,
    blur: u < 1.7 ? 0.6 : u < 3.55 ? 2.6 : 1.8,
    scene: (
      <>
        <M g={boxG(MW + 2.4, 0.3, 10)} c="#3a2a22" tex="wood" p={[0, -0.17, 0]} />
        <M g={boxG(40, 0.1, 40)} c="#14101a" p={[0, -1.2, 0]} />
        <M g={boxG(40, 9, 0.3)} c="#4a3a2e" tex="plaster" p={[0, 3.3, -6.5]} />
        <M g={boxG(0.3, 9, 40)} c="#3a2e26" tex="plaster" p={[-7.5, 3.3, 0]} />
        <mesh rotation={[-Math.PI / 2, 0, 0]} receiveShadow userData={{ outline: false }}>
          <planeGeometry args={[MW, 7.68]} />
          <meshLambertMaterial map={mapTexture()} />
        </mesh>
        <M g={slab("iraq", 0.05)} c="#ea5f5b" />
        <M g={slab("kuwait", 0.07)} c={taken ? "#ea5f5b" : "#8fd060"} />
        <MapName text="IRAQ" p={world(45.0, 34.0, 0.07)} w={1.9} />
        <Flag p={world(44.4, 33.3, 0.05)} t={t} />
        {tanks.map((k, i) => {
          const rumble = roll > 0 && roll < 1 ? Math.abs(Math.sin(u * 9 + i)) * 0.006 : 0;
          return <Tank key={i} p={[k.p[0], 0.05 + (i === 2 ? 0.02 * ease((roll - 0.4) / 0.3) : 0) + rumble, k.p[2]]} yaw={Math.atan2(-(k.b[2] - k.a[2]), k.b[0] - k.a[0])} s={0.3} />;
        })}
        <GroundArrow a={[world(45.7, 32.7)[0], world(45.7, 32.7)[2]]} b={[world(47.9, 30.3)[0], world(47.9, 30.3)[2]]} y={0.06} w={0.12} color="#a8141a" grow={ease((u - 0.3) / 2.2)} />
        <Stamp text="ANNEXED" p={[KW[0] + 0.1, 0.62, KW[2] - 0.25]} w={1.0} k={(u - 4.0) / 0.3} yaw={0.55} />
        {/* the hanging lamp and its pool of light */}
        <M g={cylG(0.012, 0.012, 6, 8)} c="#1a1620" p={[0.9, 5.7, -0.2]} />
        <M g={cylG(0.1, 0.42, 0.28, 24, true)} c="#2a2a30" p={[0.9, 2.65, -0.2]} side={THREE.DoubleSide} />
        <mesh geometry={sphG(0.09, 14)} material={coreMat("#ffd89a", 2.0)} position={[0.9, 2.55, -0.2]} userData={{ outline: false }} />
        <pointLight position={[0.9, 2.3, -0.2]} color="#ffb060" intensity={7} distance={7} decay={2} castShadow />
        {u >= 1.7 ? <Shafts from={[0.9, 2.55, -0.2]} to={[0.9, 0.05, -0.2]} w={3.2} color="#ffb060" op={0.1} n={3} /> : null}
        <pointLight position={[KW[0], 0.4, KW[2] + 0.25]} color="#ff3020" intensity={red} distance={2.6} decay={2} />
        <pointLight position={[LP[0] + 0.9, 1.5, LP[2] + 1.6]} color="#ffc890" intensity={u >= 4.6 ? 8 : 3.2} distance={4} decay={2} />
        <Cutout sprite={A.sprite} p={LP} h={1.5} cam={cam.pos} lit squash={A.squash} tilt={A.tilt} hop={A.hop} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 01 // 1990" />
        <LowerThird title="Iraq invades Kuwait" slug="PERSIAN GULF  --  LATE 1990" u={u} at={0.25} out={3.4} />
      </>
    ),
  };
};

// ------------------------------------------------------------------ B: the assembly
const HALL_CAM: Key[][] = [
  // truck along the desk at lamp height
  [
    { t: 0, pos: [-3.0, 0.98, 1.9], look: [-0.9, 1.3, -0.6], fov: 36, roll: 4 },
    { t: 1.4, pos: [-1.0, 0.98, 2.5], look: [0.3, 1.3, -0.6], fov: 34, roll: 1 },
  ],
  // from the floor, pushing in as the stamp lands
  [
    { t: 1.4, pos: [0.25, 0.38, 4.5], look: [0, 1.0, -0.4], fov: 32, roll: -6 },
    { t: 2.85, pos: [0.1, 0.46, 3.5], look: [0, 1.05, -0.4], fov: 30, roll: -2 },
  ],
];
const HALL: { id: string; x: number; beats: Beat[] }[] = [
  { id: "d1", x: -1.5, beats: [
    { t: -1, pose: "idle", expr: "angry", yaw: 0.3 },
    { t: 0.05, pose: "point", expr: "angry", yaw: 0.45, talk: true, wag: 10, lean: -0.05, head: 5 },
    { t: 1.75, pose: "hips", expr: "shocked", yaw: 0.05, dur: 0.5 },
    { t: 2.3, pose: "hold", expr: "angry", yaw: 0.3, talk: true, wag: 8, dur: 0.6 },
  ] },
  { id: "d2", x: 0, beats: [
    { t: -1, pose: "hips", expr: "angry" },
    { t: 0.4, pose: "cheer", expr: "angry", talk: true, wag: 12, stomp: 0.04 },
    { t: 1.8, pose: "facepalm", expr: "weary", dur: 0.6, head: -6, pitch: 0.5 },
  ] },
  { id: "d3", x: 1.5, beats: [
    { t: -1, pose: "idle", expr: "angry", yaw: -0.35 },
    { t: 0.75, pose: "point", expr: "angry", yaw: -0.5, talk: true, wag: 10, lean: 0.05, head: -5 },
    { t: 1.75, pose: "idle", expr: "shocked", yaw: -0.1, dur: 0.5 },
    { t: 2.25, pose: "hips", expr: "angry", yaw: -0.3, talk: true, head: -4, dur: 0.6 },
  ] },
];
const ShotHall = (u: number, t: number, reg: Reg) => {
  const cam = handheld(camAt(HALL_CAM, u), t, 0.006, [[1.62, 0.014]], u);
  const acts = HALL.map((w, i) => perform(reg, w.id, w.beats, u, t + i, 2 + i, [1.62]));
  return {
    cam,
    mood: NOIR,
    focus: (u < 1.4 ? [mix(-1.5, 0, ease(u / 1.4)), 1.4, -0.6] : [0, 1.3, -0.6]) as V3,
    blur: 2.0,
    scene: (
      <>
        <M g={boxG(14, 0.1, 9)} c="#3a4458" tex="stone" p={[0, -0.05, 0]} />
        <M g={boxG(14, 6, 0.2)} c="#2c3f6e" tex="plaster" p={[0, 3, -2.4]} />
        {[-4.2, -2.1, 2.1, 4.2].map((x) => (
          <M key={x} g={cylG(0.22, 0.24, 6, 20)} c="#8f8a80" p={[x, 3, -2.0]} />
        ))}
        <mesh geometry={sphG(0.8, 28)} material={coreMat("#4f7fd0", 0.9)} position={[0, 3.2, -2.3]} scale={[1, 1, 0.1]} userData={{ outline: false }} />
        <pointLight position={[0, 3.2, -1.4]} color="#5f8fe0" intensity={9} distance={7} decay={2} />
        <Shafts from={[0, 5.2, -1.6]} to={[0, 0.4, -1.3]} w={4.6} color="#8fb0ff" op={0.07} n={3} />
        {HALL.map((w, i) => (
          <Cutout key={w.id} sprite={acts[i].sprite} p={[w.x, 0.05, -0.6]} h={2.0} cam={cam.pos} lit shadow={false} squash={acts[i].squash} tilt={acts[i].tilt} hop={acts[i].hop} />
        ))}
        <M g={boxG(5.2, 0.62, 0.7)} c="#3a2a22" tex="wood" p={[0, 0.31, 0.15]} />
        <M g={boxG(5.4, 0.08, 0.9)} c="#4a3426" tex="wood" p={[0, 0.66, 0.15]} />
        <DeskLamp p={[-2.2, 0.7, 0.2]} yaw={0.3} power={6} />
        <DeskLamp p={[2.2, 0.7, 0.2]} yaw={2.8} power={6} />
        <Stamp text="CONDEMNED" p={[0, 0.32, 0.52]} w={1.9} k={(u - 1.6) / 0.25} roll={-0.06} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 02 // NEW YORK" />
        <LowerThird title="The world responds" slug="UNITED NATIONS  --  SECURITY COUNCIL" u={u} at={0.1} out={1.3} />
      </>
    ),
  };
};

// ------------------------------------------------------------------ C: the rivals
const L: V3 = [-1.3, 0, 0], R: V3 = [1.3, 0, 0];
const HL: V3 = [L[0], 1.5, 0], HR: V3 = [R[0], 1.5, 0];
const RIV_CAM: Key[][] = [
  // an arc from behind the American's side round to the front
  [
    { t: 0, pos: [-3.7, 1.55, 3.4], look: [-0.3, 1.25, 0], fov: 32, roll: 5 },
    { t: 1.6, pos: [-1.9, 1.2, 5.0], look: [0, 1.2, 0], fov: 31, roll: 2 },
    { t: 3.2, pos: [0.5, 0.95, 5.5], look: [0.1, 1.2, 0], fov: 30, roll: 0 },
  ],
  // low close-up, creeping in
  [
    { t: 3.2, pos: [-0.35, 0.7, 2.7], look: HL, fov: 29, roll: -6 },
    { t: 5.3, pos: [-0.75, 0.82, 2.25], look: HL, fov: 27, roll: -3 },
  ],
  // the mirror of it, then the camera cranes up and back to hold both
  [
    { t: 5.3, pos: [0.35, 0.7, 2.7], look: HR, fov: 29, roll: 6 },
    { t: 6.9, pos: [0.75, 0.82, 2.25], look: HR, fov: 27, roll: 3 },
    { t: 7.8, pos: [0.2, 2.5, 6.4], look: [0, 1.1, 0], fov: 30, roll: 0 },
  ],
];
const USA: Beat[] = [
  { t: -1, pose: "hips", expr: "angry", yaw: 0.45 },
  { t: 0.5, pose: "point", expr: "angry", yaw: 0.6, talk: true, wag: 10, lean: -0.06, head: 5, stomp: 0.025 },
  { t: 2.3, pose: "hips", expr: "angry", yaw: 0.5, talk: true, dur: 0.45 },
  { t: 3.45, pose: "idle", expr: "smug", yaw: 0.1, nod: true, dur: 0.8, head: -7 },
  { t: 7.0, pose: "hold", expr: "smug", yaw: 0.5, dur: 0.7, wag: 5 },
];
const USSR: Beat[] = [
  { t: -1, pose: "idle", expr: "angry", yaw: 0.45 },
  { t: 1.4, pose: "point", expr: "angry", yaw: 0.6, talk: true, wag: 10, lean: -0.06, head: 5, stomp: 0.025 },
  { t: 2.9, pose: "hips", expr: "angry", yaw: 0.4, talk: true, dur: 0.5 },
  { t: 5.75, pose: "idle", expr: "smug", yaw: 0.1, nod: true, dur: 0.8, head: -7 },
  { t: 7.15, pose: "hold", expr: "smug", yaw: 0.5, dur: 0.7, wag: 5 },
];
const ShotRivals = (u: number, t: number, reg: Reg) => {
  const A = perform(reg, "usa", USA, u, t, 5), B = perform(reg, "ussr", USSR, u, t + 1, 6);
  const cam = handheld(camAt(RIV_CAM, u), t, 0.005);
  // rack focus in the arc: from the American to the Soviet as he answers
  const focus: V3 = u < 3.2 ? mixV(HL, HR, ease((u - 1.3) / 0.5)) : u < 5.3 ? HL : u < 6.9 ? HR : mixV(HR, [0, 1.3, 0], ease((u - 6.9) / 0.9));
  return {
    cam,
    mood: NOIR,
    focus,
    blur: u < 3.2 ? 3.0 : 2.0,
    scene: (
      <>
        <M g={boxG(14, 0.1, 9)} c="#4a3a30" tex="planks" p={[0, -0.05, 0]} />
        <M g={boxG(7, 6, 0.2)} c="#23407e" tex="plaster" p={[-3.5, 3, -1.8]} />
        <M g={boxG(7, 6, 0.2)} c="#8a2420" tex="plaster" p={[3.5, 3, -1.81]} />
        <M g={boxG(0.12, 6, 0.26)} c="#0c0a12" p={[0, 3, -1.75]} />
        <WallFlag tex={usaTex()} p={[-2.2, 2.9, -1.66]} roll={0.05} />
        <WallFlag tex={ussrTex()} p={[2.2, 2.9, -1.66]} roll={-0.05} />
        {/* one hard top light each, in their own colour temperature */}
        <pointLight position={[-1.6, 3.4, 1.2]} color="#9fb8ff" intensity={16} distance={7} decay={2} />
        <pointLight position={[1.6, 3.4, 1.2]} color="#ff9a70" intensity={16} distance={7} decay={2} />
        <Shafts from={[-1.5, 5, -0.7]} to={[-1.3, 0.1, -0.9]} w={2.2} color="#8fb0ff" op={0.09} n={3} />
        <Shafts from={[1.5, 5, -0.7]} to={[1.3, 0.1, -0.9]} w={2.2} color="#ff9a70" op={0.09} n={3} />
        <Cutout sprite={A.sprite} p={L} h={1.9} cam={cam.pos} lit squash={A.squash} tilt={A.tilt} hop={A.hop} />
        <Cutout sprite={B.sprite} p={R} h={1.9} cam={cam.pos} lit flip squash={B.squash} tilt={-B.tilt} hop={B.hop} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 03 // COLD WAR" />
        <LowerThird title="Old rivals agree" slug="WASHINGTON  +  MOSCOW" u={u} at={0.4} out={3.0} />
        <LowerThird title="United States" slug="CONDEMNS THE INVASION" u={u} at={3.45} out={5.05} />
        <LowerThird title="Soviet Union" slug="CONDEMNS IT TOO" u={u} at={5.55} out={6.8} />
      </>
    ),
  };
};

export const GulfDarkFilm: React.FC<{ audio?: boolean }> = ({ audio = true }) => {
  const fonts = useFonts();
  const f = useCurrentFrame();
  const s = f / FPS;
  const i = s < CUTS[1] ? 0 : s < CUTS[2] ? 1 : 2;
  const u = s - CUTS[i];
  const t = 1.2 + s;
  // this frame's drawings and scene (a pure function of the frame number)
  const { sh, reg } = React.useMemo(() => {
    const reg: Reg = {};
    const sh = i === 0 ? ShotMap(u, t, reg) : i === 1 ? ShotHall(u, t, reg) : ShotRivals(u, t, reg);
    return { sh, reg };
  }, [f]);
  const live = useLiveSprites(reg);
  if (!fonts) return <AbsoluteFill style={{ background: "#000" }} />;
  return (
    <AbsoluteFill style={{ background: "#000" }}>
      <View key={i} mood={sh.mood} cam={sh.cam} t={t} focus={sh.focus} blur={sh.blur} sky={false} width={1920} height={1080}>
        {sh.scene}
        <Redraw ver={live.ver} done={live.done} />
      </View>
      {sh.overlay}
      <Bars />
      {audio ? <Audio src={staticFile("vo82.mp3")} /> : null}
    </AbsoluteFill>
  );
};

// =====================================================================================================
// Part 2 (16.07 s - 35.7 s). Maps only where geography is the point; the rest is played by the characters.
//   E 16.07-20.37  "Over the next five months, Iraq faced diplomatic pressure,"    the study: envoys press, he will not look
//   F 20.37-22.57  "economic sanctions,"                                           satellite map: Iraq sealed in a ring
//   G 22.57-26.20  "and a major military buildup on its border ..."                satellite map: the Saudi border
//   H 26.20-35.70  "... at no point did Iraq or its leaders make any attempt to back down ..."   the study at night, alone
const PH: V3 = [0.75, 0.86, 0.2];
/** the leader's study at night: moonlit window, banker's lamp, flag in shadow, a phone that keeps ringing */
const Study: React.FC<{ u: number; ring: number }> = ({ u, ring }) => (
  <>
    <M g={boxG(12, 0.1, 8)} c="#6a4a34" tex="planks" p={[0, -0.05, 0]} />
    <M g={boxG(12, 5, 0.2)} c="#8a7a62" tex="plaster" p={[0, 2.5, -1.6]} />
    <M g={boxG(0.2, 5, 8)} c="#7a6c58" tex="plaster" p={[3.3, 2.5, 0]} />
    <M g={boxG(0.2, 5, 8)} c="#6a5c4c" tex="plaster" p={[-3.9, 2.5, 0]} />
    <mesh position={[-0.2, 2.0, -1.48]} receiveShadow userData={{ outline: false }}>
      <planeGeometry args={[3.4, 2.25]} />
      <meshLambertMaterial map={flagTex()} />
    </mesh>
    <group position={[3.18, 2.1, -0.35]} rotation={[0, -Math.PI / 2, 0]}>
      <Window p={[0, 0, 0]} />
    </group>
    <pointLight position={[2.6, 2.2, -0.35]} color="#6f8cff" intensity={5} distance={7} decay={2} />
    <Shafts from={[3.1, 2.4, -0.6]} to={[0.6, 0.0, -1.2]} w={1.5} op={0.16} n={3} />
    <Desk p={[0, 0, 0.1]} s={1.1} />
    {/* unanswered paperwork */}
    {[[-0.2, 0.12, 0.2], [0.12, 0.3, -0.25], [-0.42, 0.34, 0.5]].map(([x, z, r], i) => (
      <M key={i} g={boxG(0.3, 0.012, 0.4)} c="#efe6cf" p={[x, 0.868 + i * 0.013, z]} r={[0, r, 0]} />
    ))}
    <group position={PH} rotation={[0, -0.3, ring * 0.07 * Math.sin(u * 38)]}>
      <Phone p={[0, ring * 0.012 * Math.abs(Math.sin(u * 19)), 0]} s={1.2} />
    </group>
    <pointLight position={[PH[0], PH[1] + 0.35, PH[2] + 0.1]} color="#ff3524" intensity={ring * (1.2 + 1.2 * Math.sin(u * Math.PI * 4))} distance={2.4} decay={2} />
    <DeskLamp p={[-0.72, 0.86, 0.05]} yaw={0.4} power={7} />
  </>
);
const LP2: V3 = [0, 0.12, -0.7];
const HEAD2: V3 = [0, 1.75, -0.7];
const rings = (u: number, on: [number, number][]) => on.reduce((a, [s, e]) => Math.max(a, cl((u - s) * 8) * cl((e - u) * 8)), 0);

// E: diplomatic pressure -------------------------------------------------------------------------------
const PRESS_CAM: Key[][] = [
  // wide, drifting in: two envoys lean on the desk from either side
  [
    { t: 0, pos: [-0.9, 1.05, 5.6], look: [0, 1.3, -0.5], fov: 30, roll: 3 },
    { t: 2.25, pos: [-0.3, 1.0, 4.9], look: [0, 1.32, -0.5], fov: 29, roll: 1 },
  ],
  // past an envoy's shoulder, low, onto the man who will not look at them
  [
    { t: 2.25, pos: [1.5, 0.95, 2.6], look: [-0.1, 1.6, -0.7], fov: 30, roll: -6 },
    { t: 4.3, pos: [1.15, 1.0, 2.2], look: [-0.05, 1.65, -0.7], fov: 28, roll: -3 },
  ],
];
const PRESS_LEADER: Beat[] = [
  { t: -1, pose: "idle", expr: "bored", yaw: 0 },
  { t: 0.7, pose: "idle", expr: "bored", yaw: -0.7, head: -4, dur: 0.7 },
  { t: 1.6, pose: "hips", expr: "suspicious", yaw: 0.7, head: 4, dur: 0.7 },
  { t: 2.9, pose: "idle", expr: "smug", yaw: 0.25, head: -6, dur: 0.8 },
];
const ENVOY_L: Beat[] = [
  { t: -1, pose: "hold", expr: "angry", yaw: 0.5 },
  { t: 0.25, pose: "point", expr: "angry", yaw: 0.6, talk: true, wag: 10, lean: -0.08, head: 5 },
  { t: 2.0, pose: "spread", expr: "shocked", yaw: 0.5, dur: 0.6 },
  { t: 3.2, pose: "facepalm", expr: "weary", yaw: 0.2, pitch: 0.5, head: 6, dur: 0.7 },
];
const ENVOY_R: Beat[] = [
  { t: -1, pose: "hips", expr: "angry", yaw: 0.5 },
  { t: 0.9, pose: "hold", expr: "angry", yaw: 0.6, talk: true, wag: 9, lean: -0.07, head: 5 },
  { t: 2.6, pose: "point", expr: "angry", yaw: 0.6, talk: true, wag: 11, stomp: 0.03 },
];
const ShotPress = (u: number, t: number, reg: Reg) => {
  const cam = handheld(camAt(PRESS_CAM, u), t, 0.005);
  const A = perform(reg, "leader", PRESS_LEADER, u, t, 1);
  const B = perform(reg, "d1", ENVOY_L, u, t + 1, 3), C = perform(reg, "d3", ENVOY_R, u, t + 2, 4);
  return {
    cam,
    mood: NOIR,
    focus: u < 2.25 ? ([0, 1.4, -0.4] as V3) : HEAD2,
    blur: u < 2.25 ? 1.4 : 2.6,
    scene: (
      <>
        <Study u={u} ring={rings(u, [[0.4, 1.5], [2.4, 3.6]])} />
        <Cutout sprite={A.sprite} p={LP2} h={2.3} cam={cam.pos} shadow={false} lit squash={A.squash} tilt={A.tilt} />
        <Cutout sprite={B.sprite} p={[-1.85, 0, 0.55]} h={1.9} cam={cam.pos} lit squash={B.squash} tilt={B.tilt} hop={B.hop} />
        <Cutout sprite={C.sprite} p={[1.9, 0, 0.75]} h={1.9} cam={cam.pos} lit flip squash={C.squash} tilt={-C.tilt} hop={C.hop} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 04 // BAGHDAD" />
        <LowerThird title="Five months of pressure" slug="DIPLOMACY  --  AUG 1990 TO JAN 1991" u={u} at={0.2} out={3.9} />
      </>
    ),
  };
};

// H: no step back --------------------------------------------------------------------------------------
const DEFY_CAM: Key[][] = [
  // along the desk at phone height: the phone rings in the foreground, then focus pulls to him
  [
    { t: 0, pos: [2.75, 1.02, 2.1], look: [0.45, 1.42, -0.2], fov: 32, roll: 4 },
    { t: 3.2, pos: [2.1, 1.08, 2.7], look: [0.2, 1.5, -0.4], fov: 31, roll: 2 },
  ],
  // low and close: a slow shake of the head
  [
    { t: 3.2, pos: [-0.55, 0.9, 2.3], look: HEAD2, fov: 29, roll: -6 },
    { t: 6.4, pos: [-0.3, 0.98, 1.85], look: [0, 1.8, -0.7], fov: 27, roll: -3 },
  ],
  // the camera cranes up and away and leaves him alone in the lamp light
  [
    { t: 6.4, pos: [0.3, 1.5, 3.4], look: [0, 1.35, -0.5], fov: 30, roll: 2 },
    { t: 9.5, pos: [0.9, 3.5, 6.2], look: [0, 1.0, -0.4], fov: 30, roll: 0 },
  ],
];
const DEFY: Beat[] = [
  { t: -1, pose: "idle", expr: "bored", yaw: -0.3 },
  { t: 1.5, pose: "idle", expr: "suspicious", yaw: 0.75, head: 5, dur: 0.8 }, // a glance at the phone
  { t: 2.6, pose: "hips", expr: "bored", yaw: 0.1, dur: 0.7 },
  { t: 3.5, pose: "hips", expr: "smug", yaw: -0.6, head: -4, dur: 0.6 }, // the head shake
  { t: 4.15, pose: "hips", expr: "smug", yaw: 0.6, head: 4, dur: 0.6 },
  { t: 4.8, pose: "hips", expr: "smug", yaw: -0.5, head: -3, dur: 0.6 },
  { t: 5.45, pose: "idle", expr: "smug", yaw: 0, head: -6, dur: 0.7 },
  { t: 6.9, pose: "spread", expr: "angry", yaw: 0.2, talk: true, lean: 0.04, dur: 0.7 }, // waves it all away
  { t: 8.2, pose: "hips", expr: "smug", yaw: 0, head: -5, dur: 0.8 },
];
const ShotDefy = (u: number, t: number, reg: Reg) => {
  const cam = handheld(camAt(DEFY_CAM, u), t, 0.005);
  const A = perform(reg, "leader", DEFY, u, t, 1);
  const focus: V3 = u < 3.2 ? mixV([PH[0], PH[1] + 0.1, PH[2]], HEAD2, ease((u - 1.5) / 0.6)) : u < 6.4 ? HEAD2 : [0, 1.4, -0.6];
  return {
    cam,
    mood: NOIR,
    focus,
    blur: u < 3.2 ? 3.0 : u < 6.4 ? 2.4 : 1.2,
    scene: (
      <>
        <Study u={u} ring={rings(u, [[0.1, 1.3], [1.9, 3.1], [4.0, 5.2], [6.5, 7.2]])} />
        <Cutout sprite={A.sprite} p={LP2} h={2.3} cam={cam.pos} shadow={false} lit squash={A.squash} tilt={A.tilt} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 07 // BAGHDAD" />
        <LowerThird title="At no point" slug="DID IRAQ MOVE TO BACK DOWN" u={u} at={1.7} out={5.9} />
        <LowerThird title="No retreat" slug="KUWAIT STAYS OCCUPIED  --  JAN 1991" u={u} at={6.8} out={9.3} />
      </>
    ),
  };
};

export const PART2_FRAMES = Math.round(CUTS2[4] * FPS) - MAP_START;
export const GulfPart2: React.FC<{ audio?: boolean }> = ({ audio = true }) => {
  const fonts = useFonts();
  const sheets = useSheets([GULF, WORLD]);
  const f = useCurrentFrame();
  const s = CUTS2[0] + f / FPS;
  const i = s < CUTS2[1] ? 0 : s < CUTS2[2] ? 1 : s < CUTS2[3] ? 2 : 3;
  const u = s - CUTS2[i];
  const t = 1.2 + s;
  const { sh, reg } = React.useMemo(() => {
    const reg: Reg = {};
    const sh = i === 0 ? ShotPress(u, t, reg) : i === 3 ? ShotDefy(u, t, reg) : null;
    return { sh, reg };
  }, [f]);
  const live = useLiveSprites(reg);
  if (!fonts || !sheets) return <AbsoluteFill style={{ background: "#000" }} />;
  return (
    <AbsoluteFill style={{ background: "#000" }}>
      {sh ? (
        <>
          <View key={i} mood={sh.mood} cam={sh.cam} t={t} focus={sh.focus} blur={sh.blur} sky={false} width={1920} height={1080}>
            {sh.scene}
            <Redraw ver={live.ver} done={live.done} />
          </View>
          {sh.overlay}
        </>
      ) : (
        <MapFrame sh={i === 1 ? shotB(u, s) : shotC(u, s)} id={i} />
      )}
      <Bars />
      {audio ? <Audio src={staticFile("vo82.mp3")} startFrom={MAP_START} /> : null}
    </AbsoluteFill>
  );
};
// =====================================================================================================
// Part 3 (35.7 s - 54.9 s)
//   I 35.70-39.42  "which raises the obvious question: why not?"                     a bare stage, one light, a shrug
//   J 39.42-43.40  title: "Why didn't Iraq back down in the face of all of this?"    title card over dark terrain
//   K 43.40-48.20  "So in mid-1990, Iraq-Kuwait relations were terrible."            the war room: leader against emir
//   L 48.20-50.30  "Due to its previous war with Iran,"                              satellite map: the Iran border
//   M 50.30-54.90  "Iraq was heavily in debt, much of which was owed to Kuwait."     the study: bills pile up, the emir collects
const CUTS3 = [35.7, 39.42, 43.4, 48.2, 50.3, 54.9];
const CAST3 = { emirBill: { ...C2.emir, prop: "paper" } } as Record<string, Record<string, unknown>>;
Object.assign(CAST, CAST3);

/** a big glowing character standing in the scene (the question mark) */
const Glyph: React.FC<{ ch: string; p: V3; h: number; k: number; rot?: number; color?: string }> = ({ ch, p, h, k, rot = 0, color = "#f2c23a" }) =>
  k <= 0 ? null : (
    <mesh position={p} rotation={[0, 0, rot]} scale={Math.max(0.001, k)} userData={{ outline: false }}>
      <planeGeometry args={[h * 0.75, h]} />
      <meshBasicMaterial
        map={canvasTex(`glyph${ch}${color}`, 384, 512, (g, w, hh) => {
          g.font = `700 470px Georgia, "Times New Roman", serif`;
          g.textAlign = "center";
          g.textBaseline = "middle";
          g.lineWidth = 22;
          g.lineJoin = "round";
          g.strokeStyle = "#14080c";
          g.strokeText(ch, w / 2, hh / 2 + 16);
          g.fillStyle = color;
          g.fillText(ch, w / 2, hh / 2 + 16);
        })}
        transparent
        alphaTest={0.3}
        toneMapped={false}
      />
    </mesh>
  );
const pop = (x: number) => {
  const q = cl(x);
  return q <= 0 ? 0 : 1 - Math.exp(-6 * q) * Math.cos(9 * q);
};

// I: the obvious question ------------------------------------------------------------------------------
const Q_CAM: Key[][] = [
  [
    { t: 0, pos: [-1.6, 0.7, 5.4], look: [0.3, 1.3, 0], fov: 30, roll: 5 },
    { t: 2.5, pos: [-0.4, 0.75, 4.7], look: [0.35, 1.35, 0], fov: 29, roll: 2 },
  ],
  // "why not?": straight in on his face, tilted
  [
    { t: 2.5, pos: [0.45, 1.0, 3.0], look: [-0.25, 1.5, 0], fov: 28, roll: -7 },
    { t: 3.72, pos: [0.3, 1.05, 2.6], look: [-0.25, 1.52, 0], fov: 27, roll: -4 },
  ],
];
const Q_LEADER: Beat[] = [
  { t: -1, pose: "hips", expr: "smug", yaw: 0.2 },
  { t: 0.45, pose: "spread", expr: "smug", yaw: 0, head: -7, dur: 0.8 }, // the shrug
  { t: 2.3, pose: "idle", expr: "suspicious", yaw: 0.3, head: 6, dur: 0.6 },
];
const ShotQuestion = (u: number, t: number, reg: Reg) => {
  const cam = handheld(camAt(Q_CAM, u), t, 0.005);
  const A = perform(reg, "leader", Q_LEADER, u, t, 1);
  const qk = pop((u - 0.7) / 0.9);
  return {
    cam,
    mood: NOIR,
    focus: [-0.3, 1.4, 0] as V3,
    blur: u < 2.5 ? 1.6 : 2.6,
    scene: (
      <>
        <M g={boxG(16, 0.1, 12)} c="#3a2a30" tex="planks" p={[0, -0.05, 0]} />
        <M g={boxG(16, 7, 0.2)} c="#4a1c20" tex="plaster" p={[0, 3.5, -2.4]} />
        <pointLight position={[-0.2, 3.6, 1.4]} color="#ffd9a8" intensity={22} distance={8} decay={2} castShadow />
        <Shafts from={[-0.3, 5.2, -0.8]} to={[-0.3, 0.1, -1.0]} w={2.6} color="#ffcf96" op={0.1} n={3} />
        <pointLight position={[1.5, 1.8, -0.6]} color="#f2c23a" intensity={qk * 5} distance={4} decay={2} />
        <Glyph ch="?" p={[1.5, 1.55 + 0.06 * Math.sin(u * 2.2), -1.0]} h={2.3} k={qk} rot={-0.12 + 0.05 * Math.sin(u * 1.6)} />
        <Cutout sprite={A.sprite} p={[-0.3, 0, 0]} h={2.0} cam={cam.pos} lit squash={A.squash} tilt={A.tilt} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 07 // BAGHDAD" />
        <LowerThird title="The obvious question" slug="WHY NOT?" u={u} at={0.3} out={3.5} />
      </>
    ),
  };
};

// K: relations were terrible ---------------------------------------------------------------------------
const KL: V3 = world(42.2, 31.0, 0.05), KE: V3 = world(49.4, 28.4, 0.05);
const FEUD_CAM: Key[][] = [
  // low two-shot across the table, sliding sideways
  [
    { t: 0, pos: [-0.2, 0.42, 5.4], look: [0.95, 0.85, 0.6], fov: 32, roll: -4 },
    { t: 1.7, pos: [1.1, 0.46, 5.2], look: [0.95, 0.85, 0.6], fov: 31, roll: -1 },
  ],
  // past the emir onto the leader
  [
    { t: 1.7, pos: [1.5, 0.95, 2.7], look: [KL[0], 1.05, KL[2]], fov: 30, roll: 6 },
    { t: 3.2, pos: [1.2, 1.0, 2.3], look: [KL[0], 1.08, KL[2]], fov: 28, roll: 3 },
  ],
  // and the reverse onto the emir
  [
    { t: 3.2, pos: [0.3, 0.95, 3.2], look: [KE[0], 1.05, KE[2]], fov: 30, roll: -6 },
    { t: 4.8, pos: [0.6, 1.0, 2.9], look: [KE[0], 1.08, KE[2]], fov: 28, roll: -3 },
  ],
];
const FEUD_L: Beat[] = [
  { t: -1, pose: "hips", expr: "angry", yaw: 0.6 },
  { t: 0.35, pose: "point", expr: "angry", yaw: 0.7, talk: true, wag: 10, lean: -0.08, head: 5, stomp: 0.03 },
  { t: 2.4, pose: "hold", expr: "angry", yaw: 0.6, talk: true, wag: 9, dur: 0.6 },
  { t: 3.6, pose: "hips", expr: "angry", yaw: 0.6, dur: 0.5 },
];
const FEUD_E: Beat[] = [
  { t: -1, pose: "hips", expr: "angry", yaw: 0.6 },
  { t: 0.9, pose: "spread", expr: "shocked", yaw: 0.6, dur: 0.6 },
  { t: 1.9, pose: "point", expr: "angry", yaw: 0.7, talk: true, wag: 10, lean: -0.07, stomp: 0.03 },
  { t: 3.9, pose: "hold", expr: "angry", yaw: 0.6, talk: true, wag: 9, dur: 0.6 },
];
const ShotFeud = (u: number, t: number, reg: Reg) => {
  const cam = handheld(camAt(FEUD_CAM, u), t, 0.006);
  const A = perform(reg, "leader", FEUD_L, u, t, 1), B = perform(reg, "emir", FEUD_E, u, t + 1, 7);
  const kw = world(47.7, 29.3);
  const focus: V3 = u < 1.7 ? [0.8, 0.8, 0.6] : u < 3.2 ? [KL[0], 1.0, KL[2]] : [KE[0], 1.0, KE[2]];
  return {
    cam,
    mood: WAR,
    focus,
    blur: u < 1.7 ? 1.4 : 2.4,
    scene: (
      <>
        <M g={boxG(MW + 2.4, 0.3, 10)} c="#3a2a22" tex="wood" p={[0, -0.17, 0]} />
        <M g={boxG(40, 0.1, 40)} c="#14101a" p={[0, -1.2, 0]} />
        <M g={boxG(40, 9, 0.3)} c="#4a3a2e" tex="plaster" p={[0, 3.3, -6.5]} />
        <mesh rotation={[-Math.PI / 2, 0, 0]} receiveShadow userData={{ outline: false }}>
          <planeGeometry args={[MW, 7.68]} />
          <meshLambertMaterial map={mapTexture()} />
        </mesh>
        <M g={slab("iraq", 0.05)} c="#ea5f5b" />
        <M g={slab("kuwait", 0.07)} c="#8fd060" />
        <Flag p={world(44.4, 33.3, 0.05)} t={t} />
        <M g={cylG(0.012, 0.012, 6, 8)} c="#1a1620" p={[0.9, 5.7, 0.4]} />
        <M g={cylG(0.1, 0.42, 0.28, 24, true)} c="#2a2a30" p={[0.9, 2.65, 0.4]} side={THREE.DoubleSide} />
        <mesh geometry={sphG(0.09, 14)} material={coreMat("#ffd89a", 2.0)} position={[0.9, 2.55, 0.4]} userData={{ outline: false }} />
        <pointLight position={[0.9, 2.3, 0.4]} color="#ffb060" intensity={8} distance={7} decay={2} castShadow />
        <Shafts from={[0.9, 2.55, 0.4]} to={[0.9, 0.05, 0.4]} w={3.2} color="#ffb060" op={0.1} n={3} />
        <pointLight position={[kw[0], 0.4, kw[2] + 0.2]} color="#ff3020" intensity={0.5 + 0.5 * Math.sin(u * 5)} distance={2.6} decay={2} />
        <pointLight position={[KL[0] + 0.9, 1.5, KL[2] + 1.6]} color="#ffc890" intensity={4} distance={4} decay={2} />
        <pointLight position={[KE[0] - 0.6, 1.5, KE[2] + 1.6]} color="#9fb4ff" intensity={4} distance={4} decay={2} />
        <Cutout sprite={A.sprite} p={KL} h={1.5} cam={cam.pos} lit squash={A.squash} tilt={A.tilt} hop={A.hop} />
        <Cutout sprite={B.sprite} p={KE} h={1.5} cam={cam.pos} lit flip squash={B.squash} tilt={-B.tilt} hop={B.hop} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 09 // MID-1990" />
        <LowerThird title="Relations collapse" slug="IRAQ  vs  KUWAIT  --  MID-1990" u={u} at={0.2} out={4.4} />
      </>
    ),
  };
};

// M: heavily in debt -----------------------------------------------------------------------------------
const DEBT_CAM: Key[][] = [
  // looking down across the desk as the bills stack up
  [
    { t: 0, pos: [-2.5, 2.35, 3.7], look: [-0.1, 1.5, -0.3], fov: 32, roll: 5 },
    { t: 2.24, pos: [-2.0, 2.15, 3.2], look: [-0.05, 1.5, -0.35], fov: 30, roll: 2 },
  ],
  // wide and low: the creditor walks in
  [
    { t: 2.24, pos: [0.2, 0.95, 5.9], look: [0.75, 1.3, -0.3], fov: 30, roll: -3 },
    { t: 4.6, pos: [0.7, 1.0, 5.3], look: [0.8, 1.32, -0.3], fov: 29, roll: -1 },
  ],
];
const DEBT_L: Beat[] = [
  { t: -1, pose: "idle", expr: "weary", yaw: -0.4, pitch: 0.4 },
  { t: 0.7, pose: "facepalm", expr: "weary", yaw: -0.3, pitch: 0.6, head: -5, dur: 0.8 },
  { t: 2.5, pose: "spread", expr: "shocked", yaw: 0.7, dur: 0.6 },
  { t: 3.6, pose: "hips", expr: "angry", yaw: 0.6, head: 4, dur: 0.6 },
];
const DEBT_E: Beat[] = [
  { t: -1, pose: "hold", expr: "smug", yaw: 0.5 },
  { t: 2.9, pose: "hold", expr: "smug", yaw: 0.6, wag: 8, head: -5, dur: 0.5 },
];
const ShotDebt = (u: number, t: number, reg: Reg) => {
  const cam = handheld(camAt(DEBT_CAM, u), t, 0.005);
  const A = perform(reg, "leader", DEBT_L, u, t, 1), B = perform(reg, "emirBill", DEBT_E, u, t + 1, 7);
  const n = Math.floor(ease(u / 2.1) * 14);
  const walk = ease((u - 2.24) / 0.7);
  const ex = mix(3.9, 1.85, walk);
  const step = walk > 0 && walk < 1 ? 0.05 * Math.abs(Math.sin((u - 2.24) * Math.PI * 4.2)) : 0;
  return {
    cam,
    mood: NOIR,
    focus: u < 2.24 ? ([-0.4, 1.0, 0.3] as V3) : ([0.6, 1.4, -0.2] as V3),
    blur: u < 2.24 ? 2.2 : 1.3,
    scene: (
      <>
        <Study u={u} ring={0} />
        {/* the bills: each one drops onto the pile and settles */}
        {Array.from({ length: n }, (_, i) => {
          const born = (i / 14) * 2.1 * 0.9;
          const drop = Math.max(0, 1 - (u - born) / 0.18);
          return <M key={i} g={boxG(0.34, 0.026, 0.2)} c={i % 4 === 3 ? "#d8473c" : "#efe6cf"} p={[-0.38 + 0.02 * Math.sin(i * 2.4), 0.9 + i * 0.027 + drop * drop * 0.5, 0.42 + 0.02 * Math.cos(i * 1.7)]} r={[0, 0.25 * Math.sin(i * 1.3), 0]} />;
        })}
        <Cutout sprite={A.sprite} p={LP2} h={2.3} cam={cam.pos} shadow={false} lit squash={A.squash} tilt={A.tilt} />
        <pointLight position={[ex - 0.5, 1.9, 2.2]} color="#ffd2a0" intensity={u > 2.2 ? 9 : 0} distance={4.5} decay={2} />
        {u > 2.2 ? <Cutout sprite={B.sprite} p={[ex, 0, 0.7]} h={1.9} cam={cam.pos} lit flip squash={B.squash} tilt={-B.tilt} hop={B.hop + step} /> : null}
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 10 // THE DEBT" />
        <LowerThird title="Heavily in debt" slug="MUCH OF IT OWED TO KUWAIT" u={u} at={0.25} out={4.3} />
      </>
    ),
  };
};

export const PART3_START = Math.round(CUTS3[0] * FPS);
export const PART3_FRAMES = Math.round(CUTS3[5] * FPS) - PART3_START;
export const GulfPart3: React.FC<{ audio?: boolean }> = ({ audio = true }) => {
  const fonts = useFonts();
  const sheets = useSheets([GULF, WORLD]);
  const f = useCurrentFrame();
  const s = CUTS3[0] + f / FPS;
  let i = 0;
  while (i < 4 && s >= CUTS3[i + 1]) i++;
  const u = s - CUTS3[i];
  const t = 1.2 + s;
  const { sh, reg } = React.useMemo(() => {
    const reg: Reg = {};
    const sh = i === 0 ? ShotQuestion(u, t, reg) : i === 2 ? ShotFeud(u, t, reg) : i === 4 ? ShotDebt(u, t, reg) : null;
    return { sh, reg };
  }, [f]);
  const live = useLiveSprites(reg);
  if (!fonts || !sheets) return <AbsoluteFill style={{ background: "#000" }} />;
  return (
    <AbsoluteFill style={{ background: "#000" }}>
      {sh ? (
        <>
          <View key={i} mood={sh.mood} cam={sh.cam} t={t} focus={sh.focus} blur={sh.blur} sky={false} width={1920} height={1080}>
            {sh.scene}
            <Redraw ver={live.ver} done={live.done} />
          </View>
          {sh.overlay}
        </>
      ) : (
        <MapFrame sh={i === 1 ? shotTitle(u, s) : shotIran(u, s)} id={i} />
      )}
      <Bars />
      {audio ? <Audio src={staticFile("vo82.mp3")} startFrom={PART3_START} /> : null}
    </AbsoluteFill>
  );
};
// =====================================================================================================
// Part 4 (54.9 s - 78.55 s)
//   N 54.90-61.84  "...the price of oil was very low at this time, which was bad for the Iraqi economy."   a wall chart falls
//   O 61.84-65.55  "And furthermore, the Iraqi government accused the Kuwaitis"                           the war room: the accusation
//   P 65.55-68.65  "of stealing oil from right underneath it."                                            satellite map: the border field
//   Q 68.65-75.26  "As such, Saddam Hussein, Iraq's leader, gave the order on August 2nd to invade,"       the study: the order
//   R 75.26-78.55  "and Kuwait was conquered in no time at all."                                          satellite map: Kuwait falls
const CUTS4 = [54.9, 61.84, 65.55, 68.65, 75.26, 78.55];

// N: the oil price ------------------------------------------------------------------------------------
const BC: V3 = [1.45, 1.95, -2.22]; // chart board centre
const BW = 3.0, BH = 1.9;
const CHART: [number, number][] = [[0, 0.84], [0.1, 0.9], [0.2, 0.78], [0.3, 0.83], [0.42, 0.6], [0.52, 0.66], [0.64, 0.42], [0.74, 0.46], [0.86, 0.22], [1, 0.07]];
const cpt = (i: number): [number, number] => [BC[0] + (CHART[i][0] - 0.5) * (BW - 0.5), BC[1] + (CHART[i][1] - 0.5) * (BH - 0.55) - 0.1];
const Bar3: React.FC<{ a: [number, number]; b: [number, number]; k: number; z: number; th?: number; color?: string }> = ({ a, b, k, z, th = 0.075, color = "#b3141a" }) => {
  if (k <= 0) return null;
  const q = Math.min(1, k);
  const ex = a[0] + (b[0] - a[0]) * q, ey = a[1] + (b[1] - a[1]) * q;
  const len = Math.hypot(ex - a[0], ey - a[1]);
  return (
    <mesh position={[(a[0] + ex) / 2, (a[1] + ey) / 2, z]} rotation={[0, 0, Math.atan2(ey - a[1], ex - a[0])]} scale={[Math.max(0.001, len), th, 0.02]} userData={{ outline: false }}>
      <boxGeometry args={[1, 1, 1]} />
      <meshBasicMaterial color={color} toneMapped={false} />
    </mesh>
  );
};
const OIL_CAM: Key[][] = [
  [
    { t: 0, pos: [-1.4, 1.0, 5.9], look: [0.35, 1.5, -1], fov: 32, roll: 4 },
    { t: 4.39, pos: [-0.2, 1.1, 5.0], look: [0.5, 1.5, -1], fov: 31, roll: 1 },
  ],
  // "bad for the Iraqi economy": low on him, the chart out of focus behind
  [
    { t: 4.39, pos: [-0.1, 0.85, 2.7], look: [-1.0, 1.45, -0.4], fov: 30, roll: -7 },
    { t: 6.94, pos: [-0.3, 0.9, 2.35], look: [-1.0, 1.48, -0.4], fov: 29, roll: -4 },
  ],
];
const OIL_L: Beat[] = [
  { t: -1, pose: "hips", expr: "neutral", yaw: 0.5 },
  { t: 0.5, pose: "point", expr: "suspicious", yaw: 0.7, head: 4, dur: 0.6 },
  { t: 2.5, pose: "spread", expr: "shocked", yaw: 0.7, dur: 0.6 },
  { t: 4.5, pose: "facepalm", expr: "weary", yaw: 0.2, pitch: 0.5, head: -6, dur: 0.9 },
];
const ShotOilPrice = (u: number, t: number, reg: Reg) => {
  const cam = handheld(camAt(OIL_CAM, u), t, 0.005);
  const A = perform(reg, "leader", OIL_L, u, t, 1);
  const g = ease((u - 1.3) / 3.0) * (CHART.length - 1);
  const gi = Math.min(CHART.length - 2, Math.floor(g));
  const a = cpt(gi), b = cpt(gi + 1), q = Math.min(1, g - gi);
  const tip: V3 = [a[0] + (b[0] - a[0]) * q, a[1] + (b[1] - a[1]) * q, BC[2] + 0.09];
  return {
    cam,
    mood: NOIR,
    focus: u < 4.39 ? ([0.4, 1.5, -1.2] as V3) : ([-1.0, 1.45, -0.4] as V3),
    blur: u < 4.39 ? 1.2 : 2.6,
    scene: (
      <>
        <M g={boxG(16, 0.1, 12)} c="#3a2a30" tex="planks" p={[0, -0.05, 0]} />
        <M g={boxG(16, 7, 0.2)} c="#3d2a2e" tex="plaster" p={[0, 3.5, -2.4]} />
        <pointLight position={[-0.8, 3.6, 1.6]} color="#ffd9a8" intensity={20} distance={8} decay={2} castShadow />
        <pointLight position={[1.5, 2.9, 0.2]} color="#ffe6c0" intensity={9} distance={6} decay={2} />
        <Shafts from={[1.5, 5.2, -1.2]} to={[1.5, 0.1, -1.4]} w={3.4} color="#ffcf96" op={0.07} n={3} />
        {/* the chart board */}
        <M g={boxG(BW + 0.16, BH + 0.16, 0.06)} c="#2a1c16" p={[BC[0], BC[1], BC[2] - 0.02]} />
        <M g={boxG(BW, BH, 0.06)} c="#eadfc4" p={[BC[0], BC[1], BC[2] + 0.01]} />
        <mesh position={[BC[0], BC[1] + BH / 2 - 0.2, BC[2] + 0.05]} userData={{ outline: false }}>
          <planeGeometry args={[BW - 0.3, 0.26]} />
          <meshBasicMaterial
            map={canvasTex("oilhead", 1024, 96, (c, w, h) => {
              c.fillStyle = "#eadfc4";
              c.fillRect(0, 0, w, h);
              c.fillStyle = "#2a1c16";
              c.font = `700 58px "Courier New", Courier, monospace`;
              c.textBaseline = "middle";
              c.fillText("OIL PRICE  //  $ PER BARREL", 8, h / 2 + 4);
            })}
            toneMapped={false}
          />
        </mesh>
        {[0.2, 0.4, 0.6, 0.8].map((y, i) => (
          <Bar3 key={i} a={[BC[0] - BW / 2 + 0.2, BC[1] - BH / 2 + 0.12 + y * (BH - 0.55)]} b={[BC[0] + BW / 2 - 0.2, BC[1] - BH / 2 + 0.12 + y * (BH - 0.55)]} k={1} z={BC[2] + 0.045} th={0.008} color="#b9ab8c" />
        ))}
        {CHART.slice(0, -1).map((_, i) => (
          <Bar3 key={i} a={cpt(i)} b={cpt(i + 1)} k={g - i} z={BC[2] + 0.06} />
        ))}
        {g > 0 ? (
          <mesh position={tip} userData={{ outline: false }}>
            <circleGeometry args={[0.07, 20]} />
            <meshBasicMaterial color="#d5302a" toneMapped={false} />
          </mesh>
        ) : null}
        {/* barrels */}
        {([[3.5, -1.3, 0], [4.25, -1.0, 0.4]] as [number, number, number][]).map(([x, z, ry], i) => (
          <group key={i} position={[x, 0, z]} rotation={[0, ry, 0]}>
            <M g={cylG(0.33, 0.33, 0.95, 20)} c="#24364a" p={[0, 0.475, 0]} />
            <M g={cylG(0.345, 0.345, 0.05, 20)} c="#3c5672" p={[0, 0.3, 0]} />
            <M g={cylG(0.345, 0.345, 0.05, 20)} c="#3c5672" p={[0, 0.66, 0]} />
            <M g={cylG(0.3, 0.3, 0.02, 20)} c="#16222e" p={[0, 0.955, 0]} />
          </group>
        ))}
        <Cutout sprite={A.sprite} p={[-1.0, 0, -0.4]} h={2.0} cam={cam.pos} lit squash={A.squash} tilt={A.tilt} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 11 // OIL MARKET, 1990" />
        <LowerThird title="Oil prices slump" slug="BAD NEWS FOR IRAQ'S ECONOMY" u={u} at={1.5} out={6.5} />
      </>
    ),
  };
};

// O: the accusation -----------------------------------------------------------------------------------
const ACC_CAM: Key[][] = [
  // tight and low on the leader as he points
  [
    { t: 0, pos: [KL[0] + 1.8, 0.7, KL[2] + 2.9], look: [KL[0] + 0.2, 1.12, KL[2]], fov: 30, roll: 6 },
    { t: 1.11, pos: [KL[0] + 1.6, 0.75, KL[2] + 2.6], look: [KL[0] + 0.2, 1.14, KL[2]], fov: 29, roll: 4 },
  ],
  // high over the table: the accuser and the accused
  [
    { t: 1.11, pos: [0.3, 2.3, 5.3], look: [0.95, 0.75, 0.5], fov: 31, roll: -3 },
    { t: 3.71, pos: [0.9, 2.0, 4.8], look: [0.95, 0.8, 0.5], fov: 30, roll: -1 },
  ],
];
const ACC_L: Beat[] = [
  { t: -1, pose: "hips", expr: "angry", yaw: 0.6 },
  { t: 0.15, pose: "point", expr: "angry", yaw: 0.7, talk: true, wag: 11, lean: -0.1, head: 5, stomp: 0.03, dur: 0.5 },
  { t: 2.6, pose: "hold", expr: "angry", yaw: 0.6, talk: true, wag: 8, dur: 0.6 },
];
const ACC_E: Beat[] = [
  { t: -1, pose: "idle", expr: "neutral", yaw: 0.5 },
  { t: 1.3, pose: "spread", expr: "shocked", yaw: 0.6, hop: 0.05, dur: 0.5 },
  { t: 2.7, pose: "spread", expr: "smug", yaw: 0.5, head: -6, dur: 0.6 },
];
const ShotAccuse = (u: number, t: number, reg: Reg) => {
  const cam = handheld(camAt(ACC_CAM, u), t, 0.006, [[0.3, 0.01]], u);
  const A = perform(reg, "leader", ACC_L, u, t, 1), B = perform(reg, "emir", ACC_E, u, t + 1, 7);
  const kw = world(47.7, 29.3);
  return {
    cam,
    mood: WAR,
    focus: u < 1.11 ? ([KL[0], 1.0, KL[2]] as V3) : ([0.95, 0.8, 0.5] as V3),
    blur: u < 1.11 ? 2.4 : 1.3,
    scene: (
      <>
        <M g={boxG(MW + 2.4, 0.3, 10)} c="#3a2a22" tex="wood" p={[0, -0.17, 0]} />
        <M g={boxG(40, 0.1, 40)} c="#14101a" p={[0, -1.2, 0]} />
        <M g={boxG(40, 9, 0.3)} c="#4a3a2e" tex="plaster" p={[0, 3.3, -6.5]} />
        <mesh rotation={[-Math.PI / 2, 0, 0]} receiveShadow userData={{ outline: false }}>
          <planeGeometry args={[MW, 7.68]} />
          <meshLambertMaterial map={mapTexture()} />
        </mesh>
        <M g={slab("iraq", 0.05)} c="#ea5f5b" />
        <M g={slab("kuwait", 0.07)} c="#8fd060" />
        <Flag p={world(44.4, 33.3, 0.05)} t={t} />
        <M g={cylG(0.012, 0.012, 6, 8)} c="#1a1620" p={[0.9, 5.7, 0.4]} />
        <M g={cylG(0.1, 0.42, 0.28, 24, true)} c="#2a2a30" p={[0.9, 2.65, 0.4]} side={THREE.DoubleSide} />
        <mesh geometry={sphG(0.09, 14)} material={coreMat("#ffd89a", 2.0)} position={[0.9, 2.55, 0.4]} userData={{ outline: false }} />
        <pointLight position={[0.9, 2.3, 0.4]} color="#ffb060" intensity={8} distance={7} decay={2} castShadow />
        <Shafts from={[0.9, 2.55, 0.4]} to={[0.9, 0.05, 0.4]} w={3.2} color="#ffb060" op={0.1} n={3} />
        <pointLight position={[kw[0], 0.4, kw[2] + 0.2]} color="#ffb020" intensity={0.8 + 0.6 * Math.sin(u * 6)} distance={2.6} decay={2} />
        <pointLight position={[KL[0] + 0.9, 1.5, KL[2] + 1.6]} color="#ffc890" intensity={4} distance={4} decay={2} />
        <pointLight position={[KE[0] - 0.6, 1.5, KE[2] + 1.6]} color="#9fb4ff" intensity={4} distance={4} decay={2} />
        <Cutout sprite={A.sprite} p={KL} h={1.5} cam={cam.pos} lit squash={A.squash} tilt={A.tilt} hop={A.hop} />
        <Cutout sprite={B.sprite} p={KE} h={1.5} cam={cam.pos} lit flip squash={B.squash} tilt={-B.tilt} hop={B.hop} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 12 // THE ACCUSATION" />
        <LowerThird title="The accusation" slug="BAGHDAD BLAMES KUWAIT" u={u} at={1.2} out={3.4} />
      </>
    ),
  };
};

// Q: the order ----------------------------------------------------------------------------------------
const ORDER_CAM: Key[][] = [
  // slow push straight at him across the desk
  [
    { t: 0, pos: [-0.5, 1.25, 5.2], look: [0, 1.5, -0.6], fov: 31, roll: 2 },
    { t: 3.3, pos: [-0.2, 1.3, 3.9], look: [0, 1.55, -0.6], fov: 30, roll: 0 },
  ],
  // low from the side as he gives it
  [
    { t: 3.3, pos: [1.9, 0.75, 3.3], look: [0.15, 1.55, -0.5], fov: 30, roll: -6 },
    { t: 6.61, pos: [1.6, 0.8, 2.9], look: [0.15, 1.58, -0.5], fov: 29, roll: -3 },
  ],
];
const ORDER_L: Beat[] = [
  { t: -1, pose: "hold", expr: "suspicious", yaw: 0, pitch: 0.3 },
  { t: 0.9, pose: "hips", expr: "smug", yaw: 0.1, head: -4, dur: 0.7 },
  { t: 3.4, pose: "hips", expr: "angry", yaw: 0.5, dur: 0.5 },
  { t: 4.2, pose: "point", expr: "angry", yaw: 0.6, talk: true, wag: 10, lean: -0.08, stomp: 0.04, dur: 0.5 },
  { t: 5.9, pose: "hips", expr: "smug", yaw: 0.4, head: -5, dur: 0.6 },
];
const ShotOrder = (u: number, t: number, reg: Reg) => {
  const cam = handheld(camAt(ORDER_CAM, u), t, 0.005, [[5.42, 0.014]], u);
  const A = perform(reg, "leader", ORDER_L, u, t, 1);
  return {
    cam,
    mood: NOIR,
    focus: [0, 1.5, -0.6] as V3,
    blur: u < 3.3 ? 1.3 : 2.0,
    scene: (
      <>
        <Study u={u} ring={0} />
        <Cutout sprite={A.sprite} p={LP2} h={2.3} cam={cam.pos} shadow={false} lit squash={A.squash} tilt={A.tilt} />
        <pointLight position={[1.4, 1.9, 1.2]} color="#ff5040" intensity={u > 5.4 ? 6 : 0} distance={4} decay={2} />
        <Stamp text="INVADE" p={[-0.62, 1.68, 0.5]} w={0.9} k={(u - 5.42) / 0.22} yaw={0.45} roll={-0.1} />
      </>
    ),
    overlay: (
      <>
        <Slug text="ARCHIVE 13 // BAGHDAD" />
        <LowerThird title="Saddam Hussein" slug="LEADER OF IRAQ" u={u} at={0.9} out={3.2} />
        <LowerThird title="The order" slug="2 AUGUST 1990  --  INVADE KUWAIT" u={u} at={3.6} out={6.4} />
      </>
    ),
  };
};

export const PART4_START = Math.round(CUTS4[0] * FPS);
export const PART4_FRAMES = Math.round(CUTS4[5] * FPS) - PART4_START;
export const GulfPart4: React.FC<{ audio?: boolean }> = ({ audio = true }) => {
  const fonts = useFonts();
  const sheets = useSheets([GULF, WORLD]);
  const f = useCurrentFrame();
  const s = CUTS4[0] + f / FPS;
  let i = 0;
  while (i < 4 && s >= CUTS4[i + 1]) i++;
  const u = s - CUTS4[i];
  const t = 1.2 + s;
  const { sh, reg } = React.useMemo(() => {
    const reg: Reg = {};
    const sh = i === 0 ? ShotOilPrice(u, t, reg) : i === 1 ? ShotAccuse(u, t, reg) : i === 3 ? ShotOrder(u, t, reg) : null;
    return { sh, reg };
  }, [f]);
  const live = useLiveSprites(reg);
  if (!fonts || !sheets) return <AbsoluteFill style={{ background: "#000" }} />;
  return (
    <AbsoluteFill style={{ background: "#000" }}>
      {sh ? (
        <>
          <View key={i} mood={sh.mood} cam={sh.cam} t={t} focus={sh.focus} blur={sh.blur} sky={false} width={1920} height={1080}>
            {sh.scene}
            <Redraw ver={live.ver} done={live.done} />
          </View>
          {sh.overlay}
        </>
      ) : (
        <MapFrame sh={i === 2 ? shotOil(u, s) : shotConquest(u, s)} id={i} />
      )}
      <Bars />
      {audio ? <Audio src={staticFile("vo82.mp3")} startFrom={PART4_START} /> : null}
    </AbsoluteFill>
  );
};
```

### `template/src/gulf/Film.tsx`
*292 lines · 13,193 bytes*

```tsx
// The film, part 1 (first 16.1 s): three shots in 3D, driven only by the frame number.
//   A 0.00-5.45  the map: tanks roll from Baghdad to Kuwait, Kuwait is annexed
//   B 5.45-8.30  the assembly hall condemns it
//   C 8.30-16.1  USA and USSR, for once on the same side (master, then a close-up each)
import React from "react";
import { AbsoluteFill, Audio, staticFile, useCurrentFrame } from "remotion";
import * as THREE from "three";
import { Character3D, headOf } from "../inkbeat/char/Character3D";
import type { CharacterSpec } from "../inkbeat/char/Character3D";
import { CastLight } from "../inkbeat/core/castLight";
import { useFonts } from "../inkbeat/core/frame";
import { M, boxG, canvasTex, cylG, sphG } from "../inkbeat/core/kit";
import { moodOf } from "../inkbeat/core/moods";
import { aim } from "../inkbeat/core/rig";
import { View } from "../inkbeat/core/View";
import type { Cam } from "../inkbeat/core/View";
import type { V3 } from "../inkbeat/types";
import { Flag, LEADER, MW, Text, mapTexture, slab, world } from "./Look";
import { GroundArrow, Tank } from "./props";

export const FPS = 30;
export const PART1_FRAMES = Math.round(16.1 * FPS);
const CUTS = [0, 5.45, 8.3, 16.1];

const cl = (x: number) => Math.max(0, Math.min(1, x));
const ease = (x: number) => {
  const t = cl(x);
  return t * t * (3 - 2 * t);
};
const back = (x: number) => {
  const t = cl(x), c = 2.2;
  return 1 + (c + 1) * Math.pow(t - 1, 3) + c * Math.pow(t - 1, 2);
};
const mix = (a: number, b: number, k: number) => a + (b - a) * k;
const mixV = (a: V3, b: V3, k: number): V3 => [mix(a[0], b[0], k), mix(a[1], b[1], k), mix(a[2], b[2], k)];
const push = (p0: V3, p1: V3, l0: V3, l1: V3, fov: number, k: number): Cam => aim(mixV(p0, p1, k), mixV(l0, l1, k), fov, 0.5);

// ------------------------------------------------------------------ cast (one family: the leader's build)
const suit = (hair: "swoop" | "sides" | "crop", hairColor: string, top: string, accent: string, seed: number): CharacterSpec => ({
  height: LEADER.height,
  build: LEADER.build,
  look: { skin: "#f7f5f2", outfit: "jacket", colors: { top, inner: "#efe6d2", bottom: "#2c2a31", shoes: "#1c1a1f", accent }, hair, hairColor, ears: false, face: { nose: "none", blush: 0, brow: 1.3, eyeColor: "#33222b" }, seed },
});
const USA = suit("swoop", "#b9b3ad", "#243a66", "#c8322c", 5);
const USSR = suit("sides", "#8a8a90", "#4a4650", "#a82020", 8);
const DIPS = [suit("crop", "#3d2a22", "#2f4466", "#f2c23a", 11), suit("sides", "#9a9aa6", "#5a4a3c", "#c8b89a", 12), suit("swoop", "#a04e2c", "#3d5a4a", "#efe6d2", 13)];

// ------------------------------------------------------------------ painted signs and flags
const stampTex = (text: string) =>
  canvasTex(`fstamp${text}`, 1024, 300, (g, w, h) => {
    g.fillStyle = "#fbf6ea";
    g.fillRect(0, 0, w, h);
    g.strokeStyle = "#c2251f";
    g.fillStyle = "#c2251f";
    g.lineWidth = 26;
    g.strokeRect(22, 22, w - 44, h - 44);
    g.textAlign = "center";
    g.textBaseline = "middle";
    let fs = 190;
    g.font = `700 ${fs}px "Courier New", monospace`;
    while (g.measureText(text).width > w * 0.82 && fs > 20) g.font = `700 ${(fs -= 8)}px "Courier New", monospace`;
    g.fillText(text, w / 2, h / 2 + 8);
  });
/** a red rubber-stamp card that pops in (k 0..1) */
export const Stamp: React.FC<{ text: string; p: V3; w: number; k: number; yaw?: number; roll?: number }> = ({ text, p, w, k, yaw = 0, roll = -0.12 }) =>
  k <= 0 ? null : (
    <group position={p} rotation={[0, yaw, roll]} scale={0.001 + back(k)}>
      <mesh castShadow>
        <boxGeometry args={[w, w * 0.293, 0.03]} />
        <meshToonMaterial color="#fbf6ea" />
      </mesh>
      <mesh position={[0, 0, 0.018]} userData={{ outline: false }}>
        <planeGeometry args={[w, w * 0.293]} />
        <meshBasicMaterial map={stampTex(text)} toneMapped={false} />
      </mesh>
    </group>
  );
export const usaTex = () =>
  canvasTex("flagUSA", 760, 400, (g, w, h) => {
    for (let i = 0; i < 13; i++) {
      g.fillStyle = i % 2 ? "#fbfbf7" : "#c8322c";
      g.fillRect(0, (i * h) / 13, w, h / 13 + 1);
    }
    g.fillStyle = "#2a3f7a";
    g.fillRect(0, 0, w * 0.42, (h * 7) / 13);
    g.fillStyle = "#fbfbf7";
    for (let r = 0; r < 4; r++) for (let c = 0; c < 5; c++) {
      g.beginPath();
      g.arc(34 + c * 62, 30 + r * 52, 11, 0, 7);
      g.fill();
    }
  });
export const ussrTex = () =>
  canvasTex("flagUSSR", 760, 400, (g, w, h) => {
    g.fillStyle = "#c8201c";
    g.fillRect(0, 0, w, h);
    g.fillStyle = "#f2c23a";
    g.beginPath();
    for (let i = 0; i < 10; i++) {
      const a = (i * Math.PI) / 5 - Math.PI / 2, r = i % 2 ? 26 : 62;
      g.lineTo(150 + Math.cos(a) * r, 120 + Math.sin(a) * r);
    }
    g.fill();
  });
export const WallFlag: React.FC<{ tex: THREE.Texture; p: V3; roll?: number }> = ({ tex, p, roll = 0 }) => (
  <group position={p} rotation={[0, 0, roll]}>
    <mesh castShadow>
      <boxGeometry args={[1.98, 1.06, 0.04]} />
      <meshToonMaterial color="#2a2630" />
    </mesh>
    <mesh position={[0, 0, 0.025]} userData={{ outline: false }}>
      <planeGeometry args={[1.9, 1.0]} />
      <meshToonMaterial map={tex} />
    </mesh>
  </group>
);

// ------------------------------------------------------------------ the year tag (2D graphic over the picture)
export const Tag: React.FC<{ text: string; k: number; top?: number }> = ({ text, k, top = 54 }) => (
  <div style={{ position: "absolute", top, right: 70 - (1 - ease(k)) * 520, transform: "skewX(-14deg)", background: "linear-gradient(#f6cf52,#d99a1e)", border: "9px solid #17130f", boxShadow: "8px 10px 0 rgba(0,0,0,.3)", padding: "6px 34px" }}>
    <div style={{ transform: "skewX(14deg)", font: "800 54px Poppins", color: "#17130f", letterSpacing: 1 }}>{text}</div>
  </div>
);

// ------------------------------------------------------------------ shots
const ShotMap = (u: number, t: number) => {
  const k = ease(u / 5.45);
  const cam = push([0.9, 3.6, 5.2], [1.1, 3.1, 4.6], [0.5, 0.5, -0.5], [0.75, 0.4, -0.25], 34, k);
  const lp = world(41.2, 31.6, 0.09);
  const head = headOf(lp, LEADER.height, LEADER.build);
  const roll = ease((u - 0.6) / 3.0);
  const taken = u > 3.9;
  const raise = ease(u / 0.7);
  const kw = world(47.7, 29.3);
  return {
    cam,
    mood: "day",
    exposure: -1.1,
    focus: mixV(head, [kw[0], 0.3, kw[2]], k),
    blur: 0.5,
    light: head,
    scene: (
      <>
        <M g={boxG(MW + 3, 0.3, 10.7)} c="#7a5236" tex="wood" p={[0, -0.17, 0]} />
        <mesh rotation={[-Math.PI / 2, 0, 0]} receiveShadow userData={{ outline: false }}>
          <planeGeometry args={[MW, 7.68]} />
          <meshToonMaterial map={mapTexture()} />
        </mesh>
        <M g={slab("iraq", 0.09)} c="#ea5f5b" />
        <M g={slab("kuwait", 0.13)} c={taken ? "#ea5f5b" : "#9fd67c"} />
        <Text text="IRAQ" p={world(43.6, 33.4, 0.125)} w={1.9} flat fill="#6a4a4c" />
        <Text text="KUWAIT" p={world(50.0, 28.4, 0.45)} w={1.1} fill="#ffffff" stroke="#1b1a2a" yaw={-0.15} />
        <Flag p={world(44.4, 33.3, 0.09)} t={t} />
        {[0, 1, 2].map((i) => {
          const a = world(44.6 + i * 1.0, 31.6 - i * 0.75), b = world(45.9 + i * 1.0, 30.5 - i * 0.75);
          const p = mixV(a, b, roll);
          const onKw = i === 2 ? ease((roll - 0.35) / 0.3) : 0;
          return <Tank key={i} p={[p[0], 0.09 + 0.04 * onKw + (roll > 0 && roll < 1 ? Math.abs(Math.sin(u * 9 + i)) * 0.006 : 0), p[2]]} yaw={Math.atan2(-(b[2] - a[2]), b[0] - a[0])} s={0.36} />;
        })}
        <GroundArrow a={[world(45.6, 32.6)[0], world(45.6, 32.6)[2]]} b={[world(47.9, 30.2)[0], world(47.9, 30.2)[2]]} y={0.1} w={0.13} color="#a8141a" grow={ease((u - 0.3) / 2.2)} />
        <Stamp text="ANNEXED" p={[kw[0] + 0.1, 0.95, kw[2] - 0.1]} w={1.5} k={(u - 4.0) / 0.35} yaw={-0.2} />
        <Character3D
          {...LEADER}
          position={lp}
          yaw={0.5}
          t={t}
          face={{ eyes: taken ? "squint" : "open", mouth: taken ? "grin" : "flat", brows: taken ? "raised" : "angry" }}
          pose={{ armL: [10, 8], armR: [mix(10, 95, raise), 20], armRFwd: 30, headTilt: taken ? 6 : 0 }}
          faceCamera={cam.pos}
        />
      </>
    ),
    overlay: <Tag text="LATE 1990" k={(u - 0.2) / 0.5} />,
  };
};

const ShotHall = (u: number, t: number) => {
  const cam = push([0.3, 1.75, 5.6], [0.2, 1.7, 5.0], [0, 1.3, -0.3], [0, 1.3, -0.3], 34, ease(u / 2.85));
  const xs = [-1.45, 0, 1.45];
  return {
    cam,
    mood: "day",
    exposure: -0.9,
    focus: [0, 1.4, -0.55] as V3,
    blur: 0.6,
    light: headOf([0, 0, -0.55], LEADER.height, LEADER.build),
    scene: (
      <>
        <M g={boxG(14, 0.1, 9)} c="#8fa0b8" tex="stone" p={[0, -0.05, 0]} />
        <M g={boxG(14, 5, 0.2)} c="#3f5f9a" tex="plaster" p={[0, 2.5, -2.4]} />
        {[-4.2, -2.1, 2.1, 4.2].map((x) => (
          <M key={x} g={cylG(0.22, 0.24, 5, 20)} c="#e9e4d8" p={[x, 2.5, -2.0]} />
        ))}
        <M g={sphG(0.85, 28)} c="#7fb0e0" p={[0, 3.1, -2.25]} s={[1, 1, 0.12]} />
        <M g={boxG(5.0, 0.6, 0.7)} c="#6b4b3b" tex="wood" p={[0, 0.3, 0.15]} />
        <M g={boxG(5.2, 0.08, 0.9)} c="#7a5236" tex="wood" p={[0, 0.64, 0.15]} />
        <Stamp text="CONDEMNED" p={[0, 0.31, 0.52]} w={1.8} k={(u - 0.9) / 0.3} roll={-0.06} />
        {DIPS.map((d, i) => {
          const bang = 62 + 30 * Math.sin(u * Math.PI * 2 * 1.5 + i * 2.1);
          return (
            <Character3D
              key={i}
              {...d}
              position={[xs[i], 0, -0.55]}
              yaw={-xs[i] * 0.12}
              t={t + i * 0.7}
              face={{ eyes: "angry", mouth: i === 1 ? "yell" : "frown", brows: "angry" }}
              pose={i === 1 ? { armL: [bang, 70], armR: [150 - bang, 70], armLFwd: 40, armRFwd: 40 } : { armL: [14, 10], armR: [bang * 1.5, 25], armRFwd: 35 }}
              faceCamera={cam.pos}
              threeQuarter={0}
            />
          );
        })}
      </>
    ),
    overlay: null,
  };
};

const ShotRivals = (u: number, t: number) => {
  const L: V3 = [-1.25, 0, 0], R: V3 = [1.25, 0, 0];
  const hl = headOf(L, LEADER.height, LEADER.build), hr = headOf(R, LEADER.height, LEADER.build);
  const cam =
    u < 3.2
      ? push([0, 1.6, 5.3], [0, 1.55, 4.8], [0, 1.3, 0], [0, 1.3, 0], 34, ease(u / 3.2))
      : u < 5.3
        ? push([-0.5, 1.6, 3.1], [-0.55, 1.6, 2.85], hl, hl, 30, ease((u - 3.2) / 2.1))
        : push([0.5, 1.6, 3.1], [0.55, 1.6, 2.85], hr, hr, 30, ease((u - 5.3) / 2.5));
  const dn = 1 - ease((u - 2.9) / 0.3);
  const upL = ease((u - 0.5) / 0.5) * dn, upR = ease((u - 1.4) / 0.5) * dn;
  const shake = (ph: number) => 8 * Math.sin(u * Math.PI * 2 * 1.6 + ph);
  const nod = (a: number) => (u > a ? 9 * Math.max(0, Math.sin((u - a) * Math.PI * 2 * 1.4)) * cl(1.6 - (u - a)) : 0);
  return {
    cam,
    mood: "day",
    exposure: -0.9,
    focus: u < 3.2 ? ([0, 1.5, 0] as V3) : u < 5.3 ? hl : hr,
    blur: u < 3.2 ? 0.5 : 1.3,
    light: u < 3.2 ? ([0, hl[1], 0] as V3) : u < 5.3 ? hl : hr,
    scene: (
      <>
        <M g={boxG(14, 0.1, 9)} c="#b9a58c" tex="planks" p={[0, -0.05, 0]} />
        <M g={boxG(7, 5, 0.2)} c="#2f4f96" tex="plaster" p={[-3.5, 2.5, -1.8]} />
        <M g={boxG(7, 5, 0.2)} c="#b0302a" tex="plaster" p={[3.5, 2.5, -1.81]} />
        <M g={boxG(0.12, 5, 0.26)} c="#1b1a2a" p={[0, 2.5, -1.75]} />
        <WallFlag tex={usaTex()} p={[-2.1, 3.0, -1.66]} roll={0.05} />
        <WallFlag tex={ussrTex()} p={[2.1, 3.0, -1.66]} roll={-0.05} />
        <Character3D
          {...USA}
          position={L}
          yaw={0.25}
          t={t}
          face={{ eyes: u < 3.2 ? "angry" : "open", mouth: u < 3.2 ? "frown" : "smirk", brows: u < 3.2 ? "angry" : "raised" }}
          pose={{ armL: [12, 10], armR: [mix(10, 85 + shake(0), upL), mix(10, 95, upL)], armRFwd: 15, headNod: nod(3.5) }}
          faceCamera={cam.pos}
        />
        <Character3D
          {...USSR}
          position={R}
          yaw={-0.25}
          t={t + 1.3}
          face={{ eyes: u < 5.3 ? "angry" : "half", mouth: u < 5.3 ? "frown" : "smirk", brows: u < 5.3 ? "angry" : "neutral" }}
          pose={{ armR: [12, 10], armL: [mix(10, 85 + shake(2), upR), mix(10, 95, upR)], armLFwd: 15, headNod: nod(5.7) }}
          faceCamera={cam.pos}
        />
      </>
    ),
    overlay: null,
  };
};

export const GulfFilm: React.FC<{ audio?: boolean }> = ({ audio = true }) => {
  const ready = useFonts();
  const f = useCurrentFrame();
  if (!ready) return <AbsoluteFill style={{ background: "#1a1220" }} />;
  const s = f / FPS;
  const i = s < CUTS[1] ? 0 : s < CUTS[2] ? 1 : 2;
  const u = s - CUTS[i];
  const t = 1.2 + s;
  const sh = i === 0 ? ShotMap(u, t) : i === 1 ? ShotHall(u, t) : ShotRivals(u, t);
  const m = moodOf(sh.mood);
  return (
    <AbsoluteFill style={{ background: "#1a1220" }}>
      <View key={i} mood={m} cam={sh.cam} t={t} focus={sh.focus} blur={sh.blur} sky={false} exposure={sh.exposure} width={1920} height={1080}>
        {sh.scene}
        <CastLight at={sh.light} cam={sh.cam.pos} mood={m} />
      </View>
      {sh.overlay}
      {audio ? <Audio src={staticFile("vo82.mp3")} /> : null}
    </AbsoluteFill>
  );
};
```

### `template/src/gulf/Look.tsx`
*234 lines · 9,548 bytes*

```tsx
// Look-dev for the 3D remake: a painted paper map as the floor, Iraq and Kuwait raised as flat-colored slabs,
// and the leader (white-headed family) standing on it. 2D drawings are used as textures on real 3D geometry.
import React from "react";
import { AbsoluteFill, useCurrentFrame } from "remotion";
import * as THREE from "three";
import { Character3D, headOf } from "../inkbeat/char/Character3D";
import type { CharacterSpec } from "../inkbeat/char/Character3D";
import { CastLight } from "../inkbeat/core/castLight";
import { useFonts } from "../inkbeat/core/frame";
import { M, boxG, canvasTex, cylG, sphG } from "../inkbeat/core/kit";
import { moodOf } from "../inkbeat/core/moods";
import { aim } from "../inkbeat/core/rig";
import { View } from "../inkbeat/core/View";
import type { V3 } from "../inkbeat/types";
import { Cash, Crate, Desk, GroundArrow, Phone, Tank, TV } from "./props";
import { GEO, ISLES, NAMES, RIVERS, SEAS } from "./mapdata";

// ---- map space: lon 34..54, lat 23..39 on a plane 8.4 x 7.68 world units (north = -z)
const LON0 = 34, LON1 = 54, LAT0 = 23, LAT1 = 39;
export const MW = 8.4, MD = 7.68;
export const world = (lon: number, lat: number, y = 0): V3 => [(lon - 44) * 0.42, y, -(lat - 31) * 0.48];

const TW = 2048, TH = Math.round((2048 * MD) / MW);
const px = (lon: number, lat: number): [number, number] => [((lon - LON0) / (LON1 - LON0)) * TW, ((LAT1 - lat) / (LAT1 - LAT0)) * TH];
const trace = (g: CanvasRenderingContext2D, pts: number[][], close = true) => {
  g.beginPath();
  pts.forEach(([lo, la], i) => {
    const [x, y] = px(lo, la);
    if (i) g.lineTo(x, y);
    else g.moveTo(x, y);
  });
  if (close) g.closePath();
};
export const mapTexture = () =>
  canvasTex("gulfmap", TW, TH, (g) => {
    g.fillStyle = "#e8b872";
    g.fillRect(0, 0, TW, TH);
    // halftone dots
    g.fillStyle = "rgba(190,140,70,.28)";
    for (let y = 0; y < TH; y += 22) for (let x = (y / 22) % 2 ? 11 : 0; x < TW; x += 22) g.fillRect(x, y, 4, 4);
    g.lineJoin = "round";
    // seas with a pale shore band
    for (const s of SEAS as number[][][]) {
      trace(g, s);
      g.fillStyle = "#a9a4e6";
      g.fill();
      g.strokeStyle = "#d9d5f5";
      g.lineWidth = 26;
      g.save();
      g.clip();
      g.stroke();
      g.restore();
      g.strokeStyle = "#d8843c";
      g.lineWidth = 7;
      g.stroke();
    }
    for (const s of ISLES as number[][][]) {
      trace(g, s);
      g.fillStyle = "#f3d09c";
      g.fill();
      g.strokeStyle = "#d8843c";
      g.lineWidth = 5;
      g.stroke();
    }
    // borders
    for (const k of Object.keys(GEO)) {
      trace(g, (GEO as Record<string, number[][]>)[k]);
      g.strokeStyle = "#d8843c";
      g.lineWidth = 6;
      g.stroke();
    }
    for (const r of RIVERS as number[][][]) {
      trace(g, r, false);
      g.strokeStyle = "#8f8be0";
      g.lineWidth = 6;
      g.stroke();
    }
    g.textAlign = "center";
    g.textBaseline = "middle";
    g.fillStyle = "rgba(170,110,60,.75)";
    for (const k of Object.keys(NAMES)) {
      const [lo, la, s, size] = (NAMES as unknown as Record<string, [number, number, string, number]>)[k];
      const [x, y] = px(lo, la);
      g.font = `800 ${size * 2.4}px Poppins`;
      g.fillText(s, x, y);
    }
  });

const slabCache = new Map<string, THREE.BufferGeometry>();
export const slab = (k: string, h: number) => {
  const key = k + h;
  let geo = slabCache.get(key);
  if (!geo) {
    const sh = new THREE.Shape();
    ((GEO as Record<string, number[][]>)[k]).forEach(([lo, la], i) => {
      const [x, , z] = world(lo, la);
      if (i) sh.lineTo(x, -z);
      else sh.moveTo(x, -z);
    });
    geo = new THREE.ExtrudeGeometry(sh, { depth: h, bevelEnabled: true, bevelThickness: 0.02, bevelSize: 0.02, bevelSegments: 2 });
    geo.rotateX(-Math.PI / 2);
    slabCache.set(key, geo);
  }
  return geo;
};

const labelTex = (text: string, fill: string, stroke: string) =>
  canvasTex(`t${text}${fill}`, 1024, 256, (g, w, h) => {
    g.font = "800 190px Poppins";
    g.textAlign = "center";
    g.textBaseline = "middle";
    g.lineJoin = "round";
    if (stroke !== "none") {
      g.strokeStyle = stroke;
      g.lineWidth = 34;
      g.strokeText(text, w / 2, h / 2);
    }
    g.fillStyle = fill;
    g.fillText(text, w / 2, h / 2);
  });
/** flat text lying on a surface (printed) or standing up (a sign) */
export const Text: React.FC<{ text: string; p: V3; w: number; flat?: boolean; fill?: string; stroke?: string; yaw?: number }> = ({ text, p, w, flat, fill = "#5a4a48", stroke = "none", yaw = 0 }) => (
  <mesh position={p} rotation={flat ? [-Math.PI / 2, 0, yaw] : [0, yaw, 0]} userData={{ outline: false }}>
    <planeGeometry args={[w, w / 4]} />
    <meshBasicMaterial map={labelTex(text, fill, stroke)} transparent alphaTest={0.4} toneMapped={false} />
  </mesh>
);

export const flagTex = () =>
  canvasTex("flagIraq", 600, 400, (g, w, h) => {
    g.fillStyle = "#d8262c";
    g.fillRect(0, 0, w, h / 3);
    g.fillStyle = "#fbfbf7";
    g.fillRect(0, h / 3, w, h / 3);
    g.fillStyle = "#1a1a1e";
    g.fillRect(0, (2 * h) / 3, w, h / 3);
    g.fillStyle = "#1f8a4c";
    for (const x of [0.28, 0.5, 0.72]) {
      g.beginPath();
      for (let i = 0; i < 10; i++) {
        const a = (i * Math.PI) / 5 - Math.PI / 2, r = i % 2 ? 16 : 38;
        g.lineTo(w * x + Math.cos(a) * r, h / 2 + Math.sin(a) * r);
      }
      g.fill();
    }
  });
export const Flag: React.FC<{ p: V3; t: number }> = ({ p, t }) => (
  <group position={p}>
    <M g={cylG(0.025, 0.025, 1.5, 12)} c="#6b4b3b" p={[0, 0.75, 0]} />
    <M g={sphG(0.05, 12)} c="#e2b23a" p={[0, 1.52, 0]} />
    <mesh position={[0.36, 1.22, 0]} rotation={[0, Math.sin(t * 1.6) * 0.12, 0]} castShadow>
      <planeGeometry args={[0.7, 0.46]} />
      <meshToonMaterial map={flagTex()} side={THREE.DoubleSide} />
    </mesh>
  </group>
);

export const LEADER: CharacterSpec = {
  height: 1.9,
  build: { headScale: 1.8, torso: "pear", torsoWidth: 1.4, torsoHeight: 0.82, limb: 1.5, armLength: 0.9, hand: 1.35, neck: 0.3 },
  look: {
    skin: "#f7f5f2",
    outfit: "jacket",
    colors: { top: "#3a383f", inner: "#efe6d2", bottom: "#302e35", shoes: "#1c1a1f", accent: "#8f8b82" },
    hair: "swoop",
    hairColor: "#4c3326",
    mustache: "#35221a",
    ears: false,
    face: { nose: "none", blush: 0, brow: 1.4, eyeColor: "#33222b" },
    seed: 3,
  },
};

export const GulfLook: React.FC<{ shot?: "map" | "close" | "props" }> = ({ shot = "map" }) => {
  const ready = useFonts();
  const f = useCurrentFrame();
  if (!ready) return <AbsoluteFill style={{ background: "#1a1220" }} />;
  const t = 1.2 + f / 30;
  if (shot === "props") {
    const pc = aim([0.6, 1.9, 5.2], [0.1, 0.75, 0], 34, 0.5);
    return (
      <AbsoluteFill style={{ background: "#1a1220" }}>
        <View mood={moodOf("day")} cam={pc} t={t} focus={[0, 0.8, 0]} blur={0.5} sky={false} exposure={-0.9} width={1920} height={1080}>
          <M g={boxG(12, 0.1, 8)} c="#c9a36f" tex="planks" p={[0, -0.05, 0]} />
          <M g={boxG(12, 4.4, 0.2)} c="#ecd9a6" tex="plaster" p={[0, 2.2, -2.2]} />
          <M g={boxG(12, 0.22, 0.06)} c="#f4ead6" p={[0, 0.11, -2.07]} />
          <Desk p={[-1.5, 0, -0.6]} yaw={0.25} />
          <Phone p={[-1.15, 0.78, -0.45]} yaw={0.25} />
          <Cash p={[-1.95, 0.78, -0.6]} yaw={0.4} n={5} />
          <TV p={[0.55, 0, -1.2]} yaw={-0.25} />
          <Crate p={[2.0, 0, -0.5]} yaw={-0.4} stamp="SANCTIONED" />
          <Tank p={[0.3, 0, 1.3]} yaw={0.5} gun={8} />
        </View>
      </AbsoluteFill>
    );
  }
  const m = moodOf("day");
  const lp = world(41.2, 31.6, 0.09);
  const head = headOf(lp, LEADER.height, LEADER.build);
  const cam = shot === "close" ? aim([lp[0] + 1.2, 1.7, lp[2] + 3.6], [lp[0] + 0.3, 1.15, lp[2]], 30, 0.5) : aim([0.9, 3.4, 4.9], [0.5, 0.55, -0.5], 34, 0.5);
  return (
    <AbsoluteFill style={{ background: "#1a1220" }}>
      <View mood={m} cam={cam} t={t} focus={head} blur={shot === "close" ? 1.4 : 0.5} sky={false} exposure={-1.1} width={1920} height={1080}>
        {/* table and the paper map */}
        <M g={boxG(MW + 3, 0.3, MD + 3)} c="#7a5236" tex="wood" p={[0, -0.17, 0]} />
        <mesh position={[0, 0, 0]} rotation={[-Math.PI / 2, 0, 0]} receiveShadow userData={{ outline: false }}>
          <planeGeometry args={[MW, MD]} />
          <meshToonMaterial map={mapTexture()} />
        </mesh>
        {/* raised countries */}
        <M g={slab("iraq", 0.09)} c="#ea5f5b" />
        <M g={slab("kuwait", 0.13)} c="#9fd67c" />
        <Text text="IRAQ" p={world(43.6, 33.4, 0.125)} w={1.9} flat fill="#6a4a4c" />
        <Text text="KUWAIT" p={world(49.6, 28.6, 0.5)} w={1.1} fill="#ffffff" stroke="#1b1a2a" yaw={-0.15} />
        <Flag p={world(44.4, 33.3, 0.09)} t={t} />
        {[0, 1, 2].map((i) => {
          const a = world(44.6 + i * 1.0, 31.6 - i * 0.75, 0.09), b = world(47.6, 29.6);
          return <Tank key={i} p={a} yaw={Math.atan2(-(b[2] - a[2]), b[0] - a[0])} s={0.36} />;
        })}
        <GroundArrow a={[world(45.6, 32.6)[0], world(45.6, 32.6)[2]]} b={[world(47.9, 30.2)[0], world(47.9, 30.2)[2]]} y={0.1} w={0.13} color="#a8141a" />
        <Character3D
          {...LEADER}
          position={lp}
          yaw={0.5}
          t={t}
          face={{ eyes: "open", mouth: "flat", brows: "angry", blink: false }}
          pose={{ armL: [10, 8], armR: [95, 20], armRFwd: 30 }}
          faceCamera={cam.pos}
        />
        <CastLight at={head} cam={cam.pos} mood={m} />
      </View>
    </AbsoluteFill>
  );
};
```

### `template/src/gulf/MapFilm.tsx`
*687 lines · 32,708 bytes*

```tsx
// Part 2 (16.07 s - 35.7 s): documentary map animation on real satellite imagery, in the dark crimson look.
//   A 16.07-20.37  "Over the next five months, Iraq faced diplomatic pressure,"   world map, routes converge on Baghdad
//   B 20.37-22.57  "economic sanctions,"                                          Iraq sealed inside a dashed ring
//   C 22.57-26.20  "and a major military buildup on its border by an international coalition."   bases along the Saudi border
//   D 26.20-35.70  "And during this period, at no point did Iraq ... back down or defuse the situation,"   the big "5 months"
// The satellite plane is drawn in WebGL and graded dark with a crimson wash; every line, fill, pin and label is
// projected through the same camera and drawn on top, so nothing drifts off the terrain.
import { useThree } from "@react-three/fiber";
import { ThreeCanvas } from "@remotion/three";
import React from "react";
import { AbsoluteFill, Audio, continueRender, delayRender, staticFile, useCurrentFrame } from "remotion";
import * as THREE from "three";
import { useFonts } from "../inkbeat/core/frame";
import type { V3 } from "../inkbeat/types";
import { Bars } from "./Dark";
import { GEO } from "./mapdata";

export const FPS = 30;
const T0 = 16.0667, T1 = 35.7;
export const MAP_START = Math.round(T0 * FPS);
export const MAP_FRAMES = Math.round(T1 * FPS) - MAP_START;
export const CUTS = [T0, 20.3667, 22.5667, 26.2, T1];
const W = 1920, H = 1080;

const cl = (x: number) => Math.max(0, Math.min(1, x));
const ease = (x: number) => {
  const t = cl(x);
  return t * t * (3 - 2 * t);
};
const back = (x: number) => {
  const t = cl(x);
  return 1 + 2.2 * Math.pow(t - 1, 3) + 1.2 * Math.pow(t - 1, 2);
};
const mix = (a: number, b: number, k: number) => a + (b - a) * k;
const mixV = (a: V3, b: V3, k: number): V3 => [mix(a[0], b[0], k), mix(a[1], b[1], k), mix(a[2], b[2], k)];

// ------------------------------------------------------------------ geography (web mercator, like the tiles)
const K = 80; // world units per full map width
const mx = (lon: number) => (lon + 180) / 360;
const my = (lat: number) => (1 - Math.log(Math.tan(Math.PI / 4 + (lat * Math.PI) / 360)) / Math.PI) / 2;
type Sheet = { file: string; x0: number; x1: number; y0: number; y1: number; cx: number; cy: number };
export const GULF: Sheet = { file: "maps/gulf_sat.jpg", x0: 72 / 128, x1: 88 / 128, y0: 44 / 128, y1: 60 / 128, cx: mx(45), cy: my(30.5) };
export const WORLD: Sheet = { file: "maps/world_sat.jpg", x0: 0, x1: 1, y0: 2 / 16, y1: 10 / 16, cx: mx(-12), cy: my(38) };
const at = (s: Sheet, lon: number, lat: number, h = 0): V3 => [(mx(lon) - s.cx) * K, h, (my(lat) - s.cy) * K];

// ------------------------------------------------------------------ camera
type Cam = { pos: V3; look: V3; fov: number; roll?: number };
type Key = Cam & { t: number };
const camAt = (keys: Key[], u: number): Cam => {
  let i = 0;
  while (i < keys.length - 2 && u >= keys[i + 1].t) i++;
  const a = keys[i], b = keys[Math.min(i + 1, keys.length - 1)];
  const k = b.t > a.t ? ease((u - a.t) / (b.t - a.t)) : 0;
  return { pos: mixV(a.pos, b.pos, k), look: mixV(a.look, b.look, k), fov: mix(a.fov, b.fov, k), roll: mix(a.roll ?? 0, b.roll ?? 0, k) };
};
const drift = (c: Cam, t: number, amp: number): Cam => {
  const d = Math.hypot(c.pos[0] - c.look[0], c.pos[1] - c.look[1], c.pos[2] - c.look[2]);
  const n = (a: number, b: number, p: number) => Math.sin(t * a + p) * 0.6 + Math.sin(t * b + p * 1.7) * 0.4;
  return { ...c, look: [c.look[0] + n(0.9, 1.9, 1) * amp * d, c.look[1], c.look[2] + n(0.8, 2.1, 3) * amp * d], roll: (c.roll ?? 0) + n(0.6, 1.3, 5) * amp * 20 };
};
const setCam = (c: THREE.PerspectiveCamera, cam: Cam) => {
  c.fov = cam.fov;
  c.aspect = W / H;
  c.near = 0.05;
  c.far = 500;
  c.position.set(...cam.pos);
  const dir = new THREE.Vector3(...cam.look).sub(c.position).normalize();
  c.up.copy(new THREE.Vector3(0, 0, -1).applyAxisAngle(dir, ((cam.roll ?? 0) * Math.PI) / 180));
  c.lookAt(...cam.look);
  c.updateProjectionMatrix();
  c.updateMatrixWorld(true);
};
const CamSet: React.FC<{ cam: Cam }> = ({ cam }) => {
  const { camera } = useThree();
  setCam(camera as THREE.PerspectiveCamera, cam);
  return null;
};
/** screen position (px) of a point on the terrain, and its distance scale (1 at the look point) */
const projector = (cam: Cam) => {
  const c = new THREE.PerspectiveCamera();
  setCam(c, cam);
  const d0 = new THREE.Vector3(...cam.pos).distanceTo(new THREE.Vector3(...cam.look));
  return (p: V3) => {
    const v = new THREE.Vector3(...p);
    const dist = v.distanceTo(c.position);
    v.project(c);
    return { x: (v.x * 0.5 + 0.5) * W, y: (-v.y * 0.5 + 0.5) * H, s: d0 / dist, ok: v.z < 1 };
  };
};
type Proj = ReturnType<typeof projector>;

// ------------------------------------------------------------------ satellite textures (loaded before the canvas mounts)
const texStore = new Map<string, THREE.Texture>();
export const useSheets = (sheets: Sheet[]) => {
  const [ok, setOk] = React.useState(() => sheets.every((s) => texStore.has(s.file)));
  React.useEffect(() => {
    if (sheets.every((s) => texStore.has(s.file))) return setOk(true);
    const h = delayRender("satellite sheets");
    Promise.all(
      sheets.map(
        (s) =>
          new Promise<void>((res, rej) =>
            new THREE.TextureLoader().load(
              staticFile(s.file),
              (t) => {
                t.colorSpace = THREE.SRGBColorSpace;
                t.anisotropy = 16;
                t.minFilter = THREE.LinearMipmapLinearFilter;
                texStore.set(s.file, t);
                res();
              },
              undefined,
              () => rej(new Error("map sheet failed: " + s.file)),
            ),
          ),
      ),
    ).then(() => {
      setOk(true);
      continueRender(h);
    });
  }, []);
  return ok;
};
const Terrain: React.FC<{ s: Sheet; o?: Sheet; y?: number }> = ({ s, o = s, y = 0 }) => {
  const w = (s.x1 - s.x0) * K, h = (s.y1 - s.y0) * K;
  return (
    <mesh rotation={[-Math.PI / 2, 0, 0]} position={[((s.x0 + s.x1) / 2 - o.cx) * K, y, ((s.y0 + s.y1) / 2 - o.cy) * K]}>
      <planeGeometry args={[w, h]} />
      <meshBasicMaterial map={texStore.get(s.file)} toneMapped={false} />
    </mesh>
  );
};

// ------------------------------------------------------------------ drawn layers
const SANS = "Poppins, Helvetica, Arial, sans-serif";
const SERIF = 'Georgia, "Times New Roman", serif';
const CRIMSON = "#e0364a", IVORY = "#f4f1ea";

const pathOf = (P: Proj, pts: V3[], close = false) => {
  let d = "";
  pts.forEach((p, i) => {
    const q = P(p);
    d += (i ? "L" : "M") + q.x.toFixed(1) + "," + q.y.toFixed(1);
  });
  return d + (close ? "Z" : "");
};
const outline = (s: Sheet, k: keyof typeof GEO) => (GEO[k] as number[][]).map(([lo, la]) => at(s, lo, la));
/** a glowing border: warm glow under a cream core, drawn on along its length */
const Border: React.FC<{ P: Proj; pts: V3[]; grow?: number; close?: boolean; w?: number; color?: string }> = ({ P, pts, grow = 1, close = true, w = 3, color = "#f97316" }) => {
  const d = pathOf(P, pts, close);
  const dash = { pathLength: 1, strokeDasharray: 1, strokeDashoffset: 1 - cl(grow) };
  return (
    <g fill="none" strokeLinejoin="round" strokeLinecap="round">
      <path d={d} stroke={color} strokeWidth={w * 3.4} opacity={0.5} filter="url(#glow)" {...dash} />
      <path d={d} stroke="#fffbeb" strokeWidth={w} {...dash} />
    </g>
  );
};
/** a dashed ring lying on the terrain: every dash is a ground-space quad, so dashes shrink with distance */
const Ring: React.FC<{ P: Proj; c: V3; r: number; grow: number; spin?: number; n?: number; w?: number; color?: string }> = ({ P, c, r, grow, spin = 0, n = 44, w = 0.085, color = CRIMSON }) => {
  const dashes: string[] = [];
  const shown = Math.floor(cl(grow) * n);
  for (let i = 0; i < shown; i++) {
    const a0 = spin + (i / n) * Math.PI * 2, a1 = spin + ((i + 0.58) / n) * Math.PI * 2;
    const q: V3[] = [];
    for (let j = 0; j <= 4; j++) {
      const a = mix(a0, a1, j / 4);
      q.push([c[0] + Math.cos(a) * (r + w), 0, c[2] + Math.sin(a) * (r + w)]);
    }
    for (let j = 4; j >= 0; j--) {
      const a = mix(a0, a1, j / 4);
      q.push([c[0] + Math.cos(a) * (r - w), 0, c[2] + Math.sin(a) * (r - w)]);
    }
    dashes.push(pathOf(P, q, true));
  }
  return (
    <g>
      <path d={dashes.join("")} fill={color} opacity={0.55} filter="url(#glow)" />
      <path d={dashes.join("")} fill={color} />
    </g>
  );
};
/** a thin white route that rises off the map and lands on its target */
const Route: React.FC<{ P: Proj; a: V3; b: V3; grow: number; lift?: number }> = ({ P, a, b, grow, lift = 0.22 }) => {
  const len = Math.hypot(b[0] - a[0], b[2] - a[2]);
  const pts: V3[] = [];
  for (let i = 0; i <= 48; i++) {
    const k = i / 48;
    pts.push([mix(a[0], b[0], k), Math.sin(Math.PI * k) * len * lift, mix(a[2], b[2], k)]);
  }
  const d = pathOf(P, pts);
  const dash = { pathLength: 1, strokeDasharray: 1, strokeDashoffset: 1 - cl(grow) };
  const head = P(pts[Math.min(48, Math.round(cl(grow) * 48))]);
  return (
    <g fill="none" strokeLinecap="round">
      <path d={pathOf(P, [a, b])} stroke="#000" strokeWidth={5} opacity={0.28 * cl(grow)} filter="url(#glow)" {...dash} />
      <path d={d} stroke="#fff" strokeWidth={9} opacity={0.3} filter="url(#glow)" {...dash} />
      <path d={d} stroke="#fff" strokeWidth={2.6} {...dash} />
      {grow > 0 && grow < 1 ? <circle cx={head.x} cy={head.y} r={5} fill="#fff" filter="url(#glow)" /> : null}
    </g>
  );
};
/** an upright pin: a dot on the terrain, a stem, and a boxed label that pops in */
const Pin: React.FC<{ P: Proj; p: V3; text: string; k: number; color?: string; fg?: string; up?: number; size?: number }> = ({ P, p, text, k, color = "#3f5fd0", fg = "#fff", up = 46, size = 22 }) => {
  if (k <= 0) return null;
  const q = P(p);
  const s = back(k);
  return (
    <div style={{ position: "absolute", left: q.x, top: q.y, opacity: cl(k * 3) }}>
      <div style={{ position: "absolute", left: -6, top: -6, width: 12, height: 12, borderRadius: 6, background: "#fff", boxShadow: `0 0 0 ${4 + 10 * cl(1 - k)}px rgba(255,255,255,${0.35 * cl(1.4 - k)}), 0 2px 8px rgba(0,0,0,.6)` }} />
      <div style={{ position: "absolute", left: -1, top: -up * s, width: 2, height: up * s, background: "rgba(255,255,255,.85)" }} />
      <div style={{ position: "absolute", left: 0, top: -up * s, transform: `translate(-50%,-100%) scale(${s})`, transformOrigin: "50% 100%", whiteSpace: "nowrap", background: color, color: fg, font: `700 ${size}px ${SANS}`, padding: "5px 12px 4px", boxShadow: "0 6px 18px rgba(0,0,0,.55)" }}>{text}</div>
    </div>
  );
};
/** bold capitals in a slightly tilted black strip, stamped onto the map */
const Strip: React.FC<{ x: number; y: number; text: string; k: number; rot?: number; size?: number; bg?: string; fg?: string }> = ({ x, y, text, k, rot = -3, size = 34, bg = "#0c0c10", fg = "#fff" }) =>
  k <= 0 ? null : (
    <div style={{ position: "absolute", left: x, top: y, transform: `translate(-50%,-50%) rotate(${rot}deg) scale(${mix(1.5, 1, back(k))})`, opacity: cl(k * 4), background: bg, color: fg, font: `800 ${size}px ${SANS}`, letterSpacing: "0.04em", padding: "6px 18px 4px", whiteSpace: "nowrap", boxShadow: "0 10px 30px rgba(0,0,0,.6)" }}>{text}</div>
  );
/** an ivory box with crimson text (dates, sources) */
const Tag: React.FC<{ x: number; y: number; text: string; k: number; size?: number; inv?: boolean }> = ({ x, y, text, k, size = 30, inv }) =>
  k <= 0 ? null : (
    <div style={{ position: "absolute", left: x, top: y, transform: `translate(-50%,-50%) translateY(${(1 - ease(k)) * 16}px)`, opacity: ease(k), background: inv ? "#c1272d" : IVORY, color: inv ? "#fff" : "#c1272d", font: `700 ${size}px ${SANS}`, padding: "6px 16px 4px", whiteSpace: "nowrap", boxShadow: "0 8px 24px rgba(0,0,0,.5)" }}>{text}</div>
  );
/** words that appear one by one on their spoken moment; key words snap into inverted boxes */
const Words: React.FC<{ x: number; y: number; words: [string, number, boolean?][]; u: number; size?: number; width?: number }> = ({ x, y, words, u, size = 56, width = 900 }) => (
  <div style={{ position: "absolute", left: x, top: y, width, display: "flex", flexWrap: "wrap", gap: `${size * 0.16}px ${size * 0.3}px`, font: `700 ${size}px ${SANS}`, lineHeight: 1.18, textShadow: "0 3px 16px rgba(0,0,0,.8)" }}>
    {words.map(([w, t, hot], i) => {
      const k = cl((u - t) / 0.16);
      return (
        <span key={i} style={{ opacity: k, transform: `translateY(${(1 - ease(k)) * 10}px)`, color: hot ? "#c1272d" : "#fff", background: hot ? IVORY : "transparent", padding: hot ? "0 12px" : 0, textShadow: hot ? "none" : undefined }}>
          {w}
        </span>
      );
    })}
  </div>
);

// ------------------------------------------------------------------ the frame: graded terrain + drawn layers + type
type Shot = { sheet: Sheet; cam: Cam; wash: string; washK: number; filter: string; svg: (P: Proj) => React.ReactNode; html: (P: Proj) => React.ReactNode };
export const Frame: React.FC<{ sh: Shot; id: number }> = ({ sh, id }) => {
  const P = projector(sh.cam);
  return (
    <AbsoluteFill style={{ background: "#050406" }}>
      <ThreeCanvas key={id} width={W} height={H} flat style={{ position: "absolute", inset: 0, filter: sh.filter }}>
        <CamSet cam={sh.cam} />
        {sh.sheet === GULF ? <Terrain s={WORLD} o={GULF} y={-0.02} /> : null}
        <Terrain s={sh.sheet} />
      </ThreeCanvas>
      {/* the colour wash that makes the look: dark charcoal or deep crimson, multiplied over the terrain */}
      <AbsoluteFill style={{ background: sh.wash, mixBlendMode: "multiply", opacity: sh.washK }} />
      {/* tilt-shift: the far and near bands fall out of focus */}
      <AbsoluteFill style={{ backdropFilter: "blur(7px)", WebkitMaskImage: "linear-gradient(to bottom, #000 0%, #000 12%, transparent 34%, transparent 70%, #000 92%, #000 100%)", maskImage: "linear-gradient(to bottom, #000 0%, #000 12%, transparent 34%, transparent 70%, #000 92%, #000 100%)" }} />
      <svg width={W} height={H} style={{ position: "absolute", inset: 0 }}>
        <defs>
          <filter id="glow" x="-30%" y="-30%" width="160%" height="160%">
            <feGaussianBlur stdDeviation="7" />
          </filter>
        </defs>
        {sh.svg(P)}
      </svg>
      <AbsoluteFill style={{ background: "radial-gradient(ellipse 78% 70% at 50% 52%, transparent 34%, rgba(4,2,6,.55) 74%, rgba(2,1,3,.93) 100%)" }} />
      {sh.html(P)}
    </AbsoluteFill>
  );
};
const Header: React.FC<{ text: string; k: number }> = ({ text, k }) => (
  <div style={{ position: "absolute", left: 120, top: 176, font: `italic 700 50px ${SERIF}`, color: IVORY, opacity: ease(k), letterSpacing: "0.02em", textShadow: "0 4px 22px rgba(0,0,0,.9)", transform: `translateY(${(1 - ease(k)) * -12}px)` }}>{text}</div>
);
const Slug: React.FC<{ text: string }> = ({ text }) => (
  <div style={{ position: "absolute", right: 120, top: 164, font: '700 25px "Courier New", Courier, monospace', letterSpacing: "0.14em", color: "rgba(243,236,220,.7)", textShadow: "0 2px 10px rgba(0,0,0,.9)" }}>{text}</div>
);
const CHARCOAL = "grayscale(0.9) contrast(1.35) brightness(1.05)";
const BLOOD = "grayscale(0.55) contrast(1.22) brightness(0.86)";

// A: diplomatic pressure --------------------------------------------------------------------------------
const BAGHDAD_W = at(WORLD, 44.4, 33.3);
const CAPITALS: { name: string; p: V3; t: number; red?: boolean }[] = [
  { name: "Washington", p: at(WORLD, -77.0, 38.9), t: 0.55 },
  { name: "London", p: at(WORLD, -0.1, 51.5), t: 1.15 },
  { name: "Paris", p: at(WORLD, 2.35, 48.85), t: 1.5 },
  { name: "Moscow", p: at(WORLD, 37.6, 55.75), t: 1.85, red: true },
  { name: "Cairo", p: at(WORLD, 31.2, 30.0), t: 2.2 },
  { name: "Riyadh", p: at(WORLD, 46.7, 24.7), t: 2.5 },
];
const shotA = (u: number, t: number): Shot => {
  const cam = drift(
    camAt(
      [
        { t: 0, pos: [-2, 31, 20], look: [-2, 0, -0.5], fov: 34, roll: -2 },
        { t: 2.4, pos: [1.5, 27, 17.5], look: [2, 0, -0.8], fov: 33, roll: 1 },
        { t: 4.3, pos: [5.5, 21, 14], look: [5.5, 0, -1.2], fov: 32, roll: 2 },
      ],
      u,
    ),
    t,
    0.0025,
  );
  return {
    sheet: WORLD,
    cam,
    wash: "#5a6072",
    washK: 0.8,
    filter: CHARCOAL,
    svg: (P) => (
      <>
        {CAPITALS.map((c) => (
          <Route key={c.name} P={P} a={c.p} b={BAGHDAD_W} grow={(u - c.t) / 1.05} lift={c.name === "Washington" ? 0.16 : 0.24} />
        ))}
        <Ring P={P} c={BAGHDAD_W} r={0.5 + 0.12 * Math.sin(u * 4)} grow={(u - 2.2) / 0.5} spin={u * 0.5} n={20} w={0.035} />
      </>
    ),
    html: (P) => (
      <>
        <Header text="Five months of pressure" k={(u - 0.1) / 0.5} />
        {CAPITALS.map((c) => (
          <Pin key={c.name} P={P} p={c.p} text={c.name} k={(u - c.t + 0.15) / 0.3} color={c.red ? "#c1272d" : "#3f5fd0"} />
        ))}
        <Pin P={P} p={BAGHDAD_W} text="Baghdad" k={(u - 2.3) / 0.3} color="#0c0c10" up={62} size={26} />
        <Tag x={P(BAGHDAD_W).x + 210} y={P(BAGHDAD_W).y - 14} text="Diplomatic pressure" k={(u - 3.0) / 0.35} size={26} />
        <Slug text="ARCHIVE 04 // AUG 1990 - JAN 1991" />
      </>
    ),
  };
};

// B: sanctions ---------------------------------------------------------------------------------------
const IRAQ_C = at(GULF, 43.9, 33.1);
export const shotB = (u: number, t: number): Shot => {
  const cam = drift(
    camAt(
      [
        { t: 0, pos: [IRAQ_C[0] + 0.3, 5.4, IRAQ_C[2] + 3.6], look: [IRAQ_C[0], 0, IRAQ_C[2] + 0.1], fov: 34, roll: -4 },
        { t: 2.2, pos: [IRAQ_C[0] - 0.2, 4.7, IRAQ_C[2] + 3.2], look: [IRAQ_C[0], 0, IRAQ_C[2] + 0.1], fov: 33, roll: -1 },
      ],
      u,
    ),
    t,
    0.003,
  );
  const iraq = outline(GULF, "iraq");
  return {
    sheet: GULF,
    cam,
    wash: "#9a2c26",
    washK: 0.8,
    filter: BLOOD,
    svg: (P) => (
      <>
        <path d={pathOf(P, iraq, true)} fill="#c1272d" opacity={0.3 * ease(u / 0.4)} />
        <Border P={P} pts={iraq} grow={u / 0.7} w={2.6} />
        <Ring P={P} c={IRAQ_C} r={1.36} grow={(u - 0.25) / 0.6} spin={u * 0.22} n={60} w={0.045} />
      </>
    ),
    html: (P) => (
      <>
        <Strip x={P(IRAQ_C).x} y={P(IRAQ_C).y - 10} text="IRAQ" k={(u - 0.15) / 0.25} size={40} />
        <Strip x={520} y={742} text="ECONOMIC SANCTIONS" k={(u - 0.55) / 0.25} rot={-4} size={50} bg={IVORY} fg="#c1272d" />
        <Tag x={500} y={826} text="UN Resolution 661 · 6 Aug 1990" k={(u - 1.0) / 0.3} size={24} inv />
        <Slug text="ARCHIVE 05 // EMBARGO" />
      </>
    ),
  };
};

// C: the coalition builds up --------------------------------------------------------------------------
const BASES: { name: string; p: V3; t: number }[] = [
  { name: "Hafar al-Batin", p: at(GULF, 45.97, 28.43), t: 0.5 },
  { name: "King Khalid Mil. City", p: at(GULF, 45.53, 27.9), t: 0.95 },
  { name: "Dhahran", p: at(GULF, 50.11, 26.29), t: 1.4 },
  { name: "Riyadh", p: at(GULF, 46.7, 24.7), t: 1.85 },
];
const BORDER_S: V3[] = [[39.2, 32.15], [40.4, 31.95], [42.08, 31.1], [44.72, 29.2], [46.55, 29.1], [47.45, 28.99], [47.7, 28.53], [48.42, 28.55]].map(([lo, la]) => at(GULF, lo, la));
export const shotC = (u: number, t: number): Shot => {
  const f = at(GULF, 46.2, 28.5);
  const cam = drift(
    camAt(
      [
        { t: 0, pos: [f[0] - 1.1, 1.25, f[2] + 2.0], look: [f[0] - 0.5, 0, f[2] - 0.1], fov: 36, roll: 3 },
        { t: 3.7, pos: [f[0] + 0.1, 1.55, f[2] + 2.5], look: [f[0] + 0.35, 0, f[2] - 0.35], fov: 34, roll: -1 },
      ],
      u,
    ),
    t,
    0.003,
  );
  const kuwait = outline(GULF, "kuwait");
  // arrows of arriving forces: short routes from the south and the sea toward the border
  const flows: [V3, V3, number][] = [
    [at(GULF, 46.7, 24.7), at(GULF, 45.53, 27.9), 1.2],
    [at(GULF, 50.11, 26.29), at(GULF, 47.3, 28.3), 1.6],
    [at(GULF, 42.5, 26.3), at(GULF, 44.3, 28.9), 2.0],
  ];
  return {
    sheet: GULF,
    cam,
    wash: "#8a3028",
    washK: 0.72,
    filter: BLOOD,
    svg: (P) => (
      <>
        <path d={pathOf(P, kuwait, true)} fill="#c1272d" opacity={0.5} />
        <Border P={P} pts={BORDER_S} close={false} grow={u / 1.1} w={3.2} />
        {flows.map(([a, b, s], i) => (
          <Route key={i} P={P} a={a} b={b} grow={(u - s) / 0.9} lift={0.12} />
        ))}
      </>
    ),
    html: (P) => (
      <>
        {BASES.map((b) => (
          <Pin key={b.name} P={P} p={b.p} text={b.name} k={(u - b.t) / 0.3} up={b.name === "Hafar al-Batin" ? 104 : 46} />
        ))}
        <Pin P={P} p={at(GULF, 44.4, 33.3)} text="Iraq" k={(u - 0.2) / 0.3} color="#0c0c10" up={30} />
        <Strip x={1340} y={760} text="35-NATION COALITION" k={(u - 2.3) / 0.25} rot={-3} size={46} bg="#f2c23a" fg="#14100c" />
        <Slug text="ARCHIVE 06 // SAUDI BORDER" />
      </>
    ),
  };
};

// D: five months, and no step back -----------------------------------------------------------------------
const shotD = (u: number, t: number): Shot => {
  const f = at(GULF, 45.6, 31.2);
  const cam = drift(
    camAt(
      [
        { t: 0, pos: [f[0] - 1.2, 2.5, f[2] + 4.6], look: [f[0], 0, f[2]], fov: 36, roll: -5 },
        { t: 4.5, pos: [f[0] - 0.4, 3.0, f[2] + 4.0], look: [f[0], 0, f[2]], fov: 34, roll: -2 },
        { t: 9.5, pos: [f[0] + 0.5, 3.8, f[2] + 3.4], look: [f[0], 0, f[2] - 0.1], fov: 32, roll: 1 },
      ],
      u,
    ),
    t,
    0.003,
  );
  const pulse = 1 + 0.02 * Math.sin(u * 3);
  const big = back((u - 0.55) / 0.4);
  const out = 1 - ease((u - 4.6) / 0.4); // the number clears for the sentence
  return {
    sheet: GULF,
    cam,
    wash: "#7a1f1c",
    washK: 0.9,
    filter: "grayscale(0.6) contrast(1.25) brightness(0.6)",
    svg: (P) => (
      <>
        <Border P={P} pts={outline(GULF, "iraq")} grow={u / 1.2} w={2} color="#e0364a" />
        <Ring P={P} c={f} r={2.3 * pulse} grow={(u - 0.1) / 0.8} spin={u * 0.12} n={52} w={0.055} />
      </>
    ),
    html: () => (
      <>
        <div style={{ position: "absolute", left: 30, top: 172, font: `700 20px ${SANS}`, color: "rgba(255,255,255,.6)", marginLeft: 90 }}>2 Aug 1990 invasion · 15 Jan 1991 UN deadline</div>
        {u > 0.55 && out > 0 ? (
          <div style={{ position: "absolute", left: 0, right: 0, top: 388, textAlign: "center", font: `800 236px ${SANS}`, color: "#fff", letterSpacing: "-0.03em", lineHeight: 1, opacity: cl((u - 0.55) * 8) * out, transform: `scale(${mix(1.25, 1, big) * (1 + 0.012 * u)})`, textShadow: "0 12px 50px rgba(0,0,0,.75)" }}>5 months</div>
        ) : null}
        <Tag x={1390} y={368} text="Aug 1990 → Jan 1991" k={Math.min((u - 1.0) / 0.3, out * 3)} />
        <Tag x={960} y={676} text="at no point" k={Math.min((u - 2.0) / 0.25, out * 3)} size={40} inv />
        <Words
          x={330}
          y={400}
          width={1300}
          size={74}
          u={u}
          words={[
            ["No", 5.0], ["attempt", 5.3], ["to", 5.9], ["back down", 6.2, true], ["or", 7.2], ["defuse", 7.5, true], ["the", 8.1], ["situation.", 8.3],
          ]}
        />
        <Slug text="ARCHIVE 07 // BAGHDAD" />
      </>
    ),
  };
};

export const GulfMapFilm: React.FC<{ audio?: boolean }> = ({ audio = true }) => {
  const fonts = useFonts();
  const ok = useSheets([GULF, WORLD]);
  const f = useCurrentFrame();
  if (!fonts || !ok) return <AbsoluteFill style={{ background: "#000" }} />;
  const s = T0 + f / FPS;
  const i = s < CUTS[1] ? 0 : s < CUTS[2] ? 1 : s < CUTS[3] ? 2 : 3;
  const u = s - CUTS[i];
  const sh = [shotA, shotB, shotC, shotD][i](u, s);
  return (
    <AbsoluteFill style={{ background: "#000" }}>
      <Frame sh={sh} id={i} />
      <Bars />
      {audio ? <Audio src={staticFile("vo82.mp3")} startFrom={MAP_START} /> : null}
    </AbsoluteFill>
  );
};

// ------------------------------------------------------------------ part 3 map shots (35.7 s onward)
// title card: "Why didn't Iraq back down in the face of all of this?" over the dark terrain
export const shotTitle = (u: number, t: number): Shot => {
  const f = at(GULF, 45.0, 31.5);
  const cam = drift(
    camAt(
      [
        { t: 0, pos: [f[0] + 0.8, 4.6, f[2] + 4.4], look: [f[0], 0, f[2]], fov: 34, roll: 4 },
        { t: 4, pos: [f[0] + 0.2, 3.6, f[2] + 3.6], look: [f[0], 0, f[2]], fov: 33, roll: 1 },
      ],
      u,
    ),
    t,
    0.003,
  );
  const line1: [string, number][] = [["Why", 0.05], ["didn\u2019t", 0.3], ["Iraq", 0.65], ["back", 0.95], ["down", 1.2]];
  const line2: [string, number][] = [["in", 1.6], ["the", 1.75], ["face", 1.9], ["of", 2.2], ["all", 2.35], ["of", 2.6], ["this?", 2.75]];
  const word = (w: string, at0: number, i: number, hot?: boolean) => {
    const k = cl((u - at0) / 0.18);
    return (
      <span key={i} style={{ display: "inline-block", marginRight: "0.26em", opacity: k, transform: `translateY(${(1 - ease(k)) * 18}px)`, color: hot ? "#e0364a" : IVORY }}>
        {w}
      </span>
    );
  };
  return {
    sheet: GULF,
    cam,
    wash: "#5a1614",
    washK: 0.92,
    filter: "grayscale(0.7) contrast(1.25) brightness(0.55)",
    svg: (P) => <Border P={P} pts={outline(GULF, "iraq")} grow={u / 1.6} w={2} color="#e0364a" />,
    html: () => (
      <>
        <div style={{ position: "absolute", left: 0, right: 0, top: 356, textAlign: "center", textShadow: "0 8px 40px rgba(0,0,0,.9)" }}>
          <div style={{ height: 3, width: 520 * ease(u / 0.5), background: "#d9b25a", margin: "0 auto 26px" }} />
          <div style={{ font: `700 112px ${SERIF}`, letterSpacing: "0.01em", lineHeight: 1.1 }}>{line1.map(([w, a], i) => word(w, a, i, w === "back" || w === "down"))}</div>
          <div style={{ font: `italic 400 58px ${SERIF}`, marginTop: 18 }}>{line2.map(([w, a], i) => word(w, a, i))}</div>
        </div>
        <Slug text="CHAPTER 01 // THE QUESTION" />
      </>
    ),
  };
};
// "Due to its previous war with Iran," : the long border lights up, clashes flash along it
const IRAN_BORDER: V3[] = [[44.8, 37.15], [45.0, 36.5], [45.4, 35.95], [46.0, 35.7], [46.3, 35.1], [45.7, 34.55], [45.4, 33.95], [46.2, 32.95], [47.4, 32.4], [47.85, 31.8], [47.7, 31.0], [48.0, 30.45], [48.55, 29.95]].map(([lo, la]) => at(GULF, lo, la));
export const shotIran = (u: number, t: number): Shot => {
  const f = at(GULF, 46.6, 33.2);
  const cam = drift(
    camAt(
      [
        { t: 0, pos: [f[0] - 0.6, 2.6, f[2] + 3.3], look: [f[0], 0, f[2]], fov: 36, roll: -5 },
        { t: 2.1, pos: [f[0] + 0.2, 2.2, f[2] + 2.9], look: [f[0] + 0.1, 0, f[2] - 0.1], fov: 34, roll: -2 },
      ],
      u,
    ),
    t,
    0.003,
  );
  const clashes: [number, number][] = [[2, 0.5], [5, 0.75], [8, 1.0], [10, 1.25], [6, 1.5]];
  return {
    sheet: GULF,
    cam,
    wash: "#8a2620",
    washK: 0.82,
    filter: BLOOD,
    svg: (P) => (
      <>
        <path d={pathOf(P, outline(GULF, "iraq"), true)} fill="#c1272d" opacity={0.26} />
        <path d={pathOf(P, outline(GULF, "iran"), true)} fill="#1c2a55" opacity={0.3 * ease(u / 0.5)} />
        <Border P={P} pts={IRAN_BORDER} close={false} grow={u / 0.9} w={3.4} />
        {clashes.map(([i, at0], j) => {
          const k = (u - at0) / 0.55;
          if (k <= 0 || k >= 1) return null;
          const q = P(IRAN_BORDER[i]);
          return (
            <g key={j} opacity={1 - k}>
              <circle cx={q.x} cy={q.y} r={10 + 70 * ease(k)} fill="none" stroke="#fff" strokeWidth={5 * (1 - k)} />
              <circle cx={q.x} cy={q.y} r={18 * (1 - k)} fill="#fff" filter="url(#glow)" />
            </g>
          );
        })}
      </>
    ),
    html: (P) => (
      <>
        <Strip x={P(at(GULF, 43.3, 32.8)).x} y={P(at(GULF, 43.3, 32.8)).y} text="IRAQ" k={(u - 0.1) / 0.25} size={40} />
        <Strip x={P(at(GULF, 51.5, 33.0)).x} y={P(at(GULF, 51.5, 33.0)).y} text="IRAN" k={(u - 0.9) / 0.25} rot={3} size={40} />
        <Tag x={1380} y={760} text={"Iran\u2013Iraq War · 1980\u20131988"} k={(u - 1.1) / 0.3} size={34} />
        <Slug text="ARCHIVE 08 // THE LAST WAR" />
      </>
    ),
  };
};
// ------------------------------------------------------------------ part 4 map shots (54.9 s onward)
const KUWAIT_CITY = at(GULF, 47.98, 29.37);
const RUMAILA: V3[] = Array.from({ length: 20 }, (_, i) => {
  const a = (i / 20) * Math.PI * 2;
  return at(GULF, 47.36 + 0.17 * Math.cos(a) + 0.05 * Math.sin(a), 30.33 + 0.36 * Math.sin(a));
});
// "...of stealing oil from right underneath it": the oil field on the border, drained from the Kuwaiti side
export const shotOil = (u: number, t: number): Shot => {
  const f = at(GULF, 47.5, 30.0);
  const cam = drift(
    camAt(
      [
        { t: 0, pos: [f[0] - 0.2, 0.85, f[2] + 1.0], look: [f[0], 0, f[2] - 0.03], fov: 36, roll: 5 },
        { t: 3.1, pos: [f[0] + 0.03, 0.7, f[2] + 0.82], look: [f[0], 0, f[2] - 0.05], fov: 34, roll: 2 },
      ],
      u,
    ),
    t,
    0.002,
  );
  const kuwait = outline(GULF, "kuwait");
  const fc = at(GULF, 47.36, 30.33);
  const taps: V3[] = [at(GULF, 47.62, 29.98), at(GULF, 47.8, 29.86), at(GULF, 47.52, 29.82)];
  return {
    sheet: GULF,
    cam,
    wash: "#7a2a1c",
    washK: 0.8,
    filter: BLOOD,
    svg: (P) => (
      <>
        <path d={pathOf(P, outline(GULF, "iraq"), true)} fill="#c1272d" opacity={0.2} />
        <path d={pathOf(P, kuwait, true)} fill="#3f8f5a" opacity={0.3} />
        <Border P={P} pts={kuwait} grow={u / 0.6} w={2.6} color="#f4f1ea" />
        <path d={pathOf(P, RUMAILA, true)} fill="#0b0708" opacity={0.85 * ease(u / 0.5)} stroke="#f2b23a" strokeWidth={3} filter="url(#glow)" />
        <Ring P={P} c={fc} r={0.13} grow={(u - 0.2) / 0.6} spin={u * 0.5} n={40} w={0.008} color="#f2b23a" />
        {taps.map((a, i) => (
          <Route key={i} P={P} a={a} b={[fc[0], 0, fc[2] + (i - 1) * 0.03]} grow={(u - 1.0 - i * 0.3) / 0.7} lift={0.04} />
        ))}
      </>
    ),
    html: (P) => (
      <>
        <Pin P={P} p={fc} text="Rumaila oil field" k={(u - 0.4) / 0.3} color="#f2b23a" fg="#14080c" up={150} size={30} />
        <Strip x={P(at(GULF, 46.1, 31.0)).x} y={P(at(GULF, 46.1, 31.0)).y} text="IRAQ" k={(u - 0.1) / 0.25} size={38} />
        <Strip x={P(at(GULF, 47.75, 29.3)).x} y={P(at(GULF, 47.75, 29.3)).y} text="KUWAIT" k={(u - 0.3) / 0.25} rot={3} size={38} />
        <Strip x={1300} y={300} text={"\u201CSTOLEN OIL\u201D"} k={(u - 1.5) / 0.25} rot={-4} size={54} bg="#c1272d" fg="#fff" />
        <Tag x={1300} y={372} text={"Iraq\u2019s accusation \u00B7 July 1990"} k={(u - 1.8) / 0.3} size={30} />
        <Slug text="ARCHIVE 12 // THE BORDER FIELD" />
      </>
    ),
  };
};
// "and Kuwait was conquered in no time at all."
export const shotConquest = (u: number, t: number): Shot => {
  const f = at(GULF, 47.5, 29.6);
  const cam = drift(
    camAt(
      [
        { t: 0, pos: [f[0] - 0.5, 1.9, f[2] + 1.5], look: [f[0], 0, f[2] - 0.15], fov: 36, roll: -6 },
        { t: 1.6, pos: [f[0] + 0.05, 0.8, f[2] + 0.95], look: [f[0] + 0.05, 0, f[2] - 0.02], fov: 34, roll: -2 },
        { t: 3.3, pos: [f[0] + 0.1, 0.72, f[2] + 0.86], look: [f[0] + 0.05, 0, f[2] - 0.02], fov: 33, roll: -1 },
      ],
      u,
    ),
    t,
    0.003,
  );
  const kuwait = outline(GULF, "kuwait");
  const starts: V3[] = [at(GULF, 46.75, 30.75), at(GULF, 47.55, 30.6), at(GULF, 46.45, 29.95)];
  const taken = ease((u - 0.9) / 0.9);
  return {
    sheet: GULF,
    cam,
    wash: "#8a2620",
    washK: 0.84,
    filter: BLOOD,
    svg: (P) => (
      <>
        <path d={pathOf(P, outline(GULF, "iraq"), true)} fill="#c1272d" opacity={0.3} />
        <path d={pathOf(P, kuwait, true)} fill="#3f8f5a" opacity={0.32 * (1 - taken)} />
        <path d={pathOf(P, kuwait, true)} fill="#e0262e" opacity={0.62 * taken} filter="url(#glow)" />
        <Border P={P} pts={kuwait} grow={1} w={2.8} color={taken > 0.5 ? "#ffd0c8" : "#f4f1ea"} />
        {starts.map((a, i) => (
          <Route key={i} P={P} a={a} b={[KUWAIT_CITY[0] - 0.05 + i * 0.02, 0, KUWAIT_CITY[2] - 0.03 * i]} grow={(u - 0.15 - i * 0.2) / 0.8} lift={0.04} />
        ))}
      </>
    ),
    html: (P) => (
      <>
        <Pin P={P} p={KUWAIT_CITY} text="Kuwait City" k={(u - 0.5) / 0.3} up={70} size={28} />
        <Strip x={P(at(GULF, 45.9, 30.9)).x} y={P(at(GULF, 45.9, 30.9)).y} text="IRAQ" k={u / 0.25} size={38} />
        <Strip x={1240} y={330} text="CONQUERED" k={(u - 1.7) / 0.22} rot={-5} size={84} bg="#c1272d" fg="#fff" />
        <Tag x={1240} y={430} text={"2\u20134 August 1990 \u00B7 about two days"} k={(u - 2.0) / 0.3} size={32} />
        <Slug text="ARCHIVE 14 // KUWAIT" />
      </>
    ),
  };
};
```

### `template/src/gulf/mapdata.ts`
*26 lines · 7,106 bytes*

```typescript
// Hand-plotted outlines (lon, lat) shared with the 2D sample.
// @ts-nocheck
export const GEO={
  iraq:[[39.2,32.15],[38.8,33.37],[40.9,34.4],[41.2,34.75],[41.4,35.6],[41.3,36.35],[42.35,37.1],[43.0,37.35],[44.2,37.2],[44.8,37.15],[45.0,36.5],[45.4,35.95],[46.0,35.7],[46.3,35.1],[45.7,34.55],[45.4,33.95],[46.2,32.95],[47.4,32.4],[47.85,31.8],[47.7,31.0],[48.0,30.45],[48.55,29.95],[48.1,29.95],[47.95,30.0],[47.7,30.1],[47.1,30.0],[46.55,29.1],[44.72,29.2],[42.08,31.1],[40.4,31.95]],
  kuwait:[[46.55,29.1],[47.1,30.0],[47.7,30.1],[47.95,30.0],[48.1,29.95],[48.2,29.6],[47.95,29.6],[47.75,29.4],[48.0,29.35],[48.1,29.0],[48.4,28.55],[47.7,28.53],[47.45,29.0]],
  iran:[[44.8,37.15],[44.4,38.0],[44.05,39.4],[44.8,39.7],[46.1,38.9],[46.9,39.2],[48.0,39.7],[48.3,39.0],[48.9,38.4],[49.0,37.6],[50.1,37.4],[51.2,36.75],[52.6,36.75],[53.9,36.9],[53.9,37.35],[54.8,37.45],[56.2,38.1],[57.3,38.2],[59.3,37.5],[61.1,36.65],[61.2,35.6],[61.1,34.6],[60.5,33.7],[60.9,31.5],[61.8,31.0],[60.85,29.85],[61.9,28.5],[62.8,28.2],[63.2,27.2],[62.8,26.6],[61.6,25.2],[58.9,25.5],[57.3,25.8],[56.9,27.0],[56.3,27.15],[55.6,26.75],[54.6,26.55],[53.4,26.85],[52.5,27.5],[51.4,27.95],[50.85,28.9],[50.6,29.5],[50.1,30.2],[49.5,30.15],[48.9,30.35],[48.55,29.95],[48.0,30.45],[47.7,31.0],[47.85,31.8],[47.4,32.4],[46.2,32.95],[45.4,33.95],[45.7,34.55],[46.3,35.1],[46.0,35.7],[45.4,35.95],[45.0,36.5]],
  saudi:[[34.95,29.35],[36.05,29.2],[37.5,30.0],[38.0,30.5],[37.0,31.5],[39.2,32.15],[40.4,31.95],[42.08,31.1],[44.72,29.2],[46.55,29.1],[47.45,29.0],[47.7,28.53],[48.4,28.55],[48.6,28.3],[48.9,27.7],[49.3,27.3],[50.0,26.7],[50.15,26.1],[50.3,25.4],[50.8,24.8],[51.0,24.55],[51.6,24.2],[52.6,22.95],[55.15,22.65],[55.65,22.0],[55.0,20.0],[52.0,19.0],[49.1,18.6],[48.2,18.15],[47.4,17.1],[46.4,17.25],[45.4,17.35],[44.6,17.45],[43.4,17.55],[43.15,16.7],[42.8,16.4],[42.3,17.1],[41.2,18.6],[40.1,20.2],[39.1,21.4],[38.6,22.9],[37.3,24.3],[36.6,25.9],[35.2,28.0],[34.8,28.6]],
  jordan:[[34.95,29.35],[36.05,29.2],[37.5,30.0],[38.0,30.5],[37.0,31.5],[39.2,32.15],[38.8,33.37],[36.85,32.3],[35.75,32.75],[35.55,32.4],[35.5,31.5],[35.4,31.0],[35.0,29.55]],
  israel:[[34.9,29.5],[35.0,29.55],[35.4,31.0],[35.5,31.5],[35.55,32.4],[35.75,32.75],[35.65,33.25],[35.1,33.1],[34.95,32.8],[34.6,31.9],[34.25,31.3]],
  lebanon:[[35.1,33.1],[35.5,33.9],[35.8,34.6],[36.35,34.65],[36.6,34.2],[35.85,33.4],[35.65,33.25]],
  syria:[[35.65,33.25],[35.85,33.4],[36.6,34.2],[36.35,34.65],[35.8,34.6],[35.95,35.6],[36.15,36.0],[36.65,36.25],[36.7,36.8],[38.0,36.85],[39.2,36.7],[40.7,37.1],[42.35,37.1],[41.3,36.35],[41.4,35.6],[41.2,34.75],[40.9,34.4],[38.8,33.37],[36.85,32.3],[35.75,32.75]],
  turkey:[[36.15,36.0],[36.15,36.6],[35.5,36.6],[34.6,36.8],[33.7,36.15],[32.6,36.1],[31.0,36.85],[30.5,36.3],[29.2,36.3],[28.0,36.6],[27.3,37.0],[27,38.5],[26.3,39.5],[26,40.5],[28.2,41.5],[29.2,41.2],[31.3,41.1],[33.3,42.0],[35.2,41.7],[36.5,41.25],[38.3,40.95],[40.3,41.0],[41.6,41.55],[42.6,41.5],[43.5,41.1],[43.6,40.2],[44.8,39.7],[44.05,39.4],[44.4,38.0],[44.8,37.15],[44.2,37.2],[43.0,37.35],[42.35,37.1],[40.7,37.1],[39.2,36.7],[38.0,36.85],[36.7,36.8],[36.65,36.25]],
  egypt:[[25,31.6],[27.4,31.2],[29.0,30.85],[30.3,31.4],[31.1,31.6],[32.3,31.25],[33.6,31.05],[34.25,31.3],[34.9,29.5],[34.85,29.45],[34.5,28.4],[34.2,27.75],[33.3,28.4],[33.0,29.0],[32.75,29.7],[32.55,29.95],[32.4,29.4],[32.7,28.7],[33.3,27.9],[33.8,27.2],[34.4,26.0],[35.6,23.9],[36.9,22.0],[25,22]],
  uae:[[51.6,24.2],[52.6,24.15],[53.5,24.1],[54.5,24.4],[55.3,25.3],[56.05,26.05],[56.3,25.6],[56.0,24.9],[55.8,24.2],[55.15,22.65],[52.6,22.95]],
  oman:[[56.3,25.6],[56.6,24.5],[57.6,23.8],[58.6,23.6],[59.8,22.5],[59.3,21.4],[58.5,20.4],[57.8,18.9],[56.3,17.9],[55.0,17.0],[53.1,16.6],[52.0,19.0],[55.0,20.0],[55.65,22.0],[55.15,22.65],[55.8,24.2],[56.0,24.9]],
  yemen:[[53.1,16.6],[52.2,15.6],[50,14.8],[48.7,14.0],[46.5,13.4],[45,12.8],[43.4,12.7],[43.2,13.6],[42.8,15.6],[42.8,16.4],[43.15,16.7],[43.4,17.55],[44.6,17.45],[45.4,17.35],[46.4,17.25],[47.4,17.1],[48.2,18.15],[49.1,18.6],[52.0,19.0]],
  qatar:[[50.8,24.8],[51.0,24.55],[51.6,24.6],[51.6,25.3],[51.5,25.95],[51.25,26.15],[50.85,25.6]]};
export const SEAS=[
  [[48.55,29.95],[48.9,30.35],[49.5,30.15],[50.1,30.2],[50.6,29.5],[50.85,28.9],[51.4,27.95],[52.5,27.5],[53.4,26.85],[54.6,26.55],[55.6,26.75],[56.3,27.15],[56.9,27.0],[57.3,25.8],[58.9,25.5],[61.6,25.2],[64,25.3],[66.5,25.4],[70,24],[70,6],[43.3,6],[43.4,12.7],[45,12.8],[46.5,13.4],[48.7,14.0],[50,14.8],[52.2,15.6],[53.1,16.6],[55,17],[56.3,17.9],[57.8,18.9],[58.5,20.4],[59.3,21.4],[59.8,22.5],[58.6,23.6],[57.6,23.8],[56.6,24.5],[56.3,25.6],[56.4,26.35],[56.05,26.05],[55.3,25.3],[54.5,24.4],[53.5,24.1],[52.6,24.15],[51.6,24.2],[51.6,24.6],[51.6,25.3],[51.5,25.95],[51.25,26.15],[50.85,25.6],[50.8,24.8],[50.3,25.4],[50.15,26.1],[50.0,26.7],[49.3,27.3],[48.9,27.7],[48.6,28.3],[48.4,28.55],[48.1,29.0],[48.0,29.35],[47.75,29.4],[47.95,29.6],[48.2,29.6],[48.1,29.95]],
  [[34.95,29.55],[34.8,28.6],[35.2,28.0],[36.6,25.9],[37.3,24.3],[38.6,22.9],[39.1,21.4],[40.1,20.2],[41.2,18.6],[42.3,17.1],[42.8,15.6],[43.2,13.6],[43.4,12.7],[43.3,6],[40,6],[41.2,14.6],[39.6,15.6],[38.6,18.0],[37.4,18.8],[37.2,21.0],[36.9,22.0],[35.6,23.9],[34.4,26.0],[33.8,27.2],[33.3,27.9],[32.7,28.7],[32.4,29.4],[32.55,29.95],[32.75,29.7],[33.0,29.0],[33.3,28.4],[34.2,27.75],[34.5,28.4],[34.85,29.45]],
  [[20,31.9],[25.2,31.5],[27.4,31.2],[29.0,30.85],[30.3,31.4],[31.1,31.6],[32.3,31.25],[33.6,31.05],[34.25,31.3],[34.6,31.9],[34.95,32.8],[35.1,33.1],[35.5,33.9],[35.8,34.6],[35.95,35.6],[36.15,36.0],[36.15,36.6],[35.5,36.6],[34.6,36.8],[33.7,36.15],[32.6,36.1],[31.0,36.85],[30.5,36.3],[29.2,36.3],[28.0,36.6],[27.3,37.0],[27,38.5],[26.3,39.5],[20,40]],
  [[27.9,42],[28.2,41.5],[29.2,41.2],[31.3,41.1],[33.3,42.0],[35.2,41.7],[36.5,41.25],[38.3,40.95],[40.3,41.0],[41.6,41.6],[41.5,42.6],[39.5,43.6],[38,44.4],[36,46],[28,46]],
  [[49.0,37.6],[50.1,37.4],[51.2,36.75],[52.6,36.75],[53.9,36.9],[53.9,37.9],[53.6,39.2],[52.9,40.0],[53.4,40.9],[52.8,41.6],[52.4,42.6],[51.2,43.3],[50.0,44.5],[47.5,44.7],[47.4,43.2],[48.4,41.9],[49.3,40.9],[49.6,40.3],[49.0,39.4],[48.9,38.4]]];
export const ISLES=[[[32.3,34.9],[32.6,35.15],[33.6,35.35],[34.55,35.65],[34.0,35.05],[33.6,34.85],[33.0,34.6],[32.5,34.65]],[[50.45,26.25],[50.65,26.2],[50.65,25.85],[50.5,25.85]],[[55.8,26.95],[56.25,26.9],[55.9,26.7],[55.4,26.6]],[[53.0,12.6],[54.4,12.7],[54.5,12.4],[53.4,12.3]]];
export const RIVERS=[[[42.35,37.1],[43.1,36.35],[43.5,35.0],[44.0,34.1],[44.4,33.35],[45.1,32.9],[45.8,32.5],[46.7,31.7],[47.4,31.0],[47.8,30.5],[48.4,30.05]],[[38.0,36.85],[38.4,36.2],[38.9,35.85],[40.2,35.1],[40.9,34.4],[42.3,34.0],[43.3,33.6],[43.9,33.1],[44.3,32.5],[45.3,31.3],[46.6,30.95],[47.4,31.0]],[[31.2,31.5],[31.2,30.1],[30.9,28.5],[31.6,26.6],[32.7,26.0],[32.6,25.0],[32.9,24.0],[32.5,22.0]]];
export const NAMES={turkey:[35,39.2,'TURKEY',30],syria:[38.4,35.2,'SYRIA',20],jordan:[36.7,30.9,'JORDAN',15],egypt:[29.5,27.4,'EGYPT',30],saudi:[44.5,24.2,'SAUDI ARABIA',34],iran:[54.5,32.6,'IRAN',40],yemen:[47.5,15.6,'YEMEN',22],oman:[56.8,20.6,'OMAN',20],uae:[54,23.6,'UAE',12]};
```

### `template/src/gulf/props.tsx`
*164 lines · 7,493 bytes*

```tsx
// Toon-shaded props for the film, built from simple solids. Each has its origin on the floor at its centre.
// Parts only touch or sit a few millimetres proud of each other (coplanar overlaps flicker).
import React from "react";
import * as THREE from "three";
import { M, boxG, canvasTex, cylG, sphG } from "../inkbeat/core/kit";
import type { V3 } from "../inkbeat/types";

type GP = { p?: V3; yaw?: number; s?: number; children?: React.ReactNode };
const G: React.FC<GP> = ({ p = [0, 0, 0], yaw = 0, s = 1, children }) => (
  <group position={p} rotation={[0, yaw, 0]} scale={s}>
    {children}
  </group>
);
const HALF = Math.PI / 2;

/** a stubby cartoon tank, about 1.5 long (x), 0.8 wide, 0.8 tall; the gun points along +x */
export const Tank: React.FC<GP & { color?: string; gun?: number }> = ({ color = "#6f7d45", gun = 0, ...g }) => {
  const dark = "#4d5a30";
  const wheels = [-0.5, -0.25, 0, 0.25, 0.5];
  return (
    <G {...g}>
      {[-1, 1].map((sd) => (
        <group key={sd} position={[0, 0, sd * 0.33]}>
          <M g={boxG(1.2, 0.26, 0.2)} c="#2e2b2f" p={[0, 0.15, 0]} />
          <M g={cylG(0.13, 0.13, 0.2, 18)} c="#2e2b2f" p={[0.6, 0.15, 0]} r={[HALF, 0, 0]} />
          <M g={cylG(0.13, 0.13, 0.2, 18)} c="#2e2b2f" p={[-0.6, 0.15, 0]} r={[HALF, 0, 0]} />
          {wheels.map((x) => (
            <M key={x} g={cylG(0.085, 0.085, 0.03, 14)} c="#8a8f86" p={[x, 0.15, sd * 0.11]} r={[HALF, 0, 0]} />
          ))}
        </group>
      ))}
      <M g={boxG(1.3, 0.2, 0.46)} c={color} p={[0, 0.36, 0]} />
      <M g={boxG(1.5, 0.05, 0.88)} c={dark} p={[0, 0.485, 0]} />
      <M g={cylG(0.27, 0.33, 0.24, 20)} c={color} p={[-0.08, 0.63, 0]} />
      <M g={cylG(0.1, 0.1, 0.04, 14)} c={dark} p={[-0.16, 0.77, 0.08]} />
      <group position={[0.1, 0.64, 0]} rotation={[0, 0, (gun * Math.PI) / 180]}>
        <M g={cylG(0.045, 0.05, 0.75, 12)} c={dark} p={[0.42, 0, 0]} r={[0, 0, -HALF]} />
        <M g={cylG(0.065, 0.065, 0.12, 12)} c="#2e2b2f" p={[0.82, 0, 0]} r={[0, 0, -HALF]} />
      </group>
    </G>
  );
};

/** a wooden shipping crate, side `size`, with plank bands and an optional painted stamp on the front */
export const Crate: React.FC<GP & { size?: number; stamp?: string }> = ({ size = 0.9, stamp, ...g }) => {
  const h = size / 2, b = size * 0.11;
  const tex = stamp
    ? canvasTex(`stamp${stamp}`, 1024, 320, (c, w, hh) => {
        c.font = "800 190px Poppins";
        c.textAlign = "center";
        c.textBaseline = "middle";
        c.strokeStyle = "#c2251f";
        c.fillStyle = "#c2251f";
        c.lineWidth = 22;
        c.strokeRect(20, 20, w - 40, hh - 40);
        let fs = 190;
        while (c.measureText(stamp).width > w * 0.84 && fs > 20) c.font = `800 ${(fs -= 8)}px Poppins`;
        c.fillText(stamp, w / 2, hh / 2 + 8);
      })
    : null;
  return (
    <G {...g}>
      <M g={boxG(size, size, size)} c="#c69256" tex="planks" p={[0, h, 0]} />
      {[-1, 1].map((sy) => (
        <React.Fragment key={sy}>
          <M g={boxG(size + 0.04, b, size + 0.04)} c="#9a6a38" p={[0, h + sy * (h - b / 2 + 0.006), 0]} />
        </React.Fragment>
      ))}
      {[-1, 1].flatMap((sx) => [-1, 1].map((sz) => <M key={`${sx}${sz}`} g={boxG(b, size - 2 * b, b)} c="#9a6a38" p={[sx * (h - b / 2 + 0.02), h, sz * (h - b / 2 + 0.02)]} />))}
      {tex ? (
        <mesh position={[0, h, h + 0.006]} rotation={[0, 0, -0.14]} userData={{ outline: false }}>
          <planeGeometry args={[size * 0.74, size * 0.23]} />
          <meshBasicMaterial map={tex} transparent alphaTest={0.4} toneMapped={false} />
        </mesh>
      ) : null}
    </G>
  );
};

/** an office desk 1.9 wide, 0.78 high, 0.85 deep: a top on two drawer pedestals with brass knobs (front = +z) */
export const Desk: React.FC<GP> = (g) => (
  <G {...g}>
    <M g={boxG(1.9, 0.07, 0.85)} c="#7a4a2c" tex="wood" p={[0, 0.745, 0]} />
    {[-1, 1].map((sd) => (
      <group key={sd} position={[sd * 0.66, 0, 0]}>
        <M g={boxG(0.5, 0.7, 0.75)} c="#633a22" tex="wood" p={[0, 0.36, 0]} />
        {[0.56, 0.36, 0.16].map((y) => (
          <React.Fragment key={y}>
            <M g={boxG(0.42, 0.16, 0.02)} c="#7a4a2c" p={[0, y, 0.386]} />
            <M g={sphG(0.022, 12)} c="#d9aa3c" p={[0, y, 0.41]} />
          </React.Fragment>
        ))}
      </group>
    ))}
    <M g={boxG(0.8, 0.5, 0.03)} c="#5a331e" p={[0, 0.45, -0.34]} />
  </G>
);

/** a 1990 tube TV on a small stand, about 1.25 tall in all; `screen` is the glass colour (emissive) */
export const TV: React.FC<GP & { screen?: string }> = ({ screen = "#5f8fb8", ...g }) => (
  <G {...g}>
    <M g={boxG(0.8, 0.05, 0.5)} c="#6b4b3b" tex="wood" p={[0, 0.55, 0]} />
    {[-1, 1].flatMap((sx) => [-1, 1].map((sz) => <M key={`${sx}${sz}`} g={boxG(0.05, 0.525, 0.05)} c="#5a3a2b" p={[sx * 0.34, 0.2625, sz * 0.2]} />))}
    <M g={boxG(0.74, 0.56, 0.42)} c="#4a4650" p={[0, 0.855, 0]} />
    <M g={boxG(0.5, 0.4, 0.2)} c="#3b3840" p={[0, 0.86, -0.3]} />
    <M g={boxG(0.5, 0.4, 0.02)} c={screen} e={screen} ei={0.55} p={[-0.08, 0.875, 0.216]} />
    {[0.99, 0.9].map((y) => (
      <M key={y} g={cylG(0.03, 0.03, 0.025, 12)} c="#c9c4b8" p={[0.28, y, 0.22]} r={[HALF, 0, 0]} />
    ))}
    <M g={cylG(0.008, 0.008, 0.45, 6)} c="#8a8f96" p={[-0.12, 1.33, -0.1]} r={[0, 0, 0.45]} />
    <M g={cylG(0.008, 0.008, 0.45, 6)} c="#8a8f96" p={[0.12, 1.33, -0.1]} r={[0, 0, -0.45]} />
  </G>
);

/** a red desk telephone, about 0.3 wide (sits on a surface) */
export const Phone: React.FC<GP> = (g) => (
  <G {...g}>
    <M g={boxG(0.3, 0.07, 0.22)} c="#c2302b" p={[0, 0.035, 0]} />
    <M g={boxG(0.24, 0.05, 0.16)} c="#c2302b" p={[0, 0.095, -0.01]} />
    <M g={cylG(0.055, 0.055, 0.012, 16)} c="#f2ead8" p={[0, 0.127, 0]} />
    <M g={boxG(0.34, 0.045, 0.06)} c="#a32622" p={[0, 0.17, -0.02]} />
    {[-1, 1].map((sd) => (
      <M key={sd} g={cylG(0.045, 0.05, 0.07, 14)} c="#a32622" p={[sd * 0.15, 0.14, -0.02]} />
    ))}
  </G>
);

/** a stack of banknote bundles, n high */
export const Cash: React.FC<GP & { n?: number }> = ({ n = 6, ...g }) => (
  <G {...g}>
    {Array.from({ length: n }, (_, i) => (
      <group key={i} position={[((i * 7) % 3) * 0.012 - 0.012, 0.045 + i * 0.09, 0]} rotation={[0, ((i * 5) % 4) * 0.05 - 0.07, 0]}>
        <M g={boxG(0.42, 0.085, 0.2)} c="#8fc27a" />
        <M g={boxG(0.08, 0.089, 0.204)} c="#f2ead8" />
      </group>
    ))}
  </G>
);

const arrowCache = new Map<string, THREE.BufferGeometry>();
/** a flat arrow lying on a surface from a to b (world x, z), raised y */
export const GroundArrow: React.FC<{ a: [number, number]; b: [number, number]; y: number; w?: number; color?: string; grow?: number }> = ({ a, b, y, w = 0.14, color = "#d8262c", grow = 1 }) => {
  const dx = b[0] - a[0], dz = b[1] - a[1];
  const len = Math.hypot(dx, dz) * Math.max(0.001, Math.min(1, grow));
  const head = Math.min(len * 0.5, w * 2.2);
  const sh = new THREE.Shape();
  sh.moveTo(0, -w / 2);
  sh.lineTo(len - head, -w / 2);
  sh.lineTo(len - head, -w * 1.1);
  sh.lineTo(len, 0);
  sh.lineTo(len - head, w * 1.1);
  sh.lineTo(len - head, w / 2);
  sh.lineTo(0, w / 2);
  sh.closePath();
  const key = `${len.toFixed(2)}|${w}`;
  let geo = arrowCache.get(key);
  if (!geo) {
    if (arrowCache.size > 400) arrowCache.clear();
    geo = new THREE.ExtrudeGeometry(sh, { depth: 0.03, bevelEnabled: false });
    geo.rotateX(-HALF);
    arrowCache.set(key, geo);
  }
  return <M g={geo} c={color} p={[a[0], y, a[1]]} r={[0, Math.atan2(-dz, dx), 0]} cast={false} />;
};
```

## 6. Inkbeat Engine — Types & Utilities

### `template/src/inkbeat/types.ts`
*5 lines · 293 bytes*

```typescript
// Shared types.
export type V3 = [number, number, number];
export type Eyes = "open" | "wide" | "half" | "closed" | "squint" | "angry";
export type Mouth = "smile" | "grin" | "open" | "yell" | "flat" | "frown" | "o" | "smirk";
export type Hat = "none" | "cap" | "flat" | "beanie" | "sunhat";
```

### `template/src/inkbeat/util.ts`
*14 lines · 636 bytes*

```typescript
// Small math / color helpers.
export const lerp = (a: number, b: number, u: number) => a + (b - a) * u;
const hex = (c: string) => [1, 3, 5].map((i) => parseInt(c.slice(i, i + 2), 16));
export const clamp = (v: number, a = 0, b = 1) => Math.min(b, Math.max(a, v));
export const smooth = (t: number, a: number, b: number) => {
  const u = clamp((t - a) / (b - a));
  return u * u * (3 - 2 * u);
};
export const mix = (a: string, b: string, u: number) => {
  const A = hex(a);
  const B = hex(b);
  const v = A.map((x, i) => Math.round(lerp(x, B[i], clamp(u))));
  return `#${v.map((x) => x.toString(16).padStart(2, "0")).join("")}`;
};
```

## 7. Inkbeat Engine — Core (`src/inkbeat/core/`)

### `template/src/inkbeat/core/View.tsx`
*92 lines · 3,874 bytes*

```tsx
// One world through one camera: LookLights (hemisphere + shadowed key + rim + fill + fog + toon tint) for the mood,
// a lens-side fill, an optional sky dome, your scene, and the post chain (ink, grade, bloom, DOF, vignette).
// A pure function of its props: the camera is set every render, the shadow box is snapped (core/shadows.ts).
import { useFrame, useThree } from "@react-three/fiber";
import { ThreeCanvas } from "@remotion/three";
import React from "react";
import * as THREE from "three";
import { applyToon, LookLights, LookSky } from "../lookdev/LookRig";
import { PostFX } from "../post/PostFX";
import type { V3 } from "../types";
import { moodOf } from "./moods";
import type { MoodPreset } from "./moods";
import { shotLight } from "./shadows"; // also patches three's screen-locked PCF dither
import type { Cam } from "./shadows";

export type { Cam };

const CamSet: React.FC<{ cam: Cam; far: number }> = ({ cam, far }) => {
  const { camera } = useThree();
  const c = camera as THREE.PerspectiveCamera;
  c.fov = cam.fov;
  c.near = 0.02;
  c.far = far;
  c.position.set(...cam.pos);
  const dir = new THREE.Vector3(...cam.look).sub(c.position).normalize();
  c.up.copy(new THREE.Vector3(0, 1, 0).applyAxisAngle(dir, ((cam.roll ?? 0) * Math.PI) / 180));
  c.lookAt(...cam.look);
  c.updateProjectionMatrix();
  return null;
};
const ToonSync: React.FC<{ look: MoodPreset }> = ({ look }) => {
  useFrame(() => applyToon(look), 0);
  return null;
};
const CamFill: React.FC<{ cam: Cam; color: string; intensity: number }> = ({ cam, color, intensity }) => {
  const target = React.useMemo(() => new THREE.Object3D(), []);
  target.position.set(...cam.look);
  target.updateMatrixWorld();
  const d = new THREE.Vector3(...cam.pos).sub(new THREE.Vector3(...cam.look));
  const side = new THREE.Vector3(0, 1, 0).cross(d).normalize();
  const p = new THREE.Vector3(...cam.pos).addScaledVector(side, d.length() * 0.3).add(new THREE.Vector3(0, d.length() * 0.35, 0));
  return (
    <>
      <primitive object={target} />
      <directionalLight position={[p.x, p.y, p.z]} target={target} color={color} intensity={intensity} />
    </>
  );
};

export type ViewProps = {
  mood: string | MoodPreset;
  cam: Cam;
  t: number;
  /** subject point for depth of field */
  focus?: V3;
  /** max DOF blur px at 1080 wide: wide 0.6, medium 1.4, close 2.4, macro 3.0 */
  blur?: number;
  /** extra exposure (stops) */
  exposure?: number;
  /** draw the sky dome (exteriors) */
  sky?: boolean;
  width?: number;
  height?: number;
  children?: React.ReactNode;
  style?: React.CSSProperties;
};

export const View: React.FC<ViewProps> = ({ mood: m, cam, t, focus, blur = 1.4, exposure = 0, sky = true, width = 1080, height = 1920, children, style }) => {
  const mood = typeof m === "string" ? moodOf(m) : m;
  const L = shotLight(mood, cam);
  const fd = Math.max(0.2, new THREE.Vector3(...cam.pos).distanceTo(new THREE.Vector3(...(focus ?? cam.look))));
  const P = mood.post;
  const k = width / 1080; // post px values are authored at 1080 wide
  const post = {
    ...P,
    outline: { ...P.outline, widthPx: P.outline.widthPx * k },
    dof: { enabled: blur > 0, focusDistance: fd, focusRange: fd * 2.2, maxBlurPx: blur * k },
    bloom: { ...P.bloom, radiusPx: P.bloom.radiusPx * k },
    grade: { ...P.grade, exposure: P.grade.exposure + exposure },
  };
  return (
    <ThreeCanvas width={width} height={height} shadows flat style={{ position: "absolute", inset: 0, ...style }}>
      <CamSet cam={cam} far={600} />
      <LookLights look={L.look} center={L.center} extent={L.extent} fog />
      <ToonSync look={L.look} />
      <CamFill cam={cam} color={mood.camFill.color} intensity={mood.camFill.intensity} />
      {sky ? <LookSky look={L.look} t={t} cloudSeed={3} /> : null}
      {children}
      <PostFX settings={post} />
    </ThreeCanvas>
  );
};
```

### `template/src/inkbeat/core/captions.tsx`
*58 lines · 2,795 bytes*

```tsx
// Burned-in Shorts captions: 1–2 lowercase words per chunk (2 when both are short and not across a sentence end),
// swapped instantly on each chunk's onset, shown 2 frames early, held until the next onset; spoken punctuation kept.
// A heavy geometric sans (Poppins ExtraBold) 92 px at 1080 wide, a heavy dark stroke drawn under the fill, a soft
// shadow, centered at 70% of the frame height. Every word is white by default. An accent color is optional: pass
// `accentColor` and the few key words in `accent` (at most one per chunk, about one per sentence).
import React from "react";

export type Word = [string, number, number]; // text, onset s, end s
export type Chunk = { words: string[]; a: number; b: number };
const letters = (w: string) => w.replace(/[^a-z0-9]/gi, "").length;

export const makeChunks = (words: Word[], pictureEnd: number, fps = 30): Chunk[] => {
  const out: Chunk[] = [];
  let i = 0;
  while (i < words.length) {
    const w = words[i];
    const n = words[i + 1];
    const endsSentence = /[.?!,]$/.test(w[0]);
    const two = !!n && !endsSentence && letters(w[0]) <= 4 && letters(n[0]) <= 5 && letters(w[0]) + letters(n[0]) <= 9;
    const ws = two ? [w[0], n[0]] : [w[0]];
    out.push({ words: ws.map((x) => x.toLowerCase()), a: w[1] - 2 / fps, b: 0 });
    i += ws.length;
  }
  out.forEach((c, k) => (c.b = k + 1 < out.length ? out[k + 1].a : pictureEnd));
  return out;
};

const norm = (w: string) => w.toLowerCase().replace(/[^a-z0-9'-]/g, "");

export const Captions: React.FC<{
  chunks: Chunk[];
  t: number;
  /** optional: key words drawn in `accentColor` (normalized, lowercase); no effect while accentColor is white */
  accent?: Set<string>;
  accentColor?: string;
  /** hide after this time (the last word's end + ~0.35 s) */
  until?: number;
  width?: number;
  height?: number;
}> = ({ chunks, t, accent = new Set(), accentColor = "#ffffff", until = Infinity, width = 1080, height = 1920 }) => {
  const c = chunks.find((x) => t >= x.a && t < x.b);
  if (!c || t > until) return null;
  const k = width / 1080;
  let used = false; // one accent word per chunk at most
  return (
    <div style={{ position: "absolute", left: 0, right: 0, top: height * 0.7 - 70 * k, height: 140 * k, display: "flex", justifyContent: "center", alignItems: "center", gap: 26 * k }}>
      {c.words.map((w, i) => {
        const key = !used && accent.has(norm(w));
        if (key) used = true;
        return (
          <span key={i} style={{ fontFamily: "Poppins", fontWeight: 800, fontSize: 92 * k, lineHeight: 1, color: key ? accentColor : "#ffffff", WebkitTextStroke: `${14 * k}px #120a10`, paintOrder: "stroke fill", textShadow: `0 ${8 * k}px ${18 * k}px rgba(0,0,0,0.55)` }}>
            {w}
          </span>
        );
      })}
    </div>
  );
};
```

### `template/src/inkbeat/core/castLight.tsx`
*67 lines · 2,799 bytes*

```tsx
// Per-character light rig: a small face key ~40° off the lens on the scene key's side and a warm rim opposite, so
// heads always have a lit and a shadow side and separate from the background (heads read flat without it).
// Placed before every render from the camera and the scene key, so stills and video frames agree.
import { useFrame, useThree } from "@react-three/fiber";
import React from "react";
import * as THREE from "three";
import type { V3 } from "../types";
import type { MoodPreset } from "./moods";

export type CastLightProps = {
  /** the head center (standing adult ≈ y 1.75 × height/1.8) */
  at: V3;
  /** camera position */
  cam: V3;
  mood: MoodPreset;
  /** master multiplier (0 = off, keeps the lights mounted: a constant light count avoids shader recompiles) */
  k?: number;
  rimBack?: number;
  rimUp?: number;
  rimSide?: number;
  fillDist?: number;
  fillUp?: number;
  fillSide?: number;
};

const norm2 = (x: number, z: number): [number, number] => {
  const l = Math.hypot(x, z) || 1;
  return [x / l, z / l];
};

export const castLightRig = (at: V3, cam: V3, o: Partial<CastLightProps> = {}, keySide = -1) => {
  const [fx, fz] = norm2(cam[0] - at[0], cam[2] - at[2]); // toward the lens (horizontal)
  const sx = -fz; // screen-right of the lens looking at the anchor
  const sz = fx;
  const rb = o.rimBack ?? 0.85;
  const ru = o.rimUp ?? 0.55;
  const rs = o.rimSide ?? 0.35 * -keySide; // rim opposite the face key: the shadow side keeps a warm edge
  const fd = o.fillDist ?? 1.05;
  const fu = o.fillUp ?? 0.5;
  const fs = o.fillSide ?? 0.9 * keySide;
  const rim: V3 = [at[0] - fx * rb + sx * rs, at[1] + ru, at[2] - fz * rb + sz * rs];
  const fill: V3 = [at[0] + fx * fd + sx * fs, at[1] + fu, at[2] + fz * fd + sz * fs];
  return { rim, fill };
};

const keySideOf = (dir: V3, at: V3, cam: V3): number => {
  const [fx, fz] = norm2(cam[0] - at[0], cam[2] - at[2]);
  const s = dir[0] * -fz + dir[2] * fx; // dot(keyDir, screen-right)
  return Math.abs(s) < 1e-3 ? -1 : Math.sign(s);
};

export const CastLight: React.FC<CastLightProps> = ({ at, cam, mood, k = 1, ...o }) => {
  const rimRef = React.useRef<THREE.PointLight>(null);
  const fillRef = React.useRef<THREE.PointLight>(null);
  useThree();
  const P = castLightRig(at, cam, o, keySideOf(mood.lights.key.dir, at, cam));
  useFrame(() => {
    rimRef.current?.position.set(...P.rim);
    fillRef.current?.position.set(...P.fill);
  }, 0);
  return (
    <>
      <pointLight ref={rimRef} position={P.rim} color={mood.castLight.rim.color} intensity={mood.castLight.rim.intensity * k} distance={2.4} decay={2} />
      <pointLight ref={fillRef} position={P.fill} color={mood.castLight.fill.color} intensity={mood.castLight.fill.intensity * k} distance={3.0} decay={2} />
    </>
  );
};
```

### `template/src/inkbeat/core/frame.tsx`
*44 lines · 1,605 bytes*

```tsx
// Fonts (wait for them so no frame ever shows the fallback font) and motion-blur timing.
import React, { useState } from "react";
import { continueRender, delayRender, staticFile } from "remotion";

let fontsP: Promise<void> | null = null;
const loadFonts = () => {
  if (!fontsP)
    fontsP = Promise.all(
      [
        ["fonts/Poppins-ExtraBold.ttf", "800"],
        ["fonts/Poppins-Bold.ttf", "700"],
      ].map(([f, w]) =>
        new FontFace("Poppins", `url(${staticFile(f)})`, { weight: w })
          .load()
          .then((x) => {
            document.fonts.add(x);
          })
          .catch(() => undefined),
      ),
    ).then(() => undefined);
  return fontsP;
};
export const useFonts = () => {
  const [ready, setReady] = useState(false);
  const [h] = useState(() => delayRender("fonts"));
  React.useEffect(() => {
    loadFonts().then(() => {
      setReady(true);
      continueRender(h);
    });
  }, [h]);
  return ready;
};

/** MOTION BLUR. Register a second composition at SUB × fps with SUB × frames. Sub-frame k of output frame n is drawn at
 * frame position n + ((k + 0.5) / SUB) · shutter − shutter / 2 (shutter 0.5 = 180°). Key captions to n, not to the
 * sub-time, so text stays sharp. Then average with ffmpeg:
 *   ffmpeg -i sub.mp4 -vf "tmix=frames=4:weights='1 1 1 1',select='eq(mod(n\,4)\,3)',setpts=N/30/TB" -r 30 out.mp4 */
export const SUB = 4;
export const subFrame = (g: number, sub = SUB, shutter = 0.5) => {
  const n = Math.floor(g / sub);
  const k = g % sub;
  return { n, fp: Math.max(0, n + ((k + 0.5) / sub) * shutter - shutter / 2) };
};
```

### `template/src/inkbeat/core/ik.ts`
*67 lines · 4,653 bytes*

```typescript
// Props held IN the hand (never floating): the world position of a Character3D hand for a given arm pose (forward
// kinematics through the character's own arm chain, char/skeleton.ts), and an arm pose that lands the hand on a world
// target (deterministic grid search + refinement, memoized in a bounded cache). Put the prop at handWorld(...) and
// orient it from there. Pass the same `build` and `height` as the character, and its body yaw (bodyYawOf when the
// character uses faceCamera). Walking swings the arms, so solve hands on a standing pose.
//   const a = solveArm({ position, yaw, side: "R", target: cupHandle, height, build });
//   <Character3D ... pose={{ armR: a.arm, armRFwd: a.fwd }} />
import * as THREE from "three";
import type { Build } from "../char/family";
import { handLocal } from "../char/skeleton";
import type { ArmPose } from "../char/skeleton";
import type { V3 } from "../types";

/** world position of the hand center of an angle-posed arm. side "L"/"R" = the character's -x / +x arm. */
export const handWorld = (o: { position: V3; yaw: number; height?: number; pose: ArmPose; side: "L" | "R"; build?: Partial<Build> }): V3 => {
  const h = o.height ?? 1.7;
  const H = handLocal(o.pose, o.side, o.build);
  H.multiplyScalar(h).applyAxisAngle(new THREE.Vector3(0, 1, 0), o.yaw);
  return [o.position[0] + H.x, o.position[1] + H.y, o.position[2] + H.z];
};

const solveCache = new Map<string, { arm: [number, number]; fwd: number; err: number }>();
/** angle-pose an arm so its hand lands on `target` (err = remaining distance in meters; > 0.03 = out of reach) */
export const solveArm = (o: { position: V3; yaw: number; side: "L" | "R"; base?: ArmPose; target: V3; height?: number; build?: Partial<Build> }): { arm: [number, number]; fwd: number; err: number } => {
  const key = [JSON.stringify(o.build ?? {}), o.side, ...o.position, o.yaw, ...o.target, o.base?.lean ?? 0, o.base?.bob ?? 0, o.height ?? 1.7].map((v) => (typeof v === "number" ? v.toFixed(3) : v)).join("|");
  const hit = solveCache.get(key);
  if (hit) return hit;
  const f = (a: number, b: number, w: number) => {
    const pose: ArmPose = { ...(o.base ?? {}), ...(o.side === "L" ? { armL: [a, b] as [number, number], armLFwd: w } : { armR: [a, b] as [number, number], armRFwd: w }) };
    const hh = handWorld({ position: o.position, yaw: o.yaw, pose, side: o.side, height: o.height, build: o.build });
    return Math.hypot(hh[0] - o.target[0], hh[1] - o.target[1], hh[2] - o.target[2]);
  };
  let best = { a: 30, b: 30, w: 30, e: Infinity };
  for (let a = 0; a <= 170; a += 10) for (let b = 0; b <= 140; b += 14) for (let w = -40; w <= 170; w += 10) {
    const e = f(a, b, w);
    if (e < best.e) best = { a, b, w, e };
  }
  for (const st of [5, 2.5, 1.2])
    for (let i = 0; i < 3; i++)
      for (const [da, db, dw] of [[st, 0, 0], [-st, 0, 0], [0, st, 0], [0, -st, 0], [0, 0, st], [0, 0, -st]]) {
        const e = f(best.a + da, best.b + db, best.w + dw);
        if (e < best.e) best = { a: best.a + da, b: best.b + db, w: best.w + dw, e };
      }
  const r = { arm: [best.a, best.b] as [number, number], fwd: best.w, err: best.e };
  if (solveCache.size > 4000) solveCache.clear();
  solveCache.set(key, r);
  return r;
};

/** HOLD A PROP IN FRONT without covering the face. The family's chin sits at about 0.7 of the height (lower on kids),
 * so a hand raised to ~0.6 h puts a book or a phone in front of the face. Keep held props at chest or belly height
 * (up ≈ 0.42–0.5 h; kids ≈ 0.38–0.44 h), a little forward and to the side, and let the camera look down a touch.
 * Returns the arm pose to pass to Character3D and the hand position to put the prop at. */
export const holdInFront = (o: { position: V3; yaw: number; height?: number; side?: "L" | "R"; forward?: number; up?: number; out?: number; build?: Partial<Build> }) => {
  const h = o.height ?? 1.7;
  const side = o.side ?? "R";
  const s = side === "R" ? 1 : -1;
  const f: V3 = [Math.sin(o.yaw), 0, Math.cos(o.yaw)];
  const r: V3 = [Math.cos(o.yaw), 0, -Math.sin(o.yaw)]; // the character's +x side
  const fw = (o.forward ?? 0.2) * h;
  const ou = (o.out ?? 0.09) * h * s;
  const target: V3 = [o.position[0] + f[0] * fw + r[0] * ou, o.position[1] + (o.up ?? 0.46) * h, o.position[2] + f[2] * fw + r[2] * ou];
  const a = solveArm({ position: o.position, yaw: o.yaw, side, target, height: h, build: o.build });
  const pose = side === "R" ? { armR: a.arm, armRFwd: a.fwd } : { armL: a.arm, armLFwd: a.fwd };
  const hand = handWorld({ position: o.position, yaw: o.yaw, pose, side, height: h, build: o.build });
  return { pose, hand, err: a.err };
};
```

### `template/src/inkbeat/core/kit.tsx`
*146 lines · 7,520 bytes*

```tsx
// Small building blocks for sets and props (toon materials; everything a pure function of t).
import React from "react";
import * as THREE from "three";
import { toonMaterial } from "../mat/materials";
import type { TexKind } from "../mat/materials";

import type { V3 } from "../types";
export type { V3 };

// ------------------------------------------------------------------ bounded caches (never keyed by Object3D.id)
const geoCache = new Map<string, THREE.BufferGeometry>();
const geo = (key: string, make: () => THREE.BufferGeometry) => {
  let g = geoCache.get(key);
  if (!g) {
    if (geoCache.size > 300) geoCache.clear();
    g = make();
    geoCache.set(key, g);
  }
  return g;
};
export const boxG = (w: number, h: number, d: number) => geo(`b${w}|${h}|${d}`, () => new THREE.BoxGeometry(w, h, d));
export const cylG = (rt: number, rb: number, h: number, n = 24, open = false, a0 = 0, arc = Math.PI * 2) =>
  geo(`c${rt}|${rb}|${h}|${n}|${open}|${a0}|${arc}`, () => new THREE.CylinderGeometry(rt, rb, h, n, 1, open, a0, arc));
export const sphG = (r: number, n = 24) => geo(`s${r}|${n}`, () => new THREE.SphereGeometry(r, n, Math.max(8, Math.round(n * 0.6))));
export const coneG = (r: number, h: number, n = 16) => geo(`k${r}|${h}|${n}`, () => new THREE.ConeGeometry(r, h, n));
export const torG = (r: number, t: number, arc = Math.PI * 2) => geo(`t${r}|${t}|${arc}`, () => new THREE.TorusGeometry(r, t, 10, 28, arc));

type MP = { p?: V3; r?: V3; s?: V3 | number; c: string; tex?: TexKind; ts?: number; e?: string; ei?: number; cast?: boolean; recv?: boolean; op?: number; side?: THREE.Side };
const mat = (o: MP) => toonMaterial({ color: o.c, tex: o.tex, texScale: o.ts, emissive: o.e, emissiveIntensity: o.ei, transparent: o.op !== undefined && o.op < 1, opacity: o.op, side: o.side });
/** a toon-shaded mesh */
export const M: React.FC<MP & { g: THREE.BufferGeometry }> = ({ g, p, r, s, cast = true, recv = true, ...o }) => (
  <mesh geometry={g} material={mat(o)} position={p} rotation={r} scale={s} castShadow={cast} receiveShadow={recv} />
);
/** an unlit HDR core (lamp bulb, flame, glowing window): > 1.0 blooms */
const coreCache = new Map<string, THREE.MeshBasicMaterial>();
export const coreMat = (col: string, k: number, op = 1) => {
  const key = `${col}|${k.toFixed(2)}|${op.toFixed(2)}`;
  let m = coreCache.get(key);
  if (!m) {
    if (coreCache.size > 200) coreCache.clear();
    const c = new THREE.Color(col).multiplyScalar(k);
    m = new THREE.MeshBasicMaterial({ color: c, toneMapped: false, transparent: op < 1, opacity: op, depthWrite: op >= 1 });
    coreCache.set(key, m);
  }
  return m;
};

// ------------------------------------------------------------------ text tags (sound-off readability: 1–3 word tags on KEY objects only, unlit)
const texCache = new Map<string, THREE.CanvasTexture>();
export const canvasTex = (key: string, w: number, h: number, draw: (g: CanvasRenderingContext2D, w: number, h: number) => void) => {
  let t = texCache.get(key);
  if (!t) {
    if (texCache.size > 120) texCache.clear();
    const c = document.createElement("canvas");
    c.width = w;
    c.height = h;
    draw(c.getContext("2d")!, w, h);
    t = new THREE.CanvasTexture(c);
    t.colorSpace = THREE.SRGBColorSpace;
    t.anisotropy = 8;
    texCache.set(key, t);
  }
  return t;
};
const labelMats = new Map<string, THREE.Material>();
/** a bold painted text panel (lit, so it sits in the set's light); bg "none" = transparent paint on the surface */
export const Label: React.FC<{ text: string; p: V3; r?: V3; w: number; h: number; fg?: string; bg?: string; font?: number; stamp?: boolean }> = ({ text, p, r, w, h, fg = "#1a1416", bg = "#f4ead6", font = 0.62, stamp }) => {
  const key = `${text}|${fg}|${bg}|${w}|${h}|${font}|${stamp ? 1 : 0}`;
  let m = labelMats.get(key);
  if (!m) {
    if (labelMats.size > 80) labelMats.clear();
    const W = 1024;
    const H = Math.max(64, Math.round((W * h) / w));
    const tex = canvasTex(`L${key}`, W, H, (g) => {
      if (bg !== "none") {
        g.fillStyle = bg;
        g.fillRect(0, 0, W, H);
      }
      g.fillStyle = fg;
      g.textAlign = "center";
      g.textBaseline = "middle";
      let fs = H * font;
      g.font = `800 ${fs}px Poppins`;
      while (g.measureText(text).width > W * 0.9 && fs > 10) {
        fs *= 0.94;
        g.font = `800 ${fs}px Poppins`;
      }
      g.fillText(text, W / 2, H / 2 + fs * 0.04);
      if (stamp) {
        g.strokeStyle = fg;
        g.lineWidth = H * 0.07;
        g.strokeRect(H * 0.08, H * 0.08, W - H * 0.16, H - H * 0.16);
      }
    });
    // paint on a surface (bg "none": stamps, stencils, signs) is unlit at its true color so no key light can wash it out;
    // a label with its own background stays lit (it sits in the set's light). Cut-out (alphaTest), NOT transparent: a
    // transparent label skips the depth buffer and shows THROUGH anything in front of it (a prop, a character).
    // no mipmaps: a cut-out label's alpha would fall under the alphaTest at a distance and the text would vanish
    tex.generateMipmaps = false;
    tex.minFilter = THREE.LinearFilter;
    m = bg === "none" ? new THREE.MeshBasicMaterial({ map: tex, alphaTest: 0.5, toneMapped: false, polygonOffset: true, polygonOffsetFactor: -2 }) : new THREE.MeshToonMaterial({ map: tex });
    labelMats.set(key, m);
  }
  return (
    <mesh position={p} rotation={r} material={m} receiveShadow userData={{ outline: false }}>
      <planeGeometry args={[w, h]} />
    </mesh>
  );
};

// liquids: see core/liquid.tsx (thickLiquidMaterial, LiquidWave, LiquidPour, LiquidPool)

// ------------------------------------------------------------------ fire + smoke (deterministic flicker)
const h1 = (n: number) => {
  const x = Math.sin(n * 127.1 + 311.7) * 43758.5453;
  return x - Math.floor(x);
};
/** a cartoon flame: three nested teardrops (sphere + cone tip), saturated cores ≤ 1.0 so the grade never burns them
 * to cream; wobbling with t */
const Drop: React.FC<{ r: number; col: string; k: number; p: V3; sc: V3 }> = ({ r, col, k, p, sc }) => (
  <group position={p} scale={sc}>
    <mesh geometry={sphG(r, 20)} material={coreMat(col, k)} />
    <mesh geometry={coneG(r * 0.98, r * 2.4, 20)} material={coreMat(col, k)} position={[0, r * 1.18, 0]} />
  </group>
);
export const Flame: React.FC<{ p: V3; s?: number; t: number; seed?: number }> = ({ p, s = 1, t, seed = 0 }) => {
  const w = (k: number) => 1 + 0.1 * Math.sin(t * (9 + k) + seed * 3.1 + k);
  return (
    <group position={p} scale={s}>
      <Drop r={0.42} col="#e8300a" k={0.8} p={[0, 0.42, 0]} sc={[w(1), w(0) * 1.05, w(2)]} />
      <Drop r={0.3} col="#ff7a10" k={0.9} p={[0.04, 0.34, 0.12]} sc={[w(4), w(3), w(4)]} />
      <Drop r={0.17} col="#ffc21a" k={1.0} p={[0, 0.24, 0.26]} sc={[1, w(5), 1]} />
      <pointLight position={[0, 0.9, 0.4]} color="#ff7a20" intensity={6 * s * w(6)} distance={6 * s} decay={2} />
    </group>
  );
};
/** rising smoke puffs (dark, soft, no ink at distance) */
export const Smoke: React.FC<{ p: V3; s?: number; t: number; seed?: number; n?: number; color?: string }> = ({ p, s = 1, t, seed = 0, n = 5, color = "#8a7a84" }) => (
  <group position={p} scale={s}>
    {Array.from({ length: n }, (_, i) => {
      const u = (t * 0.18 + i / n + h1(seed + i) * 0.1) % 1;
      return <M key={i} g={sphG(0.6, 16)} c={color} p={[Math.sin(i * 2.3 + seed) * 0.4 + u * 1.2, u * 6, Math.cos(i * 1.7) * 0.3]} s={0.35 + u * 1.2} cast={false} />;
    })}
  </group>
);
export { h1 };
```

### `template/src/inkbeat/core/liquid.tsx`
*269 lines · 14,585 bytes*

```tsx
// Thick liquids (mud, lava, oil, paint, tar, goo).
// A big liquid mass reads as "liquid" only with ALL of these; any one missing and it reads as a wall, a cone or a dome:
//   1. a dark floor: the material marks its pixels (scene alpha 0.4) and the grade skips most of the mood lift there,
//      so near-black stays near-black instead of turning mid plum-brown;
//   2. glossy specular: small, hard-edged (banded) highlights broken up by flow ridges, plus slow glossy streaks;
//   2b. a thin-edge glow: where the liquid is seen at a grazing angle (lips, crests, the edge of a pour) it is thin
//      and the light comes through it, so it turns a warm translucent `edge` color instead of staying black;
//   3. a shape that moves: a rolling front with a thicker curled lip, a hollow under it, churning bulges along the
//      width, drips falling off the lip, a toe that runs ahead; a pour that bulges as it flows;
//   4. settling: `settle` 0..1 lowers and spreads every mass (a wave becomes a sheet, a pour becomes a pool).
// Modifies three.js shader chunks (MIT, (c) three.js authors); see THIRD_PARTY_NOTICES.md
import React, { useEffect, useMemo } from "react";
import * as THREE from "three";
import type { V3 } from "../types";

// ------------------------------------------------------------------ material
let streakTex: THREE.CanvasTexture | null = null;
const streaks = () => {
  if (streakTex) return streakTex;
  const W = 256;
  const H = 512;
  const c = document.createElement("canvas");
  c.width = W;
  c.height = H;
  const g = c.getContext("2d")!;
  g.fillStyle = "#000";
  g.fillRect(0, 0, W, H);
  let s = 7;
  const rnd = () => ((s = (s * 16807) % 2147483647) / 2147483647);
  for (let i = 0; i < 9; i++) {
    const x0 = rnd() * W;
    const w = 1.5 + rnd() * 3;
    const a = 0.2 + rnd() * 0.45;
    const grd = g.createLinearGradient(0, 0, 0, H);
    const y0 = rnd();
    grd.addColorStop(0, `rgba(255,236,200,0)`);
    grd.addColorStop(Math.min(0.95, y0 * 0.5 + 0.1), `rgba(255,236,200,${a})`);
    grd.addColorStop(Math.min(0.98, y0 * 0.5 + 0.45), `rgba(255,236,200,${a * 0.7})`);
    grd.addColorStop(1, `rgba(255,236,200,0)`);
    g.strokeStyle = grd;
    g.lineWidth = w;
    g.lineCap = "round";
    g.beginPath();
    for (let y = 0; y <= H; y += 16) {
      const x = x0 + Math.sin(y * 0.02 + i) * 6;
      if (y === 0) g.moveTo(x, y);
      else g.lineTo(x, y);
    }
    g.stroke();
  }
  streakTex = new THREE.CanvasTexture(c);
  streakTex.wrapS = streakTex.wrapT = THREE.RepeatWrapping;
  streakTex.colorSpace = THREE.SRGBColorSpace;
  return streakTex;
};

const matCache = new Map<string, THREE.MeshPhongMaterial>();
/** a glossy dark liquid. `flow` scrolls the gloss streaks (pass time × speed; all liquids in a frame share it). */
/** `edgeK`: strength of the thin-edge glow (0.9 for big masses; less on thin shapes like a pour, where most of the
 * visible surface is at a grazing angle and the whole shape would turn the edge color) */
export const thickLiquidMaterial = (o: { color?: string; glint?: string; edge?: string; edgeK?: number; specK?: number; streak?: number; flow?: number; spec?: boolean } = {}) => {
  const color = o.color ?? "#3a2a3a";
  const glint = o.glint ?? "#ffd8b0";
  const spec = o.spec ?? true;
  // the thin-edge color: the body color, much brighter and a little more saturated (pass `edge` to set it)
  const edge = o.edge ?? "#" + new THREE.Color(color).offsetHSL(0, 0.15, 0.22).getHexString();
  const edgeK = o.edgeK ?? 0.9;
  const specK = o.specK ?? 1;
  const key = `${color}|${glint}|${edge}|${edgeK}|${specK}|${o.streak ?? 0.32}|${spec}`;
  let m = matCache.get(key);
  if (!m) {
    m = new THREE.MeshPhongMaterial({ color, specular: spec ? new THREE.Color(glint).multiplyScalar(specK) : "#000000", shininess: 22, emissive: glint, emissiveMap: streaks(), emissiveIntensity: o.streak ?? 0.32 });
    const uFlow = { value: 0 };
    const uEdge = { value: new THREE.Color(edge).multiplyScalar(edgeK) };
    m.userData.uFlow = uFlow;
    m.onBeforeCompile = (sh) => {
      sh.uniforms.uFlow = uFlow;
      sh.uniforms.uEdge = uEdge;
      sh.fragmentShader = sh.fragmentShader
        .replace("#include <common>", "#include <common>\nuniform float uFlow;\nuniform vec3 uEdge;")
        .replace(
          "#include <emissivemap_fragment>",
          `#ifdef USE_EMISSIVEMAP
  vec4 emissiveColor = texture2D( emissiveMap, vEmissiveMapUv + vec2( 0.0, uFlow ) );
  totalEmissiveRadiance *= emissiveColor.rgb;
#endif`,
        )
        // a soft broad sheen (a hard toon band breaks into square blobs on a curved, ridged surface and reads as windows)
        .replace(
          "#include <aomap_fragment>",
          `{ float sl = max( max( reflectedLight.directSpecular.r, reflectedLight.directSpecular.g ), reflectedLight.directSpecular.b );
  reflectedLight.directSpecular = specular * smoothstep( 0.05, 0.9, sl ) * 0.75;
  float rimF = 1.0 - max( dot( normal, normalize( vViewPosition ) ), 0.0 );
  // thin edges glow with the translucent edge color (soft), the very silhouette gets a thin wet highlight (hard)
  totalEmissiveRadiance += uEdge * smoothstep( 0.45, 0.85, rimF );
  reflectedLight.directSpecular += specular * smoothstep( 0.86, 0.9, rimF ) * 0.6; }
#include <aomap_fragment>`,
        )
        // liquid marker for the grade (see post/shaders.ts uLiq)
        .replace("#include <dithering_fragment>", "#include <dithering_fragment>\n  gl_FragColor.a = 0.4;");
    };
    m.customProgramCacheKey = () => "thick-liquid-2";
    if (matCache.size > 40) matCache.clear();
    matCache.set(key, m);
  }
  (m.userData.uFlow as { value: number }).value = o.flow ?? 0;
  return m;
};

/** dispose a per-frame geometry when it is replaced */
const useGeo = (make: () => THREE.BufferGeometry, deps: unknown[]) => {
  // eslint-disable-next-line react-hooks/exhaustive-deps
  const g = useMemo(make, deps);
  useEffect(() => () => g.dispose(), [g]);
  return g;
};

// ------------------------------------------------------------------ the rolling wave
const WAVE_PROFILE: [number, number][] = [
  [-1.4, 0], [-0.9, 0.18], [-0.45, 0.55], [-0.12, 0.88], [0.12, 1.0], [0.38, 0.96], [0.56, 0.84],
  [0.62, 0.7], [0.58, 0.57], [0.46, 0.52], [0.34, 0.58], [0.24, 0.6], [0.14, 0.5], [0.12, 0.34],
  [0.2, 0.16], [0.42, 0.05], [0.66, 0],
];
/** a rolling front: height h, width w, facing +z (yaw it). settle 0..1 lowers and spreads it. */
export const LiquidWave: React.FC<{ p: V3; w: number; h: number; t: number; yaw?: number; seed?: number; settle?: number; color?: string; glint?: string; edge?: string; drips?: number; splash?: number }> = ({ p, w, h, t, yaw = 0, seed = 1, settle = 0, color, glint, edge, drips = 5, splash = 8 }) => {
  const tq = Math.round(t * 60) / 60;
  const geo = useGeo(() => {
    const sh = new THREE.Shape();
    sh.moveTo(WAVE_PROFILE[0][0], WAVE_PROFILE[0][1]);
    sh.splineThru(WAVE_PROFILE.slice(1).map(([x, y]) => new THREE.Vector2(x, y)));
    sh.closePath();
    const g = new THREE.ExtrudeGeometry(sh, { depth: 1, steps: 140, curveSegments: 80, bevelEnabled: false });
    const pos = g.attributes.position as THREE.BufferAttribute;
    const uv = new Float32Array(pos.count * 2);
    for (let i = 0; i < pos.count; i++) {
      const px = pos.getX(i);
      const py = pos.getY(i);
      const pz = pos.getZ(i);
      const X = (0.5 - pz) * w; // (0.5 - pz): swapping two axes mirrors the mesh; negating one keeps the faces outward
      const e = Math.min(1, Math.abs(X) / (w / 2));
      const k = 1 - 0.6 * e * e * e;
      let Y = py * h * k;
      let Z = px * h * (0.75 + 0.25 * k);
      // churn along the width: the front bulges and the crest rises and falls, rolling slowly
      const yk = Y / h;
      Y += h * 0.05 * Math.sin(X * 0.8 + seed + tq * 1.1) * yk;
      Z += h * 0.07 * Math.sin(X * 0.5 - tq * 0.7 + seed * 2) * yk;
      // flow ridges running straight down the face (no change with height): the gloss stretches into long vertical
      // streaks, which is what reads as "liquid"; short bumps would catch the light as square blobs instead
      const ridge = Math.sin(X * 3.1 + Math.sin(X * 0.9 + seed) * 1.6 - tq * 0.4) + 0.35 * Math.sin(X * 6.7 + seed * 2);
      Z += h * 0.012 * ridge * Math.sin(Math.PI * Math.min(1, yk * 1.1));
      Y *= 1 - 0.88 * settle;
      Z *= 1 + 0.7 * settle;
      pos.setXYZ(i, X, Y, Z);
      uv[i * 2] = X * 0.18;
      uv[i * 2 + 1] = yk * 1.4 - (Z / h) * 0.35;
    }
    g.setAttribute("uv", new THREE.BufferAttribute(uv, 2));
    g.computeVertexNormals();
    return g;
  }, [w, h, seed, settle, tq]);
  const m = thickLiquidMaterial({ color, glint, edge, flow: -t * 0.05 });
  const md = thickLiquidMaterial({ color, glint, edge, flow: -t * 0.05, spec: false });
  // flying droplets are thin all through, so they take the translucent edge color (a dark droplet reads as a speck)
  const edgeCol = edge ?? "#" + new THREE.Color(color ?? "#3a2a3a").offsetHSL(0, 0.15, 0.22).getHexString();
  const mDrop = thickLiquidMaterial({ color: edgeCol, glint, edge: glint, flow: -t * 0.05 }); // drips: no highlight (a lit blob reads as an eye)
  return (
    <group position={p} rotation={[0, yaw, 0]}>
      <mesh geometry={geo} material={m} castShadow receiveShadow />
      {/* drips falling off the lip, slowly */}
      {settle < 0.5
        ? Array.from({ length: drips }, (_, i) => {
            const X = (-0.4 + (0.8 * (i + 0.5)) / drips) * w + Math.sin(i * 7.3 + seed) * 0.3;
            const ph = (t * 0.45 + i * 0.37 + seed * 0.11) % 1;
            const y = h * (0.55 - ph * 0.5);
            const s = h * (0.015 + 0.008 * ((i * 13) % 3));
            return <mesh key={i} geometry={dropG} material={md} position={[X, y, h * 0.6]} scale={[s, s * (1.6 + ph * 1.4), s]} castShadow />;
          })
        : null}
      {/* splash: small droplets thrown forward and up off the crest on slow arcs */}
      {settle < 0.5
        ? Array.from({ length: splash }, (_, i) => {
            const X = (-0.45 + (0.9 * (i + 0.5)) / splash) * w + Math.sin(i * 3.7 + seed) * 0.4;
            const ph = (t * 0.6 + i * 0.29 + seed * 0.07) % 1;
            const z = h * (0.62 + ph * 0.35);
            const y = h * (0.9 + ph * 0.25 - ph * ph * 0.55);
            const s = h * (0.014 + 0.008 * ((i * 7) % 3)) * (1 - ph * 0.4);
            return <mesh key={`s${i}`} geometry={dropG} material={mDrop} position={[X, y, z]} scale={s} />;
          })
        : null}
    </group>
  );
};
const dropG = new THREE.SphereGeometry(1, 16, 12);

// ------------------------------------------------------------------ a pour (a stream from a spout or off a ledge)
/** a thick stream from `from` to `to`, arching by `arch` (m, up), radius r0 -> r1, bulges flowing along it */
export const LiquidPour: React.FC<{ from: V3; to: V3; r0: number; r1: number; t: number; arch?: number; out?: V3; color?: string; glint?: string; edge?: string }> = ({ from, to, r0, r1, t, arch = 1, out, color, glint, edge }) => {
  const tq = Math.round(t * 60) / 60;
  const geo = useGeo(() => {
    const a = new THREE.Vector3(...from);
    const b = new THREE.Vector3(...to);
    const c = out ? new THREE.Vector3(...out) : a.clone().lerp(b, 0.35).add(new THREE.Vector3(0, arch, 0));
    const curve = new THREE.QuadraticBezierCurve3(a, c, b);
    const TS = 120;
    const RS = 20;
    const g = new THREE.TubeGeometry(curve, TS, 1, RS, false);
    const pos = g.attributes.position as THREE.BufferAttribute;
    const uv = g.attributes.uv as THREE.BufferAttribute;
    const P = new THREE.Vector3();
    for (let i = 0; i <= TS; i++) {
      const u = i / TS;
      curve.getPointAt(u, P);
      const r = (r0 + (r1 - r0) * u * u) * (1 + 0.06 * Math.sin(u * 22 - tq * 3.2)) * (1 + 0.5 * Math.max(0, u - 0.88) / 0.12);
      for (let j = 0; j <= RS; j++) {
        const k = i * (RS + 1) + j;
        const v = new THREE.Vector3(pos.getX(k), pos.getY(k), pos.getZ(k)).sub(P).multiplyScalar(r).add(P);
        pos.setXYZ(k, v.x, v.y, v.z);
        uv.setXY(k, (j / RS) * 2, u * 3);
      }
    }
    g.computeVertexNormals();
    return g;
  }, [from.join(), to.join(), r0, r1, arch, out?.join(), tq]);
  // a pour is a thin curved tube: most of it faces the light at some angle, so its sheen and edge glow are kept low
  const m = thickLiquidMaterial({ color, glint, edge, edgeK: 0.3, specK: 0.3, streak: 0.12, flow: -t * 0.35 });
  return (
    <group>
      <mesh geometry={geo} material={m} castShadow receiveShadow />
      <mesh geometry={dropG} material={m} position={from} scale={r0 * 1.05} />
    </group>
  );
};

// ------------------------------------------------------------------ a pool / sheet with a thick rolling rim
/** a spreading pool: radius r, depth d, a thick rounded rim (the advancing front), lobed outline. settle spreads it. */
export const LiquidPool: React.FC<{ p: V3; r: number; d?: number; t: number; seed?: number; settle?: number; sx?: number; sz?: number; color?: string; glint?: string; edge?: string }> = ({ p, r, d = 0.12, t, seed = 1, settle = 0, sx = 1, sz = 1, color, glint, edge }) => {
  const tq = Math.round(t * 30) / 30;
  const geo = useGeo(() => {
    const R = r * (1 + 0.5 * settle);
    const D = d * (1 - 0.5 * settle);
    const prof = [
      new THREE.Vector2(0.0001, D),
      new THREE.Vector2(R * 0.6, D),
      new THREE.Vector2(R * 0.82, D * 1.15),
      new THREE.Vector2(R * 0.93, D * 1.55),
      new THREE.Vector2(R * 0.99, D * 1.2),
      new THREE.Vector2(R, D * 0.5),
      new THREE.Vector2(R * 0.97, 0),
    ];
    // a lathe profile must run rim -> center (bottom -> top) or its faces point down and the pool is culled from above
    const g = new THREE.LatheGeometry(prof.reverse(), 72);
    const pos = g.attributes.position as THREE.BufferAttribute;
    for (let i = 0; i < pos.count; i++) {
      const x = pos.getX(i);
      const z = pos.getZ(i);
      const a = Math.atan2(z, x);
      const f = 1 + 0.12 * Math.sin(3 * a + seed) + 0.07 * Math.sin(7 * a - seed * 1.7 + tq * 0.4);
      const rr = Math.hypot(x, z);
      const y = pos.getY(i) + (rr < R * 0.7 ? Math.sin(rr * 5 - tq * 1.5) * D * 0.08 : 0);
      pos.setXYZ(i, x * f * sx, y, z * f * sz);
    }
    g.computeVertexNormals();
    return g;
  }, [r, d, seed, settle, sx, sz, tq]);
  // a flat sheet is seen at a grazing angle almost everywhere: a strong edge glow would turn the whole pool amber
  const m = thickLiquidMaterial({ color, glint, edge, edgeK: 0.18, specK: 0.7, flow: -t * 0.03 });
  return <mesh geometry={geo} material={m} position={p} receiveShadow castShadow />;
};
```

### `template/src/inkbeat/core/moods.ts`
*119 lines · 8,821 bytes*

```typescript
// Act moods: lights + fog + sky + toon tint + post, built by one factory `mk` that applies the crisp + PREMIUM pass:
// stronger key and rim, less ambient, a fresnel rim on the toon material, soft halation (bloom on cores only, threshold
// 1.15), no grain, ink settings that never crawl (wobble 0, depth-jump test off, object-id edges on, skip ink under
// 2.5 px, flat normals for double-sided cloth). Light follows the acts: give each act its own mood.
// Each act keeps its own palette, but no mood is a one-color wash: the hemisphere ground and the shadow tint are always
// a complementary (violet/plum/blue) color against a warm key, and the fill comes from the opposite side, cool vs warm.
import type { LookPreset } from "../lookdev/presets";
import type { V3 } from "../types";

export type MoodPreset = LookPreset & {
  /** soft no-shadow light from just above/beside the lens (faces read in every framing) */
  camFill: { color: string; intensity: number };
  /** the light rig a character gets in this mood (see core/castLight.tsx) */
  castLight: { rim: { color: string; intensity: number }; fill: { color: string; intensity: number } };
  note: string;
};

type Sky = LookPreset["sky"];
const sky = (top: string, mid: string, bottom: string, o: Partial<Sky> = {}): Sky => ({
  top, mid, bottom, cloudColor: mid, cloudLit: "#fff4e4", clouds: 0.3, stars: 0, rays: 0, horizon: 0.16, brush: 0.05,
  sun: { dir: [-0.6, 0.12, -1], color: "#ffd9a0", size: 7 }, sunOn: 0, moon: { dir: [-0.4, 0.45, -1], color: "#e6eaff", size: 4 }, moonOn: 0, ...o,
});

type MkOpts = {
  note: string;
  hemi: [string, string, number];
  key: [string, number, V3];
  rim: [string, number, V3];
  fill: [string, number, V3];
  prac: [string, number, string];
  fog: [string, number];
  sky: Sky;
  toon: { shadowTint: V3; hiTint: V3; rimColor: string };
  grade: { exposure: number; contrast: number; saturation: number; shadowTint: string; highlightTint: string; gain: string };
  bloomTint: string;
  ink: string;
  camFill: [string, number];
  cast: { rim: [string, number]; fill: [string, number] };
};
export const mk = (o: MkOpts): MoodPreset => ({
  note: o.note,
  lights: {
    hemi: { sky: o.hemi[0], ground: o.hemi[1], intensity: o.hemi[2] },
    key: { color: o.key[0], intensity: o.key[1], dir: o.key[2], castShadow: true, shadowBias: -0.0004, shadowNormalBias: 0.025, mapSize: 2048 },
    rim: { color: o.rim[0], intensity: o.rim[1], dir: o.rim[2] },
    fill: { color: o.fill[0], intensity: o.fill[1], dir: o.fill[2] },
    practical: { color: o.prac[0], intensity: o.prac[1], distance: 6, decay: 2, core: o.prac[2], coreIntensity: 2.4, glow: 0.3, glowSize: 3.5 },
    window: { color: o.prac[0], intensity: 0, distance: 0, decay: 2, core: o.prac[2], coreIntensity: 1.6, glow: 0.2, glowSize: 2 },
  },
  fog: { color: o.fog[0], density: o.fog[1] },
  sky: o.sky,
  toon: { shadowTint: o.toon.shadowTint, shadowAmt: 0.9, hiTint: o.toon.hiTint, hiAmt: 0.6, rimColor: o.toon.rimColor, rimAmt: 0.42, paint: 0.05 },
  post: {
    outline: { enabled: true, color: o.ink, widthPx: 3.2, depthThreshold: 0.07, normalThreshold: 0.34, strength: 0.95, fadeNear: 8, fadeFar: 30, farWidth: 0.6, farOpacity: 0.45, wobble: 0, jumpEdges: 0, idEdges: 1, minPx: 2.5, clothFlat: true },
    dof: { enabled: true, focusDistance: 3, focusRange: 4, maxBlurPx: 1.4 },
    bloom: { enabled: true, threshold: 1.15, strength: 0.5, radiusPx: 42, scatter: 0.45, tint: o.bloomTint },
    grade: { exposure: o.grade.exposure, contrast: o.grade.contrast, saturation: o.grade.saturation, lift: "#2f232e", gamma: "#808080", gain: o.grade.gain, shadowTint: o.grade.shadowTint, highlightTint: o.grade.highlightTint, splitAmount: 0.1, sharpen: 0.45 },
    vignette: { amount: 0.22, softness: 0.8, color: "#1a1020" },
    grain: 0,
  },
  camFill: { color: o.camFill[0], intensity: o.camFill[1] },
  castLight: { rim: { color: o.cast.rim[0], intensity: o.cast.rim[1] }, fill: { color: o.cast.fill[0], intensity: o.cast.fill[1] } },
});

export const MOODS: Record<string, MoodPreset> = {
  /** bright crisp day: warm sun, blue sky fill, violet shade (L* ≈ 50–54) */
  day: mk({
    note: "bright crisp day", hemi: ["#cfe0ff", "#7a6a8a", 0.95], key: ["#fff0d6", 4.6, [0.55, 0.65, 0.45]], rim: ["#fff4dc", 1.8, [-0.6, 0.45, -0.7]],
    fill: ["#a8b8ff", 0.45, [-0.7, 0.3, 0.5]], prac: ["#ffd8a0", 3, "#fff0d0"], fog: ["#d0dcf0", 0.004],
    sky: sky("#3f7ae6", "#8ab8f4", "#e4f0ff", { sunOn: 0.7, clouds: 0.35, sun: { dir: [0.55, 0.5, -0.6], color: "#fff1c9", size: 6 } }),
    toon: { shadowTint: [0.88, 0.86, 1.14], hiTint: [1.06, 1.02, 0.92], rimColor: "#fff0d8" },
    grade: { exposure: 0.88, contrast: 1.14, saturation: 1.14, shadowTint: "#4a4aa0", highlightTint: "#fff2d8", gain: "#fbfcff" }, bloomTint: "#fff0d8", ink: "#1a1424",
    camFill: ["#eef2ff", 0.25], cast: { rim: ["#fff0d0", 1.8], fill: ["#e0e8ff", 0.6] },
  }),
  /** dusk: a warm practical against a violet-blue sky */
  dusk: mk({
    note: "dusk, warm practicals", hemi: ["#b8a0e0", "#5a3040", 0.75], key: ["#ff9a50", 4.2, [-0.7, 0.35, -0.4]], rim: ["#ffb060", 2.6, [0.6, 0.4, -0.8]],
    fill: ["#7a80ff", 0.5, [0.8, 0.3, 0.5]], prac: ["#ff8a30", 9, "#ffc070"], fog: ["#b07a90", 0.006],
    sky: sky("#3a3a9a", "#c070a0", "#ffb070", { sunOn: 0.7, rays: 0.25, clouds: 0.35, cloudLit: "#ffb880" }),
    toon: { shadowTint: [0.95, 0.75, 1.1], hiTint: [1.12, 0.98, 0.84], rimColor: "#ffc080" },
    grade: { exposure: 0.92, contrast: 1.16, saturation: 1.2, shadowTint: "#5a2a7a", highlightTint: "#ffd0a0", gain: "#fff6ea" }, bloomTint: "#ffb070", ink: "#1e0f14",
    camFill: ["#ffd8c0", 0.25], cast: { rim: ["#ffb060", 2.2], fill: ["#d8c8ff", 0.6] },
  }),
  /** night: blue moon key, a warm lamp / lantern practical */
  night: mk({
    note: "night, moon key, warm practical", hemi: ["#4a5ac8", "#1e1630", 0.82], key: ["#a8b8ff", 2.8, [-0.5, 0.6, -0.6]], rim: ["#d8e0ff", 2.4, [0.6, 0.45, -0.7]],
    fill: ["#ffb060", 0.45, [0.6, 0.2, 0.7]], prac: ["#ffb050", 7, "#ffd890"], fog: ["#2a3070", 0.006],
    sky: sky("#141a5a", "#2a3a9a", "#5a6ad0", { moonOn: 0.9, clouds: 0.25, cloudColor: "#222a7a", cloudLit: "#6a7ae0" }),
    toon: { shadowTint: [0.82, 0.86, 1.2], hiTint: [1.0, 1.02, 1.1], rimColor: "#cdd6ff" },
    grade: { exposure: 0.72, contrast: 1.14, saturation: 1.12, shadowTint: "#2a3a9a", highlightTint: "#ffe0b0", gain: "#e8ecff" }, bloomTint: "#ffd8a0", ink: "#0c0c1e",
    camFill: ["#c8d0ff", 0.3], cast: { rim: ["#d8e0ff", 2.0], fill: ["#ffc890", 0.7] },
  }),
  /** a cold interior: cool white key, cyan fill */
  cold: mk({
    note: "cold interior", hemi: ["#c8e4f8", "#4a6a8a", 0.7], key: ["#f4fbff", 3.6, [0.4, 0.8, 0.45]], rim: ["#a8f0ff", 2.2, [-0.6, 0.5, -0.7]],
    fill: ["#6ad8ff", 0.6, [-0.8, 0.3, 0.4]], prac: ["#c8f0ff", 5, "#f0fcff"], fog: ["#c8e8f4", 0.006],
    sky: sky("#8ac0e8", "#c8e4f4", "#eef8ff"), toon: { shadowTint: [0.8, 0.95, 1.18], hiTint: [1.0, 1.04, 1.08], rimColor: "#c8f8ff" },
    grade: { exposure: 0.62, contrast: 1.16, saturation: 1.12, shadowTint: "#1a5a8a", highlightTint: "#f0faff", gain: "#f6fcff" }, bloomTint: "#d8f4ff", ink: "#0a1420",
    camFill: ["#e8f8ff", 0.3], cast: { rim: ["#b8f4ff", 1.8], fill: ["#e0f0ff", 0.6] },
  }),
  /** a warm lamp-lit interior at night */
  lamp: mk({
    note: "lamp-lit interior at night", hemi: ["#7a6ab0", "#2a1a24", 0.7], key: ["#ffc070", 4.2, [0.5, 0.75, 0.3]], rim: ["#8a9aff", 1.6, [-0.6, 0.4, -0.7]],
    fill: ["#6a70d0", 0.35, [-0.8, 0.3, 0.4]], prac: ["#ffb050", 8, "#ffe0a0"], fog: ["#2a1a30", 0.004],
    sky: sky("#101030", "#181a40", "#20204a"), toon: { shadowTint: [0.9, 0.78, 1.12], hiTint: [1.12, 1.0, 0.82], rimColor: "#b0b8ff" },
    grade: { exposure: 1.0, contrast: 1.18, saturation: 1.15, shadowTint: "#3a1a5a", highlightTint: "#ffd8a0", gain: "#fff4e4" }, bloomTint: "#ffc070", ink: "#160c10",
    camFill: ["#ffe0c0", 0.25], cast: { rim: ["#ffc070", 1.8], fill: ["#c0c8ff", 0.5] },
  }),
  /** golden hour: low warm sun, long shadows, violet shade */
  golden: mk({
    note: "golden hour", hemi: ["#ffe0b0", "#6a4a7a", 0.9], key: ["#ffc060", 5.2, [-0.7, 0.3, 0.45]], rim: ["#ffe090", 2.8, [0.6, 0.35, -0.8]],
    fill: ["#a090e0", 0.5, [0.8, 0.3, 0.4]], prac: ["#ffb050", 6, "#ffe0a0"], fog: ["#e0a070", 0.005],
    sky: sky("#5a7ae0", "#ffb070", "#ffe0a0", { sunOn: 0.9, rays: 0.3, clouds: 0.3, cloudLit: "#ffd8a0" }),
    toon: { shadowTint: [0.95, 0.82, 1.08], hiTint: [1.14, 1.02, 0.8], rimColor: "#ffd890" },
    grade: { exposure: 0.85, contrast: 1.14, saturation: 1.12, shadowTint: "#5a3a7a", highlightTint: "#ffe0a0", gain: "#fff4e0" }, bloomTint: "#ffd080", ink: "#1e1008",
    camFill: ["#ffe8c8", 0.25], cast: { rim: ["#ffd070", 2.2], fill: ["#e0d8ff", 0.5] },
  }),
};
export const moodOf = (id: string): MoodPreset => MOODS[id] ?? MOODS.day;
```

### `template/src/inkbeat/core/rig.ts`
*126 lines · 6,114 bytes*

```typescript
// The Shorts camera rig: every plan beat is a move from the current pose, ~19 frames, symmetric
// ease; between beats a drift-push of 3%/s (never still); a beat may carry a target lens (`to`). Pure function of t.
import type { V3 } from "../types";

/** a plan beat: a move starting at t (s) for dur (s); generate these from your word-anchored plan, never type them */
export type Beat = { t: number; move: string; dur: number; word?: string };

export type Cam = { pos: V3; look: V3; fov: number; roll?: number };
export type BeatPrm = { frac?: number; deg?: number; up?: number; side?: number; pan?: number; tilt?: number; to?: Cam; dur?: number };
type Pose = { pos: V3; look: V3; fov: number; roll: number };

const clamp = (v: number, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const ease = (u: number) => (u < 0.5 ? 4 * u * u * u : 1 - Math.pow(-2 * u + 2, 3) / 2);
const easeOut = (u: number) => 1 - Math.pow(1 - clamp(u), 3);
const sub = (a: V3, b: V3): V3 => [a[0] - b[0], a[1] - b[1], a[2] - b[2]];
const add = (a: V3, b: V3, k = 1): V3 => [a[0] + b[0] * k, a[1] + b[1] * k, a[2] + b[2] * k];
const len = (a: V3) => Math.hypot(a[0], a[1], a[2]);
const mix = (a: V3, b: V3, u: number): V3 => [a[0] + (b[0] - a[0]) * u, a[1] + (b[1] - a[1]) * u, a[2] + (b[2] - a[2]) * u];
const rotY = (v: V3, a: number): V3 => [v[0] * Math.cos(a) + v[2] * Math.sin(a), v[1], -v[0] * Math.sin(a) + v[2] * Math.cos(a)];

export const FPS = 30;
export const DRIFT = 0.03;
export const ARC = 3; // deg/s (between moves the camera keeps ~1/3 of peak speed)

const moveAt = (m: string, p0: Pose, u: number, prm: BeatPrm): Pose => {
  if (prm.to) {
    const to = prm.to;
    return { pos: mix(p0.pos, to.pos, u), look: mix(p0.look, to.look, u), fov: p0.fov + (to.fov - p0.fov) * u, roll: p0.roll + ((to.roll ?? 0) - p0.roll) * u };
  }
  const d = sub(p0.look, p0.pos);
  const dist = len(d) || 1;
  const right: V3 = [-d[2] / dist, 0, d[0] / dist];
  switch (m) {
    case "PUSH":
    case "MACRO":
    case "PULL":
    case "PUNCH": {
      const f = prm.frac ?? (m === "PUSH" ? 0.12 : m === "MACRO" ? 0.3 : m === "PULL" ? -0.16 : 0.08);
      return { ...p0, pos: add(p0.pos, d, f * u) };
    }
    case "ORBIT_L":
    case "ORBIT_R": {
      const a = (((prm.deg ?? 18) * Math.PI) / 180) * (m === "ORBIT_L" ? 1 : -1) * u;
      return { ...p0, pos: add(p0.look, rotY(sub(p0.pos, p0.look), a)), roll: p0.roll + (m === "ORBIT_L" ? -1 : 1) * 3 * Math.sin(Math.PI * u) };
    }
    case "CRANE_UP":
    case "CRANE_DOWN": {
      const h = (prm.up ?? 0.25 * dist) * (m === "CRANE_UP" ? 1 : -1) * u;
      return { ...p0, pos: add(p0.pos, [0, h, 0]), look: add(p0.look, [0, h * (prm.tilt ?? 0.55), 0]) };
    }
    case "DOLLY_L":
    case "DOLLY_R": {
      const s = (prm.side ?? 0.25 * dist) * (m === "DOLLY_R" ? 1 : -1) * u;
      return { ...p0, pos: add(p0.pos, right, s), look: add(p0.look, right, s) };
    }
    case "TILT_UP":
    case "TILT_DOWN": {
      const a = (((prm.deg ?? 14) * Math.PI) / 180) * (m === "TILT_UP" ? 1 : -1) * u;
      const h = Math.hypot(d[0], d[2]);
      const el = Math.atan2(d[1], h) + a;
      return { ...p0, look: [p0.pos[0] + (d[0] / h) * Math.cos(el) * dist, p0.pos[1] + Math.sin(el) * dist, p0.pos[2] + (d[2] / h) * Math.cos(el) * dist] };
    }
    case "WHIP": {
      const a = (((prm.pan ?? 25) * Math.PI) / 180) * u;
      return { ...p0, look: add(p0.pos, rotY(d, -a)) };
    }
    default:
      return p0;
  }
};

const drift = (p: Pose, dt: number): Pose => {
  if (dt <= 0) return p;
  const d = sub(p.look, p.pos);
  const dist = len(d);
  const k = Math.min(0.3, DRIFT * dt);
  const pushed = add(p.pos, d, (k * Math.min(dist, 30)) / Math.max(dist, 1e-3));
  // + a slow lateral arc around the look point (1.5°/s): parallax keeps a hold alive without a stronger zoom
  return { ...p, pos: add(p.look, rotY(sub(pushed, p.look), ((ARC * Math.PI) / 180) * Math.min(dt, 4))) };
};

/** the camera of a setup at time t, plus a 0..1 decaying shake */
export const poseAt = (base: Cam, beats: Beat[], t0: number, t: number, prms: (BeatPrm | undefined)[] = []): Pose & { shake: number } => {
  let p: Pose = { pos: base.pos, look: base.look, fov: base.fov, roll: base.roll ?? 0 };
  let cur = t0;
  let shake = 0;
  for (let i = 0; i < beats.length; i++) {
    const b = beats[i];
    const prm = prms[i] ?? {};
    if (b.move === "SHAKE") {
      const s = t - b.t;
      if (s >= 0 && s < 0.4) shake = Math.max(shake, (1 - s / 0.4) * Math.sin(s * 70));
      continue;
    }
    if (b.move === "SLOWPUSH" || b.move === "RACK") continue;
    if (t < b.t) return { ...drift(p, t - cur), shake };
    p = drift(p, b.t - cur);
    const dur = prm.dur ?? (b.move === "PUNCH" ? 0.2 : b.move === "WHIP" ? 0.3 : b.dur || 0.63);
    const u = clamp((t - b.t) / dur);
    const e = b.move === "PUNCH" ? easeOut(u) : ease(u);
    if (u < 1) return { ...moveAt(b.move, p, e, prm), shake };
    p = moveAt(b.move, p, 1, prm);
    cur = b.t + dur;
  }
  return { ...drift(p, t - cur), shake };
};

export const withShake = (p: Pose, shake: number): Cam => {
  if (!shake) return p;
  const a = 0.004 * len(sub(p.look, p.pos)) * shake;
  return { ...p, look: add(p.look, [a, a * 0.6, 0]), pos: add(p.pos, [a * 0.3, a * 0.2, 0]) };
};
/** a lens aimed so `subject` sits at `face` (fraction from the top of the frame) */
export const aim = (from: V3, subject: V3, fov: number, face = 0.4): Cam => {
  const d = Math.hypot(subject[0] - from[0], subject[1] - from[1], subject[2] - from[2]);
  const drop = Math.tan(((0.5 - face) * fov * Math.PI) / 180) * d;
  return { pos: from, look: [subject[0], subject[1] - drop, subject[2]], fov, roll: 0 };
};
/** keep the look point `d` m ahead (PUSH / ORBIT scale with |look − pos|) */
export const near = (c: Cam, d: number): Cam => {
  const v = sub(c.look, c.pos);
  const L = len(v);
  return { ...c, look: add(c.pos, v, d / L) };
};
/** yaw the look by `deg` about the lens (a WHIP beat pans back by 25°) */
export const panned = (c: Cam, deg: number): Cam => ({ ...c, look: add(c.pos, rotY(sub(c.look, c.pos), (deg * Math.PI) / 180)) });
```

### `template/src/inkbeat/core/shadows.ts`
*49 lines · 3,161 bytes*

```typescript
// Stable shadows. Import this module once, before any material compiles (View.tsx does).
//
// 1. PCF dither patch. three r186 rotates its PCF soft-shadow taps by interleavedGradientNoise(gl_FragCoord): a
//    screen-locked stipple in every penumbra that crawls over the set as soon as the camera moves. A fixed rotation
//    keeps the same hardware-PCF taps (a smooth 1-texel soft edge), now locked to the shadow map: stable and crisp.
// 2. Shadow box. If the key's shadow box follows the look point and resizes with the camera distance every frame,
//    the shadow-map texel grid slides across the set and every shadow edge crawls. The extent is quantized to 2 m
//    steps and the center is snapped to whole shadow texels in the light's own view plane (light at center + dir·60,
//    looking at the center, up = +y), so a static object's shadow is pixel-identical from frame to frame.
// Modifies three.js shader chunks (MIT, (c) three.js authors); see THIRD_PARTY_NOTICES.md
import * as THREE from "three";
import type { V3 } from "../types";
import type { MoodPreset } from "./moods";

const IGN = "interleavedGradientNoise( gl_FragCoord.xy )";
if (THREE.ShaderChunk.shadowmap_pars_fragment.includes(IGN)) {
  (THREE.ShaderChunk as Record<string, string>).shadowmap_pars_fragment = THREE.ShaderChunk.shadowmap_pars_fragment.split(IGN).join("0.0");
}

const clamp = (v: number, a = 0, b = 1) => Math.min(b, Math.max(a, v));
const dist = (a: V3, b: V3) => Math.hypot(a[0] - b[0], a[1] - b[1], a[2] - b[2]);

export const snapShadowCenter = (c: V3, dir: V3, extent: number, mapSize: number): V3 => {
  const l = Math.hypot(dir[0], dir[1], dir[2]) || 1;
  const f: V3 = [-dir[0] / l, -dir[1] / l, -dir[2] / l]; // light → target
  let r: V3 = [-f[2], 0, f[0]]; // right = f × up(0,1,0)
  const rl = Math.hypot(r[0], r[2]);
  if (rl < 1e-4) return c;
  r = [r[0] / rl, 0, r[2] / rl];
  const u: V3 = [r[1] * f[2] - r[2] * f[1], r[2] * f[0] - r[0] * f[2], r[0] * f[1] - r[1] * f[0]]; // up' = right × f
  const texel = (2 * extent) / mapSize;
  const dr = c[0] * r[0] + c[1] * r[1] + c[2] * r[2];
  const du = c[0] * u[0] + c[1] * u[1] + c[2] * u[2];
  const er = Math.round(dr / texel) * texel - dr;
  const eu = Math.round(du / texel) * texel - du;
  return [c[0] + r[0] * er + u[0] * eu, c[1] + r[1] * er + u[1] * eu, c[2] + r[2] * er + u[2] * eu];
};

export type Cam = { pos: V3; look: V3; fov: number; roll?: number };
export type ShotLight = { look: MoodPreset; center: V3; extent: number };

/** the shadow box for a lens: extent from the lens→look distance (2 m steps, 4–16 m), center snapped to texels */
export const shotLight = (mood: MoodPreset, cam: Cam, keyDir?: V3): ShotLight => {
  const look = keyDir ? { ...mood, lights: { ...mood.lights, key: { ...mood.lights.key, dir: keyDir } } } : mood;
  const d = dist(cam.pos, cam.look);
  const extent = clamp(Math.ceil((d * 1.2 + 3) / 2) * 2, 4, 16);
  const c0: V3 = [Math.round(cam.look[0] * 2) / 2, Math.round(cam.look[1] * 2) / 2, Math.round(cam.look[2] * 2) / 2];
  return { look, center: snapShadowCenter(c0, look.lights.key.dir, extent, look.lights.key.mapSize), extent };
};
```

### `template/src/inkbeat/core/shots.ts`
*71 lines · 3,669 bytes*

```typescript
// Shot presets for a vertical (9:16) frame. Each returns a camera, the focus point, a depth-of-field strength and
// spots for FOREGROUND props (near the lens, to one side, so they fall soft in the depth of field and frame the hero).
//   heroLow  : a low lens (hip height), the hero fills ~40% of the frame height, 3/4 view, foreground props
//   medium   : waist-up-ish, lens at chest height, 3/4 view
//   closeUp  : head and shoulders, lens at eye height, longer lens
//   wide     : establishing, the hero ~18% of the frame, a high-ish lens
// `facing` is the character's yaw (the direction it faces); `side` (deg) puts the lens that far round from the face,
// so heads read 3/4 (20-35 deg is the sweet spot; never dead frontal in most shots).
import type { V3 } from "../types";
import { aim } from "./rig";
import type { Cam } from "./rig";

export type Shot = { cam: Cam; focus: V3; blur: number; fg: V3[] };
type ShotIn = { feet: V3; height: number; facing: number; side?: number; fov?: number; headAt?: number };

const D2R = Math.PI / 180;
const head = (o: ShotIn): V3 => [o.feet[0], o.feet[1] + o.height * (o.headAt ?? 0.86), o.feet[2]];
const place = (o: ShotIn, dist: number, lensY: number, sideDeg: number): V3 => {
  const a = o.facing + sideDeg * D2R;
  return [o.feet[0] + Math.sin(a) * dist, o.feet[1] + lensY, o.feet[2] + Math.cos(a) * dist];
};
/** the distance at which `span` meters fill `fill` of the frame height with a vertical fov */
const distFor = (span: number, fill: number, fov: number) => span / fill / (2 * Math.tan((fov * D2R) / 2));
/** foreground spots: between lens and hero at `k` of the way, offset sideways to `edge` of the frame half-width
 * (1.0 = centered on the frame edge, half cropped), so they sit low in a corner, soft, framing the hero. Keep them
 * SMALL (0.3-0.5 m): near the lens a barrel already fills half the frame. */
const fgSpots = (cam: V3, feet: V3, fov: number, k = 0.34, edge = 1.0): V3[] => {
  const dx = feet[0] - cam[0];
  const dz = feet[2] - cam[2];
  const L = Math.hypot(dx, dz) || 1;
  const rx = dz / L;
  const rz = -dx / L;
  const bx = cam[0] + dx * k;
  const bz = cam[2] + dz * k;
  const half = Math.tan(((fov * 9) / 16 / 2) * D2R) * L * k; // the frame half-width at that depth
  const o = half * edge;
  return [
    [bx + rx * o, feet[1], bz + rz * o],
    [bx - rx * o * 1.2, feet[1], bz - rz * o * 1.2],
  ];
};

export const heroLow = (o: ShotIn & { fill?: number }): Shot => {
  const fov = o.fov ?? 56;
  const d = distFor(o.height, o.fill ?? 0.4, fov);
  const pos = place(o, d, o.height * 0.36, o.side ?? 30);
  const h = head(o);
  return { cam: aim(pos, h, fov, 0.33), focus: h, blur: 2.2, fg: fgSpots(pos, o.feet, fov) };
};
export const medium = (o: ShotIn): Shot => {
  const fov = o.fov ?? 48;
  const d = distFor(o.height * 0.75, 0.62, fov);
  const pos = place(o, d, o.height * 0.72, o.side ?? 28);
  const h = head(o);
  return { cam: aim(pos, h, fov, 0.36), focus: h, blur: 1.6, fg: fgSpots(pos, o.feet, fov, 0.4, 1.0) };
};
export const closeUp = (o: ShotIn): Shot => {
  const fov = o.fov ?? 42;
  const d = distFor(o.height * 0.55, 0.5, fov);
  const pos = place(o, d, o.height * 0.84, o.side ?? 25);
  const h = head(o);
  return { cam: aim(pos, h, fov, 0.38), focus: h, blur: 2.6, fg: [] };
};
export const wide = (o: ShotIn): Shot => {
  const fov = o.fov ?? 62;
  const d = distFor(o.height, 0.18, fov);
  const pos = place(o, d, Math.max(1.6, o.height * 1.1), o.side ?? 20);
  const h = head(o);
  return { cam: aim(pos, h, fov, 0.5), focus: h, blur: 0.6, fg: fgSpots(pos, o.feet, fov, 0.3, 0.8) };
};
export const SHOTS = { heroLow, medium, closeUp, wide };
```

## 8. Inkbeat Engine — Characters (`src/inkbeat/char/`)

### `template/src/inkbeat/char/Character3D.tsx`
*472 lines · 21,433 bytes*

```tsx
// Character3D: a 3D cartoon person built from the family in family.ts. Real lit meshes: an egg head with a drawn
// face decal and ears, a skin neck, a shaped torso with a painted outfit, thick two-tone limbs (sleeves, pants)
// with skin hands and small shoes, hair and hat meshes that cast shadows, inverted-hull ink on every part, a soft
// contact shadow. Acting: expressions, auto blinks and breathing from `t`, head tilt / nod / turn, lean, stoop, walk,
// props held in the hand (the arm chain is shared with core/ik.ts).
//   <Character3D {...CAST.adult} position={[0, 0, 0]} yaw={0.4} faceCamera={cam.pos} t={t} face={{ mouth: "smile" }} />
import { useThree } from "@react-three/fiber";
import React, { useEffect, useMemo } from "react";
import * as THREE from "three";
import type { Eyes, Hat, Mouth, V3 } from "../types";
import { clothTexture, hairTexture, hatTexture, outfitColors, shade } from "./clothes";
import type { Outfit, OutfitColors } from "./clothes";
import { faceTexture } from "./face";
import {
  ANKLE_Y,
  ARM_R,
  buildOf,
  CLOTH,
  CONTACT,
  DEFAULT_FACE_STYLE,
  EYE_X,
  EYE_Y,
  FACE_SPAN,
  FOOT_X,
  HAIR,
  HAND_R,
  HAT_COLORS,
  HEAD_BOT,
  HEAD_HW,
  HEAD_ROLL,
  HIP_X,
  INK_K,
  INK_PARTS,
  LEG_R,
  LIGHT,
  NECK_R,
  SKIN,
  THUMB,
  TORSO_DEPTH,
  TORSO_R,
  WALK,
} from "./family";
import type { Build, FaceStyle } from "./family";
import {
  bunGeo,
  cuffGeo,
  earGeo,
  glassesGeo,
  hairGeo,
  hairHemGeo,
  handGeo,
  hatParts,
  hattedHairGeo,
  headGeo,
  shoeGeo,
  sphere,
  taperTube,
  torsoGeo,
} from "./geometry";
import type { HairKind } from "./geometry";
import { HandProp } from "./handProps";
import type { HandPropKind } from "./handProps";
import { Inked } from "./Inked";
import { charMat, faceMat, hullUniforms, inkMat, skinMat } from "./material";
import type { FaceUniforms } from "./material";
import { armChain, layoutOf, toCharacter, torsoRadiusAt } from "./skeleton";
import type { ArmPose, Layout } from "./skeleton";

export type { V3 };

export type Look = {
  skin?: string;
  outfit?: Outfit;
  /** outfit colors (top, inner shirt, bottom, shoes, accent / buttons) */
  colors?: Partial<OutfitColors>;
  hair?: HairKind;
  hairColor?: string;
  hat?: Hat;
  hatColor?: string;
  /** the hat band / pom-pom color */
  hatBand?: string;
  /** round glasses; a string sets the frame color */
  glasses?: boolean | string;
  /** facial hair drawn in the face decal; a string sets its color (default: the hair color) */
  mustache?: boolean | string;
  beard?: boolean | string;
  ears?: boolean;
  /** face style overrides (eye color, brows, nose, blush, lash, lines) */
  face?: Partial<FaceStyle>;
  /** head shape variant (any integer); default derived from the look */
  seed?: number;
};

export type FaceState = {
  eyes?: Eyes;
  mouth?: Mouth;
  brows?: "none" | "neutral" | "angry" | "worried" | "raised";
  /** -1..1: the eyes look sideways */
  look?: number;
  /** force a blink (otherwise blinks come from `t`) */
  blink?: boolean;
  /** 0..1 red face, cheeks first */
  flush?: number;
  /** a sweat drop on the temple */
  sweat?: boolean;
};

export type Pose = ArmPose & {
  /** walk phase in radians (advance ~2π per stride) */
  walk?: number;
  /** head roll (degrees, + = toward the character's right), nod (+ = down), extra turn (+ = toward its left) */
  headTilt?: number;
  headNod?: number;
  headYaw?: number;
};

/** a reusable character definition (see cast.ts) */
export type CharacterSpec = { height: number; build?: Partial<Build>; look: Look; face?: FaceState };

export type CharacterProps = {
  /** the soles, world units */
  position: V3;
  /** radians, 0 = facing +z */
  yaw?: number;
  /** soles to the top of the skull (no hat), world units */
  height?: number;
  /** turn toward this point (usually the camera): the body by faceCameraAmount, the head the rest, stopping
   *  threeQuarter degrees short so the face reads 3/4 (0 = allow a frontal face) */
  faceCamera?: V3;
  faceCameraAmount?: number;
  threeQuarter?: number;
  build?: Partial<Build>;
  look?: Look;
  face?: FaceState;
  pose?: Pose;
  /** seconds: drives the automatic blinks and breathing (omit for a still pose) */
  t?: number;
  /** a prop in the hand */
  hold?: HandPropKind | null;
  holdSide?: "L" | "R";
  castShadow?: boolean;
};

const D2R = Math.PI / 180;
const UP = new THREE.Vector3(0, 1, 0);
const wrap = (a: number) => Math.atan2(Math.sin(a), Math.cos(a));
const strHash = (s: string) => {
  let h = 2166136261;
  for (let i = 0; i < s.length; i++) h = Math.imul(h ^ s.charCodeAt(i), 16777619);
  return (h >>> 0) / 4294967296;
};
/** bright hats are capped to this sRGB luminance so they never bloom into a halo next to the face */
const HAT_MAX_L = 0.82;
const capLum = (c: string, maxL: number) => {
  const m = /^#([0-9a-f]{6})$/i.exec(c);
  if (!m) return c;
  const v = [0, 2, 4].map((i) => parseInt(m[1].slice(i, i + 2), 16) / 255);
  const l = 0.2126 * v[0] + 0.7152 * v[1] + 0.0722 * v[2];
  if (l <= maxL) return c;
  return "#" + v.map((x) => Math.round(Math.min(1, (x * maxL) / l) * 255).toString(16).padStart(2, "0")).join("");
};

/** deterministic blinks: one every ~3.9 s, 0.1 s long, about 18% doubles, none in the first 0.6 s */
export const blinkAt = (t: number, seed: number) => {
  if (t < 0.6) return false;
  const P = 3.9;
  const x = t + seed * 1.37;
  const k = Math.floor(x / P);
  const ph = x - k * P;
  const dbl = (k * 7919 + seed * 31) % 100 < 18;
  const on = (u: number) => u >= 0 && u < 0.1;
  return on(ph - 1.2) || (dbl && on(ph - 1.42));
};

/** the body yaw a character ends up with (pass it to core/ik.ts when the character uses faceCamera) */
export const bodyYawOf = (position: V3, yaw: number, faceCamera?: V3, amount = 0.5) => {
  if (!faceCamera) return yaw;
  const target = Math.atan2(faceCamera[0] - position[0], faceCamera[2] - position[2]);
  return yaw + wrap(target - yaw) * amount;
};

/** the head center in world space (for CastLight, focus and framing) */
export const headOf = (position: V3, height = 1.7, build?: Partial<Build>, pose: ArmPose = {}): V3 => {
  const l = layoutOf(build);
  const p = toCharacter(new THREE.Vector3(0, l.headY, 0), l, pose);
  return [position[0], position[1] + p.y * height, position[2] + p.z * height];
};

// push a point out of the torso so sleeves never sink into it
const clearTorso = (p: THREE.Vector3, l: Layout, margin: number) => {
  const rx = torsoRadiusAt(p.y, l);
  if (rx > 0) {
    const rz = rx * TORSO_DEPTH * l.b.torsoDepth;
    const e = Math.hypot(p.x / (rx * 1.08 + margin), p.z / (rz * 1.08 + margin));
    if (e < 1 && e > 1e-4) {
      p.x /= e;
      p.z /= e;
    }
  }
  return p;
};

const curvePts = (ctrl: THREE.Vector3[], n: number) => new THREE.CatmullRomCurve3(ctrl, false, "centripetal").getPoints(n);

export const Character3D: React.FC<CharacterProps> = (props) => {
  const { position } = props;
  const height = props.height ?? 1.7;
  const look = props.look ?? {};
  const face = props.face ?? {};
  const pose = props.pose ?? {};
  const b = buildOf(props.build);
  const l = layoutOf(b);
  const size = useThree((s) => s.size);
  hullUniforms.uViewH.value = size.height || 1920;

  const hat: Hat = look.hat ?? "none";
  const hair: HairKind = look.hair ?? "crop";
  const skin = look.skin ?? SKIN.light;
  const hairColor = look.hairColor ?? HAIR.espresso;
  const colors: OutfitColors = { top: CLOTH.teal, inner: CLOTH.cream, bottom: CLOTH.denim, shoes: CLOTH.chestnut, accent: CLOTH.horn, ...(look.colors ?? {}) };
  const outfit: Outfit = look.outfit ?? "shirt";
  const oc = outfitColors(outfit, colors);
  const seed = look.seed ?? Math.floor(strHash(colors.top + hat + hairColor + skin + height.toFixed(2)) * 16);
  const style: FaceStyle = { ...DEFAULT_FACE_STYLE, ...(look.face ?? {}) };
  const cast = props.castShadow ?? true;
  const hs = b.headScale;
  const W = INK_K * HEAD_HW * 2; // ink hull base width
  const ink = (part: keyof typeof INK_PARTS, k = 1) => INK_PARTS[part][0] * W * k;
  const under = (part: keyof typeof INK_PARTS) => INK_PARTS[part][1];

  // ---------------------------------------------------------------- orientation: body, then a 3/4 head
  const yaw0 = props.yaw ?? 0;
  const yaw = bodyYawOf(position, yaw0, props.faceCamera, props.faceCameraAmount);
  let headYaw = (pose.headYaw ?? 0) * D2R;
  if (props.faceCamera) {
    const target = Math.atan2(props.faceCamera[0] - position[0], props.faceCamera[2] - position[2]);
    const rest = wrap(target - yaw);
    const tq = (props.threeQuarter ?? 22) * D2R;
    const sgn = rest >= 0 ? 1 : -1;
    headYaw += Math.max(-50 * D2R, Math.min(50 * D2R, rest - sgn * tq));
  }
  const t = props.t;
  const breath = t === undefined ? 0 : Math.sin(t * 1.7 + seed);
  const blink = face.blink ?? (t !== undefined && blinkAt(t, seed));
  const walking = pose.walk !== undefined;
  const ph = pose.walk ?? 0;
  const walkBob = walking ? Math.abs(Math.cos(ph)) * 0.011 - 0.0055 : 0;
  const rollSeed = strHash(String(seed) + "roll") * 2 - 1;
  const seedRoll = Math.sign(rollSeed || 1) * (HEAD_ROLL[0] + (HEAD_ROLL[1] - HEAD_ROLL[0]) * Math.abs(rollSeed));
  const headTilt = (pose.headTilt ?? 0) + seedRoll;
  const headNod = (pose.headNod ?? 0) - b.stoop * 0.75;

  // ---------------------------------------------------------------- materials
  const headMat = useMemo(() => faceMat(skin, 1 / (2 * FACE_SPAN * HEAD_HW), FACE_SPAN), [skin]);
  useEffect(() => () => headMat.dispose(), [headMat]);
  const facial = (v: boolean | string | undefined) => (v ? (typeof v === "string" ? v : hairColor) : false);
  const ftex = faceTexture({
    eyes: face.eyes,
    mouth: face.mouth,
    brows: face.brows,
    look: face.look,
    blink,
    sweat: face.sweat,
    style,
    skin,
    browColor: style.browColor ?? (hair === "none" ? shade(skin, 0.45) : shade(hairColor, 0.72)),
    mustache: facial(look.mustache),
    beard: facial(look.beard),
  });
  {
    const u = headMat.userData.u as FaceUniforms;
    u.uFaceMap.value = ftex;
    u.uFlush.value = face.flush ?? 0;
  }
  const skinM = skinMat(skin);
  const torsoMat = charMat("#ffffff", { spec: LIGHT.clothSpec, map: clothTexture(outfit, colors, seed + 1) });
  const sleeveMat = charMat(oc.sleeve, { spec: LIGHT.clothSpec * 0.8 });
  const cuffMat = charMat(oc.cuff, { spec: LIGHT.clothSpec * 0.6 });
  const legMat = charMat(oc.leg, { spec: LIGHT.clothSpec * 0.7 });
  const hemMat = charMat(oc.hem, { spec: LIGHT.clothSpec * 0.5 });
  const shoeMat = charMat(colors.shoes, { spec: 0.55, gloss: 0.3 });
  const soleMat = charMat(shade(colors.shoes, 0.5), { spec: 0.1 });
  const hairMat = charMat(hairColor, { spec: 0.12, rim: 0.4, map: hairTexture() });

  // ---------------------------------------------------------------- limbs (rebuilt when the pose changes)
  const armL = pose.armL;
  const armR = pose.armR;
  const limbKey = [JSON.stringify(b), armL, armR, pose.armLFwd ?? 0, pose.armRFwd ?? 0, walking ? ph.toFixed(3) : "-"].join("|");
  const limbs = useMemo(() => {
    const arm = (side: "L" | "R") => {
      const s = side === "L" ? -1 : 1;
      const { S, E, H } = armChain(pose, side, l);
      if (walking) {
        const sw = -s * Math.sin(ph) * WALK.arm;
        E.z += sw * 0.45;
        H.z += sw;
      }
      const fore = H.clone().sub(E).normalize();
      const wrist = H.clone().addScaledVector(fore, -HAND_R * b.hand * 0.85);
      // the sleeve starts inside the torso, so its open end never shows at the shoulder
      const S0 = new THREE.Vector3(S.x * 0.5, S.y - 0.025, S.z);
      const raw = curvePts([S0, S, E, wrist], 28);
      const cleared = raw.map((p, i) => (i < 6 || i > raw.length - 3 ? p : clearTorso(p.clone(), l, ARM_R[0] * b.limb)));
      // refit a smooth curve through every fourth cleared point, so pushing out of the torso never leaves a kink
      const pts = curvePts(cleared.filter((_, i) => i % 4 === 0 || i === cleared.length - 1), 28);
      const geo = taperTube(pts, ARM_R[0] * b.limb, ARM_R[1] * b.limb, 34, 14);
      return { geo, hand: H, wrist, fore, side: s };
    };
    const leg = (side: 1 | -1) => {
      const sw = walking ? side * Math.sin(ph) * WALK.stride : 0;
      const lift = walking ? Math.max(0, side * Math.cos(ph)) * WALK.lift : 0;
      const hx = side * TORSO_R * b.torsoWidth * HIP_X;
      const fx = side * TORSO_R * b.torsoWidth * FOOT_X;
      const hip = new THREE.Vector3(hx, l.hipY, 0);
      const ankle = new THREE.Vector3(fx, ANKLE_Y + lift, sw);
      const knee = new THREE.Vector3((hx + fx) / 2, (l.hipY + ankle.y) / 2 + lift * 0.3, sw * 0.45 + 0.008 + lift * 0.6);
      const pts = curvePts([hip, knee, ankle], 30);
      const r = LEG_R.map((x) => x * b.limb) as [number, number];
      return { geo: taperTube(pts, r[0], r[1], 34, 16), ankle, lift, r1: r[1], dir: ankle.clone().sub(knee).normalize() };
    };
    return { aL: arm("L"), aR: arm("R"), lL: leg(-1), lR: leg(1) };
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [limbKey]);
  useEffect(
    () => () => {
      limbs.aL.geo.dispose();
      limbs.aR.geo.dispose();
      limbs.lL.geo.dispose();
      limbs.lR.geo.dispose();
    },
    [limbs],
  );

  const holdArm = (props.holdSide ?? "R") === "L" ? limbs.aL : limbs.aR;
  const quatAlong = (d: THREE.Vector3) => new THREE.Quaternion().setFromUnitVectors(UP, d.clone().normalize());

  // ---------------------------------------------------------------- head parts
  const head = headGeo(seed);
  const parts = hatParts(hat, seed);
  const hatColor = capLum(look.hatColor ?? HAT_COLORS[hat] ?? CLOTH.charcoal, HAT_MAX_L);
  const hatBand = look.hatBand ?? (hat === "beanie" ? CLOTH.cream : hat === "sunhat" ? CLOTH.rose : shade(hatColor, 0.6));
  const hairG = hair === "none" ? null : hat !== "none" ? hattedHairGeo(hat, hair, seed) : hairGeo(hair, seed);
  const hairHem = hairG && hat !== "none" ? hairHemGeo(hairG) : null;
  const bun = hair === "bun" && hat === "none" ? bunGeo(seed) : null;
  const ears = (look.ears ?? true) && !(hair === "bob" && hat === "none");
  const glasses = look.glasses ? glassesGeo(seed, EYE_X, EYE_Y) : null;
  const glassesMat = charMat(typeof look.glasses === "string" ? look.glasses : "#4a3426", { spec: 0.8, gloss: 0.5 });

  const lean = (pose.lean ?? 0) * D2R;
  const bob = (pose.bob ?? 0) / 430 + walkBob;
  const shoes = shoeGeo();
  const handScale = HAND_R * b.hand;

  return (
    <group position={position} rotation={[0, yaw, 0]} scale={height}>
      <ContactShadow w={TORSO_R * 2 * b.torsoWidth * CONTACT.size} />
      <group rotation={[lean, 0, 0]}>
        {/* legs, pant hems and shoes */}
        {[limbs.lL, limbs.lR].map((g, i) => (
          <group key={i}>
            <Inked geo={g.geo} mat={legMat} ink={ink("limb")} under={under("limb")} cast={cast} />
            <Inked geo={cuffGeo()} mat={hemMat} ink={ink("limb", 0.6)} under={0.2} cast={cast} position={g.ankle.clone().addScaledVector(g.dir, -g.r1 * 0.6)} quaternion={quatAlong(g.dir)} scale={[g.r1 * 1.12, g.r1 * 0.9, g.r1 * 1.12]} />
            <group position={[g.ankle.x, g.lift, g.ankle.z]} rotation={[-g.lift * 3, 0, 0]}>
              <Inked geo={shoes.upper} mat={shoeMat} ink={ink("shoe")} under={under("shoe")} cast={cast} />
              <Inked geo={shoes.sole} mat={soleMat} ink={ink("shoe", 0.7)} under={0.1} cast={cast} />
            </group>
          </group>
        ))}
        <group position={[0, bob, 0]}>
          {/* upper body: stoops about the hips */}
          <group position={[0, l.hipY, 0]} rotation={[b.stoop * D2R, 0, 0]}>
            <group position={[0, -l.hipY, 0]}>
              <group position={[0, l.torsoY0, 0]} scale={[1 + breath * 0.004, 1 + breath * 0.007, 1 + breath * 0.006]}>
                <Inked geo={torsoGeo(b.torso, b.torsoWidth, b.torsoDepth, b.torsoHeight)} mat={torsoMat} ink={ink("torso")} under={under("torso")} cast={cast} />
              </group>
              <Neck l={l} mat={skinM} ink={ink("ear")} cast={cast} />
              {/* arms, cuffs, hands */}
              {[limbs.aL, limbs.aR].map((a, i) => (
                <group key={i}>
                  <Inked geo={a.geo} mat={sleeveMat} ink={ink("limb")} under={under("limb")} cast={cast} />
                  <Inked geo={cuffGeo()} mat={cuffMat} ink={ink("limb", 0.6)} under={0.2} cast={cast} position={a.wrist} quaternion={quatAlong(a.fore)} scale={[ARM_R[1] * b.limb * 1.18, ARM_R[1] * b.limb * 0.75, ARM_R[1] * b.limb * 1.18]} />
                  <group position={a.hand} quaternion={quatAlong(a.fore)}>
                    <Inked geo={handGeo()} mat={skinM} ink={ink("hand")} under={under("hand")} cast={cast} scale={handScale} />
                    <Inked geo={sphere()} mat={skinM} ink={ink("hand", 0.7)} under={0.2} cast={cast} position={[-a.side * handScale * 0.62, -handScale * 0.15, handScale * 0.62]} scale={handScale * THUMB} />
                  </group>
                </group>
              ))}
              {props.hold ? (
                <group position={holdArm.hand} quaternion={quatAlong(holdArm.fore)}>
                  <HandProp kind={props.hold} />
                </group>
              ) : null}
              {/* head: pivots at the chin */}
              <group position={[0, l.chinY + breath * 0.0012, 0]} rotation={[0, headYaw, 0]}>
                <group rotation={[headNod * D2R, 0, -headTilt * D2R]}>
                  <group position={[0, HEAD_BOT * HEAD_HW * hs, 0]} scale={hs}>
                    <Inked geo={head} mat={headMat} ink={ink("head") / hs} under={under("head")} cast={cast} />
                    {ears
                      ? ([1, -1] as const).map((s) => <Inked key={s} geo={earGeo(s, seed)} mat={skinM} ink={ink("ear") / hs} under={under("ear")} cast={cast} />)
                      : null}
                    {hairG ? <Inked geo={hairG} mat={hairMat} ink={ink("hair") / hs} under={under("hair")} cast={cast} /> : null}
                    {hairHem ? <mesh geometry={hairHem} material={inkMat()} /> : null}
                    {bun ? <Inked geo={bun} mat={hairMat} ink={ink("hair") / hs} under={under("hair")} cast={cast} /> : null}
                    {/* thin wire: no post ink on the glasses (it would fill the rims) */}
                    {glasses ? <mesh geometry={glasses} material={glassesMat} castShadow={cast} userData={{ outline: false }} /> : null}
                    {parts.map((p, i) => (
                      <Inked
                        key={i}
                        geo={p.geo}
                        mat={charMat(p.color === "hat" ? hatColor : p.color === "band" ? hatBand : p.color, { spec: p.spec ?? 0, gloss: (p.spec ?? 0) * 0.2, rim: p.rim, map: p.tex ? hatTexture(p.tex) : null })}
                        ink={p.hull ? (ink("hat") * (p.inkK ?? 1)) / hs : 0}
                        under={under("hat")}
                        cast={cast && (p.cast ?? false)}
                      />
                    ))}
                  </group>
                </group>
              </group>
            </group>
          </group>
        </group>
      </group>
    </group>
  );
};

// ------------------------------------------------------------------ neck
const neckCache = new Map<string, THREE.BufferGeometry>();
const Neck: React.FC<{ l: Layout; mat: THREE.Material; ink: number; cast: boolean }> = ({ l, mat, ink, cast }) => {
  const r = NECK_R * Math.sqrt(l.b.headScale) * (0.85 + 0.15 * l.b.torsoWidth);
  const key = [r.toFixed(4), l.neckY0.toFixed(4), l.neckY1.toFixed(4)].join("|");
  let g = neckCache.get(key);
  if (!g) {
    g = new THREE.CylinderGeometry(r * 0.94, r, l.neckY1 - l.neckY0, 24, 1, true);
    g.translate(0, (l.neckY0 + l.neckY1) / 2, -r * 0.15);
    if (neckCache.size > 64) neckCache.clear();
    neckCache.set(key, g);
  }
  return <Inked geo={g} mat={mat} ink={ink} under={0.2} cast={cast} />;
};

// ------------------------------------------------------------------ soft contact shadow
let shadowTex: THREE.CanvasTexture | null = null;
const contactTex = () => {
  if (shadowTex) return shadowTex;
  const cv = document.createElement("canvas");
  cv.width = cv.height = 128;
  const ctx = cv.getContext("2d")!;
  const [r, g0, b] = CONTACT.rgb;
  const g = ctx.createRadialGradient(64, 64, 0, 64, 64, 64);
  g.addColorStop(0, `rgba(${r},${g0},${b},1)`);
  g.addColorStop(0.5, `rgba(${r},${g0},${b},0.7)`);
  g.addColorStop(1, `rgba(${r},${g0},${b},0)`);
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, 128, 128);
  shadowTex = new THREE.CanvasTexture(cv);
  shadowTex.colorSpace = THREE.SRGBColorSpace;
  return shadowTex;
};
let shadowMat: THREE.MeshBasicMaterial | null = null;
let shadowGeo: THREE.PlaneGeometry | null = null;
const ContactShadow: React.FC<{ w: number }> = ({ w }) => {
  shadowMat ??= new THREE.MeshBasicMaterial({ map: contactTex(), transparent: true, opacity: CONTACT.opacity, depthWrite: false, toneMapped: false, polygonOffset: true, polygonOffsetFactor: -2 });
  shadowGeo ??= new THREE.PlaneGeometry(1, 1);
  return <mesh geometry={shadowGeo} material={shadowMat} rotation={[-Math.PI / 2, 0, 0]} position={[0, 0.004, 0.012]} scale={[w, w * 0.72, 1]} renderOrder={1} />;
};

export { charLook, setCharInk } from "./material";
export type { Outfit, OutfitColors } from "./clothes";
export type { HairKind } from "./geometry";
export type { HandPropKind } from "./handProps";
export type { Build, FaceStyle } from "./family";
```

### `template/src/inkbeat/char/Inked.tsx`
*26 lines · 1,127 bytes*

```tsx
// A lit mesh plus its inverted-hull ink outline.
import React from "react";
import * as THREE from "three";
import { hullGeo } from "./geometry";
import { hullMat } from "./material";

export type InkedProps = {
  geo: THREE.BufferGeometry;
  mat: THREE.Material;
  ink?: number; // hull width in character units (h = 1); 0 = no hull
  under?: number; // extra hull width on the underside (0.5 = 1.5x under the chin)
  cast?: boolean;
  receive?: boolean;
  position?: [number, number, number] | THREE.Vector3;
  rotation?: [number, number, number];
  quaternion?: THREE.Quaternion;
  scale?: number | [number, number, number];
  renderOrder?: number;
};

export const Inked: React.FC<InkedProps> = ({ geo, mat, ink = 0.007, under = 0.5, cast = true, receive = true, position, rotation, quaternion, scale, renderOrder }) => (
  <group position={position} rotation={rotation} quaternion={quaternion} scale={scale}>
    <mesh geometry={geo} material={mat} castShadow={cast} receiveShadow={receive} renderOrder={renderOrder} />
    {ink > 0 ? <mesh geometry={hullGeo(geo)} material={hullMat(ink, under)} /> : null}
  </group>
);
```

### `template/src/inkbeat/char/cast.ts`
*52 lines · 2,046 bytes*

```typescript
// Three example characters of the family, ready to spread into <Character3D {...CAST.adult} position={...} />.
// Copy one and change the overrides to design your own: build (proportions), look (skin, outfit, colors, hair, hat,
// glasses, facial hair, face style). Keep every character of a film inside one family (family.ts).
import type { CharacterSpec } from "./Character3D";
import { CLOTH, ELDER_BUILD, HAIR, KID_BUILD, SKIN } from "./family";

export const CAST = {
  /** an adult: block torso, open jacket over a shirt, swept hair, a hook nose */
  adult: {
    height: 1.74,
    build: { torso: "block", torsoWidth: 1.02 },
    look: {
      skin: SKIN.medium,
      outfit: "jacket",
      colors: { top: CLOTH.teal, inner: CLOTH.cream, bottom: CLOTH.charcoal, shoes: CLOTH.oxblood, accent: CLOTH.horn },
      hair: "swoop",
      hairColor: HAIR.espresso,
      face: { nose: "hook", blush: 0.22, brow: 1.1 },
      seed: 3,
    },
  },
  /** a kid: a bigger head (1.32x), a barrel torso, shorter arms and legs, overalls, a cap, curly hair */
  kid: {
    height: 1.16,
    build: KID_BUILD,
    look: {
      skin: SKIN.brown,
      outfit: "overalls",
      colors: { top: CLOTH.denim, inner: CLOTH.mustard, bottom: CLOTH.denim, shoes: CLOTH.brick, accent: CLOTH.brass },
      hair: "curly",
      hairColor: HAIR.black,
      hat: "cap",
      face: { nose: "button", blush: 0.5, lash: true, eyeColor: "#2a1d1a" },
      seed: 6,
    },
  },
  /** an elder: a pear torso, a 9° stoop, silver hair in a bun, round glasses, smile lines, an apron over a print dress */
  elder: {
    height: 1.62,
    build: ELDER_BUILD,
    look: {
      skin: SKIN.fair,
      outfit: "apron",
      colors: { top: CLOTH.mustard, inner: CLOTH.rose, bottom: CLOTH.cocoa, shoes: CLOTH.chestnut, accent: CLOTH.cream },
      hair: "bun",
      hairColor: HAIR.silver,
      glasses: true,
      face: { nose: "button", blush: 0.3, lines: true, brow: 1.25, eyeColor: "#4a5a6a" },
      seed: 9,
    },
  },
} satisfies Record<string, CharacterSpec>;
```

### `template/src/inkbeat/char/clothes.ts`
*651 lines · 25,409 bytes*

```typescript
// Painted clothing for the torso, plus the hair and hat textures. The torso canvas wraps the lathe:
// canvas x = angle (front at x = 512, the visible front half spans x 256…768), canvas y = height (top row = torso
// top, bottom row = torso bottom). Base colors are flat; the light does the shading. Every outfit has seams,
// stitching, pockets and buttons; outfitColors() tells the limbs which colors continue the outfit.
import * as THREE from "three";
import { CLOTH, INK } from "./family";

export type Outfit = "shirt" | "vest" | "jacket" | "sweater" | "apron" | "overalls";
export const OUTFITS: Outfit[] = ["shirt", "vest", "jacket", "sweater", "apron", "overalls"];

/** outfit colors: top = the main garment, inner = the shirt under it, bottom = pants / skirt, accent = buttons */
export type OutfitColors = { top: string; inner: string; bottom: string; shoes: string; accent: string };

const S = 1024;
const hex = (c: string) => {
  const h = c.replace("#", "");
  const f = h.length === 3 ? h.split("").map((x) => x + x).join("") : h;
  return [0, 2, 4].map((i) => parseInt(f.slice(i, i + 2), 16));
};
const toHex = (v: number[]) => `#${v.map((x) => Math.max(0, Math.min(255, Math.round(x))).toString(16).padStart(2, "0")).join("")}`;
/** multiply a color (optionally per channel) */
export const shade = (c: string, k: number, tint: [number, number, number] = [1, 1, 1]) => toHex(hex(c).map((x, i) => x * k * tint[i]));
export const mixc = (a: string, b: string, u: number) => {
  const A = hex(a);
  const B = hex(b);
  return toHex(A.map((x, i) => x + (B[i] - x) * u));
};
const rgba = (c: string, a: number) => {
  const [r, g, b] = hex(c);
  return `rgba(${r},${g},${b},${a})`;
};

/** which colors the sleeves, cuffs and pant legs take for an outfit */
export const outfitColors = (o: Outfit, c: OutfitColors) => {
  switch (o) {
    case "vest":
      return { sleeve: c.inner, cuff: shade(c.inner, 0.9), leg: c.bottom, hem: shade(c.bottom, 0.82) };
    case "jacket":
      return { sleeve: c.top, cuff: c.inner, leg: c.bottom, hem: shade(c.bottom, 0.82) };
    case "sweater":
      return { sleeve: c.top, cuff: shade(c.top, 0.8), leg: c.bottom, hem: shade(c.bottom, 0.82) };
    case "apron":
      return { sleeve: c.inner, cuff: shade(c.inner, 0.86), leg: c.bottom, hem: shade(c.bottom, 0.82) };
    case "overalls":
      return { sleeve: c.inner, cuff: shade(c.inner, 0.86), leg: c.top, hem: mixc(c.top, "#ffffff", 0.18) };
    default:
      return { sleeve: c.top, cuff: shade(c.top, 0.84), leg: c.bottom, hem: shade(c.bottom, 0.82) };
  }
};

// t = height fraction on the torso (0 bottom … 1 top); u = around (0.5 front)
const Y = (t: number) => (1 - t) * S;
const X = (u: number) => u * S;
/** front-half unit: -1 … 1 spans the visible front (u 0.25 … 0.75) */
const FX = (f: number) => X(0.5 + f * 0.25);

type Ctx = CanvasRenderingContext2D;
type Pt = [number, number];

const line = (ctx: Ctx, pts: Pt[]) => {
  ctx.beginPath();
  pts.forEach(([x, y], i) => (i ? ctx.lineTo(x, y) : ctx.moveTo(x, y)));
};
/** dashed thread stitching */
const stitch = (ctx: Ctx, pts: Pt[], color: string, w = 4) => {
  ctx.save();
  ctx.strokeStyle = color;
  ctx.lineWidth = w;
  ctx.lineCap = "round";
  ctx.setLineDash([11, 9]);
  line(ctx, pts);
  ctx.stroke();
  ctx.restore();
};
/** a seam: a dark fold line with a faint light edge beside it */
const seam = (ctx: Ctx, pts: Pt[], color: string, w = 7) => {
  ctx.save();
  ctx.lineCap = "round";
  ctx.lineJoin = "round";
  ctx.strokeStyle = "rgba(255,252,246,0.12)";
  ctx.lineWidth = w * 0.6;
  ctx.translate(w * 0.55, 0);
  line(ctx, pts);
  ctx.stroke();
  ctx.translate(-w * 0.55, 0);
  ctx.strokeStyle = color;
  ctx.lineWidth = w;
  line(ctx, pts);
  ctx.stroke();
  ctx.restore();
};
/** a four-hole button with an ink rim and a soft highlight */
const button = (ctx: Ctx, x: number, y: number, r: number, col: string) => {
  ctx.beginPath();
  ctx.arc(x, y, r, 0, Math.PI * 2);
  ctx.fillStyle = col;
  ctx.fill();
  ctx.lineWidth = r * 0.26;
  ctx.strokeStyle = INK;
  ctx.stroke();
  ctx.beginPath();
  ctx.arc(x, y, r * 0.62, 0, Math.PI * 2);
  ctx.strokeStyle = shade(col, 0.72);
  ctx.lineWidth = r * 0.12;
  ctx.stroke();
  ctx.fillStyle = shade(col, 0.45);
  for (const [dx, dy] of [[-1, -1], [1, -1], [-1, 1], [1, 1]]) {
    ctx.beginPath();
    ctx.arc(x + dx * r * 0.24, y + dy * r * 0.24, r * 0.12, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.beginPath();
  ctx.ellipse(x + r * 0.32, y - r * 0.38, r * 0.3, r * 0.16, -0.5, 0, Math.PI * 2);
  ctx.fillStyle = "rgba(255,253,246,0.7)";
  ctx.fill();
};
const rrect = (ctx: Ctx, x: number, y: number, w: number, h: number, fill: string, stroke?: string, lw = 6, r = 8) => {
  ctx.beginPath();
  ctx.roundRect(x, y, w, h, r);
  ctx.fillStyle = fill;
  ctx.fill();
  if (stroke) {
    ctx.strokeStyle = stroke;
    ctx.lineWidth = lw;
    ctx.stroke();
  }
};
/** a patch pocket with stitching on three sides, an optional flap and button */
const pocket = (ctx: Ctx, cx: number, top: number, w: number, h: number, fill: string, dark: string, thread: string, flap = false, btn?: string) => {
  ctx.beginPath();
  ctx.moveTo(cx - w / 2, top);
  ctx.lineTo(cx + w / 2, top);
  ctx.lineTo(cx + w / 2, top + h * 0.82);
  ctx.lineTo(cx, top + h);
  ctx.lineTo(cx - w / 2, top + h * 0.82);
  ctx.closePath();
  ctx.fillStyle = fill;
  ctx.fill();
  ctx.strokeStyle = dark;
  ctx.lineWidth = 6;
  ctx.lineJoin = "round";
  ctx.stroke();
  stitch(ctx, [[cx - w / 2 + 9, top + 6], [cx - w / 2 + 9, top + h * 0.8 - 2], [cx, top + h - 10], [cx + w / 2 - 9, top + h * 0.8 - 2], [cx + w / 2 - 9, top + 6]], thread, 3);
  if (flap) {
    rrect(ctx, cx - w / 2 - 4, top - 6, w + 8, h * 0.3, mixc(fill, "#000000", 0.06), dark, 6, 6);
    stitch(ctx, [[cx - w / 2 + 6, top + h * 0.3 - 16], [cx + w / 2 - 6, top + h * 0.3 - 16]], thread, 3);
    if (btn) button(ctx, cx, top + h * 0.2, 10, btn);
  }
};
/** pants below a line: side seams, a fly, a light weave */
const pants = (ctx: Ctx, t: number, col: string) => {
  ctx.fillStyle = col;
  ctx.fillRect(0, Y(t), S, S - Y(t));
  const dk = shade(col, 0.62);
  seam(ctx, [[X(0.5), Y(t)], [X(0.5), Y(0.0)]], dk, 6);
  stitch(ctx, [[X(0.5) + 18, Y(t) + 6], [X(0.5) + 18, Y(0.04)], [X(0.5) + 4, Y(0.0)]], rgba(shade(col, 1.45), 0.7), 3);
  for (const u of [0.25, 0.75]) seam(ctx, [[X(u), Y(t)], [X(u), S]], dk, 6);
};
/** a belt with loops and a prong buckle */
const belt = (ctx: Ctx, t0: number, t1: number, col: string, metal: string) => {
  ctx.fillStyle = col;
  ctx.fillRect(0, Y(t1), S, Y(t0) - Y(t1));
  ctx.fillStyle = "rgba(255,250,240,0.1)";
  ctx.fillRect(0, Y(t1), S, 4);
  stitch(ctx, [[0, Y(t1) + 8], [S, Y(t1) + 8]], rgba(shade(col, 1.8), 0.55), 2);
  stitch(ctx, [[0, Y(t0) - 8], [S, Y(t0) - 8]], rgba(shade(col, 1.8), 0.55), 2);
  const h = Y(t0) - Y(t1);
  for (const f of [-0.7, -0.35, 0.35, 0.7]) rrect(ctx, FX(f) - 6, Y(t1) - 4, 12, h + 8, shade(col, 1.15), shade(col, 0.6), 3, 3);
  const bx = FX(0.06);
  ctx.strokeStyle = metal;
  ctx.lineWidth = 9;
  ctx.beginPath();
  ctx.roundRect(bx - h * 0.55, Y(t1) - h * 0.1, h * 1.1, h * 1.2, 6);
  ctx.stroke();
  ctx.strokeStyle = INK;
  ctx.lineWidth = 3;
  ctx.stroke();
  seam(ctx, [[bx, Y(t1) + h * 0.1], [bx, Y(t0) - h * 0.1]], metal, 6);
};
/** soft painterly drift and a fine diagonal twill so large fabric areas are not dead flat */
const fabric = (ctx: Ctx, col: string, seed: number) => {
  ctx.fillStyle = col;
  ctx.fillRect(0, 0, S, S);
  for (let i = 0; i < 22; i++) {
    const a = Math.sin(seed * 11.7 + i * 5.3) * 0.5 + 0.5;
    const b = Math.sin(seed * 2.9 + i * 9.1) * 0.5 + 0.5;
    const r = 70 + 150 * (Math.sin(i * 4.3 + seed) * 0.5 + 0.5);
    const g = ctx.createRadialGradient(a * S, b * S, 0, a * S, b * S, r);
    g.addColorStop(0, i % 2 ? "rgba(20,24,40,0.05)" : "rgba(255,248,236,0.05)");
    g.addColorStop(1, "rgba(0,0,0,0)");
    ctx.fillStyle = g;
    ctx.fillRect(0, 0, S, S);
  }
  ctx.save();
  ctx.globalAlpha = 0.04;
  ctx.strokeStyle = "#000000";
  ctx.lineWidth = 1.5;
  for (let k = -S; k < S; k += 7) {
    ctx.beginPath();
    ctx.moveTo(k, 0);
    ctx.lineTo(k + S, S);
    ctx.stroke();
  }
  ctx.restore();
};
/** the head and neck shade the top of the torso */
const neckShade = (ctx: Ctx) => {
  const g = ctx.createLinearGradient(0, Y(0.97), 0, Y(0.74));
  g.addColorStop(0, "rgba(22,26,46,0.4)");
  g.addColorStop(1, "rgba(22,26,46,0)");
  ctx.fillStyle = g;
  ctx.fillRect(0, Y(1), S, Y(0.74) - Y(1));
};
/** shirt collar points around the neck */
const collar = (ctx: Ctx, col: string, dark: string, spread = 0.3) => {
  for (const s of [-1, 1]) {
    ctx.beginPath();
    ctx.moveTo(FX(s * 0.03), Y(0.86));
    ctx.quadraticCurveTo(FX(s * spread * 0.6), Y(0.93), FX(s * spread * 1.15), Y(0.955));
    ctx.lineTo(FX(s * spread * 0.95), Y(0.79));
    ctx.closePath();
    ctx.fillStyle = col;
    ctx.fill();
    ctx.strokeStyle = dark;
    ctx.lineWidth = 6;
    ctx.lineJoin = "round";
    ctx.stroke();
    stitch(ctx, [[FX(s * 0.07), Y(0.855)], [FX(s * spread * 0.88), Y(0.81)]], rgba(shade(col, 0.6), 0.8), 2.5);
  }
};
/** a knit rib band between two heights */
const rib = (ctx: Ctx, t0: number, t1: number, col: string) => {
  ctx.fillStyle = shade(col, 0.92);
  ctx.fillRect(0, Y(t1), S, Y(t0) - Y(t1));
  ctx.strokeStyle = rgba(shade(col, 0.66), 0.7);
  ctx.lineWidth = 4;
  for (let x = 0; x < S; x += 12) {
    ctx.beginPath();
    ctx.moveTo(x, Y(t1));
    ctx.lineTo(x, Y(t0));
    ctx.stroke();
  }
  ctx.fillStyle = "rgba(20,24,40,0.18)";
  ctx.fillRect(0, Y(t0) - 5, S, 5);
};

const cache = new Map<string, THREE.CanvasTexture>();
export const clothTexture = (outfit: Outfit, c: OutfitColors, seed = 1) => {
  const key = [outfit, c.top, c.inner, c.bottom, c.accent, seed].join("|");
  const hit = cache.get(key);
  if (hit) return hit;
  const cv = document.createElement("canvas");
  cv.width = S;
  cv.height = S;
  const ctx = cv.getContext("2d")!;
  const top = c.top;
  const dark = shade(top, 0.6, [0.96, 0.96, 1.06]);
  const thread = rgba(mixc(top, "#fff8ea", 0.72), 0.85);
  const innerDark = shade(c.inner, 0.62);

  switch (outfit) {
    case "vest": {
      // a shirt under a buttoned waistcoat with welt pockets
      fabric(ctx, c.inner, seed);
      pants(ctx, 0.16, c.bottom);
      collar(ctx, mixc(c.inner, "#ffffff", 0.2), innerDark, 0.26);
      ctx.beginPath();
      ctx.moveTo(0, Y(0.9));
      ctx.lineTo(FX(-0.3), Y(0.9));
      ctx.lineTo(FX(-0.02), Y(0.5));
      ctx.lineTo(FX(-0.02), Y(0.16));
      ctx.lineTo(FX(-0.12), Y(0.08));
      ctx.lineTo(FX(-0.5), Y(0.14));
      ctx.lineTo(FX(-1.6), Y(0.14));
      ctx.lineTo(FX(-1.6), Y(0.9));
      ctx.closePath();
      ctx.moveTo(S, Y(0.9));
      ctx.lineTo(FX(0.3), Y(0.9));
      ctx.lineTo(FX(0.02), Y(0.5));
      ctx.lineTo(FX(0.02), Y(0.16));
      ctx.lineTo(FX(0.12), Y(0.08));
      ctx.lineTo(FX(0.5), Y(0.14));
      ctx.lineTo(FX(1.6), Y(0.14));
      ctx.lineTo(FX(1.6), Y(0.9));
      ctx.closePath();
      ctx.save();
      ctx.clip();
      fabric(ctx, top, seed + 3);
      ctx.restore();
      for (const s of [-1, 1]) {
        seam(ctx, [[FX(s * 0.3), Y(0.9)], [FX(s * 0.02), Y(0.5)], [FX(s * 0.02), Y(0.16)], [FX(s * 0.12), Y(0.08)], [FX(s * 0.5), Y(0.14)], [FX(s * 1.6), Y(0.14)]], dark, 7);
        stitch(ctx, [[FX(s * 0.26), Y(0.88)], [FX(s * 0.05), Y(0.52)], [FX(s * 0.05), Y(0.18)]], thread, 3);
        // welt pockets
        ctx.save();
        ctx.translate(FX(s * 0.48), Y(0.32));
        ctx.rotate(s * -0.12);
        rrect(ctx, -46, -7, 92, 14, dark, undefined, 0, 4);
        stitch(ctx, [[-46, -16], [46, -16]], thread, 2.5);
        ctx.restore();
        // a back seam
        seam(ctx, [[X(s > 0 ? 0.02 : 0.98), Y(0.9)], [X(s > 0 ? 0.02 : 0.98), Y(0.14)]], dark, 5);
      }
      for (const t of [0.46, 0.36, 0.26, 0.17]) button(ctx, FX(0.05), Y(t), 12, c.accent);
      break;
    }
    case "jacket": {
      // an open jacket over a shirt: lapels, a two-button front, flap pockets, a chest welt
      fabric(ctx, top, seed);
      pants(ctx, 0.07, c.bottom);
      ctx.fillStyle = c.inner;
      ctx.beginPath();
      ctx.moveTo(FX(-0.3), Y(0.93));
      ctx.lineTo(FX(0.3), Y(0.93));
      ctx.lineTo(FX(0.12), Y(0.42));
      ctx.lineTo(FX(0.14), Y(0.07));
      ctx.lineTo(FX(-0.14), Y(0.07));
      ctx.lineTo(FX(-0.12), Y(0.42));
      ctx.closePath();
      ctx.fill();
      seam(ctx, [[X(0.5), Y(0.86)], [X(0.5), Y(0.07)]], innerDark, 5);
      for (const t of [0.74, 0.6, 0.46, 0.32, 0.18]) button(ctx, X(0.5) + 13, Y(t), 7, mixc(c.inner, "#ffffff", 0.4));
      collar(ctx, mixc(c.inner, "#ffffff", 0.2), innerDark, 0.24);
      for (const s of [-1, 1]) {
        // lapel
        ctx.beginPath();
        ctx.moveTo(FX(s * 0.3), Y(0.95));
        ctx.lineTo(FX(s * 0.5), Y(0.87));
        ctx.lineTo(FX(s * 0.4), Y(0.76));
        ctx.lineTo(FX(s * 0.44), Y(0.7));
        ctx.lineTo(FX(s * 0.13), Y(0.44));
        ctx.closePath();
        ctx.fillStyle = mixc(top, dark, 0.3);
        ctx.fill();
        ctx.strokeStyle = dark;
        ctx.lineWidth = 7;
        ctx.lineJoin = "round";
        ctx.stroke();
        stitch(ctx, [[FX(s * 0.46), Y(0.865)], [FX(s * 0.37), Y(0.76)], [FX(s * 0.39), Y(0.7)], [FX(s * 0.16), Y(0.49)]], thread, 3);
        seam(ctx, [[FX(s * 0.13), Y(0.44)], [FX(s * 0.15), Y(0.03)]], dark, 7);
        stitch(ctx, [[FX(s * 0.2), Y(0.42)], [FX(s * 0.21), Y(0.06)]], thread, 3);
        pocket(ctx, FX(s * 0.55), Y(0.3), 104, 70, top, dark, thread, true);
        seam(ctx, [[X(s > 0 ? 0.76 : 0.24), Y(0.94)], [X(s > 0 ? 0.76 : 0.24), Y(0.03)]], dark, 5);
      }
      ctx.save();
      ctx.translate(FX(-0.5), Y(0.62));
      ctx.rotate(0.06);
      rrect(ctx, -40, -8, 80, 16, dark, undefined, 0, 4);
      ctx.restore();
      for (const t of [0.36, 0.22]) button(ctx, FX(-0.21), Y(t), 13, c.accent);
      seam(ctx, [[0, Y(0.05)], [S, Y(0.05)]], dark, 6);
      break;
    }
    case "sweater": {
      // a knit crew-neck: rib collar and waistband, a cable down the front, two chest stripes
      fabric(ctx, top, seed);
      ctx.strokeStyle = rgba(shade(top, 0.75), 0.35);
      ctx.lineWidth = 3;
      for (let x = 0; x < S; x += 16) {
        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, S);
        ctx.stroke();
      }
      for (const [t, h] of [[0.6, 0.045], [0.52, 0.025]]) {
        ctx.fillStyle = c.accent;
        ctx.fillRect(0, Y(t + h), S, Y(t) - Y(t + h));
        ctx.fillStyle = "rgba(20,24,40,0.15)";
        ctx.fillRect(0, Y(t) - 3, S, 3);
      }
      // the cable: two strands crossing down the center front
      for (const s of [-1, 1]) {
        ctx.beginPath();
        for (let i = 0; i <= 60; i++) {
          const t = 0.86 - (i / 60) * 0.66;
          const x = X(0.5) + s * 18 * Math.sin(i * 0.62);
          if (i) ctx.lineTo(x, Y(t));
          else ctx.moveTo(x, Y(t));
        }
        ctx.strokeStyle = shade(top, 1.18);
        ctx.lineWidth = 15;
        ctx.lineCap = "round";
        ctx.stroke();
        ctx.strokeStyle = rgba(shade(top, 0.6), 0.6);
        ctx.lineWidth = 3;
        ctx.stroke();
      }
      for (const s of [-1, 1]) seam(ctx, [[X(0.5) + s * 44, Y(0.88)], [X(0.5) + s * 44, Y(0.2)]], rgba(shade(top, 0.7), 0.6), 4);
      rib(ctx, 0.12, 0.2, top);
      pants(ctx, 0.12, c.bottom);
      rib(ctx, 0.86, 0.96, top);
      break;
    }
    case "apron": {
      // a print dress under a bib apron: straps, a waist tie, a big stitched pocket
      fabric(ctx, c.inner, seed);
      ctx.fillStyle = rgba(mixc(c.inner, "#ffffff", 0.55), 0.55);
      for (let i = 0; i < 40; i++)
        for (let j = 0; j < 24; j++) {
          const x = i * 26 + (j % 2) * 13;
          const y = j * 44 + 10;
          ctx.beginPath();
          for (let k = 0; k < 5; k++) {
            const a = (k / 5) * Math.PI * 2;
            ctx.ellipse(x + Math.cos(a) * 4, y + Math.sin(a) * 4, 3.2, 2.2, a, 0, Math.PI * 2);
          }
          ctx.fill();
        }
      ctx.fillStyle = c.bottom;
      ctx.fillRect(0, Y(0.1), S, S - Y(0.1));
      collar(ctx, mixc(c.inner, "#ffffff", 0.35), innerDark, 0.22);
      const apron = c.top;
      const aDark = shade(apron, 0.66);
      const aThread = rgba(mixc(apron, INK, 0.45), 0.8);
      ctx.beginPath();
      ctx.moveTo(FX(-0.4), Y(0.8));
      ctx.lineTo(FX(0.4), Y(0.8));
      ctx.lineTo(FX(0.46), Y(0.46));
      ctx.lineTo(FX(0.68), Y(0.42));
      ctx.lineTo(FX(0.66), Y(0.02));
      ctx.lineTo(FX(-0.66), Y(0.02));
      ctx.lineTo(FX(-0.68), Y(0.42));
      ctx.lineTo(FX(-0.46), Y(0.46));
      ctx.closePath();
      ctx.save();
      ctx.clip();
      fabric(ctx, apron, seed + 5);
      ctx.restore();
      ctx.strokeStyle = aDark;
      ctx.lineWidth = 7;
      ctx.lineJoin = "round";
      ctx.stroke();
      stitch(ctx, [[FX(-0.36), Y(0.785)], [FX(0.36), Y(0.785)], [FX(0.42), Y(0.47)]], aThread, 3);
      stitch(ctx, [[FX(-0.36), Y(0.785)], [FX(-0.42), Y(0.47)]], aThread, 3);
      stitch(ctx, [[FX(-0.62), Y(0.05)], [FX(0.62), Y(0.05)]], aThread, 3);
      for (const s of [-1, 1]) {
        seam(ctx, [[FX(s * 0.38), Y(0.8)], [FX(s * 0.6), Y(1.0)]], apron, 22);
        stitch(ctx, [[FX(s * 0.38), Y(0.8)], [FX(s * 0.6), Y(1.0)]], aThread, 2.5);
        button(ctx, FX(s * 0.37), Y(0.76), 11, c.accent);
      }
      // the waist tie runs around the back to a bow
      ctx.fillStyle = apron;
      ctx.fillRect(0, Y(0.45), S, Y(0.4) - Y(0.45));
      stitch(ctx, [[0, Y(0.44)], [S, Y(0.44)]], aThread, 2);
      stitch(ctx, [[0, Y(0.41)], [S, Y(0.41)]], aThread, 2);
      for (const s of [-1, 1]) {
        ctx.beginPath();
        ctx.ellipse(X(0) + s * 40, Y(0.425), 40, 22, s * 0.3, 0, Math.PI * 2);
        ctx.ellipse(X(1) + s * 40, Y(0.425), 40, 22, s * 0.3, 0, Math.PI * 2);
        ctx.fillStyle = shade(apron, 0.92);
        ctx.fill();
        ctx.strokeStyle = aDark;
        ctx.lineWidth = 5;
        ctx.stroke();
      }
      pocket(ctx, X(0.5), Y(0.3), 190, 108, mixc(apron, "#ffffff", 0.08), aDark, aThread);
      seam(ctx, [[X(0.5), Y(0.3) + 8], [X(0.5), Y(0.3) + 96]], aDark, 4);
      break;
    }
    case "overalls": {
      // a shirt under denim overalls: bib, straps with brass buttons, a bib pocket, contrast stitching
      fabric(ctx, c.inner, seed);
      ctx.strokeStyle = rgba(shade(c.inner, 0.72), 0.45);
      ctx.lineWidth = 6;
      for (let x = 0; x < S; x += 34) {
        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, S);
        ctx.stroke();
      }
      collar(ctx, mixc(c.inner, "#ffffff", 0.2), innerDark, 0.26);
      const den = top;
      const dDark = shade(den, 0.62);
      const orange = rgba(c.accent, 0.95);
      ctx.beginPath();
      ctx.moveTo(FX(-0.46), Y(0.7));
      ctx.lineTo(FX(0.46), Y(0.7));
      ctx.lineTo(FX(0.52), Y(0.38));
      ctx.lineTo(FX(1.6), Y(0.38));
      ctx.lineTo(FX(1.6), 0 + S);
      ctx.lineTo(FX(-1.6), S);
      ctx.lineTo(FX(-1.6), Y(0.38));
      ctx.lineTo(FX(-0.52), Y(0.38));
      ctx.closePath();
      ctx.save();
      ctx.clip();
      fabric(ctx, den, seed + 7);
      ctx.restore();
      ctx.strokeStyle = dDark;
      ctx.lineWidth = 7;
      ctx.lineJoin = "round";
      ctx.stroke();
      stitch(ctx, [[FX(-0.5), Y(0.4)], [FX(-0.43), Y(0.685)], [FX(0.43), Y(0.685)], [FX(0.5), Y(0.4)]], orange, 3);
      stitch(ctx, [[0, Y(0.36)], [S, Y(0.36)]], orange, 3);
      for (const s of [-1, 1]) {
        seam(ctx, [[FX(s * 0.38), Y(0.7)], [FX(s * 0.42), Y(1.0)]], den, 30);
        stitch(ctx, [[FX(s * 0.38) - 10, Y(0.7)], [FX(s * 0.42) - 10, Y(1.0)]], orange, 2.5);
        stitch(ctx, [[FX(s * 0.38) + 10, Y(0.7)], [FX(s * 0.42) + 10, Y(1.0)]], orange, 2.5);
        button(ctx, FX(s * 0.38), Y(0.66), 15, c.accent);
        button(ctx, FX(s * 0.6), Y(0.3), 10, c.accent);
        seam(ctx, [[X(s > 0 ? 0.76 : 0.24), Y(0.36)], [X(s > 0 ? 0.76 : 0.24), S]], dDark, 5);
      }
      pocket(ctx, X(0.5), Y(0.62), 120, 92, den, dDark, orange);
      seam(ctx, [[X(0.5), Y(0.36)], [X(0.5), S]], dDark, 6);
      stitch(ctx, [[X(0.5) + 16, Y(0.34)], [X(0.5) + 16, Y(0.05)]], orange, 3);
      break;
    }
    default: {
      // a shirt: collar, placket and buttons, a chest pocket, side seams, tucked into belted pants
      fabric(ctx, top, seed);
      pants(ctx, 0.15, c.bottom);
      collar(ctx, mixc(top, "#ffffff", 0.16), dark, 0.3);
      seam(ctx, [[X(0.5) - 14, Y(0.86)], [X(0.5) - 14, Y(0.15)]], dark, 6);
      seam(ctx, [[X(0.5) + 14, Y(0.86)], [X(0.5) + 14, Y(0.15)]], rgba(dark, 0.6), 4);
      for (const t of [0.76, 0.62, 0.48, 0.34]) button(ctx, X(0.5), Y(t), 10, c.accent);
      pocket(ctx, FX(0.48), Y(0.7), 96, 84, top, dark, thread, true, c.accent);
      for (const u of [0.24, 0.76]) seam(ctx, [[X(u), Y(0.92)], [X(u), Y(0.2)]], dark, 5);
      belt(ctx, 0.15, 0.21, shade(CLOTH.chestnut, 0.85), CLOTH.brass);
    }
  }
  neckShade(ctx);
  const tex = new THREE.CanvasTexture(cv);
  tex.colorSpace = THREE.SRGBColorSpace;
  tex.anisotropy = 8;
  tex.wrapS = THREE.RepeatWrapping;
  if (cache.size > 64) {
    const first = cache.keys().next().value as string;
    cache.get(first)?.dispose();
    cache.delete(first);
  }
  cache.set(key, tex);
  return tex;
};

/** hair locks for the hair shells (multiplies the hair color). capGeo uv: u = around, v = 1 at the crown → 0 at the
 *  hem (canvas top = crown). Combed darker clumps, a few lighter strands, a darker hem. */
let hairTex: THREE.CanvasTexture | null = null;
export const hairTexture = () => {
  if (hairTex) return hairTex;
  const cv = document.createElement("canvas");
  cv.width = 1024;
  cv.height = 256;
  const ctx = cv.getContext("2d")!;
  ctx.fillStyle = "#ffffff";
  ctx.fillRect(0, 0, 1024, 256);
  const g = ctx.createLinearGradient(0, 0, 0, 256);
  g.addColorStop(0, "rgba(24,20,40,0)");
  g.addColorStop(0.55, "rgba(24,20,40,0.05)");
  g.addColorStop(1, "rgba(24,20,40,0.26)");
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, 1024, 256);
  ctx.lineCap = "round";
  for (let i = 0; i < 64; i++) {
    const x = (i / 64) * 1024 + Math.sin(i * 7.3) * 10;
    const y0 = 20 + 50 * (Math.sin(i * 2.9) * 0.5 + 0.5);
    const len = 110 + 70 * (Math.sin(i * 1.3) * 0.5 + 0.5);
    const light = i % 5 === 0;
    ctx.strokeStyle = light ? "rgba(255,250,240,0.35)" : i % 2 ? "rgba(30,22,40,0.3)" : "rgba(30,22,40,0.17)";
    ctx.lineWidth = light ? 3 : i % 2 ? 7 : 4;
    ctx.beginPath();
    ctx.moveTo(x, y0);
    ctx.quadraticCurveTo(x + 18 * Math.sin(i * 1.7), y0 + len * 0.5, x + 8 * Math.sin(i * 0.9), Math.min(252, y0 + len));
    ctx.stroke();
  }
  hairTex = new THREE.CanvasTexture(cv);
  hairTex.colorSpace = THREE.SRGBColorSpace;
  hairTex.wrapS = THREE.RepeatWrapping;
  hairTex.anisotropy = 8;
  return hairTex;
};

/** hat cloth textures (white base, multiplied by the hat color): six panels with stitched seams, a knit rib,
 *  a straw weave, a fine tweed */
const hatTexCache = new Map<string, THREE.CanvasTexture>();
export const hatTexture = (kind: "panels" | "rib" | "weave" | "tweed") => {
  const hit = hatTexCache.get(kind);
  if (hit) return hit;
  const W = 1024;
  const H = 256;
  const cv = document.createElement("canvas");
  cv.width = W;
  cv.height = H;
  const ctx = cv.getContext("2d")!;
  ctx.fillStyle = "#ffffff";
  ctx.fillRect(0, 0, W, H);
  if (kind === "panels") {
    for (let i = 0; i < 6; i++) {
      const x = (i / 6) * W;
      ctx.fillStyle = "rgba(24,22,40,0.32)";
      ctx.fillRect(x - 3, 0, 6, H);
      ctx.save();
      ctx.strokeStyle = "rgba(255,255,255,0.9)";
      ctx.lineWidth = 2.5;
      ctx.setLineDash([9, 7]);
      for (const d of [-11, 11]) {
        ctx.beginPath();
        ctx.moveTo(x + d, 10);
        ctx.lineTo(x + d, H);
        ctx.stroke();
      }
      ctx.restore();
    }
    ctx.save();
    ctx.strokeStyle = "rgba(24,22,40,0.35)";
    ctx.lineWidth = 2.5;
    ctx.setLineDash([9, 7]);
    for (const y of [H - 14, H - 30]) {
      ctx.beginPath();
      ctx.moveTo(0, y);
      ctx.lineTo(W, y);
      ctx.stroke();
    }
    ctx.restore();
  } else if (kind === "rib") {
    for (let x = 0; x < W; x += 14) {
      ctx.fillStyle = "rgba(24,22,40,0.2)";
      ctx.fillRect(x, 0, 5, H);
      ctx.fillStyle = "rgba(255,255,255,0.5)";
      ctx.fillRect(x + 8, 0, 2, H);
    }
    ctx.fillStyle = "rgba(24,22,40,0.06)";
    for (let y = 0; y < H; y += 8) ctx.fillRect(0, y, W, 2);
  } else if (kind === "weave") {
    for (let y = 0; y < H; y += 12)
      for (let x = 0; x < W; x += 24) {
        const o = (y / 12) % 2 ? 12 : 0;
        ctx.fillStyle = "rgba(90,60,20,0.16)";
        ctx.beginPath();
        ctx.ellipse(x + o + 12, y + 6, 11, 5, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "rgba(255,255,255,0.45)";
        ctx.fillRect(x + o + 6, y + 3, 10, 2);
      }
  } else {
    for (let y = 0; y < H; y += 6)
      for (let x = 0; x < W; x += 12) {
        const up = Math.floor(x / 24) % 2 ? 1 : -1;
        ctx.strokeStyle = (x + y) % 18 ? "rgba(24,22,40,0.14)" : "rgba(255,250,240,0.3)";
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.moveTo(x, y);
        ctx.lineTo(x + 10, y + up * 5);
        ctx.stroke();
      }
  }
  const tex = new THREE.CanvasTexture(cv);
  tex.colorSpace = THREE.SRGBColorSpace;
  tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
  tex.anisotropy = 8;
  hatTexCache.set(kind, tex);
  return tex;
};
```

### `template/src/inkbeat/char/face.ts`
*526 lines · 20,146 bytes*

```typescript
// Face decal: features drawn with Canvas2D as filled, tapered shapes and cached by expression. The canvas covers
// head-local x, y in [-FACE_SPAN, FACE_SPAN] head half-widths (y down on the canvas) and is transparent elsewhere;
// material.ts projects it onto the front of the head and lights it with the head.
// Style: oval eyes with a highlight and an upper lid line, thick arched brows, a small nose, a mouth with a lip line,
// cheek blush. Expressions: eyes, mouth, brows, look, blink, sweat (and flush in the material).
import * as THREE from "three";
import type { Eyes, Mouth } from "../types";
import { shade } from "./clothes";
import { BROW_UP, CHEEK, EYE_X, EYE_Y, FACE_COLORS, FACE_SPAN, INK, IRIS, MOUTH_Y, NOSE_Y } from "./family";
import type { FaceStyle } from "./family";

const SIZE = 1024;
const PX = SIZE / (2 * FACE_SPAN); // px per hw

export type Brows = "none" | "angry" | "worried" | "raised" | "neutral";
export type FaceSpec = {
  eyes?: Eyes;
  mouth?: Mouth;
  brows?: Brows;
  look?: number; // -1..1, the eyes look sideways
  blink?: boolean;
  sweat?: boolean; // a drop on the temple
  style: FaceStyle;
  skin: string;
  browColor: string;
  mustache?: string | false;
  beard?: string | false;
};

type P = [number, number];
const X = (x: number) => SIZE / 2 + x * PX;
const Y = (y: number) => SIZE / 2 + y * PX;
type Ctx = CanvasRenderingContext2D;

const qpt = (a: P, c: P, b: P, t: number): P => {
  const u = 1 - t;
  return [u * u * a[0] + 2 * u * t * c[0] + t * t * b[0], u * u * a[1] + 2 * u * t * c[1] + t * t * b[1]];
};

/** a filled tapered stroke along a quadratic curve: thick middle, round thin ends; bias > 0 = thicker at a */
const taper = (ctx: Ctx, a: P, c: P, b: P, wMid: number, wEnd = wMid * 0.4, color = INK, bias = 0) => {
  const N = 30;
  const L: P[] = [];
  const R: P[] = [];
  for (let i = 0; i <= N; i++) {
    const t = i / N;
    const p = qpt(a, c, b, t);
    const p2 = qpt(a, c, b, Math.min(1, t + 0.01));
    const p1 = qpt(a, c, b, Math.max(0, t - 0.01));
    let dx = p2[0] - p1[0];
    let dy = p2[1] - p1[1];
    const l = Math.hypot(dx, dy) || 1;
    dx /= l;
    dy /= l;
    const prof = Math.pow(Math.sin(Math.PI * t), 0.6);
    const w = (wEnd + (wMid - wEnd) * prof) * (1 + bias * (0.5 - t)) * 0.5;
    L.push([p[0] - dy * w, p[1] + dx * w]);
    R.push([p[0] + dy * w, p[1] - dx * w]);
  }
  ctx.fillStyle = color;
  ctx.beginPath();
  ctx.moveTo(X(L[0][0]), Y(L[0][1]));
  for (const p of L) ctx.lineTo(X(p[0]), Y(p[1]));
  for (let i = R.length - 1; i >= 0; i--) ctx.lineTo(X(R[i][0]), Y(R[i][1]));
  ctx.closePath();
  ctx.fill();
  for (const [p, k] of [
    [a, 1 + bias * 0.5],
    [b, 1 - bias * 0.5],
  ] as [P, number][]) {
    ctx.beginPath();
    ctx.arc(X(p[0]), Y(p[1]), Math.max(1, wEnd * 0.5 * k * PX), 0, Math.PI * 2);
    ctx.fill();
  }
};

const ellipse = (ctx: Ctx, cx: number, cy: number, rx: number, ry: number, fill?: string, stroke?: string, lw = 0.03, rot = 0) => {
  ctx.beginPath();
  ctx.ellipse(X(cx), Y(cy), rx * PX, ry * PX, rot, 0, Math.PI * 2);
  if (fill) {
    ctx.fillStyle = fill;
    ctx.fill();
  }
  if (stroke) {
    ctx.strokeStyle = stroke;
    ctx.lineWidth = lw * PX;
    ctx.stroke();
  }
};

// ------------------------------------------------------------------ eyes
/** iris + highlight (clipped to an optional top line) */
const iris = (ctx: Ctx, cx: number, cy: number, rx: number, ry: number, color: string, clipTop?: number) => {
  ctx.save();
  if (clipTop !== undefined) {
    ctx.beginPath();
    ctx.rect(X(cx - 0.4), Y(clipTop), 0.8 * PX, 0.6 * PX);
    ctx.clip();
  }
  ellipse(ctx, cx, cy, rx, ry, color);
  // a darker pupil and the glint
  ellipse(ctx, cx, cy + ry * 0.08, rx * 0.55, ry * 0.55, shade(color, 0.55));
  ellipse(ctx, cx + rx * 0.36, cy - ry * 0.36, rx * 0.34, ry * 0.27, FACE_COLORS.glint);
  ellipse(ctx, cx - rx * 0.3, cy + ry * 0.42, rx * 0.13, ry * 0.1, "rgba(253,253,251,0.8)");
  ctx.restore();
};

/** the upper lid line; s = side (+1 viewer's right), lift moves it up, drop flattens it onto the eye */
const lid = (ctx: Ctx, cx: number, s: number, y: number, style: FaceStyle, tilt = 0, w = 0.056) => {
  const ix = cx - s * 0.13;
  const ox = cx + s * 0.14;
  taper(ctx, [ix, y + 0.055 + tilt * -0.5], [cx + s * 0.01, y - 0.04], [ox, y + 0.045 + tilt * 0.5], w, w * 0.4, INK, -0.35);
  if (style.lash) taper(ctx, [ox - s * 0.01, y + 0.045 + tilt * 0.5], [ox + s * 0.03, y + 0.02], [ox + s * 0.05, y - 0.02], 0.032, 0.012);
};

const drawEye = (ctx: Ctx, s: -1 | 1, eyes: Eyes, look: number, blink: boolean, style: FaceStyle) => {
  const cx = s * EYE_X;
  const lx = look * 0.055;
  const top = EYE_Y - IRIS.ry - 0.035; // lid line height over an open eye
  if (blink) {
    taper(ctx, [cx - 0.13, EYE_Y + 0.0], [cx, EYE_Y + 0.045], [cx + 0.13, EYE_Y - 0.0], 0.05, 0.02);
    if (style.lash) taper(ctx, [cx + s * 0.12, EYE_Y], [cx + s * 0.15, EYE_Y - 0.005], [cx + s * 0.17, EYE_Y - 0.035], 0.03, 0.01);
    return;
  }
  switch (eyes) {
    case "wide": {
      ellipse(ctx, cx, EYE_Y - 0.01, 0.135, 0.158, FACE_COLORS.sclera, INK, 0.026);
      iris(ctx, cx + lx * 1.3, EYE_Y + 0.005, IRIS.rx * 0.88, IRIS.ry * 0.82, style.eyeColor);
      lid(ctx, cx, s, EYE_Y - 0.205, style, 0, 0.042);
      return;
    }
    case "half": {
      const cut = EYE_Y - 0.02;
      iris(ctx, cx + lx, EYE_Y + 0.02, IRIS.rx, IRIS.ry, style.eyeColor, cut);
      taper(ctx, [cx - 0.13, cut + 0.012], [cx, cut - 0.02], [cx + 0.135, cut + 0.012], 0.058, 0.026);
      if (style.lash) taper(ctx, [cx + s * 0.125, cut + 0.01], [cx + s * 0.155, cut - 0.0], [cx + s * 0.175, cut - 0.03], 0.03, 0.01);
      return;
    }
    case "angry": {
      const cut = EYE_Y - 0.01;
      ctx.save();
      ctx.translate(X(cx), Y(cut));
      ctx.rotate(s * -0.32);
      ctx.translate(-X(cx), -Y(cut));
      iris(ctx, cx + lx, EYE_Y + 0.025, IRIS.rx, IRIS.ry * 0.95, style.eyeColor, cut);
      taper(ctx, [cx - 0.135, cut + 0.008], [cx, cut - 0.012], [cx + 0.135, cut + 0.008], 0.062, 0.03);
      ctx.restore();
      return;
    }
    case "closed": {
      // asleep / content: a soft downward arc with lashes
      taper(ctx, [cx - 0.125, EYE_Y - 0.01], [cx, EYE_Y + 0.075], [cx + 0.125, EYE_Y - 0.01], 0.05, 0.022);
      for (const k of [0.35, 0.7]) {
        const bx = cx + s * 0.11 * k;
        taper(ctx, [bx, EYE_Y + 0.03 + 0.012 * (1 - k)], [bx + s * 0.012, EYE_Y + 0.06], [bx + s * 0.02, EYE_Y + 0.085], 0.022, 0.008);
      }
      return;
    }
    case "squint": {
      // happy squint: an upward arc with a lower lid crease
      taper(ctx, [cx - 0.125, EYE_Y + 0.045], [cx, EYE_Y - 0.085], [cx + 0.125, EYE_Y + 0.045], 0.056, 0.024);
      taper(ctx, [cx - 0.08, EYE_Y + 0.105], [cx, EYE_Y + 0.085], [cx + 0.08, EYE_Y + 0.105], 0.022, 0.008, shade(INK, 1.0));
      return;
    }
    default: {
      // open: an oval iris with a highlight under a curved upper lid line
      iris(ctx, cx + lx, EYE_Y, IRIS.rx, IRIS.ry, style.eyeColor);
      lid(ctx, cx, s, top, style);
    }
  }
};

const drawBrow = (ctx: Ctx, s: -1 | 1, brows: Brows, eyes: Eyes, style: FaceStyle, color: string) => {
  if (brows === "none") return;
  const cx = s * (EYE_X + 0.015);
  const by = EYE_Y - BROW_UP - (eyes === "wide" ? 0.06 : 0);
  const inner = cx - s * 0.13;
  const outer = cx + s * 0.17;
  let yi = by + 0.01;
  let yo = by + 0.03;
  let arch = -0.07;
  if (brows === "angry") {
    yi = by + 0.085;
    yo = by - 0.03;
    arch = -0.02;
  } else if (brows === "worried") {
    yi = by - 0.07;
    yo = by + 0.06;
    arch = -0.025;
  } else if (brows === "raised") {
    yi = by - 0.06;
    yo = by - 0.03;
    arch = -0.11;
  }
  const w = 0.072 * style.brow;
  // blunt, full inner end, pointed outer end; a thin darker edge underneath gives the brow volume
  taper(ctx, [inner, yi], [cx + s * 0.01, (yi + yo) / 2 + arch], [outer, yo], w, w * 0.32, color, 0.7);
  taper(ctx, [inner + s * 0.02, yi + w * 0.38], [cx + s * 0.01, (yi + yo) / 2 + arch + w * 0.42], [outer - s * 0.03, yo + w * 0.15], w * 0.22, w * 0.06, shade(color, 0.7), 0.4);
};

// ------------------------------------------------------------------ nose, cheeks, lines
const drawNose = (ctx: Ctx, style: FaceStyle, skin: string) => {
  const sh = shade(skin, 0.68, [1.02, 0.94, 0.92]);
  if (style.nose === "hook") {
    taper(ctx, [0.035, NOSE_Y - 0.13], [0.115, NOSE_Y + 0.02], [-0.015, NOSE_Y + 0.045], 0.038, 0.012, INK, -0.4);
    ellipse(ctx, -0.045, NOSE_Y + 0.04, 0.022, 0.014, sh);
  } else if (style.nose === "button") {
    ellipse(ctx, 0, NOSE_Y, 0.085, 0.068, shade(skin, 0.9, [1.02, 0.96, 0.96]));
    taper(ctx, [-0.075, NOSE_Y + 0.02], [0, NOSE_Y + 0.085], [0.075, NOSE_Y + 0.02], 0.03, 0.01, INK);
    ellipse(ctx, 0.025, NOSE_Y - 0.03, 0.022, 0.016, "rgba(255,250,244,0.55)");
  }
};

const drawBlush = (ctx: Ctx, amt: number) => {
  if (amt <= 0) return;
  for (const s of [-1, 1]) {
    const g = ctx.createRadialGradient(X(s * CHEEK.x), Y(CHEEK.y), 0, X(s * CHEEK.x), Y(CHEEK.y), CHEEK.rx * PX);
    g.addColorStop(0, `rgba(236,122,127,${(0.55 * amt).toFixed(3)})`);
    g.addColorStop(1, "rgba(236,122,127,0)");
    ctx.save();
    ctx.translate(X(s * CHEEK.x), Y(CHEEK.y));
    ctx.scale(1, CHEEK.ry / CHEEK.rx);
    ctx.translate(-X(s * CHEEK.x), -Y(CHEEK.y));
    ctx.fillStyle = g;
    ctx.beginPath();
    ctx.arc(X(s * CHEEK.x), Y(CHEEK.y), CHEEK.rx * PX, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }
};

const drawLines = (ctx: Ctx, skin: string) => {
  const c = shade(skin, 0.62, [1.02, 0.93, 0.92]);
  for (const s of [-1, 1]) {
    // a crease under the eye and a smile line beside the nose
    taper(ctx, [s * (EYE_X - 0.08), EYE_Y + 0.17], [s * EYE_X, EYE_Y + 0.2], [s * (EYE_X + 0.1), EYE_Y + 0.16], 0.02, 0.006, c);
    taper(ctx, [s * 0.17, NOSE_Y + 0.06], [s * 0.27, MOUTH_Y - 0.08], [s * 0.24, MOUTH_Y + 0.06], 0.024, 0.006, c);
  }
};

// ------------------------------------------------------------------ mouths
const MY = MOUTH_Y;

const mouthPath = (ctx: Ctx, pts: (ctx: Ctx) => void, inner: (ctx: Ctx) => void, lw = 0.03) => {
  ctx.beginPath();
  pts(ctx);
  ctx.closePath();
  ctx.fillStyle = FACE_COLORS.mouth;
  ctx.fill();
  ctx.save();
  ctx.clip();
  inner(ctx);
  ctx.restore();
  ctx.beginPath();
  pts(ctx);
  ctx.closePath();
  ctx.strokeStyle = INK;
  ctx.lineWidth = lw * PX;
  ctx.lineJoin = "round";
  ctx.stroke();
};

const teeth = (ctx: Ctx, x0: number, x1: number, yTop: number, hgt: number) => {
  ctx.fillStyle = FACE_COLORS.teeth;
  ctx.fillRect(X(x0), Y(yTop - 0.1), (x1 - x0) * PX, (hgt + 0.1) * PX);
  ctx.fillStyle = "rgba(91,30,46,0.35)";
  ctx.fillRect(X(x0), Y(yTop + hgt - 0.012), (x1 - x0) * PX, 0.012 * PX);
};

const tongue = (ctx: Ctx, cx: number, cy: number, rx: number, ry: number) => {
  ellipse(ctx, cx, cy, rx, ry, FACE_COLORS.tongue);
  ellipse(ctx, cx - rx * 0.25, cy - ry * 0.35, rx * 0.35, ry * 0.25, "rgba(255,230,232,0.35)");
};

/** the lower lip: a short soft arc under the mouth in a darker skin tone */
const lowerLip = (ctx: Ctx, skin: string, y: number, w = 0.075) => {
  taper(ctx, [-w, y], [0, y + 0.03], [w, y], 0.03, 0.008, shade(skin, 0.74, [1.04, 0.9, 0.9]));
};

const drawMouth = (ctx: Ctx, m: Mouth, skin: string) => {
  switch (m) {
    case "smile":
      taper(ctx, [-0.17, MY - 0.045], [0, MY + 0.1], [0.17, MY - 0.045], 0.044, 0.018);
      for (const s of [-1, 1]) taper(ctx, [s * 0.195, MY - 0.075], [s * 0.18, MY - 0.045], [s * 0.155, MY - 0.02], 0.022, 0.01);
      lowerLip(ctx, skin, MY + 0.105);
      return;
    case "frown":
      taper(ctx, [-0.14, MY + 0.05], [0, MY - 0.055], [0.14, MY + 0.05], 0.042, 0.018);
      lowerLip(ctx, skin, MY + 0.07, 0.06);
      return;
    case "smirk":
      taper(ctx, [-0.12, MY + 0.015], [0.05, MY + 0.06], [0.18, MY - 0.055], 0.042, 0.016, INK, 0.4);
      taper(ctx, [0.2, MY - 0.08], [0.185, MY - 0.05], [0.16, MY - 0.03], 0.02, 0.008);
      lowerLip(ctx, skin, MY + 0.085, 0.06);
      return;
    case "o":
      mouthPath(
        ctx,
        (c) => c.ellipse(X(0), Y(MY + 0.01), 0.062 * PX, 0.082 * PX, 0, 0, Math.PI * 2),
        (c) => tongue(c, 0, MY + 0.08, 0.05, 0.035),
        0.028,
      );
      lowerLip(ctx, skin, MY + 0.125, 0.055);
      return;
    case "open":
      mouthPath(
        ctx,
        (c) => {
          c.moveTo(X(-0.16), Y(MY - 0.04));
          c.quadraticCurveTo(X(0), Y(MY - 0.07), X(0.16), Y(MY - 0.04));
          c.bezierCurveTo(X(0.17), Y(MY + 0.09), X(0.07), Y(MY + 0.15), X(0), Y(MY + 0.15));
          c.bezierCurveTo(X(-0.07), Y(MY + 0.15), X(-0.17), Y(MY + 0.09), X(-0.16), Y(MY - 0.04));
        },
        (c) => {
          teeth(c, -0.14, 0.14, MY - 0.08, 0.075);
          tongue(c, 0.01, MY + 0.145, 0.1, 0.055);
        },
        0.03,
      );
      lowerLip(ctx, skin, MY + 0.19, 0.07);
      return;
    case "grin":
      mouthPath(
        ctx,
        (c) => {
          c.moveTo(X(-0.27), Y(MY - 0.07));
          c.quadraticCurveTo(X(0), Y(MY - 0.02), X(0.27), Y(MY - 0.07));
          c.bezierCurveTo(X(0.23), Y(MY + 0.12), X(0.11), Y(MY + 0.18), X(0), Y(MY + 0.18));
          c.bezierCurveTo(X(-0.11), Y(MY + 0.18), X(-0.23), Y(MY + 0.12), X(-0.27), Y(MY - 0.07));
        },
        (c) => {
          tongue(c, 0, MY + 0.18, 0.12, 0.05);
          c.save();
          c.beginPath();
          c.moveTo(X(-0.4), Y(MY - 0.2));
          c.lineTo(X(0.4), Y(MY - 0.2));
          c.lineTo(X(0.4), Y(MY + 0.0));
          c.quadraticCurveTo(X(0), Y(MY + 0.07), X(-0.4), Y(MY + 0.0));
          c.closePath();
          c.clip();
          teeth(c, -0.3, 0.3, MY - 0.2, 0.26);
          c.restore();
        },
        0.032,
      );
      for (const s of [-1, 1]) taper(ctx, [s * 0.3, MY - 0.11], [s * 0.285, MY - 0.07], [s * 0.255, MY - 0.045], 0.022, 0.01);
      lowerLip(ctx, skin, MY + 0.225, 0.09);
      return;
    case "yell":
      mouthPath(
        ctx,
        (c) => {
          c.moveTo(X(-0.23), Y(MY - 0.1));
          c.quadraticCurveTo(X(0), Y(MY - 0.15), X(0.23), Y(MY - 0.1));
          c.bezierCurveTo(X(0.24), Y(MY + 0.1), X(0.13), Y(MY + 0.25), X(0), Y(MY + 0.25));
          c.bezierCurveTo(X(-0.13), Y(MY + 0.25), X(-0.24), Y(MY + 0.1), X(-0.23), Y(MY - 0.1));
        },
        (c) => {
          tongue(c, 0.02, MY + 0.24, 0.14, 0.08);
          teeth(c, -0.2, 0.2, MY - 0.18, 0.105);
        },
        0.034,
      );
      lowerLip(ctx, skin, MY + 0.3, 0.09);
      return;
    default:
      // flat: a calm line, a slight dip at the center
      taper(ctx, [-0.13, MY], [0, MY + 0.018], [0.13, MY - 0.004], 0.04, 0.018);
      lowerLip(ctx, skin, MY + 0.06, 0.065);
  }
};

// ------------------------------------------------------------------ facial hair
/** a brush mustache: a rounded bar with turned-down ends, an ink outline and hair ticks */
const drawMustache = (ctx: Ctx, color: string) => {
  const y = MY - 0.12;
  const path = () => {
    ctx.beginPath();
    ctx.moveTo(X(0), Y(y - 0.03));
    ctx.bezierCurveTo(X(0.12), Y(y - 0.14), X(0.34), Y(y - 0.11), X(0.37), Y(y + 0.06));
    ctx.bezierCurveTo(X(0.37), Y(y + 0.16), X(0.29), Y(y + 0.17), X(0.25), Y(y + 0.1));
    ctx.bezierCurveTo(X(0.16), Y(y + 0.06), X(0.07), Y(y + 0.07), X(0), Y(y + 0.05));
    ctx.bezierCurveTo(X(-0.07), Y(y + 0.07), X(-0.16), Y(y + 0.06), X(-0.25), Y(y + 0.1));
    ctx.bezierCurveTo(X(-0.29), Y(y + 0.17), X(-0.37), Y(y + 0.16), X(-0.37), Y(y + 0.06));
    ctx.bezierCurveTo(X(-0.34), Y(y - 0.11), X(-0.12), Y(y - 0.14), X(0), Y(y - 0.03));
    ctx.closePath();
  };
  path();
  ctx.fillStyle = color;
  ctx.fill();
  ctx.save();
  ctx.clip();
  ctx.fillStyle = "rgba(255,255,255,0.2)";
  ctx.fillRect(X(-0.4), Y(y - 0.13), 0.8 * PX, 0.04 * PX);
  ctx.strokeStyle = shade(color, 0.72);
  ctx.lineWidth = 0.014 * PX;
  ctx.lineCap = "round";
  for (let i = -5; i <= 5; i++) {
    const xv = i * 0.045;
    ctx.beginPath();
    ctx.moveTo(X(xv), Y(y + 0.04));
    ctx.lineTo(X(xv + i * 0.004), Y(y - 0.03));
    ctx.stroke();
  }
  ctx.restore();
  path();
  ctx.strokeStyle = INK;
  ctx.lineWidth = 0.03 * PX;
  ctx.lineJoin = "round";
  ctx.stroke();
};

/** a short jaw beard: everything below a wavy edge, so the head's own ink hull is the beard's lower outline */
const BEARD_EDGE: P[] = [
  [-1.05, 0.22],
  [-0.9, 0.48],
  [-0.62, 0.62],
  [-0.32, 0.72],
  [0, 0.76],
];
const drawBeard = (ctx: Ctx, col: string) => {
  const e: P[] = [...BEARD_EDGE, ...BEARD_EDGE.slice(0, -1).reverse().map(([x, y]) => [-x, y] as P)];
  const edge = () => {
    ctx.moveTo(X(-1.6), Y(e[0][1]));
    ctx.lineTo(X(e[0][0]), Y(e[0][1]));
    for (let i = 1; i < e.length; i++) {
      const [ax, ay] = e[i - 1];
      const [bx, by] = e[i];
      const l = Math.hypot(bx - ax, by - ay) || 1;
      const k = 0.05;
      ctx.quadraticCurveTo(X((ax + bx) / 2 + ((by - ay) / l) * k), Y((ay + by) / 2 - ((bx - ax) / l) * k), X(bx), Y(by));
    }
    ctx.lineTo(X(1.6), Y(e[0][1]));
  };
  ctx.beginPath();
  edge();
  ctx.lineTo(X(1.6), Y(1.7));
  ctx.lineTo(X(-1.6), Y(1.7));
  ctx.closePath();
  ctx.fillStyle = col;
  ctx.fill();
  ctx.save();
  ctx.clip();
  ctx.beginPath();
  edge();
  ctx.strokeStyle = shade(col, 0.75);
  ctx.globalAlpha = 0.5;
  ctx.lineWidth = 0.12 * PX;
  ctx.stroke();
  ctx.globalAlpha = 1;
  for (let i = -3; i <= 3; i++) taper(ctx, [i * 0.15, 0.86], [i * 0.17, 0.95], [i * 0.16, 1.05], 0.022, 0.008, shade(col, i % 2 ? 0.8 : 1.12));
  ctx.restore();
  ctx.beginPath();
  edge();
  ctx.strokeStyle = INK;
  ctx.lineWidth = 0.045 * PX;
  ctx.lineCap = "round";
  ctx.lineJoin = "round";
  ctx.stroke();
};

/** a sweat drop on the temple: light blue, ink outline, a glint */
const drawSweat = (ctx: Ctx) => {
  const cx = 0.66;
  const cy = -0.4;
  const r = 0.075;
  ctx.beginPath();
  ctx.moveTo(X(cx), Y(cy - r * 2.4));
  ctx.bezierCurveTo(X(cx + r * 0.3), Y(cy - r * 1.4), X(cx + r), Y(cy - r * 0.7), X(cx + r), Y(cy));
  ctx.arc(X(cx), Y(cy), r * PX, 0, Math.PI);
  ctx.bezierCurveTo(X(cx - r), Y(cy - r * 0.7), X(cx - r * 0.3), Y(cy - r * 1.4), X(cx), Y(cy - r * 2.4));
  ctx.closePath();
  ctx.fillStyle = FACE_COLORS.sweat;
  ctx.fill();
  ctx.strokeStyle = INK;
  ctx.lineWidth = 0.024 * PX;
  ctx.lineJoin = "round";
  ctx.stroke();
  ellipse(ctx, cx - r * 0.35, cy - r * 0.15, r * 0.2, r * 0.32, FACE_COLORS.glint, undefined, 0, 0.3);
};

// ------------------------------------------------------------------ cache
const cache = new Map<string, THREE.CanvasTexture>();
export const faceKey = (f: FaceSpec) => {
  const look = Math.round((f.look ?? 0) * 10) / 10;
  return [f.eyes ?? "open", f.mouth ?? "flat", f.brows ?? "neutral", look, f.blink ? 1 : 0, f.sweat ? 1 : 0, JSON.stringify(f.style), f.skin, f.browColor, f.mustache || 0, f.beard || 0].join("|");
};

export const faceTexture = (f: FaceSpec) => {
  const key = faceKey(f);
  const hit = cache.get(key);
  if (hit) return hit;
  const cv = document.createElement("canvas");
  cv.width = SIZE;
  cv.height = SIZE;
  const ctx = cv.getContext("2d")!;
  ctx.clearRect(0, 0, SIZE, SIZE);
  const eyes: Eyes = f.eyes ?? "open";
  const look = Math.round((f.look ?? 0) * 10) / 10;
  const brows: Brows = f.brows ?? (eyes === "angry" ? "angry" : "neutral");
  drawBlush(ctx, f.style.blush);
  if (f.style.lines) drawLines(ctx, f.skin);
  if (f.beard) drawBeard(ctx, f.beard);
  drawEye(ctx, -1, eyes, look, !!f.blink, f.style);
  drawEye(ctx, 1, eyes, look, !!f.blink, f.style);
  drawBrow(ctx, -1, brows, eyes, f.style, f.browColor);
  drawBrow(ctx, 1, brows, eyes, f.style, f.browColor);
  drawNose(ctx, f.style, f.skin);
  ctx.save();
  if (f.beard && f.mustache) ctx.translate(0, 0.04 * PX);
  drawMouth(ctx, f.mouth ?? "flat", f.skin);
  ctx.restore();
  if (f.mustache) drawMustache(ctx, f.mustache);
  if (f.sweat) drawSweat(ctx);
  const tex = new THREE.CanvasTexture(cv);
  tex.colorSpace = THREE.SRGBColorSpace;
  tex.anisotropy = 8;
  tex.wrapS = tex.wrapT = THREE.ClampToEdgeWrapping;
  if (cache.size > 96) {
    const first = cache.keys().next().value as string;
    cache.get(first)?.dispose();
    cache.delete(first);
  }
  cache.set(key, tex);
  return tex;
};
```

### `template/src/inkbeat/char/family.ts`
*245 lines · 10,295 bytes*

```typescript
// The character family: every design number in one place. Change these to design your own family; change the
// per-character overrides (Build, Look, FaceStyle) to design one character inside it.
//
// Units: a character is built at height h = 1 (soles to the top of the skull, without a hat) and scaled to its
// `height` in world units. Head and face numbers are in head half-widths ("hw") where noted.
//
// The default family:
//   - an egg head, a little taller than wide, with a rounded crown, a defined chin, fuller cheeks and small ears;
//   - a short skin neck and a torso as wide as the head or wider (block, barrel or pear);
//   - thick two-tone limbs: sleeves in the top color, pants in the bottom color, skin hands with a thumb,
//     small shoes with a sole;
//   - warm, real skin tones; painted outfits with seams, stitching, pockets and buttons;
//   - a drawn face: oval eyes with a highlight and an upper lid line, thick arched brows in the hair color,
//     a small nose, a mouth with a lip line, cheek blush;
//   - a deep indigo-brown ink, heavier on the character than on the set.

// ------------------------------------------------------------------ head (h = 1)
/** head half-width: the head is 0.27 h wide at the default head scale */
export const HEAD_HW = 0.135;
/** crown radius / hw (rounded top) */
export const HEAD_TOP = 1.06;
/** jaw radius / hw: a longer lower half gives the egg shape and the chin */
export const HEAD_BOT = 1.2;
/** depth radius / hw */
export const HEAD_DEPTH = 0.94;
/** superellipse exponent at the crown (a touch boxier than a sphere) */
export const HEAD_EXP_TOP = 2.35;
/** superellipse exponent at the chin (below 2: a defined, slightly pointed chin) */
export const HEAD_EXP_CHIN = 1.82;
/** jaw narrowing toward the chin (fraction of the width) */
export const JAW_TAPER = 0.22;
/** cheek fullness just below the eyes (fraction of the width) */
export const CHEEK_FULL = 0.045;
/** seeded hand-made wobble: amplitude ranges of the 2nd and 4th harmonics around the face outline */
export const HEAD_WOBBLE: [number, number, number, number] = [0.009, 0.008, 0.005, 0.005];
/** seeded hand-made head roll, degrees (never quite straight) */
export const HEAD_ROLL = [2, 5] as const;
/** ear: size in hw (height, width, depth) and its height on the head (hw, + = up) */
export const EAR = { h: 0.33, w: 0.2, d: 0.13, y: -0.1 };

// ------------------------------------------------------------------ neck and torso (h = 1)
/** visible neck length and radius */
export const NECK_LEN = 0.035;
export const NECK_R = 0.044;
/** the torso's rounded top tucks this far above the chin line (hidden inside the neck) */
export const TORSO_TUCK = 0.012;
/** torso height and half-width (width 0.28 h: never narrower than the head) */
export const TORSO_H = 0.29;
export const TORSO_R = 0.14;
/** torso depth / width */
export const TORSO_DEPTH = 0.72;
export type TorsoKind = "block" | "barrel" | "pear";
/** torso profiles: [t (0 = bottom, 1 = top), radius / TORSO_R] and the cross-section exponent (2 = round,
 *  higher = squarer). block = broad shoulders tapering down, barrel = widest at the middle, pear = widest low. */
export const TORSO_SHAPES: Record<TorsoKind, { profile: [number, number][]; cross: number }> = {
  block: {
    profile: [[0, 0], [0.035, 0.66], [0.11, 0.86], [0.3, 0.88], [0.55, 0.93], [0.76, 1.0], [0.88, 0.97], [0.95, 0.74], [1, 0]],
    cross: 2.9,
  },
  barrel: {
    profile: [[0, 0], [0.045, 0.6], [0.15, 0.87], [0.36, 0.99], [0.56, 1.0], [0.75, 0.93], [0.88, 0.8], [0.95, 0.6], [1, 0]],
    cross: 2.15,
  },
  pear: {
    profile: [[0, 0], [0.04, 0.64], [0.13, 0.93], [0.3, 1.0], [0.5, 0.94], [0.7, 0.83], [0.85, 0.76], [0.94, 0.6], [1, 0]],
    cross: 2.0,
  },
};
/** shoulder joint: height as a fraction of the torso height, and inset from the torso surface */
export const SHOULDER_T = 0.83;
export const SHOULDER_IN = 0.78;
/** hip joints: height above the torso bottom (fraction of the torso height) and spread (fraction of TORSO_R) */
export const HIP_T = 0.11;
export const HIP_X = 0.4;

// ------------------------------------------------------------------ limbs (h = 1)
export const UPPER_ARM = 0.125;
export const FOREARM = 0.112;
/** the arm plane is turned this far toward the front so arms read in 3/4 views (degrees) */
export const ARM_PLANE_DEG = 9;
/** sleeve radius at the shoulder and at the wrist */
export const ARM_R: [number, number] = [0.026, 0.021];
/** pant-leg radius at the hip and at the ankle */
export const LEG_R: [number, number] = [0.034, 0.027];
/** hand ball radius; the thumb is THUMB × that */
export const HAND_R = 0.031;
export const THUMB = 0.44;
/** ankle height (the shoe sits below it) and the leg spread at the ankle (fraction of TORSO_R) */
export const ANKLE_Y = 0.05;
export const FOOT_X = 0.44;
/** shoe: half-width, height, half-length, toe offset forward; sole thickness */
export const SHOE = { w: 0.03, h: 0.042, l: 0.058, fwd: 0.022, sole: 0.011 };
/** walk: stride (forward swing at the ankle), foot lift, arm swing at the hand */
export const WALK = { stride: 0.085, lift: 0.035, arm: 0.05 };

// ------------------------------------------------------------------ face layout (hw, canvas y down)
/** the face decal covers x, y in [-FACE_SPAN, FACE_SPAN] hw around the head center */
export const FACE_SPAN = 1.3;
export const EYE_X = 0.36;
export const EYE_Y = -0.03;
/** open eye: iris half-size (hw) */
export const IRIS = { rx: 0.092, ry: 0.124 };
export const BROW_UP = 0.3;
export const NOSE_Y = 0.3;
export const MOUTH_Y = 0.62;
export const CHEEK = { x: 0.55, y: 0.36, rx: 0.19, ry: 0.11 };

// ------------------------------------------------------------------ palette
/** a warm, real skin range */
export const SKIN = {
  fair: "#f2cfb6",
  light: "#e9b994",
  medium: "#d39a72",
  tan: "#b77a52",
  brown: "#8e5a3c",
  deep: "#5f3a28",
} as const;
export const HAIR = {
  espresso: "#3d2a22",
  black: "#26232b",
  auburn: "#a04e2c",
  honey: "#c99a52",
  silver: "#b9bbc0",
  snow: "#e2e0dc",
} as const;
export const CLOTH = {
  teal: "#2e8a86",
  mustard: "#d6a137",
  brick: "#b0503c",
  sage: "#7c9868",
  cobalt: "#3d5fbf",
  cream: "#efe6d2",
  rose: "#c46a78",
  denim: "#3c5280",
  charcoal: "#3b3d46",
  khaki: "#a88e63",
  cocoa: "#6b4b3b",
  chestnut: "#5a3a2b",
  graphite: "#2b2d35",
  oxblood: "#6e2e2a",
  horn: "#e8d6a8",
  brass: "#c99f4b",
} as const;
/** default hat colors */
export const HAT_COLORS: Record<string, string> = { cap: "#c94a3a", flat: "#7d6a55", beanie: "#3f8f6e", sunhat: "#e3c98e" };
/** face colors */
export const FACE_COLORS = {
  eye: "#3a2a24",
  sclera: "#fbfbf7",
  glint: "#fdfdfb",
  mouth: "#5b1e2e",
  tongue: "#e2727c",
  teeth: "#f7f8f2",
  blush: "#ec7a7f",
  sweat: "#9ed3f2",
};
/** contact shadow under the feet (rgb) and its opacity */
export const CONTACT = { rgb: [28, 34, 52] as [number, number, number], opacity: 0.45, size: 1.65 };

// ------------------------------------------------------------------ ink and light
/** ink color for every character hull and the face lines (a deep indigo-brown) */
export const INK = "#1b1a2a";
/** ink hull width as a fraction of the head width (about 3.4%), never under MIN px, capped at MAX px */
export const INK_K = 0.034;
export const INK_PX = { min: 2.4, max: 6.5 };
/** hull width multipliers per part, and how much heavier the hull gets on the underside */
export const INK_PARTS = {
  head: [1, 0.75],
  hair: [0.72, 0.35],
  hat: [0.82, 0.35],
  torso: [0.95, 0.5],
  limb: [0.55, 0.4],
  hand: [0.55, 0.4],
  shoe: [0.78, 0.3],
  ear: [0.55, 0.3],
} as const;
/** the character material: soft wrap light, warm skin shade, cool cloth shade, a back rim */
export const LIGHT = {
  shadowTint: [0.9, 0.92, 1.08] as [number, number, number], // ambient multiplier on cloth / hair / hats (cool)
  skinShade: [1.07, 0.93, 0.9] as [number, number, number], // extra warmth in the skin's shadow side
  rim: 0.68,
  edge: 0.13,
  fillRim: 0.05,
  skinKeep: 0.45, // how much a warm key is desaturated on skin (skin keeps its own color under lamps)
  skinLift: 1.4, // gentle lift of mid / shadow skin (1 = off)
  skinWhite: 0.03, // pull of lit skin toward neutral (keep low: real skin tones)
  skinMax: 0.94, // skin and face whites never clip
  inkDeep: 0.05,
  clothSpec: 0.3, // restrained fabric sheen
};

// ------------------------------------------------------------------ per-character overrides
export type Build = {
  /** head size multiplier (kids 1.25–1.35, adults 0.95–1.05) */
  headScale: number;
  torso: TorsoKind;
  /** torso width and depth multipliers (keep width ≥ 0.95 so the torso is as wide as the head) */
  torsoWidth: number;
  torsoDepth: number;
  /** torso height multiplier (legs take what is left) */
  torsoHeight: number;
  /** limb thickness multiplier */
  limb: number;
  /** arm length multiplier (kids ~0.82) */
  armLength: number;
  /** hand size multiplier */
  hand: number;
  /** forward bend of the upper body at the hips, degrees (elders 6–12) */
  stoop: number;
  /** neck length multiplier */
  neck: number;
};
export const DEFAULT_BUILD: Build = {
  headScale: 1,
  torso: "block",
  torsoWidth: 1,
  torsoDepth: 1,
  torsoHeight: 1,
  limb: 1,
  armLength: 1,
  hand: 1,
  stoop: 0,
  neck: 1,
};
export const buildOf = (b?: Partial<Build>): Build => ({ ...DEFAULT_BUILD, ...(b ?? {}) });

/** presets to start from */
export const KID_BUILD: Partial<Build> = { headScale: 1.32, torso: "barrel", torsoWidth: 0.96, torsoHeight: 0.9, limb: 0.9, armLength: 0.8, hand: 0.92, neck: 0.6 };
export const ELDER_BUILD: Partial<Build> = { torso: "pear", torsoWidth: 1.06, torsoDepth: 1.06, armLength: 0.97, stoop: 9, neck: 0.8 };

export type FaceStyle = {
  eyeColor: string;
  /** brow color; default: the hair color, darkened */
  browColor?: string;
  /** brow thickness multiplier */
  brow: number;
  nose: "hook" | "button" | "none";
  /** cheek blush 0..1 */
  blush: number;
  /** a lash flick at the outer end of the lid line */
  lash: boolean;
  /** smile lines at the mouth corners and under the eyes (elders) */
  lines: boolean;
};
export const DEFAULT_FACE_STYLE: FaceStyle = { eyeColor: FACE_COLORS.eye, brow: 1, nose: "hook", blush: 0.35, lash: false, lines: false };
```

### `template/src/inkbeat/char/geometry.ts`
*727 lines · 30,459 bytes*

```typescript
// Character geometry. Everything is built for a character of height h = 1 (soles to the top of the skull) from the
// numbers in family.ts; Character3D scales the root group by `height`. Head parts (head, ears, hair, hats, glasses)
// are head-local: origin at the head's widest row, before the per-character head scale. All builders are cached.
import * as THREE from "three";
import { mergeVertices } from "three/examples/jsm/utils/BufferGeometryUtils.js";
import {
  CHEEK_FULL,
  EAR,
  HEAD_BOT,
  HEAD_DEPTH,
  HEAD_EXP_CHIN,
  HEAD_EXP_TOP,
  HEAD_HW,
  HEAD_TOP,
  HEAD_WOBBLE,
  JAW_TAPER,
  SHOE,
  TORSO_DEPTH,
  TORSO_H,
  TORSO_R,
  TORSO_SHAPES,
} from "./family";
import type { TorsoKind } from "./family";

const D2R = Math.PI / 180;
export const sstep = (a: number, b: number, x: number) => {
  const u = Math.min(1, Math.max(0, (x - a) / (b - a)));
  return u * u * (3 - 2 * u);
};
const hash = (n: number) => {
  const s = Math.sin(n * 91.7 + 47.3) * 24634.6345;
  return s - Math.floor(s);
};

// ------------------------------------------------------------------ helpers
/** Average normals across duplicated seam vertices (sphere / lathe seams, cap edges). */
export const smoothSeams = (g: THREE.BufferGeometry) => {
  g.computeVertexNormals();
  const p = g.attributes.position as THREE.BufferAttribute;
  const n = g.attributes.normal as THREE.BufferAttribute;
  const map = new Map<string, number[]>();
  for (let i = 0; i < p.count; i++) {
    const k = `${Math.round(p.getX(i) * 1e5)},${Math.round(p.getY(i) * 1e5)},${Math.round(p.getZ(i) * 1e5)}`;
    const a = map.get(k);
    if (a) a.push(i);
    else map.set(k, [i]);
  }
  const v = new THREE.Vector3();
  for (const ids of map.values()) {
    if (ids.length < 2) continue;
    v.set(0, 0, 0);
    for (const i of ids) v.add(new THREE.Vector3(n.getX(i), n.getY(i), n.getZ(i)));
    v.normalize();
    for (const i of ids) n.setXYZ(i, v.x, v.y, v.z);
  }
  n.needsUpdate = true;
  return g;
};

/** Geometry for an inverted hull: welded, smooth normals (hard edges get averaged normals). */
const hullCache = new WeakMap<THREE.BufferGeometry, THREE.BufferGeometry>();
export const hullGeo = (g: THREE.BufferGeometry) => {
  const hit = hullCache.get(g);
  if (hit) return hit;
  const c = new THREE.BufferGeometry();
  c.setAttribute("position", (g.attributes.position as THREE.BufferAttribute).clone());
  if (g.index) c.setIndex(g.index.clone());
  const m = mergeVertices(c, 1e-4);
  m.computeVertexNormals();
  hullCache.set(g, m);
  return m;
};

// ------------------------------------------------------------------ head shape
export type HeadVariant = { seed: number; p1: number; p2: number; a1: number; a2: number };
export const headVariant = (seed: number): HeadVariant => ({
  seed,
  p1: hash(seed * 2.3 + 0.4) * Math.PI * 2,
  p2: hash(seed * 4.1 + 1.7) * Math.PI * 2,
  a1: HEAD_WOBBLE[0] + HEAD_WOBBLE[1] * hash(seed * 6.7 + 2.2),
  a2: HEAD_WOBBLE[2] + HEAD_WOBBLE[3] * hash(seed * 1.3 + 3.9),
});

/** Head surface point for a unit direction (head-local, origin at the widest row, +z = face). */
export const headPoint = (dx: number, dy: number, dz: number, hv: HeadVariant, out = new THREE.Vector3()) => {
  // superellipsoid: a rounded-square crown easing into a defined chin
  const n = HEAD_EXP_TOP + (HEAD_EXP_CHIN - HEAD_EXP_TOP) * sstep(0.05, -0.85, dy);
  const s = Math.pow(Math.pow(Math.abs(dx), n) + Math.pow(Math.abs(dy), n) + Math.pow(Math.abs(dz), n), -1 / n);
  let x = dx * s;
  let y = dy * s;
  let z = dz * s;
  const k = y > 0 ? HEAD_TOP : HEAD_BOT;
  const th = Math.atan2(y, x);
  const wob = 1 + hv.a1 * Math.sin(2 * th + hv.p1) + hv.a2 * Math.sin(4 * th + hv.p2);
  const low = sstep(0, -1, y); // 0 at the widest row, 1 at the chin
  const jaw = 1 - JAW_TAPER * low * low;
  const cheek = 1 + CHEEK_FULL * Math.exp(-Math.pow((y + 0.3) / 0.24, 2)) * Math.max(0, dz + 0.2);
  x *= HEAD_HW * wob * jaw * cheek;
  y *= HEAD_HW * k * wob;
  // the chin and jaw come forward a little; the back of the skull is fuller
  z *= HEAD_HW * HEAD_DEPTH * (1 + (wob - 1) * 0.4) * (1 - 0.1 * low * low) * (z < 0 ? 1.04 : 1);
  if (z > 0) z += HEAD_HW * 0.06 * low * sstep(0.3, 0.9, dz);
  return out.set(x, y, z);
};

const headCache = new Map<number, THREE.BufferGeometry>();
export const headGeo = (seed: number) => {
  const hit = headCache.get(seed);
  if (hit) return hit;
  const hv = headVariant(seed);
  const g = new THREE.SphereGeometry(1, 80, 60);
  const p = g.attributes.position as THREE.BufferAttribute;
  const v = new THREE.Vector3();
  for (let i = 0; i < p.count; i++) {
    // rotate the sphere seam (phi = 0 at -x) to the back of the head (-z)
    const x0 = p.getX(i);
    const z0 = p.getZ(i);
    headPoint(-z0, p.getY(i), x0, hv, v);
    p.setXYZ(i, v.x, v.y, v.z);
  }
  g.deleteAttribute("uv");
  smoothSeams(g);
  headCache.set(seed, g);
  return g;
};

/** the head surface point in front of a face-plane point (x, y in hw, y up), found by a few fixed-point steps */
export const facePoint = (x: number, y: number, hv: HeadVariant) => {
  const tx = x * HEAD_HW;
  const ty = y * HEAD_HW;
  let dx = x;
  let dy = y;
  const v = new THREE.Vector3();
  for (let i = 0; i < 8; i++) {
    const dz = Math.sqrt(Math.max(0.02, 1 - dx * dx - dy * dy));
    headPoint(dx, dy, dz, hv, v);
    dx *= v.x !== 0 ? Math.min(1.5, Math.max(0.5, tx / v.x)) : 1;
    dy *= v.y !== 0 ? Math.min(1.5, Math.max(0.5, ty / v.y)) : 1;
  }
  const dz = Math.sqrt(Math.max(0.02, 1 - dx * dx - dy * dy));
  return headPoint(dx, dy, dz, hv, new THREE.Vector3());
};

/** an ear: a flattened ellipsoid with a shallow bowl, placed on the side of the head */
const earCache = new Map<string, THREE.BufferGeometry>();
export const earGeo = (side: 1 | -1, seed: number) => {
  const key = side + "|" + seed;
  const hit = earCache.get(key);
  if (hit) return hit;
  const hv = headVariant(seed);
  const g = new THREE.SphereGeometry(1, 24, 18);
  const p = g.attributes.position as THREE.BufferAttribute;
  for (let i = 0; i < p.count; i++) {
    let x = p.getX(i);
    const y = p.getY(i);
    const z = p.getZ(i);
    // a shallow bowl on the outer face
    if (x > 0) x *= 0.5 + 0.5 * Math.min(1, (y * y + z * z) * 1.6);
    p.setXYZ(i, x * EAR.d * HEAD_HW, y * EAR.h * HEAD_HW * 0.5, z * EAR.w * HEAD_HW * 0.5);
  }
  g.deleteAttribute("uv");
  // built for the +x side: the top leans out, the outer face turns a little forward
  g.rotateZ(-0.12);
  g.rotateY(-0.25);
  if (side < 0) {
    g.scale(-1, 1, 1);
    const idx = g.index!;
    for (let i = 0; i < idx.count; i += 3) {
      const a = idx.getX(i + 1);
      idx.setX(i + 1, idx.getX(i + 2));
      idx.setX(i + 2, a);
    }
  }
  const base = headPoint(side, EAR.y, -0.08, hv, new THREE.Vector3());
  g.translate(base.x + side * EAR.d * HEAD_HW * 0.1, base.y, base.z);
  smoothSeams(g);
  earCache.set(key, g);
  return g;
};

// ------------------------------------------------------------------ shells hugging the head (hair, beanie)
/** A shell between polar angles a0(th)..a1(th) (0 = top), th in [t0, t1] (0 = front, + toward +x).
 *  thick(s, th) = radial puff (fraction of the head radius) for s in 0..1 across the band. uv: u around, v 1 → 0. */
export const capGeo = (o: {
  seed: number;
  t0?: number;
  t1?: number;
  a0: (th: number) => number;
  a1: (th: number) => number;
  thick: (s: number, th: number) => number;
  nt?: number;
  na?: number;
}) => {
  const hv = headVariant(o.seed);
  const t0 = o.t0 ?? -Math.PI;
  const t1 = o.t1 ?? Math.PI;
  const nt = o.nt ?? 80;
  const na = o.na ?? 30;
  const pos: number[] = [];
  const uv: number[] = [];
  const idx: number[] = [];
  const v = new THREE.Vector3();
  for (let i = 0; i <= nt; i++) {
    const th = t0 + ((t1 - t0) * i) / nt;
    const a0 = o.a0(th);
    const a1 = o.a1(th);
    for (let j = 0; j <= na; j++) {
      const s = j / na;
      const a = a0 + (a1 - a0) * s;
      headPoint(Math.sin(a) * Math.sin(th), Math.cos(a), Math.sin(a) * Math.cos(th), hv, v);
      const f = 1 + o.thick(s, th);
      pos.push(v.x * f, v.y * f, v.z * f);
      uv.push(i / nt, 1 - s);
    }
  }
  for (let i = 0; i < nt; i++)
    for (let j = 0; j < na; j++) {
      const a = i * (na + 1) + j;
      const b = (i + 1) * (na + 1) + j;
      idx.push(a, a + 1, b, b, a + 1, b + 1);
    }
  const g = new THREE.BufferGeometry();
  g.setAttribute("position", new THREE.Float32BufferAttribute(pos, 3));
  g.setAttribute("uv", new THREE.Float32BufferAttribute(uv, 2));
  g.setIndex(idx);
  return smoothSeams(g);
};

export type HairKind = "none" | "crop" | "swoop" | "curly" | "bob" | "bun" | "sides";
const fromFront = (th: number) => Math.abs(Math.atan2(Math.sin(th), Math.cos(th)));
const hairCache = new Map<string, THREE.BufferGeometry>();

/** Hair shell for a bare head. Tufts on the band give the silhouette (and its ink) a drawn, lumpy outline. */
export const hairGeo = (kind: HairKind, seed: number) => {
  const key = kind + "|" + seed;
  const hit = hairCache.get(key);
  if (hit) return hit;
  const ph = seed * 1.31;
  let g: THREE.BufferGeometry;
  if (kind === "sides") {
    // bald crown: a ring over the ears and around the back
    g = capGeo({
      seed,
      t0: Math.PI * 0.3,
      t1: Math.PI * 1.7,
      a0: (th) => (52 - 6 * sstep(1.6, 3.0, fromFront(th))) * D2R,
      a1: (th) => (96 + 18 * sstep(1.3, 2.8, fromFront(th)) + 2.5 * Math.sin(th * 7 + ph)) * D2R,
      thick: (s, th) => (0.05 + 0.018 * Math.pow(0.5 + 0.5 * Math.cos(th * 9 + ph), 2)) * Math.pow(Math.sin(Math.PI * s), 0.5) * sstep(1.0, 1.35, fromFront(th)) + 0.003,
      nt: 96,
      na: 26,
    });
  } else {
    const P = {
      crop: { front: 50, side: 92, back: 116, puff: 0.05, tuft: 0.02, freq: 6, bangs: 5 },
      swoop: { front: 46, side: 94, back: 118, puff: 0.07, tuft: 0.022, freq: 5, bangs: 0 },
      curly: { front: 44, side: 98, back: 120, puff: 0.085, tuft: 0.05, freq: 11, bangs: 7 },
      bob: { front: 46, side: 128, back: 134, puff: 0.08, tuft: 0.016, freq: 7, bangs: 3 },
      bun: { front: 40, side: 98, back: 112, puff: 0.05, tuft: 0.022, freq: 9, bangs: 0 },
      none: { front: 0, side: 0, back: 0, puff: 0, tuft: 0, freq: 1, bangs: 0 },
    }[kind];
    g = capGeo({
      seed,
      a0: () => 0,
      a1: (th) => {
        const f = fromFront(th);
        let a = P.front + (P.side - P.front) * sstep(0.35, 1.45, f) + (P.back - P.side) * sstep(1.9, 3.0, f);
        // bangs scallops across the forehead; the swoop dips on one side
        a += P.bangs * Math.abs(Math.sin(th * 5 + ph)) * (1 - sstep(0.6, 1.2, f));
        if (kind === "swoop") a += 13 * sstep(0.9, -0.1, th) * (1 - sstep(0.9, 1.4, f)) - 4 * sstep(0.0, 0.8, th) * (1 - sstep(0.8, 1.2, f));
        if (kind === "bob") a -= 10 * (1 - sstep(0.5, 1.0, f)); // bangs stay above the brows
        return (a + 2 * Math.sin(th * 3 + ph)) * D2R;
      },
      thick: (s, th) => {
        const f = fromFront(th);
        const body = P.puff * Math.pow(Math.sin(Math.PI * 0.5 + Math.PI * 0.5 * s), 0.6) * sstep(0, 0.12, 1 - s);
        const tuft = P.tuft * Math.pow(0.5 + 0.5 * Math.cos(s * Math.PI * (kind === "curly" ? 7 : 4) + th * P.freq + ph), 2.5) * sstep(0.03, 0.2, s) * (1 - sstep(0.7, 0.95, s));
        const sweep = kind === "swoop" ? 0.035 * sstep(0.2, -0.6, th) * (1 - sstep(1.0, 1.5, f)) * Math.sin(Math.PI * Math.min(1, s * 1.3)) : 0;
        const waves = kind === "bun" ? 0.028 * sstep(0.25, 1.0, f) * (1 - sstep(1.7, 2.5, f)) * Math.sin(Math.PI * Math.min(1, s * 1.15)) : 0;
        const part = kind === "bun" || kind === "bob" ? 1 - 0.75 * Math.exp(-Math.pow(th / 0.1, 2)) * (1 - sstep(0.25, 0.7, s)) * sstep(0.02, 0.12, s) : 1;
        return (body + tuft + sweep + waves) * part + 0.004;
      },
      nt: 128,
      na: 42,
    });
  }
  hairCache.set(key, g);
  return g;
};

/** the bun on top of a "bun" hairdo (head-local), a slightly squashed ball at the back of the crown */
export const bunGeo = (seed: number) => {
  const key = "bunball|" + seed;
  const hit = hairCache.get(key);
  if (hit) return hit;
  const hv = headVariant(seed);
  const at = headPoint(0, 0.72, -0.7, hv, new THREE.Vector3());
  const g = new THREE.SphereGeometry(HEAD_HW * 0.36, 28, 20);
  g.scale(1, 0.86, 0.9);
  g.translate(at.x, at.y + HEAD_HW * 0.1, at.z - HEAD_HW * 0.12);
  smoothSeams(g);
  hairCache.set(key, g);
  return g;
};

/** polar angle (deg from the top) where hair starts under each hat, just above the band's lower edge */
const HAT_HAIR_A0: Record<string, number> = { cap: 66, flat: 54, beanie: 74, sunhat: 60 };
/** hair under a hat: temples, over the ears, around the back to a soft nape; an ink line along its front edge and hem */
export const hattedHairGeo = (hat: string, kind: HairKind, seed: number) => {
  const key = "hatted|" + hat + "|" + kind + "|" + seed;
  const hit = hairCache.get(key);
  if (hit) return hit;
  const a0d = HAT_HAIR_A0[hat] ?? 62;
  const long = kind === "bob";
  const start = kind === "sides" ? 1.15 : 0.92;
  const a0 = () => a0d * D2R;
  const a1 = (th: number) => {
    const f = fromFront(th);
    const base = (long ? 122 : 86) + (long ? 12 : 32) * sstep(1.55, 2.8, f) + 4 * sstep(start, start + 0.4, f) * (1 - sstep(1.3, 1.9, f));
    return (base + 2.8 * Math.abs(Math.sin(th * 5 + seed * 1.3)) + 1.2 * Math.sin(th * 2 + seed)) * D2R;
  };
  const thick = (s: number, th: number) => {
    const f = fromFront(th);
    const puff = (kind === "curly" ? 0.058 : 0.05) + 0.014 * sstep(1.1, 1.6, f) * (1 - sstep(2.0, 2.6, f));
    const front = 0.5 + 0.5 * sstep(start, start + 0.2, f);
    return puff * sstep(0, 0.35, s) * (1 - 0.5 * sstep(0.7, 1, s)) * front + 0.003;
  };
  const t0 = start;
  const t1 = Math.PI * 2 - start;
  const g = capGeo({ seed, a0, a1, t0, t1, nt: 100, na: 24, thick });
  const hv = headVariant(seed);
  const v = new THREE.Vector3();
  const at = (th: number, s: number) => {
    const a = a0() + (a1(th) - a0()) * s;
    headPoint(Math.sin(a) * Math.sin(th), Math.cos(a), Math.sin(a) * Math.cos(th), hv, v);
    const k = 1 + thick(s, th) + 0.002;
    return new THREE.Vector3(v.x * k, v.y * k, v.z * k);
  };
  const line: THREE.Vector3[] = [];
  for (let j = 3; j <= 10; j++) line.push(at(t0 + 0.004, j / 10));
  for (let i = 1; i < 80; i++) line.push(at(t0 + ((t1 - t0) * i) / 80, 1));
  for (let j = 10; j >= 3; j--) line.push(at(t1 - 0.004, j / 10));
  g.userData.hem = line;
  hairCache.set(key, g);
  return g;
};
const hemCache = new Map<THREE.BufferGeometry, THREE.BufferGeometry>();
/** ink tube along a hatted hair shell's front edges and hem (head-local units) */
export const hairHemGeo = (hair: THREE.BufferGeometry, r = 0.0036) => {
  const hit = hemCache.get(hair);
  if (hit) return hit;
  const pts = hair.userData.hem as THREE.Vector3[] | undefined;
  if (!pts) return null;
  const g = new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts, false, "centripetal"), 260, r, 6, false);
  hemCache.set(hair, g);
  return g;
};

// ------------------------------------------------------------------ torso (lathe with a shaped cross-section)
export const torsoProfileAt = (t: number, kind: TorsoKind) => {
  if (t <= 0 || t >= 1) return 0;
  const P = TORSO_SHAPES[kind].profile;
  for (let i = 1; i < P.length; i++) {
    if (t <= P[i][0]) {
      const [t0, r0] = P[i - 1];
      const [t1, r1] = P[i];
      const u = (t - t0) / (t1 - t0);
      const k = (1 - Math.cos(u * Math.PI)) / 2; // cosine interpolation keeps the silhouette round
      return r0 + (r1 - r0) * k;
    }
  }
  return 0;
};

/** torso geometry for a kind and size; origin at the torso bottom (y = 0 … height) */
const torsoCache = new Map<string, THREE.BufferGeometry>();
export const torsoGeo = (kind: TorsoKind, width: number, depth: number, height: number) => {
  const key = [kind, width.toFixed(3), depth.toFixed(3), height.toFixed(3)].join("|");
  const hit = torsoCache.get(key);
  if (hit) return hit;
  const H = TORSO_H * height;
  const pts: THREE.Vector2[] = [];
  const N = 56;
  for (let i = 0; i <= N; i++) {
    const t = (1 - Math.cos((i / N) * Math.PI)) / 2; // denser near the round ends
    let r = torsoProfileAt(t, kind);
    if (i === 0 || i === N) r = 0.0001;
    pts.push(new THREE.Vector2(r * TORSO_R * width, t * H));
  }
  const g = new THREE.LatheGeometry(pts, 72, Math.PI, Math.PI * 2);
  // shaped cross-section: superellipse of the given exponent (2 = round)
  const ex = TORSO_SHAPES[kind].cross;
  const p = g.attributes.position as THREE.BufferAttribute;
  for (let i = 0; i < p.count; i++) {
    const x = p.getX(i);
    const z = p.getZ(i);
    const r = Math.hypot(x, z);
    if (r < 1e-6) continue;
    const c = Math.abs(x / r);
    const s = Math.abs(z / r);
    const k = Math.pow(Math.pow(c, ex) + Math.pow(s, ex), -1 / ex);
    // squarer only through the middle; the rounded top and bottom stay round
    const t = p.getY(i) / H;
    const blend = sstep(0.02, 0.2, t) * (1 - sstep(0.86, 0.98, t));
    const f = 1 + (k - 1) * blend * 0.82;
    p.setX(i, x * f);
    p.setZ(i, z * f * TORSO_DEPTH * depth);
  }
  // uv.y = height fraction, so painted rows are true heights
  const uv = g.attributes.uv as THREE.BufferAttribute;
  for (let i = 0; i < uv.count; i++) uv.setY(i, p.getY(i) / H);
  smoothSeams(g);
  torsoCache.set(key, g);
  return g;
};

// ------------------------------------------------------------------ limbs, hands, shoes
/** a tube along points whose radius eases from r0 to r1; uv: u along, v around */
export const taperTube = (pts: THREE.Vector3[], r0: number, r1: number, seg = 32, radial = 14) => {
  const curve = new THREE.CatmullRomCurve3(pts, false, "centripetal");
  const frames = curve.computeFrenetFrames(seg, false);
  const pos: number[] = [];
  const uv: number[] = [];
  const idx: number[] = [];
  for (let i = 0; i <= seg; i++) {
    const u = i / seg;
    const c = curve.getPointAt(u);
    const r = r0 + (r1 - r0) * sstep(0, 1, u);
    const n = frames.normals[i];
    const b = frames.binormals[i];
    for (let j = 0; j <= radial; j++) {
      const a = (j / radial) * Math.PI * 2;
      const ca = Math.cos(a);
      const sa = Math.sin(a);
      pos.push(c.x + r * (ca * n.x + sa * b.x), c.y + r * (ca * n.y + sa * b.y), c.z + r * (ca * n.z + sa * b.z));
      uv.push(u, j / radial);
    }
  }
  for (let i = 0; i < seg; i++)
    for (let j = 0; j < radial; j++) {
      const a = i * (radial + 1) + j;
      const b = (i + 1) * (radial + 1) + j;
      idx.push(a, a + 1, b, b, a + 1, b + 1);
    }
  const g = new THREE.BufferGeometry();
  g.setAttribute("position", new THREE.Float32BufferAttribute(pos, 3));
  g.setAttribute("uv", new THREE.Float32BufferAttribute(uv, 2));
  g.setIndex(idx);
  return smoothSeams(g);
};

export const sphere = (() => {
  let g: THREE.SphereGeometry | null = null;
  return () => (g ??= new THREE.SphereGeometry(1, 28, 20));
})();

/** a mitten hand: a slightly flattened ball (radius 1, scaled by the hand radius) */
export const handGeo = (() => {
  let g: THREE.BufferGeometry | null = null;
  return () => {
    if (g) return g;
    const s = new THREE.SphereGeometry(1, 28, 20);
    s.scale(0.92, 1.08, 0.82);
    g = smoothSeams(s);
    return g;
  };
})();

/** a cuff ring (sleeve end / pant hem): a short flared band around +y, radius 1 */
export const cuffGeo = (() => {
  let g: THREE.BufferGeometry | null = null;
  return () => {
    if (g) return g;
    const l = new THREE.LatheGeometry(
      [
        [0.82, -0.6],
        [1.0, -0.5],
        [1.06, 0],
        [1.0, 0.5],
        [0.82, 0.6],
      ].map(([r, y]) => new THREE.Vector2(r, y)),
      28,
    );
    g = smoothSeams(l);
    return g;
  };
})();

/** a small shoe (toe toward +z), origin under the ankle on the ground; the upper and the sole */
let shoeGeos: { upper: THREE.BufferGeometry; sole: THREE.BufferGeometry } | null = null;
export const shoeGeo = () => {
  if (shoeGeos) return shoeGeos;
  const u = new THREE.SphereGeometry(1, 32, 20, 0, Math.PI * 2, 0, Math.PI * 0.62);
  const p = u.attributes.position as THREE.BufferAttribute;
  for (let i = 0; i < p.count; i++) {
    const x = p.getX(i);
    let y = p.getY(i);
    const z = p.getZ(i);
    // a rounder, higher toe box and a lower heel
    const toe = sstep(-0.2, 0.9, z);
    y = Math.max(0, y) * (0.85 + 0.25 * (1 - toe)) + 0.0;
    p.setXYZ(i, x * SHOE.w * (1 + 0.12 * toe), y * SHOE.h + SHOE.sole * 0.6, z * SHOE.l + SHOE.fwd);
  }
  const upper = smoothSeams(u);
  const sh = new THREE.Shape();
  for (let i = 0; i <= 40; i++) {
    const a = (i / 40) * Math.PI * 2;
    const toe = Math.sin(a) > 0 ? 1.1 : 1;
    const x = Math.cos(a) * SHOE.w * 1.06 * toe;
    const z = Math.sin(a) * SHOE.l * 1.04 + SHOE.fwd;
    if (i === 0) sh.moveTo(x, z);
    else sh.lineTo(x, z);
  }
  const sole = new THREE.ExtrudeGeometry(sh, { depth: SHOE.sole, bevelEnabled: true, bevelThickness: SHOE.sole * 0.25, bevelSize: SHOE.sole * 0.3, bevelSegments: 2, curveSegments: 8 });
  // shape y -> +z (toe forward), extrude depth -> -y; lift it onto the ground
  sole.rotateX(Math.PI / 2);
  sole.translate(0, SHOE.sole * 1.25, 0);
  sole.computeVertexNormals();
  shoeGeos = { upper, sole };
  return shoeGeos;
};

// ------------------------------------------------------------------ hats (head-local, before the head scale)
const lathe = (pts: [number, number][], seg = 64, zs = HEAD_DEPTH * 1.03) => {
  const g = new THREE.LatheGeometry(
    pts.map(([r, y]) => new THREE.Vector2(r, y)),
    seg,
    Math.PI,
    Math.PI * 2,
  );
  g.scale(1, 1, zs);
  return smoothSeams(g);
};

/** a curved bill in front; y = height of its root, len = how far it sticks out, droop = downward tilt (rad) */
export const billGeo = (y: number, len: number, rx: number, rz: number, droop: number, thick = 0.008, span = 70) => {
  const shape = new THREE.Shape();
  const n = 28;
  const A = span * D2R;
  for (let i = 0; i <= n; i++) {
    const a = -A + (2 * A * i) / n;
    const x = Math.sin(a) * rx * 1.03;
    const z = Math.cos(a) * (rz + len * Math.pow(Math.cos(a), 1.2));
    if (i === 0) shape.moveTo(x, z);
    else shape.lineTo(x, z);
  }
  for (let i = n; i >= 0; i--) {
    const a = -A + (2 * A * i) / n;
    shape.lineTo(Math.sin(a) * rx * 0.95, Math.cos(a) * rz * 0.9);
  }
  const g = new THREE.ExtrudeGeometry(shape, { depth: thick, bevelEnabled: true, bevelThickness: thick * 0.4, bevelSize: thick * 0.5, bevelSegments: 2, curveSegments: 4 });
  g.rotateX(Math.PI / 2);
  g.translate(0, thick * 0.5, -rz * 0.9);
  // a slight side-to-side curve, like a worn cap bill
  const p = g.attributes.position as THREE.BufferAttribute;
  for (let i = 0; i < p.count; i++) p.setY(i, p.getY(i) - 0.35 * Math.pow(p.getX(i) / (rx * 1.1), 2) * len * 0.35);
  g.rotateX(droop);
  g.translate(0, y, rz * 0.9);
  g.computeVertexNormals();
  return g;
};

export type HatPart = { geo: THREE.BufferGeometry; color: string; spec?: number; hull?: boolean; inkK?: number; cast?: boolean; rim?: number; tex?: "panels" | "rib" | "weave" | "tweed" | null };

const hatCache = new Map<string, HatPart[]>();
/** hat parts (geometry + color role). Color "hat" = the hat color, "band" = the band / accent color. */
export const hatParts = (hat: string, seed: number): HatPart[] => {
  const key = hat + "|" + seed;
  const hit = hatCache.get(key);
  if (hit) return hit;
  const parts: HatPart[] = [];
  const top = HEAD_TOP * HEAD_HW; // crown height above the widest row
  const R = HEAD_HW;
  switch (hat) {
    case "cap": {
      // a six-panel cap: a rounded crown, a top button, a long curved bill
      const c = new THREE.SphereGeometry(1, 64, 28, 0, Math.PI * 2, 0, Math.PI / 2);
      c.scale(R * 1.07, top * 0.98, R * 1.07 * HEAD_DEPTH * 1.04);
      c.translate(0, R * 0.36, -R * 0.02);
      parts.push({ geo: smoothSeams(c), color: "hat", spec: 0.25, hull: true, cast: true, tex: "panels" });
      parts.push({ geo: lathe([[R * 1.07, R * 0.3], [R * 1.09, R * 0.34], [R * 1.085, R * 0.44], [R * 1.06, R * 0.47]], 64, HEAD_DEPTH * 1.04 * 1.0), color: "band", spec: 0.15, hull: true });
      parts.push({ geo: billGeo(R * 0.34, R * 0.78, R * 1.06, R * 1.0, 0.16, 0.0075, 66), color: "hat", spec: 0.2, hull: true, cast: true });
      const b = new THREE.SphereGeometry(R * 0.085, 16, 10, 0, Math.PI * 2, 0, Math.PI / 2);
      b.translate(0, R * 0.36 + top * 0.98 - R * 0.01, -R * 0.02);
      parts.push({ geo: b, color: "hat", spec: 0.2, hull: true, inkK: 0.6 });
      break;
    }
    case "flat": {
      // a flat cap: a low, wide crown pulled forward over a short stiff bill, a cloth button on top
      const c = new THREE.SphereGeometry(1, 48, 22, 0, Math.PI * 2, 0, Math.PI / 2);
      c.scale(R * 1.16, R * 0.5, R * 1.2);
      c.translate(0, R * 0.62, R * 0.04);
      c.rotateX(0.2);
      parts.push({ geo: smoothSeams(c), color: "hat", spec: 0.1, hull: true, cast: true, tex: "tweed" });
      parts.push({ geo: billGeo(R * 0.6, R * 0.42, R * 1.02, R * 1.02, 0.3, 0.0068, 54), color: "hat", spec: 0.1, hull: true, cast: true });
      const b = new THREE.SphereGeometry(R * 0.07, 12, 8);
      b.scale(1, 0.6, 1);
      b.translate(0, R * 1.12, R * 0.12);
      parts.push({ geo: b, color: "hat", hull: true, inkK: 0.6 });
      break;
    }
    case "beanie": {
      // a knit beanie hugging the head, a folded rib cuff, a pom-pom
      parts.push({
        geo: capGeo({ seed, a0: () => 0, a1: () => 74 * D2R, thick: (s) => 0.075 + 0.05 * (1 - s) * (1 - s), nt: 72, na: 24 }),
        color: "hat",
        spec: 0.05,
        hull: true,
        cast: true,
        tex: "rib",
      });
      parts.push({
        geo: capGeo({ seed, a0: () => 60 * D2R, a1: () => 80 * D2R, thick: (s) => 0.12 + 0.02 * Math.sin(Math.PI * s), nt: 72, na: 10 }),
        color: "hat",
        spec: 0.05,
        hull: true,
        cast: true,
        tex: "rib",
      });
      const pom = new THREE.IcosahedronGeometry(R * 0.26, 3);
      const pp = pom.attributes.position as THREE.BufferAttribute;
      for (let i = 0; i < pp.count; i++) {
        const v = new THREE.Vector3(pp.getX(i), pp.getY(i), pp.getZ(i));
        const k = 1 + 0.09 * Math.sin(v.x * 140) * Math.sin(v.y * 150) * Math.sin(v.z * 130);
        pp.setXYZ(i, v.x * k, v.y * k, v.z * k);
      }
      pom.translate(0, top * 1.12 + R * 0.26, 0);
      parts.push({ geo: smoothSeams(mergeVertices(pom)), color: "band", spec: 0, hull: true, inkK: 0.7, cast: true });
      break;
    }
    case "sunhat": {
      // a soft sun hat: a rounded crown, a ribbon band, a wide brim that dips a little
      parts.push({
        geo: lathe([[R * 0.98, R * 0.36], [R * 1.0, R * 0.6], [R * 0.96, R * 0.92], [R * 0.82, R * 1.18], [R * 0.5, R * 1.3], [0, R * 1.33]]),
        color: "hat",
        spec: 0.08,
        hull: true,
        cast: true,
        tex: "weave",
      });
      parts.push({ geo: lathe([[R * 1.005, R * 0.37], [R * 1.02, R * 0.4], [R * 1.02, R * 0.56], [R * 1.0, R * 0.6]]), color: "band", spec: 0.25, hull: true });
      const brim: [number, number][] = [];
      for (let i = 0; i <= 10; i++) {
        const s = i / 10;
        brim.push([R * (0.97 + 0.95 * s), R * (0.4 - 0.2 * s * s)]);
      }
      for (let i = 10; i >= 0; i--) {
        const s = i / 10;
        brim.push([R * (0.97 + 0.95 * s), R * (0.4 - 0.2 * s * s) + R * 0.05]);
      }
      parts.push({ geo: lathe(brim, 72, HEAD_DEPTH * 1.08), color: "hat", spec: 0.05, hull: true, cast: true, tex: "weave", rim: 0 });
      break;
    }
    default:
      break;
  }
  hatCache.set(key, parts);
  return parts;
};

// ------------------------------------------------------------------ glasses (head-local)
/** round wire glasses: two rims, a bridge and temple arms, sitting just in front of the eyes */
export const glassesGeo = (seed: number, eyeX: number, eyeY: number) => {
  const key = "glasses|" + seed + "|" + eyeX + "|" + eyeY;
  const hit = hairCache.get(key);
  if (hit) return hit;
  const hv = headVariant(seed);
  const geos: THREE.BufferGeometry[] = [];
  const rimR = HEAD_HW * 0.2;
  const wire = HEAD_HW * 0.014;
  const centers: THREE.Vector3[] = [];
  for (const s of [-1, 1]) {
    const p = facePoint(s * eyeX, -eyeY, hv);
    p.z += HEAD_HW * 0.1;
    centers.push(p);
    const t = new THREE.TorusGeometry(rimR, wire, 8, 36);
    t.scale(1, 0.86, 1);
    t.rotateY(s * 0.16);
    t.translate(p.x, p.y, p.z);
    geos.push(t);
  }
  const bridge = new THREE.CatmullRomCurve3([
    centers[0].clone().add(new THREE.Vector3(rimR * 0.98, rimR * 0.2, 0)),
    new THREE.Vector3(0, centers[0].y + rimR * 0.42, centers[0].z + HEAD_HW * 0.04),
    centers[1].clone().add(new THREE.Vector3(-rimR * 0.98, rimR * 0.2, 0)),
  ]);
  geos.push(new THREE.TubeGeometry(bridge, 16, wire * 0.9, 6, false));
  for (const [i, s] of [[0, -1], [1, 1]] as [number, number][]) {
    const c = centers[i];
    const ear = headPoint(s, EAR.y + 0.05, -0.1, hv, new THREE.Vector3());
    const arm = new THREE.CatmullRomCurve3([
      c.clone().add(new THREE.Vector3(s * rimR, rimR * 0.15, -wire)),
      new THREE.Vector3(c.x + s * rimR * 1.6, c.y + rimR * 0.2, c.z - HEAD_HW * 0.35),
      new THREE.Vector3(ear.x * 1.06, ear.y + HEAD_HW * 0.06, ear.z * 0.5 + c.z * 0.15),
      new THREE.Vector3(ear.x * 1.04, ear.y + HEAD_HW * 0.02, ear.z),
    ]);
    geos.push(new THREE.TubeGeometry(arm, 20, wire * 0.8, 6, false));
  }
  const merged = mergeGeos(geos);
  hairCache.set(key, merged);
  return merged;
};

/** concatenate non-indexed / indexed geometries (position + normal only) */
export const mergeGeos = (geos: THREE.BufferGeometry[]) => {
  const pos: number[] = [];
  const nor: number[] = [];
  const idx: number[] = [];
  let base = 0;
  for (const g0 of geos) {
    const g = g0;
    if (!g.attributes.normal) g.computeVertexNormals();
    const p = g.attributes.position as THREE.BufferAttribute;
    const n = g.attributes.normal as THREE.BufferAttribute;
    for (let i = 0; i < p.count; i++) {
      pos.push(p.getX(i), p.getY(i), p.getZ(i));
      nor.push(n.getX(i), n.getY(i), n.getZ(i));
    }
    if (g.index) for (let i = 0; i < g.index.count; i++) idx.push(g.index.getX(i) + base);
    else for (let i = 0; i < p.count; i++) idx.push(i + base);
    base += p.count;
  }
  const out = new THREE.BufferGeometry();
  out.setAttribute("position", new THREE.Float32BufferAttribute(pos, 3));
  out.setAttribute("normal", new THREE.Float32BufferAttribute(nor, 3));
  out.setIndex(idx);
  return out;
};
```

### `template/src/inkbeat/char/handProps.tsx`
*111 lines · 4,929 bytes*

```tsx
// Hand props for Character3D: mug, key, book, phone. Built in character units (h = 1); local +y points along the
// forearm, away from the elbow, and the origin is the hand center. Every prop is lit and inked like the character.
import React from "react";
import * as THREE from "three";
import { CLOTH } from "./family";
import { Inked } from "./Inked";
import { charMat } from "./material";

export type HandPropKind = "mug" | "key" | "book" | "phone";
export const HAND_PROPS: HandPropKind[] = ["mug", "key", "book", "phone"];

const rounded = (w: number, h: number, d: number, r: number) => {
  const s = new THREE.Shape();
  s.moveTo(-w / 2 + r, -h / 2);
  s.lineTo(w / 2 - r, -h / 2);
  s.quadraticCurveTo(w / 2, -h / 2, w / 2, -h / 2 + r);
  s.lineTo(w / 2, h / 2 - r);
  s.quadraticCurveTo(w / 2, h / 2, w / 2 - r, h / 2);
  s.lineTo(-w / 2 + r, h / 2);
  s.quadraticCurveTo(-w / 2, h / 2, -w / 2, h / 2 - r);
  s.lineTo(-w / 2, -h / 2 + r);
  s.quadraticCurveTo(-w / 2, -h / 2, -w / 2 + r, -h / 2);
  const g = new THREE.ExtrudeGeometry(s, { depth: d, bevelEnabled: true, bevelThickness: d * 0.2, bevelSize: Math.min(r * 0.5, d * 0.3), bevelSegments: 2, curveSegments: 6 });
  g.translate(0, 0, -d / 2);
  return g;
};

let geos: Record<string, THREE.BufferGeometry> | null = null;
const G = () => {
  if (geos) return geos;
  const cyl = (r0: number, r1: number, len: number, y: number, seg = 24) => {
    const g = new THREE.CylinderGeometry(r1, r0, len, seg, 1, false);
    g.translate(0, y + len / 2, 0);
    return g;
  };
  // key: a round bow with a hole, a shaft, two bits
  const bow = new THREE.TorusGeometry(0.019, 0.0075, 12, 30);
  bow.translate(0, -0.022, 0);
  const shaft = cyl(0.0058, 0.0058, 0.072, -0.005, 14);
  const bit1 = new THREE.BoxGeometry(0.007, 0.018, 0.022);
  bit1.translate(0, 0.055, 0.013);
  const bit2 = new THREE.BoxGeometry(0.007, 0.01, 0.014);
  bit2.translate(0, 0.036, 0.01);
  // mug: a tapered body, a stripe, a handle, a drink surface
  const mug = cyl(0.034, 0.037, 0.075, -0.034, 28);
  const stripe = cyl(0.0372, 0.0378, 0.012, 0.016, 28);
  const drink = new THREE.CylinderGeometry(0.033, 0.033, 0.003, 28);
  drink.translate(0, 0.036, 0);
  const handle = new THREE.TorusGeometry(0.019, 0.0062, 10, 22, Math.PI * 1.25);
  handle.rotateZ(-Math.PI * 0.62);
  handle.translate(0.039, 0.003, 0);
  // book: covers, page block, a spine band
  const cover = rounded(0.1, 0.135, 0.022, 0.006);
  const pages = new THREE.BoxGeometry(0.093, 0.127, 0.019);
  pages.translate(0.004, 0, 0);
  const band = new THREE.BoxGeometry(0.008, 0.137, 0.024);
  band.translate(-0.046, 0, 0);
  // phone: a rounded slab, a screen, a camera dot (no brand)
  const phone = rounded(0.044, 0.088, 0.008, 0.008);
  const screen = rounded(0.038, 0.078, 0.001, 0.006);
  screen.translate(0, 0, 0.0052);
  const cam = new THREE.CylinderGeometry(0.0035, 0.0035, 0.002, 12);
  cam.rotateX(Math.PI / 2);
  cam.translate(0.01, 0.034, -0.0055);
  geos = { bow, shaft, bit1, bit2, mug, stripe, drink, handle, cover, pages, band, phone, screen, cam };
  return geos;
};

export const HandProp: React.FC<{ kind: HandPropKind }> = ({ kind }) => {
  const g = G();
  switch (kind) {
    case "key": {
      const metal = charMat(CLOTH.brass, { spec: 0.9, gloss: 0.5 });
      return (
        <group position={[0, 0.012, 0.018]}>
          <Inked geo={g.bow} mat={metal} ink={0.0042} />
          <Inked geo={g.shaft} mat={metal} ink={0.004} />
          <Inked geo={g.bit1} mat={metal} ink={0.0036} />
          <Inked geo={g.bit2} mat={metal} ink={0.0036} />
        </group>
      );
    }
    case "mug":
      return (
        <group position={[0, 0.01, 0.034]}>
          <Inked geo={g.mug} mat={charMat(CLOTH.cream, { spec: 0.6, gloss: 0.3 })} ink={0.0055} />
          <Inked geo={g.stripe} mat={charMat(CLOTH.teal, { spec: 0.5 })} ink={0} />
          <Inked geo={g.drink} mat={charMat("#6a3e28", { spec: 0.5, gloss: 0.4 })} ink={0} />
          <Inked geo={g.handle} mat={charMat(CLOTH.cream, { spec: 0.4 })} ink={0.0045} />
        </group>
      );
    case "book":
      return (
        <group position={[0, 0.03, 0.03]} rotation={[0.25, 0, 0]}>
          <Inked geo={g.cover} mat={charMat(CLOTH.brick, { spec: 0.25 })} ink={0.005} />
          <Inked geo={g.pages} mat={charMat(CLOTH.cream, { spec: 0.05 })} ink={0} />
          <Inked geo={g.band} mat={charMat(CLOTH.mustard, { spec: 0.3 })} ink={0.0035} />
        </group>
      );
    case "phone":
      return (
        <group position={[0, 0.03, 0.03]} rotation={[0.35, 0, 0]}>
          <Inked geo={g.phone} mat={charMat(CLOTH.graphite, { spec: 0.6, gloss: 0.4 })} ink={0.004} />
          <Inked geo={g.screen} mat={charMat("#1f3b5c", { spec: 0.8, gloss: 0.6, emissive: "#163049" })} ink={0} />
          <Inked geo={g.cam} mat={charMat("#101218", { spec: 1 })} ink={0} />
        </group>
      );
    default:
      return null;
  }
};
```

### `template/src/inkbeat/char/material.ts`
*343 lines · 15,405 bytes*

```typescript
// Character materials: a smooth wrap-lit toon material for skin, cloth, hair and hats (form shade toward the
// silhouette and the underside, a warm skin shade, a cool cloth shade, a back-light rim, a restrained sheen), an
// object-space face decal with a flush, and the inverted-hull ink. The numbers live in family.ts (LIGHT, INK, INK_PX).
// Modifies three.js shader chunks (MIT, (c) three.js authors); see THIRD_PARTY_NOTICES.md
import * as THREE from "three";
import { INK, INK_PX, LIGHT } from "./family";

export { INK };

// ------------------------------------------------------------------ wrap ramp (smooth, never banded)
// x = dotNL * 0.5 + 0.5. A wide soft terminator: full key from dotNL ≈ 0.45, zero below dotNL ≈ -0.5.
let ramp: THREE.DataTexture | null = null;
export const charRamp = () => {
  if (ramp) return ramp;
  const N = 256;
  const d = new Uint8Array(N * 4);
  for (let i = 0; i < N; i++) {
    const dot = (i / (N - 1)) * 2 - 1;
    let u = Math.min(1, Math.max(0, (dot + 0.5) / 0.95));
    u = u * u * (3 - 2 * u);
    // the lit side keeps a gentle gradient instead of a plateau
    const v = Math.min(1, u * (0.82 + 0.18 * Math.min(1, Math.max(0, (dot + 0.1) / 1.1))));
    d[i * 4] = d[i * 4 + 1] = d[i * 4 + 2] = Math.round(v * 255);
    d[i * 4 + 3] = 255;
  }
  ramp = new THREE.DataTexture(d, N, 1, THREE.RGBAFormat);
  ramp.minFilter = THREE.LinearFilter;
  ramp.magFilter = THREE.LinearFilter;
  ramp.colorSpace = THREE.NoColorSpace;
  ramp.needsUpdate = true;
  return ramp;
};

/** Global look of every character material (tweak per act, e.g. a stronger rim at night). */
export const charLook = {
  uShadowTint: { value: new THREE.Color(...LIGHT.shadowTint) }, // ambient multiplier (cool cloth shade)
  uSkinShade: { value: new THREE.Color(...LIGHT.skinShade) }, // extra warmth in the skin's shadow side
  uRimAmt: { value: LIGHT.rim }, // back-light rim strength
  uEdge: { value: LIGHT.edge }, // soft form shade toward the silhouette
  uFillRim: { value: LIGHT.fillRim }, // a whisper of ambient fresnel so dark clothes keep their silhouette
  uSkinKeep: { value: LIGHT.skinKeep }, // 0..1: how much a warm key is desaturated on skin
  uSkinLift: { value: LIGHT.skinLift }, // 1 = off; > 1 lifts mid / shadow skin
  uSkinWhite: { value: LIGHT.skinWhite }, // 0..1 pull of lit skin toward neutral
  uSkinMax: { value: LIGHT.skinMax }, // skin and face whites roll off below this
  // decal ink and hulls are pushed this far below black in the linear HDR color pass, so bloom from the lit face
  // that lands on them cancels and they grade to the same black as the post ink lines
  uInkDeep: { value: LIGHT.inkDeep },
};

const VERT_PARS = /* glsl */ `
varying vec3 vObjP;
varying vec3 vWorldN;
`;
const VERT_MAIN = /* glsl */ `
  vObjP = position;
  vWorldN = normalize(mat3(modelMatrix) * objectNormal);
`;

const FRAG_PARS = /* glsl */ `
varying vec3 vObjP;
varying vec3 vWorldN;
uniform vec3 uShadowTint;
uniform vec3 uSkinShade;
uniform float uRimAmt;
uniform float uEdge;
uniform float uFillRim;
uniform float uSpec;
uniform float uGloss;
uniform float uFlush;
uniform float uSkinKeep;
uniform float uSkinLift;
uniform float uSkinWhite;
uniform float uSkinMax;
uniform float uFaceScale;
uniform float uFaceSpan;
uniform vec2 uFaceOffset;
uniform float uRimK;
uniform float uInkDeep;
#ifdef CHAR_FACE
uniform sampler2D uFaceMap;
#endif
`;

// face decal: planar projection of head-local xy onto the front of the head
const FRAG_MAP = /* glsl */ `
#include <map_fragment>
#ifdef CHAR_FACE
  vec4 faceDecal = vec4(0.0);
  float faceMask = 0.0;
  vec3 skinAlbedo = diffuseColor.rgb;
  {
    vec2 fuv = vec2(0.5) + (vObjP.xy - uFaceOffset) * uFaceScale;
    vec2 cp = (vObjP.xy - uFaceOffset) * uFaceScale * 2.0 * uFaceSpan; // head half-widths, y up
    float zh = vObjP.z * uFaceScale * 2.0 * uFaceSpan;
    float front = smoothstep(-0.05, 0.16, zh);
    // under the mouth the decal wraps a little around the jaw and under the chin (beard)
    float wrapM = smoothstep(-0.62, -0.46, -cp.y) * smoothstep(-0.7, -0.5, zh);
    vec4 fc = texture2D(uFaceMap, fuv);
    // flush: cheeks first, then the whole face
    float cheek = max(1.0 - length((cp - vec2(0.55, -0.36)) / vec2(0.28, 0.18)), 0.0)
                + max(1.0 - length((cp - vec2(-0.55, -0.36)) / vec2(0.28, 0.18)), 0.0);
    cheek = smoothstep(0.0, 0.7, cheek);
    float fl = uFlush * (0.4 + 0.52 * cheek) * front;
    diffuseColor.rgb = mix(diffuseColor.rgb, vec3(0.93, 0.32, 0.3), clamp(fl, 0.0, 0.8));
    skinAlbedo = diffuseColor.rgb;
    faceDecal = fc;
    faceMask = fc.a * max(front, wrapM);
  }
#endif
`;

const LIGHTS_PARS = /* glsl */ `
varying vec3 vViewPosition;
struct ToonMaterial { vec3 diffuseColor; };
void RE_Direct_Toon( const in IncidentLight directLight, const in vec3 geometryPosition, const in vec3 geometryNormal, const in vec3 geometryViewDir, const in vec3 geometryClearcoatNormal, const in ToonMaterial material, inout ReflectedLight reflectedLight ) {
  vec3 lc = directLight.color;
#ifdef CHAR_FACE
  // skin keeps its own color under warm practicals; cool light keeps its color
  {
    float mx = max(max(lc.r, lc.g), max(lc.b, 1e-4));
    float warm = clamp((lc.r - lc.b) / mx, 0.0, 1.0);
    float l = dot(lc, vec3(0.2126, 0.7152, 0.0722));
    vec3 d = mix(lc, vec3(l), uSkinKeep * smoothstep(0.05, 0.45, warm));
    lc = d * (mx / max(max(d.r, d.g), max(d.b, 1e-4)));
  }
#endif
  vec3 irradiance = getGradientIrradiance( geometryNormal, directLight.direction ) * lc;
  reflectedLight.directDiffuse += irradiance * BRDF_Lambert( material.diffuseColor );
  float nl = dot(geometryNormal, directLight.direction);
  float nv = clamp(dot(geometryNormal, geometryViewDir), 0.0, 1.0);
  float fr = 1.0 - nv;
  // back-light rim: a thin band just inside the silhouette on the side facing a light behind
  float back = smoothstep(-0.2, 0.5, -dot(directLight.direction, geometryViewDir));
  float rim = smoothstep(0.7, 0.83, fr) * smoothstep(0.0, 0.42, nl) * back;
  reflectedLight.directSpecular += directLight.color * rim * uRimAmt * uRimK * (0.3 + 0.7 * material.diffuseColor) * 0.6;
  // sheen: a soft streak along the lit silhouette + a small highlight
  if (uSpec + uGloss > 0.0) {
    float streak = smoothstep(0.66, 0.71, fr) * (1.0 - smoothstep(0.76, 0.81, fr)) * smoothstep(0.25, 0.6, nl);
    vec3 hv = normalize(directLight.direction + geometryViewDir);
    float bl = smoothstep(0.978, 0.989, dot(geometryNormal, hv));
    reflectedLight.directSpecular += min(directLight.color, vec3(1.5)) * (streak * 0.45 * uSpec + bl * 0.5 * uGloss) * 0.4;
  }
}
void RE_IndirectDiffuse_Toon( const in vec3 irradiance, const in vec3 geometryPosition, const in vec3 geometryNormal, const in vec3 geometryViewDir, const in vec3 geometryClearcoatNormal, const in ToonMaterial material, inout ReflectedLight reflectedLight ) {
  reflectedLight.indirectDiffuse += irradiance * BRDF_Lambert( material.diffuseColor );
}
#define RE_Direct RE_Direct_Toon
#define RE_IndirectDiffuse RE_IndirectDiffuse_Toon
`;

const FRAG_OUT = /* glsl */ `
#ifdef CHAR_FACE
  vec3 shadeTint = uShadowTint * uSkinShade;
#else
  vec3 shadeTint = uShadowTint;
#endif
  vec3 outgoingLight = reflectedLight.directDiffuse + reflectedLight.indirectDiffuse * shadeTint;
  {
    vec3 vN = normalize(normal);
    float nv = clamp(dot(vN, normalize(vViewPosition)), 0.0, 1.0);
    float edge = 1.0 - smoothstep(0.0, 0.6, nv);
    float under = 1.0 - smoothstep(-0.85, 0.25, vWorldN.y);
    outgoingLight *= 1.0 - uEdge * edge * (0.55 + 0.75 * under) - 0.09 * under;
    outgoingLight += reflectedLight.indirectDiffuse * smoothstep(0.55, 0.95, 1.0 - nv) * uFillRim * 4.0 * uRimK;
    outgoingLight += reflectedLight.directSpecular;
  }
#ifdef CHAR_FACE
  {
    // the light falling on this point, independent of the skin color: the decal is lit by it
    vec3 lightK = min(outgoingLight / max(skinAlbedo, vec3(0.02)), vec3(1.6));
    // skin: a gentle lift of the mid / shadow values, hue kept, rolled off before clipping
    vec3 c = max(outgoingLight, vec3(0.0));
    float mx = max(max(c.r, c.g), max(c.b, 1e-4));
    float x = mx / (1.0 + max(mx - 1.0, 0.0));
    float lifted = (1.0 - pow(1.0 - clamp(x, 0.0, 1.0), uSkinLift)) * uSkinMax;
    c *= lifted / mx;
    float cm = max(max(c.r, c.g), c.b);
    c = mix(c, vec3(cm * 0.985), uSkinWhite * smoothstep(0.15, 0.7, cm));
    // decal: its own color under the same light (ink stays ink, eye whites stay white on any skin tone)
    vec3 dc = faceDecal.rgb * lightK;
    float dm = max(max(dc.r, dc.g), max(dc.b, 1e-4));
    dc *= min(1.0, uSkinMax / dm);
    outgoingLight = mix(c, dc, faceMask);
    float inkness = faceMask * (1.0 - smoothstep(0.05, 0.18, max(max(faceDecal.r, faceDecal.g), faceDecal.b)));
    outgoingLight -= vec3(uInkDeep * inkness);
  }
#endif
  outgoingLight += totalEmissiveRadiance;
`;

const patch = (m: THREE.MeshToonMaterial, extra: Record<string, THREE.IUniform>) => {
  m.onBeforeCompile = (sh) => {
    Object.assign(sh.uniforms, charLook, extra);
    sh.vertexShader = sh.vertexShader
      .replace("#include <common>", "#include <common>\n" + VERT_PARS)
      .replace("#include <begin_vertex>", "#include <begin_vertex>\n" + VERT_MAIN);
    sh.fragmentShader = sh.fragmentShader
      .replace("#include <common>", "#include <common>\n" + FRAG_PARS)
      .replace("#include <map_fragment>", FRAG_MAP)
      .replace("#include <lights_toon_pars_fragment>", LIGHTS_PARS)
      .replace("vec3 outgoingLight = reflectedLight.directDiffuse + reflectedLight.indirectDiffuse + totalEmissiveRadiance;", FRAG_OUT);
  };
  m.customProgramCacheKey = () => "char-family" + (m.defines && "CHAR_FACE" in m.defines ? "-skin" : "");
};

const baseUniforms = (o: { spec?: number; gloss?: number; rim?: number }) => ({
  uSpec: { value: o.spec ?? 0 },
  uGloss: { value: o.gloss ?? 0 },
  uFlush: { value: 0 },
  uFaceScale: { value: 1 },
  uFaceSpan: { value: 1 },
  uFaceOffset: { value: new THREE.Vector2() },
  uRimK: { value: o.rim ?? 1 },
});

const cache = new Map<string, THREE.MeshToonMaterial>();
/** Shared lit character material (cloth, hair, hats, shoes, props). spec 0..1 = sheen streak, gloss = highlight. */
export const charMat = (color: string, o: { spec?: number; gloss?: number; map?: THREE.Texture | null; emissive?: string; side?: THREE.Side; rim?: number } = {}) => {
  const key = [color, o.spec ?? 0, o.gloss ?? 0, o.map ? o.map.uuid : "", o.emissive ?? "", o.side ?? 0, o.rim ?? 1].join("|");
  const hit = cache.get(key);
  if (hit) return hit;
  const m = new THREE.MeshToonMaterial({ color, gradientMap: charRamp(), map: o.map ?? null, side: o.side ?? THREE.FrontSide });
  if (o.emissive) {
    m.emissive.set(o.emissive);
    m.emissiveIntensity = 1;
  }
  patch(m, baseUniforms(o));
  if (cache.size > 400) cache.clear();
  cache.set(key, m);
  return m;
};

export type FaceUniforms = { uFaceMap: { value: THREE.Texture | null }; uFlush: { value: number }; uFaceScale: { value: number }; uFaceSpan: { value: number } };

/** Per-instance skin material that carries the face decal (one per head). */
export const faceMat = (albedo: string, faceScale: number, faceSpan: number) => {
  const m = new THREE.MeshToonMaterial({ color: albedo, gradientMap: charRamp() });
  m.defines = { CHAR_FACE: "" };
  const u = { ...baseUniforms({}), uFaceMap: { value: null as THREE.Texture | null } };
  u.uFaceScale.value = faceScale;
  u.uFaceSpan.value = faceSpan;
  patch(m, u as unknown as Record<string, THREE.IUniform>);
  m.userData.u = u;
  return m;
};

let blank: THREE.DataTexture | null = null;
const skinCache = new Map<string, THREE.MeshToonMaterial>();
/** Shared skin material without a decal (neck, ears, hands): lit exactly like the face. */
export const skinMat = (albedo: string) => {
  const hit = skinCache.get(albedo);
  if (hit) return hit;
  if (!blank) {
    blank = new THREE.DataTexture(new Uint8Array([0, 0, 0, 0]), 1, 1, THREE.RGBAFormat);
    blank.needsUpdate = true;
  }
  const m = faceMat(albedo, 1, 1);
  (m.userData.u as FaceUniforms).uFaceMap.value = blank;
  if (skinCache.size > 64) skinCache.clear();
  skinCache.set(albedo, m);
  return m;
};

// ------------------------------------------------------------------ inverted-hull ink
const HULL_VERT = /* glsl */ `
uniform float uWidth;      // object units (character h = 1) at the sides
uniform float uUnder;      // extra factor for the underside (n.y < 0)
uniform float uMinPx;      // never thinner than this on screen
uniform float uViewH;      // viewport height in px
uniform float uMaxPx;      // never wider than this on screen (sides; the underside may reach 1.6x)
#include <common>
#include <clipping_planes_pars_vertex>
void main() {
  vec3 n = normalize(normal);
  vec3 wn = normalize(mat3(modelMatrix) * n);
  float sc = length(modelMatrix[0].xyz);
  vec4 mv0 = modelViewMatrix * vec4(position, 1.0);
  float wpp = 2.0 * max(-mv0.z, 0.01) / (projectionMatrix[1][1] * uViewH);
  if (projectionMatrix[3][3] > 0.5) wpp = 2.0 / (projectionMatrix[1][1] * uViewH);
  float under = 1.0 - smoothstep(-0.9, 0.2, wn.y);
  float w = uWidth * (1.0 + uUnder * under);
  // capped in px: in close-ups the hull and the post ink on both of its edges merge into one solid stroke
  w = min(w, uMaxPx * (1.0 + 0.6 * under) * wpp / sc);
  w = max(w, uMinPx * wpp / sc);
  vec3 p = position + n * w;
  vec4 mvPosition = modelViewMatrix * vec4(p, 1.0);
  gl_Position = projectionMatrix * mvPosition;
  // push the hull a hair back so it never z-fights the surface it outlines
  gl_Position.z += 0.00002 * gl_Position.w;
  #include <clipping_planes_vertex>
}
`;
const HULL_FRAG = /* glsl */ `
uniform vec3 uColor;
uniform float uInkDeep;
void main() {
  gl_FragColor = vec4(uColor - vec3(uInkDeep), 1.0);
  #include <colorspace_fragment>
}
`;

export const hullUniforms = { uViewH: { value: 1920 }, uInk: { value: new THREE.Color(INK) }, uMaxPx: { value: INK_PX.max } };
/** Character ink color for every hull and flat-ink part (e.g. a bluer ink at night). Call during render. */
export const setCharInk = (c: string) => {
  hullUniforms.uInk.value.set(c);
  inkMat().color.set(c);
};
const hullCache = new Map<string, THREE.ShaderMaterial>();

/** Ink hull: width in object units of the character (h = 1). */
export const hullMat = (width: number, under = 0.5, color?: string, minPx = INK_PX.min) => {
  const key = [width.toFixed(5), under, color ?? "shared", minPx].join("|");
  const hit = hullCache.get(key);
  if (hit) return hit;
  const m = new THREE.ShaderMaterial({
    uniforms: {
      uWidth: { value: width },
      uUnder: { value: under },
      uMinPx: { value: minPx },
      uColor: color ? { value: new THREE.Color(color) } : hullUniforms.uInk,
      uViewH: hullUniforms.uViewH,
      uMaxPx: hullUniforms.uMaxPx,
      uInkDeep: charLook.uInkDeep,
    },
    vertexShader: HULL_VERT,
    fragmentShader: HULL_FRAG,
    side: THREE.BackSide,
    fog: false,
    lights: false,
  });
  hullCache.set(key, m);
  return m;
};

const inkCache = new Map<string, THREE.MeshBasicMaterial>();
/** Flat ink (the hem line of hair under a hat, glasses wire). */
export const inkMat = (color = "shared") => {
  const hit = inkCache.get(color);
  if (hit) return hit;
  const m = new THREE.MeshBasicMaterial({ color: color === "shared" ? INK : color, toneMapped: false });
  inkCache.set(color, m);
  return m;
};
```

### `template/src/inkbeat/char/skeleton.ts`
*128 lines · 4,399 bytes*

```typescript
// The character's layout and arm chain, shared by Character3D (drawing) and core/ik.ts (props in the hand), so a hand
// placed by IK is exactly where the drawn hand is. All lengths are fractions of the character's height (h = 1).
import * as THREE from "three";
import {
  ARM_PLANE_DEG,
  buildOf,
  FOREARM,
  HEAD_BOT,
  HEAD_HW,
  HEAD_TOP,
  HIP_T,
  NECK_LEN,
  SHOULDER_IN,
  SHOULDER_T,
  TORSO_H,
  TORSO_R,
  TORSO_TUCK,
  UPPER_ARM,
} from "./family";
import type { Build } from "./family";
import { torsoProfileAt } from "./geometry";

export type ArmPose = {
  /** [shoulder, elbow] in degrees: 0 = hanging straight down, + = raised outward / forward in the arm plane */
  armL?: [number, number];
  armR?: [number, number];
  /** turns the arm plane forward (+, in front of the body), degrees */
  armLFwd?: number;
  armRFwd?: number;
  /** whole-body lean about the feet, degrees (+ = forward) */
  lean?: number;
  /** body bob in 1/430 h steps (small hops, nods of the body) */
  bob?: number;
};

const D2R = Math.PI / 180;
const X_AXIS = new THREE.Vector3(1, 0, 0);
const UP = new THREE.Vector3(0, 1, 0);

export type Layout = {
  b: Build;
  headH: number; // head height
  chinY: number;
  headY: number; // head origin (widest row)
  torsoTop: number;
  torsoY0: number; // torso bottom
  torsoH: number;
  hipY: number;
  shoulderY: number;
  shoulderX: number;
  upper: number;
  fore: number;
  neckY0: number;
  neckY1: number;
};

const layoutCache = new Map<string, Layout>();
/** where everything sits for a build (cached) */
export const layoutOf = (build?: Partial<Build>): Layout => {
  const b = buildOf(build);
  const key = JSON.stringify(b);
  const hit = layoutCache.get(key);
  if (hit) return hit;
  const hs = b.headScale;
  const headH = (HEAD_TOP + HEAD_BOT) * HEAD_HW * hs;
  const chinY = 1 - headH;
  const headY = chinY + HEAD_BOT * HEAD_HW * hs;
  const torsoTop = chinY + TORSO_TUCK - (b.neck - 1) * NECK_LEN;
  const torsoH = TORSO_H * b.torsoHeight;
  const torsoY0 = torsoTop - torsoH;
  const shoulderY = torsoY0 + SHOULDER_T * torsoH;
  const l: Layout = {
    b,
    headH,
    chinY,
    headY,
    torsoTop,
    torsoY0,
    torsoH,
    hipY: torsoY0 + HIP_T * torsoH,
    shoulderY,
    shoulderX: torsoRadius(shoulderY, torsoY0, torsoH, b) * SHOULDER_IN,
    upper: UPPER_ARM * b.armLength,
    fore: FOREARM * b.armLength,
    neckY0: torsoTop - torsoH * 0.2,
    neckY1: chinY + HEAD_BOT * HEAD_HW * hs * 0.45,
  };
  if (layoutCache.size > 200) layoutCache.clear();
  layoutCache.set(key, l);
  return l;
};

const torsoRadius = (y: number, y0: number, h: number, b: Build) => TORSO_R * b.torsoWidth * torsoProfileAt((y - y0) / h, b.torso);
/** torso half-width (x) at height y above the soles */
export const torsoRadiusAt = (y: number, l: Layout) => torsoRadius(y, l.torsoY0, l.torsoH, l.b);

/** shoulder, elbow and hand center of one arm in the upper-body frame (before stoop, bob, lean and yaw) */
export const armChain = (pose: ArmPose, side: "L" | "R", l: Layout) => {
  const s = side === "L" ? -1 : 1;
  const ang = (side === "L" ? pose.armL : pose.armR) ?? [6, 6];
  const fw = (ARM_PLANE_DEG + ((side === "L" ? pose.armLFwd : pose.armRFwd) ?? 0)) * D2R;
  const out = new THREE.Vector3(s * Math.cos(fw), 0, Math.sin(fw));
  const r1 = ang[0] * D2R;
  const r2 = (ang[0] + ang[1]) * D2R;
  const S = new THREE.Vector3(s * l.shoulderX, l.shoulderY, 0.004);
  const E = S.clone().addScaledVector(out, l.upper * Math.sin(r1)).addScaledVector(UP, -l.upper * Math.cos(r1));
  const H = E.clone().addScaledVector(out, l.fore * Math.sin(r2)).addScaledVector(UP, -l.fore * Math.cos(r2));
  return { S, E, H };
};

/** upper-body frame → character frame (h = 1, before yaw): stoop about the hips, bob, then lean about the feet */
export const toCharacter = (p: THREE.Vector3, l: Layout, pose: ArmPose) => {
  const q = p.clone();
  if (l.b.stoop) {
    q.y -= l.hipY;
    q.applyAxisAngle(X_AXIS, l.b.stoop * D2R);
    q.y += l.hipY;
  }
  q.y += (pose.bob ?? 0) / 430;
  q.applyAxisAngle(X_AXIS, (pose.lean ?? 0) * D2R);
  return q;
};

/** the hand center in the character frame (h = 1, before yaw); the drawn hand sits exactly here when not walking */
export const handLocal = (pose: ArmPose, side: "L" | "R", build?: Partial<Build>) => {
  const l = layoutOf(build);
  return toCharacter(armChain(pose, side, l).H, l, pose);
};
```

## 9. Inkbeat Engine — Lookdev (`src/inkbeat/lookdev/`)

### `template/src/inkbeat/lookdev/LookRig.tsx`
*83 lines · 3,820 bytes*

```tsx
// Scene-side half of a look: global lights, fog, toon tint and sky from a LookPreset (see presets.ts).
// Practical lights stay in the sets; use look.lights.practical / .window as their recommended values.
import React from "react";
import * as THREE from "three";
import { setToonLook } from "../mat/materials";
import { SkyDome } from "../mat/components";
import type { V3 } from "../types";
import { LookPreset, skyProps } from "./presets";

const norm = (v: V3): V3 => {
  const l = Math.hypot(v[0], v[1], v[2]) || 1;
  return [v[0] / l, v[1] / l, v[2] / l];
};

/** Push the look's toon tint into the shared toon-material uniforms (call during render). */
export const applyToon = (look: LookPreset) => setToonLook({ ...look.toon });

/**
 * Hemisphere floor + shadow-casting key + rim + fill + FogExp2, and the toon tint.
 * `center` = middle of the shadowed area (the subject), `extent` = half-size of the key's shadow box (m).
 */
export const LookLights: React.FC<{ look: LookPreset; center?: V3; extent?: number; fog?: boolean }> = ({ look, center = [0, 0, 0], extent = 16, fog = true }) => {
  applyToon(look);
  const L = look.lights;
  const kd = norm(L.key.dir);
  const rd = norm(L.rim.dir);
  const fd = norm(L.fill.dir);
  const D = 60;
  const at = (d: V3): V3 => [center[0] + d[0] * D, center[1] + d[1] * D, center[2] + d[2] * D];
  const target = React.useMemo(() => new THREE.Object3D(), []);
  target.position.set(...center);
  target.updateMatrixWorld();
  // the shadow box props only reach the shadow camera's fields: three rebuilds its projection once, when the shadow
  // map is created, so without this the box stays at the FIRST rendered frame's extent (per render tab → frames
  // shaded differently by whichever tab drew them)
  const keyRef = React.useRef<THREE.DirectionalLight>(null);
  React.useLayoutEffect(() => {
    const l = keyRef.current;
    if (!l) return;
    const c = l.shadow.camera;
    c.left = -extent;
    c.right = extent;
    c.top = extent;
    c.bottom = -extent;
    c.near = 1;
    c.far = D * 2 + extent;
    c.updateProjectionMatrix();
  });
  return (
    <>
      <primitive object={target} />
      <hemisphereLight args={[L.hemi.sky, L.hemi.ground, L.hemi.intensity]} color={L.hemi.sky} groundColor={L.hemi.ground} intensity={L.hemi.intensity} />
      {L.key.intensity > 0.001 ? (
        <directionalLight
          ref={keyRef}
          position={at(kd)}
          target={target}
          color={L.key.color}
          intensity={L.key.intensity}
          castShadow={L.key.castShadow}
          shadow-mapSize-width={L.key.mapSize}
          shadow-mapSize-height={L.key.mapSize}
          shadow-camera-left={-extent}
          shadow-camera-right={extent}
          shadow-camera-top={extent}
          shadow-camera-bottom={-extent}
          shadow-camera-near={1}
          shadow-camera-far={D * 2 + extent}
          shadow-bias={L.key.shadowBias}
          shadow-normalBias={L.key.shadowNormalBias}
        />
      ) : null}
      {L.rim.intensity > 0.001 ? <directionalLight position={at(rd)} target={target} color={L.rim.color} intensity={L.rim.intensity} /> : null}
      {L.fill.intensity > 0.001 ? <directionalLight position={at(fd)} target={target} color={L.fill.color} intensity={L.fill.intensity} /> : null}
      {fog ? <fogExp2 attach="fog" args={[look.fog.color, look.fog.density]} color={look.fog.color} density={look.fog.density} /> : null}
    </>
  );
};

/** SkyDome driven by look.sky. Extra SkyDome props (cloudSeed, cloudStyle…) can be passed through. */
export const LookSky: React.FC<{ look: LookPreset; t: number; cloudSeed?: number; cloudStyle?: "mixed" | "puffy" | "streak" }> = ({ look, t, cloudSeed, cloudStyle }) => (
  <SkyDome {...skyProps(look, t)} cloudSeed={cloudSeed} cloudStyle={cloudStyle} />
);
```

### `template/src/inkbeat/lookdev/presets.ts`
*119 lines · 5,391 bytes*

```typescript
// A look preset = lights + fog + sky + toon tint + post settings for one mood. Moods live in core/moods.ts.
//   <LookLights look={look} center={[x, 0, z]} />    // hemisphere + key + rim + fill + fog + toon tint
//   <LookSky look={look} t={t} />                    // SkyDome from look.sky
//   <PostFX settings={withShot(look.post, focusDist, "medium")} />
import { clamp, mix } from "../util";
import type { PostSettings } from "../post/PostFX";
import type { V3 } from "../types";

/** A directional light. `dir` points FROM the subject TO the light, in world space, for a camera looking
 * roughly toward −z (so dir z < 0 = the light is behind the subject = back/rim light). */
export type DirLight = { color: string; intensity: number; dir: V3 };

/** A recommended practical light (pointLight + emissive core + GlowSprite) for the sets. */
export type Practical = {
  color: string; // pointLight color
  intensity: number; // candela (three r155+ units, decay 2)
  distance: number; // meters (0 = infinite)
  decay: number;
  core: string; // emissive color of the bulb / flame / window pane
  coreIntensity: number; // emissiveIntensity (linear HDR; > bloom.threshold so it blooms)
  glow: number; // GlowSprite opacity
  glowSize: number; // GlowSprite size as a multiple of the emitter's diameter (bulb 0.4 m × 10 = 4 m halo; a ~1 m window pane: ≈ meters)
};

export type LookPreset = {
  lights: {
    /** floor light: unlit faces land at the target shadow L* (night ≈ 25–35) */
    hemi: { sky: string; ground: string; intensity: number };
    /** shaping light (sun / moon / window), casts shadows */
    key: DirLight & { castShadow: boolean; shadowBias: number; shadowNormalBias: number; mapSize: number };
    /** separation light: bright edge on silhouettes, no shadows */
    rim: DirLight;
    /** cool/warm counter light, no shadows */
    fill: DirLight;
    /** the warm practicals of this mood (lamp / lantern / candle / windows / lens) */
    practical: Practical;
    /** lit windows / window panes */
    window: Practical;
  };
  /** FogExp2. 50% fog at distance d  ⇔  density = 0.8326 / d */
  fog: { color: string; density: number };
  sky: {
    top: string;
    mid: string;
    bottom: string;
    cloudColor: string;
    cloudLit: string;
    clouds: number; // 0..1 cover
    stars: number; // 0..1
    rays: number; // sun rays 0..1
    horizon: number; // elevation (sin) of the mid stop
    brush: number;
    sun: { dir: V3; color: string; size: number };
    sunOn: number; // 0..1 (blends; < 0.02 = no sun)
    moon: { dir: V3; color: string; size: number };
    moonOn: number;
  };
  /** global toon-material tint (mat/materials setToonLook): RGB multipliers in shade / in full key light */
  toon: { shadowTint: V3; shadowAmt: number; hiTint: V3; hiAmt: number; rimColor: string; rimAmt: number; paint: number };
  post: PostSettings;
};

// ------------------------------------------------------------------------------------------ blending
const isHex = (v: unknown): v is string => typeof v === "string" && /^#[0-9a-f]{6}$/i.test(v);

function blendAny(a: unknown, b: unknown, u: number): unknown {
  if (typeof a === "number" && typeof b === "number") return a + (b - a) * u;
  if (isHex(a) && isHex(b)) return mix(a, b, u);
  if (Array.isArray(a) && Array.isArray(b)) return a.map((x, i) => blendAny(x, b[i], u));
  if (a && b && typeof a === "object" && typeof b === "object") {
    const o: Record<string, unknown> = {};
    const ka = a as Record<string, unknown>;
    const kb = b as Record<string, unknown>;
    for (const k of new Set([...Object.keys(ka), ...Object.keys(kb)])) {
      if (!(k in ka)) o[k] = kb[k];
      else if (!(k in kb)) o[k] = ka[k];
      else o[k] = blendAny(ka[k], kb[k], u);
    }
    return o;
  }
  return u < 0.5 ? a : b;
}

/** Deep blend of two presets: numbers lerp, #rrggbb colors mix, booleans switch at 0.5. */
export function blendLook(a: LookPreset, b: LookPreset, u: number): LookPreset {
  const k = clamp(u);
  if (k <= 0) return a;
  if (k >= 1) return b;
  return blendAny(a, b, k) as LookPreset;
}

// ------------------------------------------------------------------------------------------ helpers
export type ShotType = "wide" | "medium" | "close" | "macro";

/** Per-shot depth of field: focus on the subject at `focus` meters from the camera (max blur in px at 1080 wide). */
export function withShot(post: PostSettings, focus: number, shot: ShotType): PostSettings {
  const r = { wide: [3.5, 0.6], medium: [2.2, 1.4], close: [1.5, 2.4], macro: [1.0, 3.0] }[shot]; // mild DOF reads crisp
  return { ...post, dof: { enabled: true, focusDistance: focus, focusRange: focus * r[0], maxBlurPx: r[1] } };
}

/** Props for <SkyDome> from a look (sun/moon fade with sunOn/moonOn). */
export function skyProps(look: LookPreset, t: number) {
  const s = look.sky;
  return {
    top: s.top,
    mid: s.mid,
    bottom: s.bottom,
    cloudColor: s.cloudColor,
    cloudLit: s.cloudLit,
    t,
    clouds: s.clouds,
    stars: s.stars,
    rays: s.rays * s.sunOn,
    horizon: s.horizon,
    brush: s.brush,
    sun: s.sunOn > 0.02 ? { dir: s.sun.dir, color: mix(s.bottom, s.sun.color, s.sunOn), size: s.sun.size * (0.5 + 0.5 * s.sunOn) } : undefined,
    moon: s.moonOn > 0.02 ? { dir: s.moon.dir, color: mix(s.mid, s.moon.color, s.moonOn), size: s.moon.size } : undefined,
  };
}
```

## 10. Inkbeat Engine — Materials & Sky (`src/inkbeat/mat/`)

### `template/src/inkbeat/mat/components.tsx`
*47 lines · 1,516 bytes*

```tsx
// React components of the mat/ module.
import React from "react";
import * as THREE from "three";
import type { V3 } from "../types";
import { TexKind, toonMaterial } from "./materials";

export { SkyDome } from "./sky";
export type { SkyDomeProps } from "./sky";
export { GlowSprite, glowTexture } from "./glow";

export type ToonMeshProps = {
  p?: V3;
  r?: V3;
  s?: V3 | number;
  color: string;
  tex?: TexKind;
  texScale?: number;
  castShadow?: boolean;
  receiveShadow?: boolean;
  children: React.ReactElement; // geometry
  // extras
  mapping?: "box" | "uv";
  emissive?: string;
  emissiveIntensity?: number;
  side?: THREE.Side;
  opacity?: number;
  seed?: number;
  renderOrder?: number;
  name?: string;
};

/** A mesh with the cached soft-toon material. Textures use object-space box mapping by default, so they keep
 * real-world density on any box/cylinder/sphere without UV work (texScale 2 = denser). */
export const ToonMesh: React.FC<ToonMeshProps> = ({ p, r, s, color, tex, texScale, castShadow = true, receiveShadow = true, children, mapping, emissive, emissiveIntensity, side, opacity, seed, renderOrder, name }) => (
  <mesh
    position={p}
    rotation={r}
    scale={s as never}
    castShadow={castShadow}
    receiveShadow={receiveShadow}
    renderOrder={renderOrder}
    name={name}
    material={toonMaterial({ color, tex, texScale, mapping, emissive, emissiveIntensity, side, opacity, transparent: opacity !== undefined && opacity < 1, seed })}
  >
    {children}
  </mesh>
);
```

### `template/src/inkbeat/mat/glow.tsx`
*42 lines · 1,943 bytes*

```tsx
// GlowSprite: additive soft halo for practical lights (lamps, windows, candles, sun/moon flares).
import React, { useMemo } from "react";
import * as THREE from "three";
import type { V3 } from "../types";

let glowTex: THREE.DataTexture | null = null;
/** Radial falloff: hot core, medium halo, long faint tail; exactly 0 at the sprite edge. */
export const glowTexture = () => {
  if (glowTex) return glowTex;
  const N = 256;
  const d = new Uint8Array(N * N * 4);
  for (let y = 0; y < N; y++)
    for (let x = 0; x < N; x++) {
      const r = Math.hypot((x + 0.5) / N - 0.5, (y + 0.5) / N - 0.5) * 2; // 0 center .. 1 edge
      const core = Math.exp(-(r * r) / 0.004);
      const halo = Math.exp(-(r * r) / 0.05) * 0.55;
      const tail = Math.exp(-r / 0.22) * 0.35;
      const edge = 1 - Math.min(1, Math.max(0, (r - 0.75) / 0.25));
      const a = Math.min(1, (core * 0.6 + halo + tail) * edge * edge);
      const i = (y * N + x) * 4;
      d[i] = d[i + 1] = d[i + 2] = 255;
      d[i + 3] = Math.round(a * 255);
    }
  glowTex = new THREE.DataTexture(d, N, N, THREE.RGBAFormat);
  glowTex.minFilter = THREE.LinearMipmapLinearFilter;
  glowTex.magFilter = THREE.LinearFilter;
  glowTex.generateMipmaps = true;
  glowTex.needsUpdate = true;
  return glowTex;
};

export const GlowSprite: React.FC<{ p: V3; size: number; color: string; opacity?: number; depthTest?: boolean; renderOrder?: number }> = ({ p, size, color, opacity = 1, depthTest = true, renderOrder = 10 }) => {
  const mat = useMemo(
    () => new THREE.SpriteMaterial({ map: glowTexture(), transparent: true, blending: THREE.AdditiveBlending, depthWrite: false, toneMapped: false, fog: false }),
    [],
  );
  mat.color.set(color);
  mat.opacity = Math.min(1, Math.max(0, opacity));
  mat.depthTest = depthTest;
  if (opacity <= 0.005 || size <= 0) return null;
  return <sprite position={p} scale={[size, size, 1]} material={mat} renderOrder={renderOrder} />;
};
```

### `template/src/inkbeat/mat/materials.ts`
*302 lines · 12,365 bytes*

```typescript
// Painterly textures + soft-banded toon material.
// Modifies three.js shader chunks (MIT, (c) three.js authors); see THIRD_PARTY_NOTICES.md
import * as THREE from "three";
import { hashStr, mulberry, PAINTERS } from "./paint";

export type TexKind = "plaster" | "planks" | "wood" | "stone" | "brick" | "roofTiles" | "shingles" | "rock" | "sand" | "grass" | "fabric" | "metal" | "paper" | "none";

export const TEX_KINDS: TexKind[] = ["plaster", "planks", "wood", "stone", "brick", "roofTiles", "shingles", "rock", "sand", "grass", "fabric", "metal", "paper", "none"];

// World meters covered by one texture tile at texScale = 1 (box/triplanar mapping).
// planks: 8 boards of 0.22 m; stone: 6 courses of 0.37 m; brick: 16 courses of 7 cm; roof: 8 rows of 0.25 m.
export const TILE_METERS: Record<TexKind, number> = {
  plaster: 3,
  planks: 1.8,
  wood: 1.4,
  stone: 2.2,
  brick: 1.15,
  roofTiles: 2,
  shingles: 2,
  rock: 5,
  sand: 3,
  grass: 1.6,
  fabric: 0.4,
  metal: 1.5,
  paper: 0.5,
  none: 1,
};

const TEX_SIZE: Partial<Record<TexKind, number>> = { fabric: 512, paper: 512 };

// ---------------------------------------------------------------- textures
const baseCache = new Map<string, THREE.Texture>();
const texCache = new Map<string, THREE.Texture>();

const finish = (tex: THREE.Texture) => {
  tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
  tex.colorSpace = THREE.SRGBColorSpace;
  tex.generateMipmaps = true;
  tex.minFilter = THREE.LinearMipmapLinearFilter;
  tex.magFilter = THREE.LinearFilter;
  tex.anisotropy = 8;
  tex.needsUpdate = true;
  return tex;
};

const paintBase = (kind: TexKind, color: string | undefined, seed: number) => {
  const key = `${kind}|${color ?? ""}|${seed}`;
  const hit = baseCache.get(key);
  if (hit) return hit;
  const S = kind === "none" ? 4 : TEX_SIZE[kind] ?? 1024;
  const cv = document.createElement("canvas");
  cv.width = cv.height = S;
  const g = cv.getContext("2d")!;
  if (kind === "none") {
    g.fillStyle = "#ffffff";
    g.fillRect(0, 0, S, S);
  } else {
    PAINTERS[kind](g, S, mulberry(hashStr(kind) ^ (seed * 7919 + 13)));
  }
  if (color) {
    g.globalCompositeOperation = "multiply";
    g.fillStyle = color;
    g.fillRect(0, 0, S, S);
    g.globalCompositeOperation = "source-over";
  }
  const tex = finish(new THREE.CanvasTexture(cv));
  tex.name = `toon:${kind}`;
  baseCache.set(key, tex);
  return tex;
};

/**
 * Painted, tileable, deterministic texture. Without `color` it is a neutral near-white detail map
 * (multiply it by a material color); with `color` the color is baked in. `scale` sets texture.repeat.
 * Cached: the same arguments always return the same Texture object.
 */
export function texture(kind: TexKind, opts: { color?: string; scale?: number; seed?: number } = {}): THREE.Texture {
  const seed = opts.seed ?? 0;
  const scale = opts.scale ?? 1;
  const key = `${kind}|${opts.color ?? ""}|${seed}|${scale}`;
  const hit = texCache.get(key);
  if (hit) return hit;
  const base = paintBase(kind, opts.color, seed);
  let tex = base;
  if (scale !== 1) {
    tex = base.clone(); // shares the image source (uploaded once)
    tex.repeat.set(scale, scale);
    tex.needsUpdate = true;
  }
  texCache.set(key, tex);
  return tex;
}

// ---------------------------------------------------------------- toon look (global, live-tweakable)
/** Shared uniforms for every toonMaterial. Change `.value` at render time (e.g. per act) and all materials follow. */
export const toonLook = {
  uShadowTint: { value: new THREE.Color(1.03, 0.86, 1.09) }, // multiplier in shade: magenta-violet
  uShadowAmt: { value: 0.75 },
  uHiTint: { value: new THREE.Color(1.08, 1.0, 0.86) }, // multiplier in full key light: warm cream
  uHiAmt: { value: 0.7 },
  uRimColor: { value: new THREE.Color("#ffd9b0") },
  uRimAmt: { value: 0.22 },
  uPaint: { value: 0.07 }, // painterly low-frequency color drift (±7%)
};

/** shadowTint / hiTint are RGB multipliers (≈1 ± 0.2), rimColor is a color. Call during render (deterministic). */
export const setToonLook = (o: { shadowTint?: [number, number, number]; shadowAmt?: number; hiTint?: [number, number, number]; hiAmt?: number; rimColor?: string; rimAmt?: number; paint?: number }) => {
  if (o.paint !== undefined) toonLook.uPaint.value = o.paint;
  if (o.shadowTint) toonLook.uShadowTint.value.setRGB(...o.shadowTint);
  if (o.shadowAmt !== undefined) toonLook.uShadowAmt.value = o.shadowAmt;
  if (o.hiTint) toonLook.uHiTint.value.setRGB(...o.hiTint);
  if (o.hiAmt !== undefined) toonLook.uHiAmt.value = o.hiAmt;
  if (o.rimColor) toonLook.uRimColor.value.set(o.rimColor);
  if (o.rimAmt !== undefined) toonLook.uRimAmt.value = o.rimAmt;
};

// soft 3-tone ramp (RGB): magenta-violet core shadow → cool mid → warm lit, smooth transitions
let rampTex: THREE.DataTexture | null = null;
export const toonRamp = () => {
  if (rampTex) return rampTex;
  const N = 256;
  const d = new Uint8Array(N * 4);
  const ss = (a: number, b: number, x: number) => {
    const u = Math.min(1, Math.max(0, (x - a) / (b - a)));
    return u * u * (3 - 2 * u);
  };
  const shadow = [0.13, 0.08, 0.17];
  const mid = [0.6, 0.52, 0.62];
  const lit = [1.0, 0.97, 0.92];
  for (let i = 0; i < N; i++) {
    const x = i / (N - 1); // = dotNL*0.5+0.5
    const k1 = ss(0.47, 0.55, x); // terminator (dotNL -0.06 .. 0.1)
    const k2 = ss(0.56, 0.7, x); // mid → lit (dotNL 0.12 .. 0.4)
    const lift = 0.74 + 0.26 * ss(0.58, 1, x); // soft gradation inside the lit band (keeps faces apart)
    for (let c = 0; c < 3; c++) {
      const v = (shadow[c] * (1 - k1) + mid[c] * k1) * (1 - k2) + lit[c] * lift * k2;
      d[i * 4 + c] = Math.round(Math.min(1, v) * 255);
    }
    d[i * 4 + 3] = 255;
  }
  rampTex = new THREE.DataTexture(d, N, 1, THREE.RGBAFormat);
  rampTex.minFilter = THREE.LinearFilter;
  rampTex.magFilter = THREE.LinearFilter;
  rampTex.colorSpace = THREE.NoColorSpace;
  rampTex.needsUpdate = true;
  return rampTex;
};

// ---------------------------------------------------------------- shader patch
const VERT_PARS = /* glsl */ `
varying vec3 vTriP;
varying vec3 vTriN;
`;
const VERT_MAIN = /* glsl */ `
  vTriP = position * vec3(length(modelMatrix[0].xyz), length(modelMatrix[1].xyz), length(modelMatrix[2].xyz));
  vTriN = normal;
`;

const FRAG_PARS = /* glsl */ `
uniform vec3 uShadowTint;
uniform float uShadowAmt;
uniform vec3 uHiTint;
uniform float uHiAmt;
uniform vec3 uRimColor;
uniform float uRimAmt;
uniform float uPaint;
uniform float uTriScale;
varying vec3 vTriP;
varying vec3 vTriN;
// Hash without Sine (c) 2014 David Hoskins, MIT; see THIRD_PARTY_NOTICES.md
float tn_h(vec3 p){ p = fract(p * 0.1031); p += dot(p, p.zyx + 31.32); return fract((p.x + p.y) * p.z); }
float tn_n(vec3 p){
  vec3 i = floor(p); vec3 f = fract(p); f = f*f*(3.0-2.0*f);
  return mix(mix(mix(tn_h(i), tn_h(i+vec3(1,0,0)), f.x), mix(tn_h(i+vec3(0,1,0)), tn_h(i+vec3(1,1,0)), f.x), f.y),
             mix(mix(tn_h(i+vec3(0,0,1)), tn_h(i+vec3(1,0,1)), f.x), mix(tn_h(i+vec3(0,1,1)), tn_h(i+vec3(1,1,1)), f.x), f.y), f.z);
}
`;

const FRAG_MAP = /* glsl */ `
#ifdef USE_MAP
  #ifdef TOON_TRI
    vec3 tw = pow(abs(normalize(vTriN)), vec3(6.0));
    tw /= (tw.x + tw.y + tw.z + 1e-5);
    vec3 tp = vTriP * uTriScale;
    vec4 sampledDiffuseColor = texture2D(map, vec2(tp.z, tp.y)) * tw.x + texture2D(map, vec2(tp.x, tp.z)) * tw.y + texture2D(map, vec2(tp.x, tp.y)) * tw.z;
  #else
    vec4 sampledDiffuseColor = texture2D(map, vMapUv);
  #endif
  diffuseColor *= sampledDiffuseColor;
#endif
  // painterly color drift over the surface (object space, so it sticks to moving objects)
  {
    float pn = tn_n(vTriP * 1.3) * 0.6 + tn_n(vTriP * 0.35 + 11.0) * 0.4 - 0.5;
    diffuseColor.rgb *= 1.0 + pn * uPaint * 2.0;
    diffuseColor.rgb *= vec3(1.0 + pn * uPaint * 0.6, 1.0, 1.0 - pn * uPaint * 0.8);
  }
`;

// gradient irradiance → RGB ramp (tinted terminator)
const GRAD = /* glsl */ `
#ifdef USE_GRADIENTMAP
	uniform sampler2D gradientMap;
#endif
vec3 getGradientIrradiance( vec3 normal, vec3 lightDirection ) {
	float dotNL = dot( normal, lightDirection );
	vec2 coord = vec2( dotNL * 0.5 + 0.5, 0.5 );
	#ifdef USE_GRADIENTMAP
		return texture2D( gradientMap, coord ).rgb;
	#else
		return vec3( smoothstep( 0.4, 0.6, coord.x ) );
	#endif
}
`;

const FRAG_OUT = /* glsl */ `
  vec3 outgoingLight = reflectedLight.directDiffuse + reflectedLight.indirectDiffuse;
  {
    float dL = dot(reflectedLight.directDiffuse, vec3(0.2126, 0.7152, 0.0722));
    float iL = dot(reflectedLight.indirectDiffuse, vec3(0.2126, 0.7152, 0.0722));
    float litK = dL / (dL + iL * 0.8 + 1e-5);          // 0 in shade / ambient-only, 1 in full key
    float shadeK = (1.0 - smoothstep(0.15, 0.7, litK)) * uShadowAmt;
    // warm highlights only where the key light itself is warm (a blue moon key keeps cool highlights)
    vec3 keyCol = reflectedLight.directDiffuse / max(diffuseColor.rgb, vec3(0.03));
    float warmth = clamp((keyCol.r - keyCol.b) / (dot(keyCol, vec3(0.333)) + 1e-4) * 2.5, 0.0, 1.0);
    float hiK = smoothstep(0.55, 0.9, litK) * uHiAmt * warmth;
    outgoingLight *= mix(vec3(1.0), uShadowTint, shadeK);
    outgoingLight *= mix(vec3(1.0), uHiTint, hiK);
    // soft rim on vertical-ish surfaces (keeps round forms from going flat)
    vec3 wN = inverseTransformDirection(normal, viewMatrix);
    float fres = pow(1.0 - clamp(dot(normal, normalize(vViewPosition)), 0.0, 1.0), 3.0);
    float rim = fres * (1.0 - abs(wN.y) * 0.85) * uRimAmt;
    outgoingLight += uRimColor * diffuseColor.rgb * rim * (0.35 + 0.65 * iL / (iL + 0.15));
  }
  outgoingLight += totalEmissiveRadiance;
`;

const patch = (mat: THREE.MeshToonMaterial) => {
  mat.onBeforeCompile = (shader) => {
    Object.assign(shader.uniforms, toonLook);
    shader.uniforms.uTriScale = mat.userData.triScale;
    shader.vertexShader = shader.vertexShader
      .replace("#include <common>", "#include <common>\n" + VERT_PARS)
      .replace("#include <begin_vertex>", "#include <begin_vertex>\n" + VERT_MAIN);
    shader.fragmentShader = shader.fragmentShader
      .replace("#include <common>", "#include <common>\n" + FRAG_PARS)
      .replace("#include <map_fragment>", FRAG_MAP)
      .replace("#include <gradientmap_pars_fragment>", GRAD)
      .replace("vec3 outgoingLight = reflectedLight.directDiffuse + reflectedLight.indirectDiffuse + totalEmissiveRadiance;", FRAG_OUT);
  };
  // all patched materials share the same code; variants differ only by defines (part of the program key)
  mat.customProgramCacheKey = () => "toon-mat";
};

export type ToonOpts = {
  color: string;
  tex?: TexKind;
  texScale?: number; // box mapping: multiplier of the default density (2 = twice as many boards); uv mapping: repeat
  emissive?: string;
  emissiveIntensity?: number;
  side?: THREE.Side;
  transparent?: boolean;
  opacity?: number;
  mapping?: "box" | "uv"; // default "box": object-space triplanar, independent of the geometry's UVs
  seed?: number;
  vertexColors?: boolean;
  depthWrite?: boolean;
};

const matCache = new Map<string, THREE.MeshToonMaterial>();

/** Cached soft-banded toon material (MeshToonMaterial + RGB ramp, tinted shadows, warm highlights, rim). */
export function toonMaterial(o: ToonOpts): THREE.Material {
  const key = JSON.stringify([o.color, o.tex, o.texScale, o.emissive, o.emissiveIntensity, o.side, o.transparent, o.opacity, o.mapping, o.seed, o.vertexColors, o.depthWrite]);
  const hit = matCache.get(key);
  if (hit) return hit;
  const tex = o.tex && o.tex !== "none" ? o.tex : undefined;
  const mapping = o.mapping ?? "box";
  const mat = new THREE.MeshToonMaterial({
    color: o.color,
    gradientMap: toonRamp(),
    emissive: o.emissive ?? "#000000",
    emissiveIntensity: o.emissiveIntensity ?? (o.emissive ? 1 : 0),
    side: o.side ?? THREE.FrontSide,
    transparent: o.transparent ?? false,
    opacity: o.opacity ?? 1,
    vertexColors: o.vertexColors ?? false,
    depthWrite: o.depthWrite ?? true,
  });
  mat.userData.triScale = { value: 1 };
  if (tex) {
    if (mapping === "box") {
      mat.map = texture(tex, { seed: o.seed });
      mat.defines = { TOON_TRI: "" };
      mat.userData.triScale.value = (o.texScale ?? 1) / TILE_METERS[tex];
    } else {
      mat.map = texture(tex, { seed: o.seed, scale: o.texScale ?? 1 });
    }
  }
  patch(mat);
  matCache.set(key, mat);
  return mat;
}
```

### `template/src/inkbeat/mat/paint.ts`
*639 lines · 22,161 bytes*

```typescript
// Deterministic hand-painted tileable textures, drawn with Canvas 2D.
// Every painter draws a NEUTRAL (near-white, mean ≈ 0.9) detail texture: plank seams, mortar, tile
// shadows, brush mottling, with slight warm/cool hue drift. Materials multiply it by their color,
// so one texture serves every color. All painters are seeded and never use Math.random.

export type Rng = () => number;
// Mulberry32 by Tommy Ettinger, CC0; see THIRD_PARTY_NOTICES.md
export const mulberry = (seed: number): Rng => {
  let a = (seed >>> 0) || 1;
  return () => {
    a = (a + 0x6d2b79f5) | 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
};
export const hashStr = (s: string) => {
  let h = 2166136261;
  for (let i = 0; i < s.length; i++) h = Math.imul(h ^ s.charCodeAt(i), 16777619);
  return h >>> 0;
};

type C2 = CanvasRenderingContext2D;
const rgb = (r: number, g: number, b: number, a = 1) =>
  `rgba(${Math.round(Math.min(1, Math.max(0, r)) * 255)},${Math.round(Math.min(1, Math.max(0, g)) * 255)},${Math.round(Math.min(1, Math.max(0, b)) * 255)},${a})`;
// neutral tone with a little hue drift: h<0 cool (blue-violet), h>0 warm (cream)
const tone = (v: number, h = 0, a = 1) => rgb(v * (1 + 0.035 * h), v * (1 + 0.005 * h), v * (1 - 0.05 * h), a);

// draw at the 9 wrapped offsets so anything crossing an edge tiles seamlessly
const wrap = (S: number, fn: (dx: number, dy: number) => void) => {
  for (const dx of [-S, 0, S]) for (const dy of [-S, 0, S]) fn(dx, dy);
};

const wrapX = (S: number, fn: (dx: number) => void) => {
  for (const dx of [-S, 0, S]) fn(dx);
};

// soft round blob (a brush dab without blur filters, so it wraps cleanly)
const blob = (g: C2, S: number, x: number, y: number, rx: number, ry: number, col: string, colEdge: string) => {
  wrap(S, (dx, dy) => {
    const cx = x + dx;
    const cy = y + dy;
    if (cx + rx < 0 || cx - rx > S || cy + ry < 0 || cy - ry > S) return;
    g.save();
    g.translate(cx, cy);
    g.scale(1, ry / rx);
    const gr = g.createRadialGradient(0, 0, 0, 0, 0, rx);
    gr.addColorStop(0, col);
    gr.addColorStop(1, colEdge);
    g.fillStyle = gr;
    g.beginPath();
    g.arc(0, 0, rx, 0, Math.PI * 2);
    g.fill();
    g.restore();
  });
};

// low-alpha mottling: big soft light and dark dabs (the "painted" feel)
const mottle = (g: C2, S: number, r: Rng, n: number, rMin: number, rMax: number, amp: number) => {
  for (let i = 0; i < n; i++) {
    const light = r() < 0.5;
    const rad = rMin + r() * (rMax - rMin);
    const a = amp * (0.4 + 0.6 * r());
    const c = light ? tone(1, 1, a) : tone(0.55, -1, a);
    const c0 = light ? tone(1, 1, 0) : tone(0.55, -1, 0);
    blob(g, S, r() * S, r() * S, rad, rad * (0.5 + r() * 0.6), c, c0);
  }
};

// short translucent brush strokes
const strokes = (g: C2, S: number, r: Rng, n: number, len: number, width: number, amp: number, angle?: number) => {
  g.lineCap = "round";
  for (let i = 0; i < n; i++) {
    const x = r() * S;
    const y = r() * S;
    const a = angle ?? r() * Math.PI;
    const l = len * (0.5 + r());
    const light = r() < 0.5;
    g.strokeStyle = light ? tone(1, 0.6, amp * r()) : tone(0.6, -0.6, amp * r());
    g.lineWidth = width * (0.5 + r());
    const bend = (r() - 0.5) * l * 0.3;
    wrap(S, (dx, dy) => {
      const x0 = x + dx - (Math.cos(a) * l) / 2;
      const y0 = y + dy - (Math.sin(a) * l) / 2;
      const x1 = x + dx + (Math.cos(a) * l) / 2;
      const y1 = y + dy + (Math.sin(a) * l) / 2;
      if (Math.max(x0, x1) < -width || Math.min(x0, x1) > S + width || Math.max(y0, y1) < -width || Math.min(y0, y1) > S + width) return;
      g.beginPath();
      g.moveTo(x0, y0);
      g.quadraticCurveTo(x + dx - Math.sin(a) * bend, y + dy + Math.cos(a) * bend, x1, y1);
      g.stroke();
    });
  }
};

const speckle = (g: C2, S: number, r: Rng, n: number, size: number, amp: number) => {
  for (let i = 0; i < n; i++) {
    const light = r() < 0.5;
    g.fillStyle = light ? tone(1, 1, amp * r()) : tone(0.45, -1, amp * r());
    const s = size * (0.4 + r());
    g.beginPath();
    g.arc(r() * S, r() * S, s, 0, Math.PI * 2);
    g.fill();
  }
};

// wavy line across the whole tile (periodic in x so it tiles)
const wavyRow = (S: number, y: number, r: Rng, amp: number) => {
  const k1 = 1 + Math.floor(r() * 3);
  const k2 = 3 + Math.floor(r() * 4);
  const p1 = r() * 6.28;
  const p2 = r() * 6.28;
  const a2 = amp * 0.35;
  return (x: number) => y + amp * Math.sin((x / S) * Math.PI * 2 * k1 + p1) + a2 * Math.sin((x / S) * Math.PI * 2 * k2 + p2);
};

const fillBase = (g: C2, S: number, v: number, h = 0) => {
  g.fillStyle = tone(v, h);
  g.fillRect(0, 0, S, S);
};

const INK_LINE = (a: number) => rgb(0.3, 0.22, 0.27, a);

// ---------------------------------------------------------------- painters
export type Painter = (g: C2, S: number, r: Rng) => void;

const plaster: Painter = (g, S, r) => {
  fillBase(g, S, 0.9, 0.3);
  mottle(g, S, r, 80, S * 0.08, S * 0.3, 0.2);
  strokes(g, S, r, 320, S * 0.1, S * 0.035, 0.13);
  mottle(g, S, r, 140, S * 0.02, S * 0.06, 0.12);
  speckle(g, S, r, 900, 1.2, 0.18);
  // a few hairline cracks
  g.lineWidth = 1.2;
  for (let i = 0; i < 4; i++) {
    let x = r() * S;
    let y = r() * S;
    g.strokeStyle = INK_LINE(0.22);
    g.beginPath();
    g.moveTo(x, y);
    for (let j = 0; j < 7; j++) {
      x += (r() - 0.3) * 22;
      y += (r() - 0.5) * 18 + 6;
      g.lineTo(x, y);
    }
    g.stroke();
  }
};

const grainLines = (g: C2, S: number, r: Rng, x0: number, x1: number, y0: number, y1: number, n: number, amp: number) => {
  g.save();
  g.beginPath();
  g.rect(x0, y0, x1 - x0, y1 - y0);
  g.clip();
  g.lineCap = "round";
  for (let i = 0; i < n; i++) {
    const y = y0 + r() * (y1 - y0);
    const w = (y1 - y0) * 0.12 * r();
    const f = ((1 + Math.floor(r() * 4)) * Math.PI * 2) / S;
    const ph = r() * 6.28;
    g.strokeStyle = r() < 0.75 ? tone(0.55, 1, amp * (0.4 + r() * 0.6)) : tone(1, 1, amp * 0.8);
    g.lineWidth = 0.8 + r() * 1.8;
    g.beginPath();
    for (let x = x0 - 4; x <= x1 + 4; x += 8) {
      const yy = y + Math.sin(x * f + ph) * w;
      if (x === x0 - 4) g.moveTo(x, yy);
      else g.lineTo(x, yy);
    }
    g.stroke();
  }
  g.restore();
};

const planks: Painter = (g, S, r) => {
  const rows = 8;
  const H = S / rows;
  fillBase(g, S, 0.9);
  for (let i = 0; i < rows; i++) {
    const y0 = i * H;
    // butt joints: 1-2 per row, staggered
    const nj = 1 + (r() < 0.6 ? 1 : 0);
    const joints: number[] = [];
    const off = r() * S;
    for (let j = 0; j < nj; j++) joints.push((off + (j * S) / nj + (r() - 0.5) * S * 0.2) % S);
    joints.sort((a, b) => a - b);
    // segments between joints (wrapping)
    for (let j = 0; j < joints.length; j++) {
      const a = joints[j];
      let b = joints[(j + 1) % joints.length];
      if (b <= a) b += S;
      const v = 0.85 + r() * 0.11;
      const h = (r() * 2 - 1) * 0.6;
      for (const dx of [-S, 0]) {
        const x0 = a + dx;
        const x1 = b + dx;
        if (x1 < 0 || x0 > S) continue;
        g.fillStyle = tone(v, h);
        g.fillRect(x0, y0, x1 - x0, H);
        // lap shading: darker just under the board above, a lit bevel at the lower edge
        const gr = g.createLinearGradient(0, y0, 0, y0 + H);
        gr.addColorStop(0, tone(0.45, -1, 0.26));
        gr.addColorStop(0.3, tone(0.45, -1, 0));
        gr.addColorStop(0.82, tone(1, 1, 0));
        gr.addColorStop(1, tone(1, 1, 0.18));
        g.fillStyle = gr;
        g.fillRect(x0, y0, x1 - x0, H);
      }
      const seed = Math.floor(r() * 1e9);
      for (const dx of [-S, 0, S]) grainLines(g, S, mulberry(seed), a + dx, b + dx, y0 + 3, y0 + H - 3, 7, 0.22);
    }
    // seam (dark line + highlight under it)
    g.fillStyle = INK_LINE(0.8);
    g.fillRect(0, y0, S, 3);
    g.fillStyle = tone(1, 1, 0.3);
    g.fillRect(0, y0 + H - 2, S, 2);
    // joints with nail dots
    for (const jx of joints) {
      wrapX(S, (dx) => {
        const x = jx + dx;
        if (x < -10 || x > S + 10) return;
        g.fillStyle = INK_LINE(0.7);
        g.fillRect(x - 1.5, y0, 3, H);
        g.fillStyle = tone(1, 1, 0.22);
        g.fillRect(x + 1.5, y0, 1.5, H);
        g.fillStyle = INK_LINE(0.45);
        for (const s of [-1, 1]) {
          g.beginPath();
          g.arc(x + s * 8, y0 + H * 0.55, 2.1, 0, Math.PI * 2);
          g.fill();
        }
      });
    }
  }
  mottle(g, S, r, 50, S * 0.05, S * 0.2, 0.06);
  speckle(g, S, r, 500, 1.1, 0.12);
};

const wood: Painter = (g, S, r) => {
  fillBase(g, S, 0.88, 0.5);
  // broad tonal streaks
  for (let i = 0; i < 18; i++) {
    const y = r() * S;
    const h = S * (0.02 + r() * 0.08);
    const light = r() < 0.5;
    wrapX(S, (dy) => {
      const gr = g.createLinearGradient(0, y + dy - h, 0, y + dy + h);
      const c = light ? tone(1, 1, 0.12) : tone(0.6, 0.5, 0.12);
      gr.addColorStop(0, light ? tone(1, 1, 0) : tone(0.6, 0.5, 0));
      gr.addColorStop(0.5, c);
      gr.addColorStop(1, light ? tone(1, 1, 0) : tone(0.6, 0.5, 0));
      g.fillStyle = gr;
      g.fillRect(0, y + dy - h, S, 2 * h);
    });
  }
  const gs = Math.floor(r() * 1e9);
  for (const dy of [-S, 0, S]) grainLines(g, S, mulberry(gs), 0, S, dy, S + dy, 60, 0.28);
  // knots
  for (let i = 0; i < 3; i++) {
    const x = r() * S;
    const y = r() * S;
    const rad = 10 + r() * 14;
    wrap(S, (dx, dy) => {
      for (let k = 3; k >= 1; k--) {
        g.strokeStyle = INK_LINE(0.18 + 0.1 * (3 - k));
        g.lineWidth = 2;
        g.beginPath();
        g.ellipse(x + dx, y + dy, rad * k * 0.9, rad * k * 0.35, 0, 0, Math.PI * 2);
        g.stroke();
      }
      g.fillStyle = INK_LINE(0.35);
      g.beginPath();
      g.ellipse(x + dx, y + dy, rad * 0.5, rad * 0.22, 0, 0, Math.PI * 2);
      g.fill();
    });
  }
  speckle(g, S, r, 300, 1, 0.1);
};

// block courses (stone/brick): returns nothing, paints blocks with bevel light/dark and mortar
const blocks = (g: C2, S: number, r: Rng, courses: number, wMin: number, wMax: number, mortar: number, bevel: number, vMin: number, vMax: number, running: boolean, irregular: number) => {
  const H = S / courses;
  // mortar
  fillBase(g, S, 0.42, -1);
  for (let i = 0; i < courses; i++) {
    const y0 = i * H;
    // widths that sum exactly to S (so the row tiles)
    const ws: number[] = [];
    let sum = 0;
    while (sum < S - wMin) {
      const w = running ? (wMin + wMax) / 2 : wMin + r() * (wMax - wMin);
      ws.push(w);
      sum += w;
    }
    const k = S / sum;
    let x = running ? (i % 2 ? -ws[0] * k * 0.5 : 0) : -r() * ws[0] * k;
    for (const w0 of ws) {
      const w = w0 * k;
      const v = vMin + r() * (vMax - vMin);
      const h = r() * 2 - 1;
      const jit = () => (r() - 0.5) * irregular;
      const pts: [number, number][] = [
        [x + mortar / 2 + jit(), y0 + mortar / 2 + jit()],
        [x + w - mortar / 2 + jit(), y0 + mortar / 2 + jit()],
        [x + w - mortar / 2 + jit(), y0 + H - mortar / 2 + jit()],
        [x + mortar / 2 + jit(), y0 + H - mortar / 2 + jit()],
      ];
      const rad = Math.min(6, mortar);
      wrapX(S, (dx) => {
        if (x + w + dx < 0 || x + dx > S) return;
        const P = pts.map(([px, py]) => [px + dx, py] as [number, number]);
        const path = () => {
          g.beginPath();
          // rounded quad
          for (let q = 0; q < 4; q++) {
            const a = P[q];
            const b = P[(q + 1) % 4];
            const mx = (a[0] + b[0]) / 2;
            const my = (a[1] + b[1]) / 2;
            if (q === 0) g.moveTo(mx, my);
            g.arcTo(b[0], b[1], (b[0] + P[(q + 2) % 4][0]) / 2, (b[1] + P[(q + 2) % 4][1]) / 2, rad);
          }
          g.closePath();
        };
        path();
        g.fillStyle = tone(v, h);
        g.fill();
        g.save();
        path();
        g.clip();
        // bevel: light top-left, dark bottom-right
        const gr = g.createLinearGradient(0, P[0][1], 0, P[3][1]);
        gr.addColorStop(0, tone(1, 1, bevel));
        gr.addColorStop(0.25, tone(1, 1, 0));
        gr.addColorStop(0.7, tone(0.4, -1, 0));
        gr.addColorStop(1, tone(0.4, -1, bevel * 1.2));
        g.fillStyle = gr;
        g.fillRect(P[0][0] - 4, P[0][1] - 4, w + 8, H + 8);
        // per-block painterly dabs
        for (let d = 0; d < 4; d++) {
          const bx = P[0][0] + r() * w;
          const by = P[0][1] + r() * H;
          const br = Math.min(w, H) * (0.2 + r() * 0.4);
          const light = r() < 0.5;
          const gr2 = g.createRadialGradient(bx, by, 0, bx, by, br);
          gr2.addColorStop(0, light ? tone(1, 1, 0.12) : tone(0.5, -1, 0.12));
          gr2.addColorStop(1, light ? tone(1, 1, 0) : tone(0.5, -1, 0));
          g.fillStyle = gr2;
          g.fillRect(bx - br, by - br, 2 * br, 2 * br);
        }
        g.restore();
        // inked edge
        path();
        g.strokeStyle = INK_LINE(0.55);
        g.lineWidth = 1.6;
        g.stroke();
      });
      x += w;
    }
  }
};

const stone: Painter = (g, S, r) => {
  blocks(g, S, r, 6, S * 0.18, S * 0.34, 7, 0.22, 0.74, 0.95, false, 5);
  mottle(g, S, r, 40, S * 0.05, S * 0.15, 0.05);
  speckle(g, S, r, 700, 1.2, 0.15);
  // chips
  g.strokeStyle = INK_LINE(0.3);
  g.lineWidth = 1.2;
  for (let i = 0; i < 10; i++) {
    const x = r() * S;
    const y = r() * S;
    g.beginPath();
    g.moveTo(x, y);
    g.lineTo(x + (r() - 0.5) * 20, y + r() * 14);
    g.lineTo(x + (r() - 0.5) * 30, y + r() * 26);
    g.stroke();
  }
};

const brick: Painter = (g, S, r) => {
  blocks(g, S, r, 16, S / 4.2, S / 4.2, 5, 0.2, 0.72, 0.97, true, 1.5);
  mottle(g, S, r, 40, S * 0.04, S * 0.14, 0.06);
  speckle(g, S, r, 900, 1, 0.16);
};

// overlapping rows (roof tiles / shingles): rows painted bottom-up so each row overlaps the one below
const rowsOverlap = (g: C2, S: number, r: Rng, rows: number, wMin: number, wMax: number, rounded: boolean) => {
  const H = S / rows;
  fillBase(g, S, 0.35, -1);
  for (let i = rows; i >= -1; i--) {
    const y0 = i * H; // top of the visible part of this row
    const ws: number[] = [];
    let sum = 0;
    while (sum < S - wMin) {
      const w = wMin + r() * (wMax - wMin);
      ws.push(w);
      sum += w;
    }
    const k = S / sum;
    let x = -r() * ws[0] * k;
    for (const w0 of ws) {
      const w = w0 * k;
      const v = 0.78 + r() * 0.2;
      const h = r() * 2 - 1;
      const bot = y0 + H + (rounded ? 0 : (r() - 0.5) * 5);
      for (const dx of [-S, 0, S]) {
        const x0 = x + dx + 1.5;
        const x1 = x + dx + w - 1.5;
        if (x1 < 0 || x0 > S) continue;
        g.beginPath();
        g.moveTo(x0, y0 - H * 0.6);
        g.lineTo(x1, y0 - H * 0.6);
        if (rounded) {
          g.lineTo(x1, bot - w * 0.25);
          g.quadraticCurveTo((x0 + x1) / 2, bot + w * 0.22, x0, bot - w * 0.25);
        } else {
          g.lineTo(x1, bot);
          g.lineTo(x0, bot + (r() - 0.5) * 3);
        }
        g.closePath();
        const gr = g.createLinearGradient(0, y0, 0, bot);
        gr.addColorStop(0, tone(v * 0.62, h)); // shadowed under the row above
        gr.addColorStop(0.35, tone(v * 0.95, h));
        gr.addColorStop(0.85, tone(v, h));
        gr.addColorStop(1, tone(v * 1.03, h));
        g.fillStyle = gr;
        g.fill();
        // barrel highlight for clay tiles
        if (rounded) {
          const gx = g.createLinearGradient(x0, 0, x1, 0);
          gx.addColorStop(0, tone(0.5, -1, 0.22));
          gx.addColorStop(0.35, tone(1, 1, 0.16));
          gx.addColorStop(0.55, tone(1, 1, 0));
          gx.addColorStop(1, tone(0.5, -1, 0.25));
          g.fillStyle = gx;
          g.fill();
        }
        g.strokeStyle = INK_LINE(0.6);
        g.lineWidth = 1.8;
        g.stroke();
      }
      x += w;
    }
    // cast shadow of this row on the row below (drawn after, on the next row's top)
  }
  // soft shadow bands under each row edge
  for (let i = 0; i <= rows; i++) {
    const y = i * H + (rounded ? H * 0.05 : 0);
    const gr = g.createLinearGradient(0, y, 0, y + H * 0.35);
    gr.addColorStop(0, tone(0.3, -1, 0.35));
    gr.addColorStop(1, tone(0.3, -1, 0));
    g.fillStyle = gr;
    g.fillRect(0, y, S, H * 0.35);
  }
};

const roofTiles: Painter = (g, S, r) => {
  rowsOverlap(g, S, r, 8, S / 9, S / 7, true);
  mottle(g, S, r, 40, S * 0.05, S * 0.15, 0.06);
  speckle(g, S, r, 500, 1.1, 0.14);
};

const shingles: Painter = (g, S, r) => {
  rowsOverlap(g, S, r, 10, S / 14, S / 7, false);
  mottle(g, S, r, 40, S * 0.05, S * 0.15, 0.07);
  strokes(g, S, r, 200, S * 0.04, 1.5, 0.12, Math.PI / 2);
};

const rock: Painter = (g, S, r) => {
  fillBase(g, S, 0.86);
  const bands = 7;
  const lines: ((x: number) => number)[] = [];
  for (let i = 0; i < bands; i++) lines.push(wavyRow(S, (i / bands) * S + (r() - 0.5) * S * 0.05, r, S * 0.015 + r() * S * 0.02));
  for (let i = 0; i < bands; i++) {
    const top = lines[i];
    const bot = i + 1 < bands ? lines[i + 1] : (x: number) => lines[0](x) + S;
    const v = 0.72 + r() * 0.25;
    const h = r() * 2 - 1;
    for (const dy of [-S, 0]) {
      g.beginPath();
      for (let x = 0; x <= S; x += 8) g.lineTo(x, top(x) + dy);
      for (let x = S; x >= 0; x -= 8) g.lineTo(x, bot(x) + dy);
      g.closePath();
      g.fillStyle = tone(v, h);
      g.fill();
      // shading inside the band: lit top ledge, darker underside
      g.save();
      g.clip();
      const yt = top(S / 2) + dy;
      const yb = bot(S / 2) + dy;
      const gr = g.createLinearGradient(0, yt - S * 0.02, 0, yb + S * 0.02);
      gr.addColorStop(0, tone(1, 1, 0.3));
      gr.addColorStop(0.18, tone(1, 1, 0));
      gr.addColorStop(0.7, tone(0.4, -1, 0));
      gr.addColorStop(1, tone(0.35, -1, 0.35));
      g.fillStyle = gr;
      g.fillRect(0, Math.min(yt, yb) - S * 0.05, S, Math.abs(yb - yt) + S * 0.1);
      g.restore();
    }
  }
  // inked strata lines
  for (const l of lines) {
    for (const dy of [-S, 0, S]) {
      g.strokeStyle = INK_LINE(0.55);
      g.lineWidth = 2.2;
      g.beginPath();
      for (let x = 0; x <= S; x += 6) g.lineTo(x, l(x) + dy);
      g.stroke();
    }
  }
  // vertical cracks
  for (let i = 0; i < 16; i++) {
    let x = r() * S;
    let y = r() * S;
    const n = 3 + Math.floor(r() * 4);
    const pts: [number, number][] = [[x, y]];
    for (let j = 0; j < n; j++) {
      x += (r() - 0.5) * 18;
      y += 10 + r() * 16;
      pts.push([x, y]);
    }
    wrap(S, (dx, dy) => {
      g.strokeStyle = INK_LINE(0.45);
      g.lineWidth = 1.6;
      g.beginPath();
      pts.forEach(([px, py], k) => (k ? g.lineTo(px + dx, py + dy) : g.moveTo(px + dx, py + dy)));
      g.stroke();
      g.strokeStyle = tone(1, 1, 0.25);
      g.lineWidth = 1.2;
      g.beginPath();
      pts.forEach(([px, py], k) => (k ? g.lineTo(px + dx + 2, py + dy) : g.moveTo(px + dx + 2, py + dy)));
      g.stroke();
    });
  }
  mottle(g, S, r, 60, S * 0.04, S * 0.14, 0.08);
  speckle(g, S, r, 800, 1.3, 0.16);
};

const sand: Painter = (g, S, r) => {
  fillBase(g, S, 0.92, 0.5);
  mottle(g, S, r, 70, S * 0.06, S * 0.22, 0.14);
  // ripples
  for (let i = 0; i < 14; i++) {
    const l = wavyRow(S, r() * S, r, S * 0.01 + r() * S * 0.01);
    for (const dy of [-S, 0, S]) {
      g.strokeStyle = tone(0.6, -1, 0.1);
      g.lineWidth = 2 + r() * 2;
      g.beginPath();
      for (let x = 0; x <= S; x += 8) g.lineTo(x, l(x) + dy);
      g.stroke();
      g.strokeStyle = tone(1, 1, 0.12);
      g.lineWidth = 1.5;
      g.beginPath();
      for (let x = 0; x <= S; x += 8) g.lineTo(x, l(x) + dy + 3);
      g.stroke();
    }
  }
  speckle(g, S, r, 3500, 1.3, 0.35);
};

const grass: Painter = (g, S, r) => {
  fillBase(g, S, 0.78, -0.3);
  mottle(g, S, r, 60, S * 0.06, S * 0.22, 0.22);
  g.lineCap = "round";
  for (let i = 0; i < 2400; i++) {
    const x = r() * S;
    const y = r() * S;
    const l = 18 + r() * 40;
    const lean = (r() - 0.5) * 10;
    const v = 0.62 + r() * 0.45;
    const h = v > 0.9 ? 1.2 : -0.8;
    g.strokeStyle = tone(v, h, 0.75);
    g.lineWidth = 2 + r() * 2.5;
    wrap(S, (dx, dy) => {
      const bx = x + dx;
      const by = y + dy;
      if (bx < -30 || bx > S + 30 || by < -30 || by > S + 30) return;
      g.beginPath();
      g.moveTo(bx, by);
      g.quadraticCurveTo(bx + lean * 0.3, by - l * 0.6, bx + lean, by - l);
      g.stroke();
    });
  }
};

const fabric: Painter = (g, S, r) => {
  fillBase(g, S, 0.9, 0.2);
  const cell = 8;
  for (let y = 0; y < S; y += cell) {
    for (let x = 0; x < S; x += cell) {
      const odd = ((x / cell) + (y / cell)) % 2;
      g.fillStyle = odd ? tone(1, 0.5, 0.16) : tone(0.5, -0.5, 0.16);
      if (odd) g.fillRect(x, y + 1, cell, cell - 2);
      else g.fillRect(x + 1, y, cell - 2, cell);
    }
  }
  mottle(g, S, r, 60, S * 0.05, S * 0.18, 0.16);
  strokes(g, S, r, 120, S * 0.08, 1, 0.12, 0);
};

const metal: Painter = (g, S, r) => {
  fillBase(g, S, 0.86, -0.4);
  mottle(g, S, r, 60, S * 0.05, S * 0.25, 0.18);
  strokes(g, S, r, 600, S * 0.15, 1.2, 0.2, 0);
  // scratches
  g.lineWidth = 1;
  for (let i = 0; i < 30; i++) {
    const x = r() * S;
    const y = r() * S;
    const a = r() * Math.PI;
    const l = 10 + r() * 40;
    g.strokeStyle = r() < 0.5 ? tone(1, 0, 0.35) : INK_LINE(0.2);
    g.beginPath();
    g.moveTo(x, y);
    g.lineTo(x + Math.cos(a) * l, y + Math.sin(a) * l);
    g.stroke();
  }
  speckle(g, S, r, 400, 1.2, 0.14);
};

const paper: Painter = (g, S, r) => {
  fillBase(g, S, 0.94, 0.6);
  mottle(g, S, r, 70, S * 0.04, S * 0.2, 0.11);
  g.lineWidth = 0.8;
  for (let i = 0; i < 700; i++) {
    const x = r() * S;
    const y = r() * S;
    const a = r() * Math.PI * 2;
    const l = 4 + r() * 12;
    g.strokeStyle = tone(0.6, 0.5, 0.12 * r());
    g.beginPath();
    g.moveTo(x, y);
    g.quadraticCurveTo(x + Math.cos(a + 0.6) * l * 0.5, y + Math.sin(a + 0.6) * l * 0.5, x + Math.cos(a) * l, y + Math.sin(a) * l);
    g.stroke();
  }
  speckle(g, S, r, 600, 0.9, 0.12);
};

export const PAINTERS: Record<string, Painter> = { plaster, planks, wood, stone, brick, roofTiles, shingles, rock, sand, grass, fabric, metal, paper };
```

### `template/src/inkbeat/mat/sky.tsx`
*528 lines · 20,875 bytes*

```tsx
// SkyDome: camera-centered painted sky at infinity: 3-stop gradient with brush variation, stylized
// cumulus and streak clouds (painted masks, recolored live), optional sun disc + halo + rays,
// optional moon and stars. Deterministic in t. Writes no depth (PostFX treats it as infinitely far).
import React, { useMemo } from "react";
import * as THREE from "three";
import type { V3 } from "../types";
import { mulberry } from "./paint";

const NOISE = /* glsl */ `
// Hash without Sine (c) 2014 David Hoskins, MIT; see THIRD_PARTY_NOTICES.md
float h13(vec3 p){ p = fract(p * 0.1031); p += dot(p, p.zyx + 31.32); return fract((p.x + p.y) * p.z); }
float vnoise(vec3 p){
  vec3 i = floor(p); vec3 f = fract(p); f = f*f*(3.0-2.0*f);
  return mix(mix(mix(h13(i), h13(i+vec3(1,0,0)), f.x), mix(h13(i+vec3(0,1,0)), h13(i+vec3(1,1,0)), f.x), f.y),
             mix(mix(h13(i+vec3(0,0,1)), h13(i+vec3(1,0,1)), f.x), mix(h13(i+vec3(0,1,1)), h13(i+vec3(1,1,1)), f.x), f.y), f.z);
}
float fbm(vec3 p){ float a = 0.5, s = 0.0; for (int i = 0; i < 4; i++){ s += a * vnoise(p); p *= 2.03; a *= 0.5; } return s; }
`;

const SKY_V = /* glsl */ `
varying vec3 vDir;
void main(){
  vDir = normalize(position);
  vec4 p = projectionMatrix * viewMatrix * vec4(cameraPosition + vDir * 100.0, 1.0);
  p.z = p.w * 0.99999;
  gl_Position = p;
}`;

const SKY_F = /* glsl */ `
uniform vec3 uTop; uniform vec3 uMid; uniform vec3 uBot;
uniform vec3 uSunDir; uniform vec3 uSunCol; uniform float uSunSize; uniform float uSunOn; uniform float uRays;
uniform vec3 uMoonDir; uniform vec3 uMoonCol; uniform float uMoonSize; uniform float uMoonOn;
uniform float uStars; uniform float uT; uniform float uHorizon; uniform float uBrush;
varying vec3 vDir;
${NOISE}
void main(){
  vec3 d = normalize(vDir);
  float e = d.y;
  float hm = uHorizon;
  vec3 c = e > hm ? mix(uMid, uTop, smoothstep(hm, 0.8, e)) : mix(uBot, uMid, smoothstep(-0.02, hm, e));
  // painterly: broad soft brush variation, stretched horizontally like hand-laid gradient strokes
  float n = fbm(vec3(d.x * 2.2, d.y * 7.0, d.z * 2.2)) - 0.5;
  c *= 1.0 + n * uBrush;
  // sun: halo, horizon glow toward its azimuth, rays, disc
  if (uSunOn > 0.0) {
    float ang = acos(clamp(dot(d, uSunDir), -1.0, 1.0));
    float rd = uSunSize;
    float halo = exp(-ang / (rd * 1.6)) * 0.85 + exp(-ang / (rd * 6.0)) * 0.45 + exp(-ang / (rd * 18.0)) * 0.2;
    float az = max(dot(normalize(d.xz + 1e-5), normalize(uSunDir.xz + 1e-5)), 0.0);
    float hz = exp(-abs(e - uSunDir.y * 0.5) / 0.09) * pow(az, 4.0) * 0.55;
    c = mix(c, uSunCol, clamp((halo + hz) * uSunOn, 0.0, 1.0));
    if (uRays > 0.0) {
      vec3 ux = normalize(cross(uSunDir, vec3(0.0, 1.0, 0.0)) + 1e-5);
      vec3 vy = cross(ux, uSunDir);
      float th = atan(dot(d, vy), dot(d, ux));
      float r = 0.5 + 0.5 * sin(th * 13.0 + 1.7 * sin(th * 5.0) + uT * 0.15);
      r = smoothstep(0.45, 0.85, r) * exp(-ang / 0.55) * smoothstep(rd * 1.2, rd * 3.0, ang);
      c += uSunCol * r * uRays * 0.35 * uSunOn;
    }
    float fw = fwidth(ang) * 1.5;
    float disc = 1.0 - smoothstep(rd - fw, rd + fw, ang);
    vec3 core = mix(uSunCol, vec3(1.0, 0.98, 0.9), 0.65);
    c = mix(c, core, disc * uSunOn);
  }
  if (uMoonOn > 0.0) {
    float ang = acos(clamp(dot(d, uMoonDir), -1.0, 1.0));
    float rd = uMoonSize;
    float fw = fwidth(ang) * 1.5;
    float disc = 1.0 - smoothstep(rd - fw, rd + fw, ang);
    float glow = exp(-ang / (rd * 1.2)) * 0.5 + exp(-ang / (rd * 5.0)) * 0.25;
    c = mix(c, uMoonCol, clamp(glow * uMoonOn, 0.0, 1.0));
    float mare = smoothstep(0.55, 0.75, fbm(d * 60.0));
    vec3 mc = mix(vec3(1.0, 0.98, 0.95), uMoonCol, 0.35) * (1.0 - 0.12 * mare);
    c = mix(c, mc, disc * uMoonOn);
  }
  if (uStars > 0.0 && e > 0.0) {
    float az = atan(d.x, -d.z);
    float el = asin(clamp(e, -1.0, 1.0));
    vec2 g = vec2(az * cos(el), el) / 0.016;
    vec2 cell = floor(g);
    float h = h13(vec3(cell, 7.0));
    if (h < 0.22) {
      vec2 o = vec2(h13(vec3(cell, 1.0)), h13(vec3(cell, 2.0))) * 0.7 + 0.15;
      float dist = length(g - cell - o) * 0.016;
      float size = 0.0006 + 0.0011 * h13(vec3(cell, 3.0));
      float tw = 0.65 + 0.35 * sin(uT * (1.5 + 3.0 * h13(vec3(cell, 4.0))) + h * 60.0);
      float fw = fwidth(dist);
      float s = (1.0 - smoothstep(size - fw, size + fw, dist)) + exp(-dist / (size * 1.6)) * 0.25;
      c += vec3(1.0, 0.96, 0.9) * s * tw * uStars * smoothstep(0.02, 0.25, e);
    }
  }
  gl_FragColor = vec4(c, 1.0);
  #include <colorspace_fragment>
  gl_FragColor.rgb += (h13(vec3(gl_FragCoord.xy, 3.0)) - 0.5) / 255.0;
}`;

// ---------------------------------------------------------------- painted cloud atlas
// 2 × 4 cells of 1024 × 512. Channels: R coverage, G lit-from-below, B lit-from-above, A brush (128..255).
const CELL_W = 1024;
const CELL_H = 512;
export const CLOUD_VARIANTS = 8;
// which variants are streaks vs puffs
const STREAK = [2, 3, 5];
const PUFF = [0, 1, 4, 6, 7];

type Shape = (g: CanvasRenderingContext2D, ox: number, oy: number) => void;

const bounds: [number, number][] = []; // per variant: [top y, bottom y] of the painted shape
const makeShapes = (): Shape[] => {
  const shapes: Shape[] = [];
  for (let v = 0; v < CLOUD_VARIANTS; v++) {
    const r = mulberry(9001 + v * 131);
    if (STREAK.includes(v)) {
      // long lens streaks: tapered ellipses, sometimes stacked
      const parts: [number, number, number, number][] = [];
      const n = v === 3 ? 2 : v === 5 ? 3 : 1;
      for (let i = 0; i < n; i++) {
        const cx = CELL_W * (0.5 + (r() - 0.5) * (n > 1 ? 0.25 : 0.05));
        const w = Math.min(CELL_W * (0.42 - i * 0.06) * (0.9 + r() * 0.1), Math.min(cx, CELL_W - cx) - CELL_W * 0.03);
        const h = CELL_H * (0.13 + r() * 0.05) * (n > 1 ? 0.8 : 1.1);
        const cy = CELL_H * (0.5 + (i - (n - 1) / 2) * 0.24);
        parts.push([cx, cy, w, h]);
      }
      bounds[v] = [Math.min(...parts.map((q) => q[1] - q[3] * 1.0)), Math.max(...parts.map((q) => q[1] + q[3] * 0.7))];
      shapes.push((g, ox, oy) => {
        for (const [cx, cy, w, h] of parts) {
          g.beginPath();
          // lens: flat-ish bottom, rounded top, pointed ends
          g.moveTo(ox + cx - w, oy + cy + h * 0.25);
          g.bezierCurveTo(ox + cx - w * 0.6, oy + cy - h * 1.15, ox + cx + w * 0.5, oy + cy - h * 1.2, ox + cx + w, oy + cy + h * 0.15);
          g.bezierCurveTo(ox + cx + w * 0.55, oy + cy + h * 0.75, ox + cx - w * 0.55, oy + cy + h * 0.85, ox + cx - w, oy + cy + h * 0.25);
          g.fill();
        }
      });
    } else {
      // flattened cumulus: a rounded flat-bottomed body with 3-5 big lobes on top
      const tall = v === 6 ? 1.35 : v === 1 ? 1.15 : 1;
      const span = v === 4 ? 0.5 : v === 7 ? 0.8 : 0.7;
      const yb = CELL_H * 0.86;
      const hb = CELL_H * 0.2 * tall;
      const x0 = CELL_W * (0.5 - span / 2);
      const x1 = CELL_W * (0.5 + span / 2);
      const lobes: [number, number, number][] = [];
      const nb = 3 + Math.floor(r() * 3);
      for (let i = 0; i < nb; i++) {
        const u = nb === 1 ? 0.5 : i / (nb - 1);
        const cx = x0 + hb * 0.7 + u * (x1 - x0 - hb * 1.4) + (r() - 0.5) * 30;
        const env = Math.sin(Math.PI * (0.15 + 0.7 * u));
        let rad = CELL_H * (0.13 + 0.2 * env * (0.75 + r() * 0.4)) * tall;
        rad = Math.min(rad, (x1 - x0) * 0.3);
        let cy = yb - hb * 0.55 - rad * (0.3 + r() * 0.25);
        if (cy - rad < CELL_H * 0.04) cy = CELL_H * 0.04 + rad;
        lobes.push([cx, cy, rad]);
      }
      shapes.push((g, ox, oy) => {
        g.beginPath();
        g.roundRect(ox + x0, oy + yb - hb, x1 - x0, hb, hb / 2);
        g.fill();
        for (const [cx, cy, rad] of lobes) {
          g.beginPath();
          g.arc(ox + cx, oy + cy, rad, 0, Math.PI * 2);
          g.fill();
        }
      });
      bounds[v] = [Math.min(...lobes.map((l) => l[1] - l[2])), yb];
    }
  }
  return shapes;
};

let atlas: THREE.DataTexture | null = null;
const cloudAtlas = () => {
  if (atlas) return atlas;
  const W = CELL_W * 2;
  const H = CELL_H * 4;
  const shapes = makeShapes();
  const chan = (fn: (g: CanvasRenderingContext2D, ox: number, oy: number, s: Shape, v: number) => void) => {
    const cv = document.createElement("canvas");
    cv.width = W;
    cv.height = H;
    const g = cv.getContext("2d")!;
    g.fillStyle = "#000";
    g.fillRect(0, 0, W, H);
    for (let v = 0; v < CLOUD_VARIANTS; v++) {
      const ox = (v % 2) * CELL_W;
      const oy = Math.floor(v / 2) * CELL_H;
      g.save();
      g.beginPath();
      g.rect(ox, oy, CELL_W, CELL_H);
      g.clip();
      fn(g, ox, oy, shapes[v], v);
      g.restore();
    }
    return g.getImageData(0, 0, W, H).data;
  };
  // coverage with a slightly soft painted edge
  const cov = chan((g, ox, oy, s) => {
    g.filter = "blur(2.5px)";
    g.fillStyle = "#fff";
    s(g, ox, oy);
    g.filter = "none";
  });
  // lit from below: vertical gradient inside the shape (lower ~half) plus a crisper rim band along the bottom edge
  const band = (g: CanvasRenderingContext2D, ox: number, oy: number, s: Shape, dx: number, dy: number, blur: number) => {
    const tmp = document.createElement("canvas");
    tmp.width = CELL_W * 2;
    tmp.height = CELL_H * 4;
    const t = tmp.getContext("2d")!;
    t.fillStyle = "#fff";
    s(t, ox, oy);
    t.globalCompositeOperation = "destination-out";
    t.filter = `blur(${blur}px)`;
    s(t, ox + dx, oy + dy);
    t.filter = "none";
    return tmp;
  };
  const below = chan((g, ox, oy, s, v) => {
    const st = STREAK.includes(v);
    const [y0, y1] = bounds[v];
    const hgt = y1 - y0;
    const gr = g.createLinearGradient(0, oy + y0 + hgt * (st ? 0.35 : 0.42), 0, oy + y1 - hgt * (st ? 0.1 : 0.12));
    gr.addColorStop(0, "#000");
    gr.addColorStop(1, "#fff");
    g.fillStyle = gr;
    g.filter = "blur(3px)";
    s(g, ox, oy);
    g.globalCompositeOperation = "lighten";
    g.filter = "blur(3px)";
    g.drawImage(band(g, ox, oy, s, 0, -hgt * (st ? 0.3 : 0.16), st ? 6 : 10), 0, 0);
    g.filter = "none";
    g.globalCompositeOperation = "source-over";
  });
  // lit from above: soft top-down gradient plus the top rim of every lobe
  const above = chan((g, ox, oy, s, v) => {
    const st = STREAK.includes(v);
    const [y0, y1] = bounds[v];
    const hgt = y1 - y0;
    const gr = g.createLinearGradient(0, oy + y0, 0, oy + y0 + hgt * (st ? 0.8 : 0.95));
    gr.addColorStop(0, "#fff");
    gr.addColorStop(0.5, st ? "#999" : "#c8c8c8");
    gr.addColorStop(0.72, st ? "#333" : "#666");
    gr.addColorStop(1, "#000");
    g.fillStyle = gr;
    g.filter = "blur(3px)";
    s(g, ox, oy);
    g.globalCompositeOperation = "lighten";
    g.drawImage(band(g, ox, oy, s, hgt * 0.05, hgt * (st ? 0.3 : 0.12), st ? 6 : 10), 0, 0);
    g.filter = "none";
    g.globalCompositeOperation = "source-over";
  });
  // brush: horizontal soft strokes
  const brush = chan((g, ox, oy, _s, v) => {
    const r = mulberry(77 + v);
    g.fillStyle = "#808080";
    g.fillRect(ox, oy, CELL_W, CELL_H);
    g.filter = "blur(6px)";
    for (let i = 0; i < 70; i++) {
      const l = 60 + r() * 260;
      const x = ox + r() * CELL_W;
      const y = oy + r() * CELL_H;
      g.fillStyle = r() < 0.5 ? "#ffffff" : "#3a3a3a";
      g.globalAlpha = 0.25 + r() * 0.3;
      g.beginPath();
      g.ellipse(x, y, l / 2, 4 + r() * 10, (r() - 0.5) * 0.15, 0, Math.PI * 2);
      g.fill();
    }
    g.globalAlpha = 1;
    g.filter = "none";
  });
  const data = new Uint8Array(W * H * 4);
  // DataTexture rows go bottom-up in UV space: flip so v=1 is the top of the painting
  for (let y = 0; y < H; y++) {
    const sy = H - 1 - y;
    for (let x = 0; x < W; x++) {
      const i = (y * W + x) * 4;
      const j = (sy * W + x) * 4;
      data[i] = cov[j];
      data[i + 1] = below[j];
      data[i + 2] = above[j];
      data[i + 3] = 128 + (brush[j] >> 1);
    }
  }
  atlas = new THREE.DataTexture(data, W, H, THREE.RGBAFormat);
  atlas.colorSpace = THREE.NoColorSpace;
  atlas.generateMipmaps = true;
  atlas.minFilter = THREE.LinearMipmapLinearFilter;
  atlas.magFilter = THREE.LinearFilter;
  atlas.anisotropy = 4;
  atlas.needsUpdate = true;
  return atlas;
};

const CLOUD_V = /* glsl */ `
attribute vec2 corner;
attribute vec4 cinfo;   // az, el, halfW (rad), halfH (rad)
attribute vec4 cinfo2;  // variant, drift speed (rad/s), flipX, rank
uniform float uT;
uniform float uCover;
varying vec2 vUv;
varying vec3 vDir;
varying vec3 vCenter;
void main(){
  float az = cinfo.x + cinfo2.y * uT;
  float el = cinfo.y;
  vec3 dc = vec3(sin(az) * cos(el), sin(el), -cos(az) * cos(el));
  vec3 rx = normalize(cross(dc, vec3(0.0, 1.0, 0.0)));
  vec3 ry = cross(rx, dc);
  vec3 p = dc + rx * corner.x * tan(cinfo.z) + ry * corner.y * tan(cinfo.w);
  vDir = normalize(p);
  vCenter = dc;
  float v = cinfo2.x;
  vec2 cell = vec2(mod(v, 2.0), floor(v / 2.0));
  vec2 uv = corner * 0.5 + 0.5;
  if (cinfo2.z > 0.5) uv.x = 1.0 - uv.x;
  uv = uv * vec2(0.497, 0.2485) + vec2(0.0015, 0.0008);   // stay inside the cell (mip bleed)
  vUv = vec2(cell.x * 0.5, 0.75 - cell.y * 0.25) + uv;
  if (cinfo2.w > uCover) p *= 0.0;
  vec4 q = projectionMatrix * viewMatrix * vec4(cameraPosition + p * 90.0, 1.0);
  q.z = q.w * 0.99998;
  gl_Position = q;
}`;

const CLOUD_F = /* glsl */ `
uniform sampler2D uAtlas;
uniform vec3 uCloud; uniform vec3 uLit; uniform vec3 uBot;
uniform vec3 uSunDir; uniform vec3 uSunCol; uniform float uSunOn;
uniform float uBelow; uniform float uOpacity;
varying vec2 vUv;
varying vec3 vDir;
varying vec3 vCenter;
void main(){
  vec4 m = texture2D(uAtlas, vUv);
  float brush = (m.a - 0.5) * 2.0;            // 0..1
  // crisp painted edge, slightly ragged by the brush channel
  float fw = fwidth(m.r) + 0.02;
  float cov = smoothstep(0.5 - fw - 0.08, 0.5 + fw + 0.08, m.r + (brush - 0.5) * 0.18);
  if (cov < 0.004) discard;
  float lit = mix(m.b, m.g, uBelow);
  vec3 c = mix(uCloud, uLit, smoothstep(0.22, 0.62, lit + (brush - 0.5) * 0.1));
  c *= 0.93 + 0.12 * brush;
  if (uSunOn > 0.0) {
    float ang = acos(clamp(dot(normalize(vDir), uSunDir), -1.0, 1.0));
    c += uSunCol * (lit * 0.6 + 0.15) * exp(-ang / 0.45) * 0.55 * uSunOn;
  }
  // aerial perspective: low clouds melt into the horizon color
  float e = vDir.y;
  c = mix(c, uBot, (1.0 - smoothstep(0.0, 0.22, e)) * 0.45);
  float a = cov * uOpacity * smoothstep(-0.03, 0.02, e);
  gl_FragColor = vec4(c, a);
  #include <colorspace_fragment>
}`;

type CloudDef = { az: number; el: number; w: number; h: number; v: number; speed: number; flip: number; rank: number };

const layoutClouds = (seed: number, count: number, style: "mixed" | "puffy" | "streak"): CloudDef[] => {
  const r = mulberry(4242 + seed * 101);
  const out: CloudDef[] = [];
  for (let i = 0; i < count; i++) {
    const az = ((i + r() * 0.8) / count) * Math.PI * 2 - Math.PI;
    const el = (1.5 + 40 * Math.pow(r(), 1.5)) * (Math.PI / 180);
    const pickStreak = style === "streak" ? true : style === "puffy" ? false : r() < 0.45;
    const v = pickStreak ? STREAK[Math.floor(r() * STREAK.length)] : PUFF[Math.floor(r() * PUFF.length)];
    const wDeg = (pickStreak ? 24 + r() * 26 : 13 + r() * 16) * (0.8 + el * 0.6);
    const w = (wDeg * Math.PI) / 180 / 2;
    const h = w * 0.5 * (pickStreak ? 0.8 + r() * 0.3 : 0.75 + r() * 0.25);
    out.push({ az, el, w, h, v, speed: (r() - 0.5) * 0.006 + (i % 2 ? 0.003 : -0.003), flip: r() < 0.5 ? 1 : 0, rank: Math.min(1, ((i * 0.618034) % 1) * (1 + el * 1.1)) });
  }
  return out.sort((a, b) => a.el - b.el);
};

const cloudGeometry = (defs: CloudDef[]) => {
  const n = defs.length;
  const corner = new Float32Array(n * 4 * 2);
  const info = new Float32Array(n * 4 * 4);
  const info2 = new Float32Array(n * 4 * 4);
  const idx: number[] = [];
  const C = [
    [-1, -1],
    [1, -1],
    [1, 1],
    [-1, 1],
  ];
  defs.forEach((d, i) => {
    for (let k = 0; k < 4; k++) {
      const j = i * 4 + k;
      corner.set(C[k], j * 2);
      info.set([d.az, d.el, d.w, d.h], j * 4);
      info2.set([d.v, d.speed, d.flip, d.rank], j * 4);
    }
    idx.push(i * 4, i * 4 + 1, i * 4 + 2, i * 4, i * 4 + 2, i * 4 + 3);
  });
  const g = new THREE.BufferGeometry();
  g.setAttribute("position", new THREE.BufferAttribute(new Float32Array(n * 4 * 3), 3));
  g.setAttribute("corner", new THREE.BufferAttribute(corner, 2));
  g.setAttribute("cinfo", new THREE.BufferAttribute(info, 4));
  g.setAttribute("cinfo2", new THREE.BufferAttribute(info2, 4));
  g.setIndex(idx);
  return g;
};

const dirOf = (v: V3) => new THREE.Vector3(...v).normalize();

export type SkyDomeProps = {
  top: string;
  mid: string;
  bottom: string;
  cloudColor: string;
  cloudLit: string;
  t: number;
  sun?: { dir: V3; color: string; size: number }; // size = angular diameter in degrees (stylized suns are big: 6–12)
  // extras
  moon?: { dir: V3; color: string; size: number };
  stars?: number; // 0..1
  rays?: number; // sun rays strength 0..1
  clouds?: number; // 0..1 cover (count and opacity)
  cloudStyle?: "mixed" | "puffy" | "streak";
  cloudSeed?: number;
  cloudLight?: "above" | "below"; // default: below when the sun is low, else above
  horizon?: number; // elevation (sin) of the mid stop, default 0.2
  brush?: number; // painterly gradient variation, default 0.06
};

export const SkyDome: React.FC<SkyDomeProps> = ({ top, mid, bottom, cloudColor, cloudLit, t, sun, moon, stars = 0, rays = 0, clouds = 1, cloudStyle = "mixed", cloudSeed = 0, cloudLight, horizon = 0.2, brush = 0.06 }) => {
  const skyMat = useMemo(
    () =>
      new THREE.ShaderMaterial({
        vertexShader: SKY_V,
        fragmentShader: SKY_F,
        side: THREE.BackSide,
        depthWrite: false,
        depthTest: true,
        fog: false,
        toneMapped: false,
        uniforms: {
          uTop: { value: new THREE.Color() },
          uMid: { value: new THREE.Color() },
          uBot: { value: new THREE.Color() },
          uSunDir: { value: new THREE.Vector3(0, 0.1, -1) },
          uSunCol: { value: new THREE.Color() },
          uSunSize: { value: 0.05 },
          uSunOn: { value: 0 },
          uRays: { value: 0 },
          uMoonDir: { value: new THREE.Vector3(0, 0.3, -1) },
          uMoonCol: { value: new THREE.Color() },
          uMoonSize: { value: 0.03 },
          uMoonOn: { value: 0 },
          uStars: { value: 0 },
          uT: { value: 0 },
          uHorizon: { value: 0.2 },
          uBrush: { value: 0.06 },
        },
      }),
    [],
  );
  const total = 64;
  const defs = useMemo(() => layoutClouds(cloudSeed, total, cloudStyle), [cloudSeed, cloudStyle]);
  const geo = useMemo(() => cloudGeometry(defs), [defs]);
  const cloudMat = useMemo(
    () =>
      new THREE.ShaderMaterial({
        vertexShader: CLOUD_V,
        fragmentShader: CLOUD_F,
        transparent: true,
        depthWrite: false,
        depthTest: true,
        fog: false,
        toneMapped: false,
        side: THREE.DoubleSide,
        uniforms: {
          uAtlas: { value: cloudAtlas() },
          uCloud: { value: new THREE.Color() },
          uLit: { value: new THREE.Color() },
          uBot: { value: new THREE.Color() },
          uSunDir: { value: new THREE.Vector3(0, 0.1, -1) },
          uSunCol: { value: new THREE.Color() },
          uSunOn: { value: 0 },
          uBelow: { value: 0 },
          uOpacity: { value: 1 },
          uT: { value: 0 },
          uCover: { value: 1 },
        },
      }),
    [],
  );
  const u = skyMat.uniforms;
  u.uTop.value.set(top);
  u.uMid.value.set(mid);
  u.uBot.value.set(bottom);
  u.uT.value = t;
  u.uHorizon.value = horizon;
  u.uBrush.value = brush;
  u.uStars.value = stars;
  u.uRays.value = rays;
  if (sun) {
    u.uSunDir.value.copy(dirOf(sun.dir));
    u.uSunCol.value.set(sun.color);
    u.uSunSize.value = (sun.size * Math.PI) / 360;
    u.uSunOn.value = 1;
  } else u.uSunOn.value = 0;
  if (moon) {
    u.uMoonDir.value.copy(dirOf(moon.dir));
    u.uMoonCol.value.set(moon.color);
    u.uMoonSize.value = (moon.size * Math.PI) / 360;
    u.uMoonOn.value = 1;
  } else u.uMoonOn.value = 0;
  const cu = cloudMat.uniforms;
  cu.uCloud.value.set(cloudColor);
  cu.uLit.value.set(cloudLit);
  cu.uBot.value.set(bottom);
  cu.uT.value = t;
  cu.uSunOn.value = sun ? 1 : 0;
  if (sun) {
    cu.uSunDir.value.copy(dirOf(sun.dir));
    cu.uSunCol.value.set(sun.color);
  }
  const below = cloudLight ? (cloudLight === "below" ? 1 : 0) : sun ? 1 - THREE.MathUtils.smoothstep(dirOf(sun.dir).y, 0.12, 0.3) : 0;
  cu.uBelow.value = below;
  cu.uCover.value = Math.min(1, clouds * 1.15);
  cu.uOpacity.value = 1;
  return (
    <group>
      <mesh material={skyMat} renderOrder={-100} frustumCulled={false}>
        <sphereGeometry args={[1, 64, 32]} />
      </mesh>
      {clouds > 0 ? <mesh geometry={geo} material={cloudMat} renderOrder={-99} frustumCulled={false} /> : null}
    </group>
  );
};
```

## 11. Inkbeat Engine — Post-Processing (`src/inkbeat/post/`)

### `template/src/inkbeat/post/PostFX.tsx`
*195 lines · 7,733 bytes*

```tsx
// PostFX: a multi-pass post-processing chain for <ThreeCanvas>.
// Ink outlines (depth + normals), depth of field, bloom, color grade, vignette, paper grain.
// Place <PostFX settings={...} /> anywhere inside <ThreeCanvas>; it takes over rendering
// (useFrame with priority 1, so R3F skips its own gl.render).
import { useFrame, useThree } from "@react-three/fiber";
import React, { useEffect, useMemo, useRef } from "react";
import { useCurrentFrame } from "remotion";
import { PostPipeline } from "./pipeline";

export type PostSettings = {
  outline: {
    enabled: boolean;
    color: string;
    widthPx: number; // line width in px at 1080 width
    depthThreshold: number; // relative 1/z jump that counts as a silhouette (0.02..0.1)
    normalThreshold: number; // 1 - cos(angle) between neighboring normals (0.1..0.6)
    strength: number; // 0..1 ink opacity
    // optional extras: distance falloff (world units from camera)
    fadeNear?: number; // lines are full width/opacity up to here (default 25)
    fadeFar?: number; // ... and reach farWidth/farOpacity here (default 160)
    farWidth?: number; // width multiplier far away (default 0.55)
    farOpacity?: number; // opacity multiplier far away (default 0.5)
    wobble?: number; // 0..1 hand-inked width variation along the lines (default 0.35)
    supersample?: 1 | 2; // resolution of the depth/normal/edge buffers (default 2 = anti-aliased lines)
    // weight of the one-sided depth "jump" test (default 1). It also fires on planes seen at a grazing angle (1/z has a
    // gradient there), where it hovers around the threshold and draws dotted, crawling ink; 0 keeps only the
    // planar-exact second-derivative test, which still catches every silhouette
    jumpEdges?: number;
    // ink every boundary between two different objects (object id written by the normal pass), 0..1 (default 0)
    idEdges?: number;
    // no ink on objects whose projected thickness is below this many px (default 0 = off)
    minPx?: number;
    // double-sided surfaces (curtains, cloth, leaves) ink only their silhouettes, not their folds (default false)
    clothFlat?: boolean;
  };
  dof: { enabled: boolean; focusDistance: number; focusRange: number; maxBlurPx: number }; // world units from camera
  bloom: {
    enabled: boolean;
    threshold: number; // linear scene value where bloom starts (soft knee below)
    strength: number;
    radiusPx: number; // approximate halo radius in px at 1080 width
    scatter?: number; // 0..1 how much the wide levels dominate (default 0.72)
    tint?: string; // multiply the halo color (default #ffffff)
  };
  grade: {
    exposure: number; // stops
    contrast: number; // 1 = neutral
    saturation: number; // 1 = neutral
    lift: string; // added to shadows, neutral #000000
    gamma: string; // maps mid-gray 0.5 to this value, neutral #808080
    gain: string; // multiplies, neutral #ffffff
    shadowTint: string; // split toning: chroma of this color added to shadows
    highlightTint: string; // ... and of this one to highlights
    splitAmount: number; // 0..1
    sharpen?: number; // optional local-contrast boost for textures, 0..1 (default 0)
  };
  vignette: { amount: number; softness: number; color: string }; // corners mix toward color*image by amount
  grain: number; // 0..1 subtle paper/film texture
};

/** Tuned defaults: bold plum-black ink on all geometry,
 * gentle background blur, warm halo on practicals, plum shadows, cream highlights,
 * corners ~0.82 of the center. */
export const defaultPost: PostSettings = {
  outline: {
    enabled: true,
    color: "#17111c",
    widthPx: 4.0,
    depthThreshold: 0.04,
    normalThreshold: 0.28,
    strength: 0.95,
    fadeNear: 25,
    fadeFar: 160,
    farWidth: 0.55,
    farOpacity: 0.55,
    wobble: 0.35,
  },
  dof: { enabled: true, focusDistance: 8, focusRange: 30, maxBlurPx: 7 },
  bloom: { enabled: true, threshold: 1.0, strength: 1.3, radiusPx: 90, scatter: 0.72, tint: "#ffe2b8" },
  grade: {
    exposure: 0.05,
    contrast: 1.2,
    saturation: 1.24,
    lift: "#100a18",
    gamma: "#818080",
    gain: "#fffcf6",
    shadowTint: "#4e3a96",
    highlightTint: "#ffdca0",
    splitAmount: 0.1,
    sharpen: 0.4,
  },
  vignette: { amount: 0.28, softness: 0.8, color: "#4a3050" },
  grain: 0.35,
};

/** Merge a partial override into defaultPost (handy for per-shot looks). */
export const withPost = (o: DeepPartial<PostSettings>, base: PostSettings = defaultPost): PostSettings => ({
  outline: { ...base.outline, ...(o.outline ?? {}) },
  dof: { ...base.dof, ...(o.dof ?? {}) },
  bloom: { ...base.bloom, ...(o.bloom ?? {}) },
  grade: { ...base.grade, ...(o.grade ?? {}) },
  vignette: { ...base.vignette, ...(o.vignette ?? {}) },
  grain: o.grain ?? base.grain,
});
export type DeepPartial<T> = { [K in keyof T]?: T[K] extends object ? Partial<T[K]> : T[K] };

/** Starting points per act (extra export). Use them directly or merge tweaks with withPost. */
export const postLooks = {
  day: defaultPost,
  // blue night with warm practicals: cool lifted blacks, ultramarine shadows, strong lamp halos
  night: withPost({
    bloom: { strength: 1.6, radiusPx: 110, tint: "#ffd09a" },
    grade: {
      exposure: 0.12,
      contrast: 1.22,
      saturation: 1.16,
      lift: "#0a0c2a",
      gamma: "#7c7f90",
      gain: "#f6f6ff",
      shadowTint: "#3440b4",
      highlightTint: "#ffc070",
      splitAmount: 0.2,
    },
    vignette: { amount: 0.42, softness: 0.85, color: "#141850" },
  }),
  // storm: darker, harder, colder; lightning flashes come from the scene lights
  storm: withPost({
    dof: { maxBlurPx: 5 },
    bloom: { strength: 1.4, radiusPx: 100, tint: "#d8e0ff" },
    grade: {
      exposure: 0.05,
      contrast: 1.3,
      saturation: 1.2,
      lift: "#080a26",
      gamma: "#787b92",
      gain: "#eef0ff",
      shadowTint: "#3038b0",
      highlightTint: "#c8d8ff",
      splitAmount: 0.18,
    },
    vignette: { amount: 0.5, softness: 0.85, color: "#101444" },
  }),
  // pink dawn / golden ending: warm highlights, magenta shadows, big soft sun bloom
  dawn: withPost({
    bloom: { threshold: 0.9, strength: 1.4, radiusPx: 140, tint: "#ffc8a0" },
    grade: {
      exposure: 0.1,
      contrast: 1.15,
      saturation: 1.2,
      lift: "#1a0a1e",
      gamma: "#848080",
      gain: "#fff2e6",
      shadowTint: "#7a3a8e",
      highlightTint: "#ffb48a",
      splitAmount: 0.18,
    },
    vignette: { amount: 0.3, softness: 0.8, color: "#5a2a50" },
  }),
  // lamp-lit interior / golden explanation close-up: warm, shallow focus
  interior: withPost({
    dof: { focusRange: 6, maxBlurPx: 10 },
    bloom: { threshold: 0.95, strength: 1.5, radiusPx: 100, tint: "#ffcf90" },
    grade: {
      exposure: 0.08,
      contrast: 1.2,
      saturation: 1.15,
      lift: "#160a18",
      gamma: "#838080",
      gain: "#fff4e4",
      shadowTint: "#5a2e7a",
      highlightTint: "#ffc878",
      splitAmount: 0.16,
    },
    vignette: { amount: 0.4, softness: 0.85, color: "#2a1630" },
  }),
};

export const PostFX: React.FC<{ settings: PostSettings }> = ({ settings }) => {
  const frame = useCurrentFrame();
  const pipeline = useMemo(() => new PostPipeline(), []);
  const sRef = useRef(settings);
  const fRef = useRef(frame);
  sRef.current = settings;
  fRef.current = frame;
  const { invalidate } = useThree();
  useEffect(() => () => pipeline.dispose(), [pipeline]);
  // in the studio (frameloop 'always' / 'demand') make sure a new frame is drawn on change
  useEffect(() => {
    invalidate();
  }, [settings, frame, invalidate]);
  useFrame((state) => {
    pipeline.render(state.gl, state.scene, state.camera, sRef.current, fRef.current);
  }, 1);
  return null;
};
```

### `template/src/inkbeat/post/pipeline.ts`
*584 lines · 23,937 bytes*

```typescript
// Multi-pass post-processing pipeline. No external post libraries.
//
// Per frame:
//   1. color pass    : scene -> sceneRT (HalfFloat, MSAA x4), linear light, no tone mapping
//   2. normal pass   : scene with per-object MeshNormalMaterial -> normalRT (+ float DepthTexture)
//                      (transparent / sprite / point / line objects are hidden; custom
//                      ShaderMaterials keep their vertex shader and write a flat normal)
//   3. edge pass     : depth 2nd-derivative + normal creases -> 1px edge mask + distance fade
//   4. ink pass      : dilate edges into AA lines, darken color; write signed CoC into alpha
//   5. DOF pass      : golden-angle scatter-as-gather blur
//   6. bloom         : prefilter + 13-tap downsample chain + tent upsample
//   7. final         : bloom add, exposure, shoulder, sRGB, contrast, LGG, sat, split tone,
//                      vignette, paper grain, dither -> canvas (alpha = 1)
import * as THREE from "three";
import {
  BLOOM_PREFILTER_FRAG,
  DOF_FRAG,
  dofTaps,
  DOWN_FRAG,
  EDGE_FRAG,
  FINAL_FRAG,
  FLAT_NORMAL_FRAG,
  FULLSCREEN_VERT,
  INK_FRAG,
  UP_FRAG,
} from "./shaders";
import type { PostSettings } from "./PostFX";

const BLOOM_LEVELS = 7;

export const hexToRgb = (hex: string): [number, number, number] => {
  const c = new THREE.Color();
  // parse as-is (display values), no color management
  const h = hex.trim();
  if (/^#([0-9a-f]{3}){1,2}$/i.test(h)) {
    let s = h.slice(1);
    if (s.length === 3) s = s.split("").map((x) => x + x).join("");
    return [parseInt(s.slice(0, 2), 16) / 255, parseInt(s.slice(2, 4), 16) / 255, parseInt(s.slice(4, 6), 16) / 255];
  }
  c.setStyle(h, THREE.SRGBColorSpace);
  const t = { r: 0, g: 0, b: 0 };
  c.getRGB(t, THREE.SRGBColorSpace);
  return [t.r, t.g, t.b];
};
const v3 = (a: [number, number, number]) => new THREE.Vector3(a[0], a[1], a[2]);

type Mat = THREE.ShaderMaterial;
const mkMat = (frag: string, uniforms: Record<string, THREE.IUniform>): Mat =>
  new THREE.ShaderMaterial({
    vertexShader: FULLSCREEN_VERT,
    fragmentShader: frag,
    uniforms,
    depthTest: false,
    depthWrite: false,
    toneMapped: false,
  });

const halfRT = (w: number, h: number, opts: Partial<THREE.RenderTargetOptions> = {}) =>
  new THREE.WebGLRenderTarget(w, h, {
    type: THREE.HalfFloatType,
    format: THREE.RGBAFormat,
    minFilter: THREE.LinearFilter,
    magFilter: THREE.LinearFilter,
    depthBuffer: false,
    stencilBuffer: false,
    ...opts,
  });

export class PostPipeline {
  w = 0;
  h = 0;
  sceneRT!: THREE.WebGLRenderTarget;
  normalRT!: THREE.WebGLRenderTarget;
  edgeRT!: THREE.WebGLRenderTarget;
  inkRT!: THREE.WebGLRenderTarget;
  dofRT!: THREE.WebGLRenderTarget;
  down: THREE.WebGLRenderTarget[] = [];
  up: THREE.WebGLRenderTarget[] = [];

  quadScene = new THREE.Scene();
  quadCam = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
  quad: THREE.Mesh;

  edgeMat: Mat;
  inkMat: Mat;
  dofMat: Mat;
  preMat: Mat;
  downMat: Mat;
  upMat: Mat;
  finalMat: Mat;

  normalMats = new Map<number, THREE.MeshNormalMaterial>();
  flatMats = new WeakMap<THREE.ShaderMaterial, THREE.ShaderMaterial>();
  black = new THREE.DataTexture(new Uint8Array([0, 0, 0, 255]), 1, 1);

  constructor() {
    const geo = new THREE.BufferGeometry();
    geo.setAttribute("position", new THREE.Float32BufferAttribute([-1, -1, 0, 3, -1, 0, -1, 3, 0], 3));
    geo.setAttribute("uv", new THREE.Float32BufferAttribute([0, 0, 2, 0, 0, 2], 2));
    this.quad = new THREE.Mesh(geo);
    this.quad.frustumCulled = false;
    this.quadScene.add(this.quad);
    this.black.needsUpdate = true;

    const depthU = () => ({ uNear: { value: 0.1 }, uFar: { value: 1000 }, uPersp: { value: 1 } });
    this.edgeMat = mkMat(EDGE_FRAG, {
      tNormal: { value: null },
      tDepth: { value: null },
      uTexel: { value: new THREE.Vector2() },
      uDepthThr: { value: 0.05 },
      uNormalThr: { value: 0.3 },
      uJump: { value: 1 },
      uIdEdge: { value: 0 },
      uFadeNear: { value: 20 },
      uFadeFar: { value: 150 },
      ...depthU(),
    });
    this.inkMat = mkMat(INK_FRAG, {
      tScene: { value: null },
      tEdge: { value: null },
      tDepth: { value: null },
      tBloom: { value: this.black },
      uTexel: { value: new THREE.Vector2() },
      uOutline: { value: 1 },
      uInk: { value: new THREE.Vector3() },
      uWidth: { value: 2.5 },
      uStrength: { value: 1 },
      uFarWidth: { value: 0.5 },
      uFarOpacity: { value: 0.45 },
      uDof: { value: 1 },
      uFocus: { value: 8 },
      uFocusRange: { value: 20 },
      uMaxBlur: { value: 10 },
      uBloom: { value: 0 },
      uBloomTint: { value: new THREE.Vector3(1, 1, 1) },
      uExposure: { value: 0 },
      uContrast: { value: 1 },
      uSaturation: { value: 1 },
      uLift: { value: new THREE.Vector3(0, 0, 0) },
      uGamma: { value: new THREE.Vector3(0.5, 0.5, 0.5) },
      uGain: { value: new THREE.Vector3(1, 1, 1) },
      uShadowTint: { value: new THREE.Vector3(0.5, 0.5, 0.5) },
      uHighTint: { value: new THREE.Vector3(0.5, 0.5, 0.5) },
      uSplit: { value: 0 },
      uWobble: { value: 0.35 },
      uSS: { value: 2 },
      uSSOff: { value: 0.5 },
      uSharpen: { value: 0 },
      uRes: { value: new THREE.Vector2(1080, 1920) },
      ...depthU(),
    });
    this.dofMat = mkMat(DOF_FRAG, {
      tColor: { value: null },
      uTexel: { value: new THREE.Vector2() },
      uMaxBlur: { value: 10 },
      uTaps: { value: dofTaps() },
    });
    this.preMat = mkMat(BLOOM_PREFILTER_FRAG, {
      tSrc: { value: null },
      uTexel: { value: new THREE.Vector2() },
      uThreshold: { value: 0.9 },
      uKnee: { value: 0.3 },
    });
    this.downMat = mkMat(DOWN_FRAG, { tSrc: { value: null }, uTexel: { value: new THREE.Vector2() } });
    this.upMat = mkMat(UP_FRAG, {
      tLow: { value: null },
      tHigh: { value: null },
      uTexel: { value: new THREE.Vector2() },
      uScatter: { value: 0.7 },
    });
    this.finalMat = mkMat(FINAL_FRAG, {
      tColor: { value: null },
      uVigAmount: { value: 0 },
      uVigSoft: { value: 0.5 },
      uVigColor: { value: new THREE.Vector3(0, 0, 0) },
      uGrain: { value: 0 },
      uFrame: { value: 0 },
      uRes: { value: new THREE.Vector2() },
    });
  }

  ss = 2;
  private alloc(w: number, h: number, ss: number) {
    if (w === this.w && h === this.h && ss === this.ss && this.sceneRT) return;
    this.ss = ss;
    this.disposeTargets();
    this.w = w;
    this.h = h;
    this.sceneRT = halfRT(w, h, { depthBuffer: true, samples: 4 });
    const depthTex = new THREE.DepthTexture(w * ss, h * ss, THREE.FloatType);
    this.normalRT = new THREE.WebGLRenderTarget(w * ss, h * ss, {
      type: THREE.UnsignedByteType,
      minFilter: THREE.NearestFilter,
      magFilter: THREE.NearestFilter,
      depthBuffer: true,
      depthTexture: depthTex,
    });
    this.edgeRT = new THREE.WebGLRenderTarget(w * ss, h * ss, {
      type: THREE.UnsignedByteType,
      minFilter: THREE.NearestFilter,
      magFilter: THREE.NearestFilter,
      depthBuffer: false,
    });
    this.inkRT = halfRT(w, h, { minFilter: THREE.NearestFilter, magFilter: THREE.NearestFilter });
    this.dofRT = halfRT(w, h);
    this.down = [];
    this.up = [];
    let lw = w,
      lh = h;
    for (let i = 0; i < BLOOM_LEVELS; i++) {
      lw = Math.max(1, Math.round(lw / 2));
      lh = Math.max(1, Math.round(lh / 2));
      this.down.push(halfRT(lw, lh));
      this.up.push(halfRT(lw, lh));
    }
  }

  private disposeTargets() {
    [this.sceneRT, this.normalRT, this.edgeRT, this.inkRT, this.dofRT, ...this.down, ...this.up].forEach((t) => {
      if (!t) return;
      t.depthTexture?.dispose();
      t.dispose();
    });
  }

  dispose() {
    this.disposeTargets();
    [this.edgeMat, this.inkMat, this.dofMat, this.preMat, this.downMat, this.upMat, this.finalMat].forEach((m) => m.dispose());
    this.normalMats.forEach((m) => m.dispose());
    this.quad.geometry.dispose();
    this.black.dispose();
  }

  private blit(gl: THREE.WebGLRenderer, mat: Mat, target: THREE.WebGLRenderTarget | null) {
    this.quad.material = mat;
    gl.setRenderTarget(target);
    gl.render(this.quadScene, this.quadCam);
  }

  private normalMatFor(side: THREE.Side, flat: boolean): THREE.MeshNormalMaterial {
    const key = side * 2 + (flat ? 1 : 0);
    let m = this.normalMats.get(key);
    if (!m) {
      m = new THREE.MeshNormalMaterial({ side, flatShading: flat });
      this.normalMats.set(key, m);
    }
    return m;
  }

  /** with outline.idEdges: one normal material per object, its id in alpha (0.52..0.99; > 0.5 keeps the "geometry
   * here" mask), so the edge pass can ink every boundary between two objects solidly, without depending on a depth
   * threshold. Same shader program for all of them (only the opacity uniform differs). */
  private idMats = new Map<string, THREE.MeshNormalMaterial>();
  private idMatFor(side: THREE.Side, flat: boolean, objId: number): THREE.MeshNormalMaterial {
    // keyed by the id's alpha step (120 values), not the object: sets remount every shot, so a per-object cache
    // would grow without bound (Chrome runs out of memory)
    const step = Math.round(((objId * 0.6180339887) % 1) * 119) + 1;
    const key = `${side}:${flat ? 1 : 0}:${step}`;
    let m = this.idMats.get(key);
    if (!m) {
      // transparent + NoBlending: three only writes the material alpha when the material is not "OPAQUE" (an opaque material
      // forces alpha 1); NoBlending writes it straight, depthWrite stays on
      m = new THREE.MeshNormalMaterial({ side, flatShading: flat, transparent: true, blending: THREE.NoBlending });
      m.opacity = 0.52 + step / 255;
      this.idMats.set(key, m);
    }
    return m;
  }

  /** with outline.clothFlat: double-sided surfaces (curtains, cloth, paper, leaves) get one flat normal in the normal
   * pass. Their folds flip front/back facing row by row of the mesh, which inks as a dotted line that crawls; now
   * only their silhouettes (depth / object id) are inked. */
  private clothMats = new Map<number, THREE.MeshBasicMaterial>();
  private clothMatFor(objId: number): THREE.MeshBasicMaterial {
    const step = objId >= 0 ? Math.round(((objId * 0.6180339887) % 1) * 119) + 1 : 0;
    let m = this.clothMats.get(step);
    if (!m) {
      m = new THREE.MeshBasicMaterial({ side: THREE.DoubleSide, transparent: true, blending: THREE.NoBlending, toneMapped: false });
      m.color.setRGB(0.5, 0.5, 1.0, THREE.LinearSRGBColorSpace);
      m.opacity = step ? 0.52 + step / 255 : 1;
      this.clothMats.set(step, m);
    }
    return m;
  }

  private flatMatFor(src: THREE.ShaderMaterial): THREE.ShaderMaterial {
    let m = this.flatMats.get(src);
    if (!m) {
      m = new THREE.ShaderMaterial({
        vertexShader: src.vertexShader,
        fragmentShader: FLAT_NORMAL_FRAG,
        uniforms: src.uniforms,
        defines: src.defines,
        side: src.side,
        glslVersion: src.glslVersion,
      });
      // RawShaderMaterial sources need their own precision header; fall back to a plain
      // vertex shader for those
      this.flatMats.set(src, m);
    }
    return m;
  }

  /** drawn cut-out cards (material.userData.cutout): the card writes depth, a flat normal and its object id only where
   * its texture is opaque, so scenery ink never draws across the drawing and the card gets a silhouette line */
  private cutoutMats = new Map<string, THREE.ShaderMaterial>();
  private cutoutMatFor(map: THREE.Texture, objId: number): THREE.ShaderMaterial {
    const step = objId >= 0 ? Math.round(((objId * 0.6180339887) % 1) * 119) + 1 : 60;
    const key = `${map.uuid}:${step}`;
    let m = this.cutoutMats.get(key);
    if (!m) {
      if (this.cutoutMats.size > 300) this.cutoutMats.clear();
      // only the texture alpha is read: the drawing's colours must not leak into the normal buffer (they would ink as edges)
      m = new THREE.ShaderMaterial({
        uniforms: { map: { value: map }, idA: { value: 0.52 + step / 255 } },
        vertexShader: "varying vec2 vUv; void main(){ vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }",
        fragmentShader: "uniform sampler2D map; uniform float idA; varying vec2 vUv; void main(){ if (texture2D(map, vUv).a < 0.4) discard; gl_FragColor = vec4(0.5, 0.5, 1.0, idA); }",
        side: THREE.DoubleSide,
        transparent: true,
        blending: THREE.NoBlending,
        toneMapped: false,
      });
      this.cutoutMats.set(key, m);
    }
    return m;
  }

  /** decide what an object looks like in the normal/depth pass */
  private outlineMaterial(mat: THREE.Material, objId = -1, clothFlat = false): THREE.Material | null {
    if (!mat.visible) return null;
    if (mat.transparent || !mat.depthWrite || !mat.colorWrite) return null;
    if ((mat as THREE.SpriteMaterial).isSpriteMaterial || (mat as THREE.PointsMaterial).isPointsMaterial) return null;
    if ((mat as THREE.LineBasicMaterial).isLineBasicMaterial) return null;
    if ((mat as THREE.RawShaderMaterial).isRawShaderMaterial) return null;
    // inverted-hull outlines (BackSide unlit shells) would double the ink: skip them
    if ((mat as THREE.MeshBasicMaterial).isMeshBasicMaterial && mat.side === THREE.BackSide) return null;
    if ((mat as THREE.ShaderMaterial).isShaderMaterial) return this.flatMatFor(mat as THREE.ShaderMaterial);
    if (mat.userData && mat.userData.cutout && (mat as THREE.MeshBasicMaterial).map) return this.cutoutMatFor((mat as THREE.MeshBasicMaterial).map!, objId);
    if (mat.alphaTest > 0 && ((mat as THREE.MeshStandardMaterial).map || (mat as THREE.MeshStandardMaterial).alphaMap)) return null;
    const flat = !!(mat as THREE.MeshStandardMaterial).flatShading;
    if (clothFlat && mat.side === THREE.DoubleSide) return this.clothMatFor(objId);
    return objId >= 0 ? this.idMatFor(mat.side, flat, objId) : this.normalMatFor(mat.side, flat);
  }

  render(gl: THREE.WebGLRenderer, scene: THREE.Scene, camera: THREE.Camera, s: PostSettings, frame: number) {
    const size = gl.getDrawingBufferSize(new THREE.Vector2());
    const w = Math.max(1, Math.floor(size.x));
    const h = Math.max(1, Math.floor(size.y));
    const ss = s.outline.supersample === 1 ? 1 : 2;
    this.alloc(w, h, ss);
    const scale = w / 1080; // settings are in px at 1080 width
    const texel = new THREE.Vector2(1 / w, 1 / h);

    const prevTarget = gl.getRenderTarget();
    const prevAutoClear = gl.autoClear;
    const prevClear = new THREE.Color();
    gl.getClearColor(prevClear);
    const prevAlpha = gl.getClearAlpha();
    const prevShadowAuto = gl.shadowMap.autoUpdate;
    gl.autoClear = true;

    // 1. color pass
    gl.setRenderTarget(this.sceneRT);
    gl.clear(true, true, true);
    gl.render(scene, camera);

    const cam = camera as THREE.PerspectiveCamera;
    const near = cam.near ?? 0.1;
    const far = cam.far ?? 1000;
    const persp = (camera as THREE.PerspectiveCamera).isPerspectiveCamera ? 1 : 0;

    const needDepth = s.outline.enabled || s.dof.enabled;
    if (needDepth) {
      // 2. normal + depth pass
      const swapped: { o: THREE.Mesh; m: THREE.Material | THREE.Material[] }[] = [];
      const minPx = s.outline.minPx ?? 0;
      let idN = 1;
      const pc = camera as THREE.PerspectiveCamera;
      const pxPerUnit = pc.isPerspectiveCamera ? (h / 2) / Math.tan((pc.fov * Math.PI) / 360) : 0;
      const camPos = new THREE.Vector3().setFromMatrixPosition(camera.matrixWorld);
      const tmpBox = new THREE.Box3();
      const tmpV = new THREE.Vector3();
      const tmpS = new THREE.Vector3();
      const thinPx = (o: THREE.Mesh) => {
        if (!pxPerUnit || !o.geometry) return Infinity;
        const g = o.geometry as THREE.BufferGeometry & { parameters?: Record<string, number> };
        if (!g.boundingBox) g.computeBoundingBox();
        o.getWorldScale(tmpS);
        const sc = Math.max(Math.abs(tmpS.x), Math.abs(tmpS.y), Math.abs(tmpS.z));
        const pr = g.parameters;
        let thick: number;
        if (pr && (pr.radius !== undefined || pr.radiusTop !== undefined) && pr.tubularSegments !== undefined) thick = 2 * pr.radius * sc; // tube
        else if (pr && pr.radiusTop !== undefined) thick = 2 * Math.max(pr.radiusTop, pr.radiusBottom ?? 0) * sc; // cylinder
        else {
          // a stick has TWO small extents (a sheet only one): the middle extent of the local box
          g.boundingBox!.getSize(tmpV);
          const e = [tmpV.x * Math.abs(tmpS.x), tmpV.y * Math.abs(tmpS.y), tmpV.z * Math.abs(tmpS.z)].sort((a, b) => a - b);
          thick = e[1];
        }
        tmpBox.copy(g.boundingBox!).applyMatrix4(o.matrixWorld);
        const d = Math.max(0.05, tmpBox.distanceToPoint(camPos));
        return (thick / d) * pxPerUnit;
      };
      const hidden: THREE.Object3D[] = [];
      scene.traverseVisible((o) => {
        const anyO = o as THREE.Mesh;
        if (o.userData && o.userData.outline === false) {
          hidden.push(o);
          return;
        }
        if ((o as THREE.Sprite).isSprite || (o as THREE.Points).isPoints || (o as THREE.Line).isLine) {
          hidden.push(o);
          return;
        }
        if (!anyO.isMesh) return;
        // sub-pixel-thin objects (a 3 cm stem 6 m away) rasterize as broken dashes in the depth/normal buffers and
        // their ink twinkles as soon as anything moves: no ink below outline.minPx of projected thickness
        if (minPx > 0 && thinPx(anyO) < minPx) {
          hidden.push(o);
          return;
        }
        const m = anyO.material;
        if (Array.isArray(m)) {
          const repl = m.map((x) => this.outlineMaterial(x, -1, !!s.outline.clothFlat));
          if (repl.every((x) => x === null)) {
            hidden.push(o);
            return;
          }
          swapped.push({ o: anyO, m });
          // null entries -> an invisible material
          anyO.material = repl.map((x) => x ?? HIDDEN_MAT);
        } else {
          // ids numbered in traversal order each frame (Object3D.id is a global counter: it differs per render tab)
          const r = this.outlineMaterial(m, (s.outline.idEdges ?? 0) > 0 ? idN++ : -1, !!s.outline.clothFlat);
          if (!r) {
            hidden.push(o);
            return;
          }
          swapped.push({ o: anyO, m });
          anyO.material = r;
        }
      });
      // hide after traversal (traverseVisible would skip children otherwise; that is fine)
      hidden.forEach((o) => (o.visible = false));
      const bg = scene.background;
      const fog = scene.fog;
      const env = scene.environment;
      scene.background = null;
      scene.fog = null;
      gl.shadowMap.autoUpdate = false;
      gl.setClearColor(0x8080ff, 0);
      gl.setRenderTarget(this.normalRT);
      gl.clear(true, true, true);
      gl.render(scene, camera);
      // restore
      swapped.forEach(({ o, m }) => (o.material = m));
      hidden.forEach((o) => (o.visible = true));
      scene.background = bg;
      scene.fog = fog;
      scene.environment = env;
      gl.shadowMap.autoUpdate = prevShadowAuto;
      gl.setClearColor(prevClear, prevAlpha);
    }

    const setDepthU = (m: Mat) => {
      m.uniforms.uNear.value = near;
      m.uniforms.uFar.value = far;
      m.uniforms.uPersp.value = persp;
    };

    // 3. edges
    if (s.outline.enabled) {
      const u = this.edgeMat.uniforms;
      u.tNormal.value = this.normalRT.texture;
      u.tDepth.value = this.normalRT.depthTexture;
      u.uTexel.value.set(1 / (w * ss), 1 / (h * ss));
      u.uDepthThr.value = s.outline.depthThreshold;
      u.uNormalThr.value = s.outline.normalThreshold;
      u.uJump.value = s.outline.jumpEdges ?? 1;
      u.uIdEdge.value = s.outline.idEdges ?? 0;
      u.uFadeNear.value = s.outline.fadeNear ?? 25;
      u.uFadeFar.value = s.outline.fadeFar ?? 160;
      setDepthU(this.edgeMat);
      this.blit(gl, this.edgeMat, this.edgeRT);
    }

    // 4. bloom from the HDR color pass
    let bloomTex: THREE.Texture = this.black;
    if (s.bloom.enabled && s.bloom.strength > 0) {
      const pu = this.preMat.uniforms;
      pu.tSrc.value = this.sceneRT.texture;
      pu.uTexel.value.copy(texel);
      pu.uThreshold.value = s.bloom.threshold;
      pu.uKnee.value = Math.max(0.05, s.bloom.threshold * 0.5);
      this.blit(gl, this.preMat, this.down[0]);
      const radius = Math.max(4, s.bloom.radiusPx * scale);
      // level i (0-based) is at 1/2^(i+1) resolution and blurs roughly 2^(i+2) px
      const levels = Math.max(2, Math.min(BLOOM_LEVELS, Math.ceil(Math.log2(radius / 2))));
      for (let i = 1; i < levels; i++) {
        const du = this.downMat.uniforms;
        du.tSrc.value = this.down[i - 1].texture;
        du.uTexel.value.set(1 / this.down[i - 1].width, 1 / this.down[i - 1].height);
        this.blit(gl, this.downMat, this.down[i]);
      }
      let low = this.down[levels - 1];
      for (let i = levels - 2; i >= 0; i--) {
        const uu = this.upMat.uniforms;
        uu.tLow.value = low.texture;
        uu.tHigh.value = this.down[i].texture;
        uu.uTexel.value.set(1 / low.width, 1 / low.height);
        uu.uScatter.value = s.bloom.scatter ?? 0.72;
        this.blit(gl, this.upMat, this.up[i]);
        low = this.up[i];
      }
      bloomTex = low.texture;
    }

    // 5. grade + ink + coc (display space)
    {
      const u = this.inkMat.uniforms;
      const g = s.grade;
      u.tScene.value = this.sceneRT.texture;
      u.tEdge.value = this.edgeRT.texture;
      u.tDepth.value = this.normalRT.depthTexture;
      u.tBloom.value = bloomTex;
      u.uTexel.value.copy(texel);
      u.uOutline.value = s.outline.enabled ? 1 : 0;
      u.uInk.value.copy(v3(hexToRgb(s.outline.color)));
      u.uWidth.value = Math.min(8.5, s.outline.widthPx * scale);
      u.uStrength.value = s.outline.strength;
      u.uFarWidth.value = s.outline.farWidth ?? 0.55;
      u.uFarOpacity.value = s.outline.farOpacity ?? 0.5;
      u.uDof.value = s.dof.enabled ? 1 : 0;
      u.uFocus.value = s.dof.focusDistance;
      u.uFocusRange.value = s.dof.focusRange;
      u.uMaxBlur.value = s.dof.maxBlurPx * scale;
      u.uBloom.value = s.bloom.enabled ? s.bloom.strength : 0;
      u.uBloomTint.value.copy(v3(hexToRgb(s.bloom.tint ?? "#ffffff")));
      u.uExposure.value = g.exposure;
      u.uContrast.value = g.contrast;
      u.uSaturation.value = g.saturation;
      u.uLift.value.copy(v3(hexToRgb(g.lift)));
      u.uGamma.value.copy(v3(hexToRgb(g.gamma)));
      u.uGain.value.copy(v3(hexToRgb(g.gain)));
      u.uShadowTint.value.copy(v3(hexToRgb(g.shadowTint)));
      u.uHighTint.value.copy(v3(hexToRgb(g.highlightTint)));
      u.uSplit.value = g.splitAmount;
      u.uWobble.value = s.outline.wobble ?? 0.35;
      u.uSS.value = ss;
      u.uSSOff.value = ss === 2 ? 0.5 : 0;
      u.uSharpen.value = g.sharpen ?? 0;
      u.uRes.value.set(w, h);
      setDepthU(this.inkMat);
      this.blit(gl, this.inkMat, this.inkRT);
    }
    let colorTex: THREE.Texture = this.inkRT.texture;

    // 6. DOF
    if (s.dof.enabled && s.dof.maxBlurPx > 0.3) {
      const u = this.dofMat.uniforms;
      u.tColor.value = this.inkRT.texture;
      u.uTexel.value.copy(texel);
      u.uMaxBlur.value = s.dof.maxBlurPx * scale;
      this.blit(gl, this.dofMat, this.dofRT);
      colorTex = this.dofRT.texture;
    }

    // 7. final: vignette, grain, dither -> canvas
    const fu = this.finalMat.uniforms;
    fu.tColor.value = colorTex;
    fu.uVigAmount.value = s.vignette.amount;
    fu.uVigSoft.value = s.vignette.softness;
    fu.uVigColor.value.copy(v3(hexToRgb(s.vignette.color)));
    fu.uGrain.value = s.grain;
    fu.uFrame.value = frame;
    fu.uRes.value.set(w, h);
    this.blit(gl, this.finalMat, null);

    gl.setRenderTarget(prevTarget);
    gl.autoClear = prevAutoClear;
  }
}

const HIDDEN_MAT = new THREE.MeshBasicMaterial({ visible: false });
```

### `template/src/inkbeat/post/shaders.ts`
*450 lines · 18,858 bytes*

```typescript
import * as THREE from "three";
// GLSL for the PostFX pipeline. All passes are fullscreen triangles drawn with
// THREE.ShaderMaterial (WebGL2 / GLSL ES 3.00 via three's prefix, so texture2D/gl_FragColor work).

export const FULLSCREEN_VERT = /* glsl */ `
varying vec2 vUv;
void main() {
  vUv = uv;
  gl_Position = vec4(position.xy, 0.0, 1.0);
}`;

// Shared helpers: depth buffer value -> positive view distance.
const DEPTH_HELPERS = /* glsl */ `
uniform float uNear;
uniform float uFar;
uniform float uPersp;
float viewDist(float d) {
  if (uPersp > 0.5) {
    // perspectiveDepthToViewZ, negated (positive distance)
    return (uNear * uFar) / ((uFar - uNear) * d - uFar) * -1.0;
  }
  return uNear + d * (uFar - uNear);
}
`;

// ---------------------------------------------------------------------------
// 1. Edge detection on the normal+depth buffer.
//    Output: r = edge strength (1px line, drawn on the NEAR side of a silhouette),
//            g = distance fade 0 (near) .. 1 (far), b = unused, a = 1.
// Depth test: second derivative of 1/z (which is affine in screen space for planes, so slanted
// floors and walls produce no false lines), relative to 1/z at the center (scale-invariant).
export const EDGE_FRAG = /* glsl */ `
precision highp float;
varying vec2 vUv;
uniform sampler2D tNormal;
uniform sampler2D tDepth;
uniform vec2 uTexel;
uniform float uDepthThr;
uniform float uNormalThr;
uniform float uJump;
uniform float uIdEdge;
uniform float uFadeNear;
uniform float uFadeFar;
${DEPTH_HELPERS}

float invZ(vec2 uv) {
  float d = texture2D(tDepth, uv).x;
  if (d >= 0.999999) return 0.0;   // background (cleared depth): treat as infinitely far
  return 1.0 / max(viewDist(d), 1e-4);
}
vec4 nrm(vec2 uv) {
  vec4 n = texture2D(tNormal, uv);
  return vec4(n.xyz * 2.0 - 1.0, n.a);
}

void main() {
  float wc = invZ(vUv);
  vec4 nc = nrm(vUv);
  float edge = 0.0;
  if (nc.a > 0.5 && wc > 0.0) {
    // --- depth: near side of silhouettes
    vec2 dirs[4];
    dirs[0] = vec2(1.0, 0.0); dirs[1] = vec2(0.0, 1.0); dirs[2] = vec2(1.0, 1.0); dirs[3] = vec2(1.0, -1.0);
    float dEdge = 0.0;
    for (int i = 0; i < 4; i++) {
      vec2 o = dirs[i] * uTexel;
      float wa = invZ(vUv + o);
      float wb = invZ(vUv - o);
      // center nearer than the average of its neighbors -> negative second derivative
      float lap = (2.0 * wc - wa - wb) / wc;
      // also a hard one-sided jump (thin objects in front of far background)
      float jump = max(wc - wa, wc - wb) / wc * uJump;
      float k = (i >= 2) ? 0.85 : 1.0;
      dEdge = max(dEdge, k * max(lap * 0.5, jump));
    }
    float depthEdge = smoothstep(uDepthThr, uDepthThr * 1.8, dEdge);

    // --- normals: creases. Compare with the right and down neighbors (1px, one-sided),
    // and only against geometry that is not clearly farther (that case is a silhouette).
    float nEdge = 0.0;
    vec2 offs[2];
    offs[0] = vec2(1.0, 0.0); offs[1] = vec2(0.0, 1.0);
    for (int i = 0; i < 2; i++) {
      vec2 uv2 = vUv + offs[i] * uTexel;
      vec4 nb = nrm(uv2);
      if (nb.a < 0.5) continue;
      float wb = invZ(uv2);
      float diff = 1.0 - dot(normalize(nc.xyz), normalize(nb.xyz));
      float sameDepth = 1.0 - smoothstep(0.03, 0.12, abs(wb - wc) / wc);
      nEdge = max(nEdge, diff * sameDepth);
    }
    float normalEdge = smoothstep(uNormalThr, uNormalThr * 1.6 + 0.02, nEdge);
    edge = max(depthEdge, normalEdge);
    // --- object boundaries: the neighbor belongs to another object (id in the normal pass alpha) and is not
    // nearer -> ink on this side. Solid along the whole boundary, no threshold to hover around.
    if (uIdEdge > 0.0) {
      vec2 io[4];
      io[0] = vec2(1.0, 0.0); io[1] = vec2(-1.0, 0.0); io[2] = vec2(0.0, 1.0); io[3] = vec2(0.0, -1.0);
      float idE = 0.0;
      for (int i = 0; i < 4; i++) {
        vec2 uv2 = vUv + io[i] * uTexel;
        vec4 nb = nrm(uv2);
        if (nb.a < 0.5 || abs(nb.a - nc.a) < 0.002) continue;
        if (invZ(uv2) <= wc * 1.0005) idE = 1.0;
      }
      edge = max(edge, idE * uIdEdge);
    }
  }
  float dist = wc > 0.0 ? 1.0 / wc : uFar;
  float fade = smoothstep(uFadeNear, uFadeFar, dist);
  gl_FragColor = vec4(edge, fade, 0.0, 1.0);
}`;

// ---------------------------------------------------------------------------
// 2. Grade + ink: bloom add, exposure, highlight shoulder, sRGB encode, contrast, lift/gamma/gain,
//    saturation, split toning (all in display space), then the ink lines are drawn ON TOP of the
//    graded image (so they keep their exact color), and the signed circle of confusion (px,
//    negative = in front of the focus) is written to alpha for the DOF pass.
export const INK_FRAG = /* glsl */ `
precision highp float;
varying vec2 vUv;
uniform sampler2D tScene;
uniform sampler2D tEdge;
uniform sampler2D tDepth;
uniform sampler2D tBloom;
uniform vec2 uTexel;
uniform float uOutline;      // 0/1
uniform vec3 uInk;           // display (sRGB) color
uniform float uWidth;        // px, already scaled to the render size
uniform float uStrength;
uniform float uFarWidth;
uniform float uFarOpacity;
uniform float uDof;          // 0/1
uniform float uFocus;
uniform float uFocusRange;
uniform float uMaxBlur;      // px, scaled
uniform float uBloom;        // strength (0 = off)
uniform vec3 uBloomTint;
uniform float uExposure;
uniform float uContrast;
uniform float uSaturation;
uniform vec3 uLift;
uniform vec3 uGamma;
uniform vec3 uGain;
uniform vec3 uShadowTint;
uniform vec3 uHighTint;
uniform float uSplit;
uniform float uWobble;
uniform float uSharpen;
uniform vec2 uRes;
${DEPTH_HELPERS}

const int MAXI = 9;
uniform float uSS;      // edge-mask supersampling (1 or 2)
uniform float uSSOff;   // 0 for 1x, 0.5 for 2x (texel-center offset)

// Hash without Sine (c) 2014 David Hoskins, MIT; see THIRD_PARTY_NOTICES.md
float hash12(vec2 p) {
  vec3 p3 = fract(vec3(p.xyx) * 0.1031);
  p3 += dot(p3, p3.yzx + 33.33);
  return fract((p3.x + p3.y) * p3.z);
}
float vnoise(vec2 p) {
  vec2 i = floor(p), f = fract(p);
  vec2 u = f * f * (3.0 - 2.0 * f);
  return mix(mix(hash12(i), hash12(i + vec2(1, 0)), u.x), mix(hash12(i + vec2(0, 1)), hash12(i + vec2(1, 1)), u.x), u.y);
}

float luma(vec3 c) { return dot(c, vec3(0.2126, 0.7152, 0.0722)); }
vec3 toSRGB(vec3 c) {
  c = max(c, vec3(0.0));
  vec3 lo = c * 12.92;
  vec3 hi = 1.055 * pow(c, vec3(1.0 / 2.4)) - 0.055;
  return mix(lo, hi, step(vec3(0.0031308), c));
}
// soft shoulder: linear up to 0.8, then rolls off toward 1
vec3 shoulder(vec3 x) {
  vec3 t = max(x - 0.8, 0.0);
  vec3 r = 0.8 + 0.2 * (1.0 - exp(-t / 0.2));
  return mix(x, r, step(0.8, x));
}

// uLiq: 0..1, how much of this pixel is "thick dark liquid" (core/liquid.tsx marks it with scene alpha 0.4). Liquids
// keep their own dark floor: the mood lift (which turns a near-black into a mid plum-brown) mostly skips them.
float uLiq = 0.0;
vec3 grade(vec3 c) {
  c *= exp2(uExposure);
  // highlight shoulder on the max channel (keeps hue), then per channel
  float M = max(c.r, max(c.g, c.b));
  float Ms = shoulder(vec3(M)).x;
  vec3 hue = c * ((M > 1e-5) ? Ms / M : 1.0);
  // over-exposed practicals burn toward a cream-white core
  float burn = clamp((M - 1.0) / 3.0, 0.0, 0.75);
  c = mix(hue, vec3(Ms) * vec3(1.0, 0.97, 0.9), burn);
  c = toSRGB(c);
  // contrast on luminance (does not over-saturate): stretch around 0.46 blended with a smooth S,
  // applied half as a ratio and half additively so dark saturated colors stay rich
  float Lc = clamp(luma(c), 0.0, 1.0);
  float Ll = (Lc - 0.46) * uContrast + 0.46;
  float Ls2 = Lc * Lc * (3.0 - 2.0 * Lc);
  float Lt = clamp(mix(Ll, Ls2, clamp((uContrast - 1.0) * 0.8, 0.0, 0.6)), 0.0, 1.0);
  vec3 cr = c * (Lt / max(Lc, 1e-4));
  vec3 ca = c + (Lt - Lc);
  c = clamp(mix(cr, ca, 0.5), 0.0, 1.0);
  // lift / gamma / gain. lift neutral #000, gamma neutral #808080 (maps 0.5 -> value), gain neutral #fff
  c = c * uGain + uLift * (1.0 - 0.88 * uLiq) * (1.0 - c);
  c = clamp(c, 0.0, 1.0);
  vec3 gExp = log(vec3(0.5)) / log(clamp(uGamma, vec3(0.02), vec3(0.98)));
  c = pow(c, gExp);
  // saturation (luma preserving)
  float l2 = luma(c);
  c = mix(vec3(l2), c, uSaturation);
  // split toning: chroma of the tint colors added by luminance band
  float l3 = clamp(luma(c), 0.0, 1.0);
  float wS = 1.0 - smoothstep(0.05, 0.5, l3);
  float wH = smoothstep(0.55, 1.0, l3);
  c += (uShadowTint - luma(uShadowTint)) * uSplit * wS;
  c += (uHighTint - luma(uHighTint)) * uSplit * wH;
  return clamp(c, 0.0, 1.0);
}

void main() {
  vec4 scene0 = texture2D(tScene, vUv);
  vec3 col = scene0.rgb;
  // liquid marker (alpha 0.4; MSAA edges against alpha 1 resolve in between; the clear color has alpha 0)
  uLiq = clamp((1.0 - scene0.a) / 0.6, 0.0, 1.0) * step(0.2, scene0.a);
  if (uSharpen > 0.0) {
    // local contrast ("clarity"): luminance unsharp mask, radius ~2.5 px
    vec3 b = vec3(0.0);
    b += texture2D(tScene, vUv + vec2( 2.5,  0.0) * uTexel).rgb;
    b += texture2D(tScene, vUv + vec2(-2.5,  0.0) * uTexel).rgb;
    b += texture2D(tScene, vUv + vec2( 0.0,  2.5) * uTexel).rgb;
    b += texture2D(tScene, vUv + vec2( 0.0, -2.5) * uTexel).rgb;
    b += texture2D(tScene, vUv + vec2( 1.8,  1.8) * uTexel).rgb;
    b += texture2D(tScene, vUv + vec2(-1.8,  1.8) * uTexel).rgb;
    b += texture2D(tScene, vUv + vec2( 1.8, -1.8) * uTexel).rgb;
    b += texture2D(tScene, vUv + vec2(-1.8, -1.8) * uTexel).rgb;
    b /= 8.0;
    float l0 = luma(col), lb = luma(b);
    float k = clamp(1.0 + uSharpen * (l0 - lb) / max(lb + 0.05, 1e-3), 0.6, 1.6);
    col *= k;
  }
  if (uBloom > 0.0) col += texture2D(tBloom, vUv).rgb * uBloom * uBloomTint;
  col = grade(col);
  if (uOutline > 0.5) {
    float ink = 0.0;
    // hand-inked variation: slow noise along the frame modulates width and density
    vec2 px = vUv * vec2(1080.0, 1080.0 * uRes.y / uRes.x);
    float nz = vnoise(px / 46.0) * 0.65 + vnoise(px / 13.0 + 7.3) * 0.35;
    float wMul = 1.0 + uWobble * (nz - 0.5) * 1.3;
    // the edge mask may be supersampled (uSS = 2): march its texel centers in 1x-pixel units,
    // so the ink is a distance field to a half-pixel-accurate line (anti-aliased)
    float wMax = uWidth * wMul;
    float dMax = wMax * 0.5 + 0.75;
    for (int y = -MAXI; y <= MAXI; y++) {
      for (int x = -MAXI; x <= MAXI; x++) {
        vec2 o = (vec2(float(x), float(y)) + uSSOff) / uSS;
        float d = length(o);
        if (d > dMax) continue;
        vec4 e = texture2D(tEdge, vUv + o * uTexel);
        if (e.r <= 0.001) continue;
        float w = wMax * mix(1.0, uFarWidth, e.g);
        float cov = clamp(w * 0.5 - d + 0.5, 0.0, 1.0);
        ink = max(ink, cov * e.r * mix(1.0, uFarOpacity, e.g));
      }
    }
    col = mix(col, uInk, clamp(ink * uStrength, 0.0, 1.0));
  }
  float coc = 0.0;
  if (uDof > 0.5) {
    float d = texture2D(tDepth, vUv).x;
    float z = d >= 0.999999 ? 1e6 : viewDist(d);
    // thin-lens CoC |1 - f/z|, normalized so that z = focus + focusRange gives the full blur
    float f = max(uFocus, 0.01);
    float norm = 1.0 - f / (f + max(uFocusRange, 0.01));
    float c = (1.0 - f / max(z, 0.001)) / max(norm, 1e-3);
    // small sharp zone around the focus
    float s = sign(c) * max(abs(c) - 0.06, 0.0) / 0.94;
    coc = clamp(s, -1.6, 1.0) * uMaxBlur;
  }
  gl_FragColor = vec4(col, coc);
}`;

// ---------------------------------------------------------------------------
// 3. Depth of field: a scatter-as-gather over a fixed disk of taps.
//    Each tap is a neighbor pixel whose own blur disk (|signed CoC| in alpha) may or may not reach this
//    pixel. A neighbor that lies BEHIND this pixel may only spread as far as this pixel's own blur, so a
//    sharp foreground keeps its edge against a blurred background; a neighbor IN FRONT spreads by its full
//    blur, so an out-of-focus foreground softly covers what is behind it. Each tap's weight is divided by its
//    blur area, so a wide, soft disk does not outweigh a small, sharp one. The tap table (DOF_TAP_COUNT
//    points on a golden-angle spiral, unit radius, radius in z) is built once in TypeScript: dofTaps().
export const DOF_TAP_COUNT = 64;
export const dofTaps = (n = DOF_TAP_COUNT) =>
  Array.from({ length: n }, (_, i) => {
    const rad = Math.sqrt((i + 0.5) / n);
    const ang = i * 2.399963229728653; // the golden angle
    return new THREE.Vector3(rad * Math.cos(ang), rad * Math.sin(ang), rad);
  });
export const DOF_FRAG = /* glsl */ `
precision highp float;
varying vec2 vUv;
uniform sampler2D tColor;            // rgb + signed CoC in px (alpha); negative = in front of the focus
uniform vec2 uTexel;
uniform float uMaxBlur;              // px: the gather disk radius
uniform vec3 uTaps[${DOF_TAP_COUNT}];       // unit disk offsets (xy) and their radius (z)

// how much of a neighbor's blur disk (radius px) covers a point at distance dist px; soft over 1 px
float reach(float radius, float dist) {
  return clamp(radius - dist + 1.0, 0.0, 1.0);
}

void main() {
  vec4 here = texture2D(tColor, vUv);
  float hereBlur = abs(here.a);
  // the pixel itself, weighted by the inverse of its blur area like every tap
  float hereW = 1.0 / max(hereBlur * hereBlur, 1.0);
  vec3 sum = here.rgb * hereW;
  float wsum = hereW;
  for (int k = 0; k < ${DOF_TAP_COUNT}; k++) {
    vec3 tap = uTaps[k];
    float dist = tap.z * uMaxBlur;
    vec4 nb = texture2D(tColor, vUv + tap.xy * uMaxBlur * uTexel);
    float nbBlur = abs(nb.a);
    // nb.a > here.a: the neighbor is farther away than this pixel -> clamp its spread to this pixel's blur
    float spread = nb.a > here.a ? min(nbBlur, hereBlur) : nbBlur;
    float w = reach(spread, dist) / max(nbBlur * nbBlur, 1.0);
    sum += nb.rgb * w;
    wsum += w;
  }
  gl_FragColor = vec4(sum / wsum, here.a);
}`;

// ---------------------------------------------------------------------------
// 4. Bloom: prefilter (soft-knee threshold) + 13-tap downsample, then tent upsample.
export const BLOOM_PREFILTER_FRAG = /* glsl */ `
precision highp float;
varying vec2 vUv;
uniform sampler2D tSrc;
uniform vec2 uTexel;          // texel of the SOURCE
uniform float uThreshold;
uniform float uKnee;
vec3 tap(vec2 o) { return texture2D(tSrc, vUv + o * uTexel).rgb; }
void main() {
  // 13-tap (Jimenez 2014) downsample
  vec3 a = tap(vec2(-2.0, -2.0)), b = tap(vec2(0.0, -2.0)), c = tap(vec2(2.0, -2.0));
  vec3 d = tap(vec2(-1.0, -1.0)), e = tap(vec2(1.0, -1.0));
  vec3 f = tap(vec2(-2.0, 0.0)), g = tap(vec2(0.0, 0.0)), h = tap(vec2(2.0, 0.0));
  vec3 i = tap(vec2(-1.0, 1.0)), j = tap(vec2(1.0, 1.0));
  vec3 k = tap(vec2(-2.0, 2.0)), l = tap(vec2(0.0, 2.0)), m = tap(vec2(2.0, 2.0));
  vec3 col = (d + e + i + j) * 0.125 + (a + b + f + g) * 0.03125 + (b + c + g + h) * 0.03125
           + (f + g + k + l) * 0.03125 + (g + h + l + m) * 0.03125;
  float br = max(col.r, max(col.g, col.b));
  float soft = clamp(br - uThreshold + uKnee, 0.0, 2.0 * uKnee);
  soft = soft * soft / (4.0 * uKnee + 1e-4);
  float contrib = max(soft, br - uThreshold) / max(br, 1e-4);
  col *= contrib;
  col = min(col, vec3(40.0));
  gl_FragColor = vec4(col, 1.0);
}`;

export const DOWN_FRAG = /* glsl */ `
precision highp float;
varying vec2 vUv;
uniform sampler2D tSrc;
uniform vec2 uTexel;
vec3 tap(vec2 o) { return texture2D(tSrc, vUv + o * uTexel).rgb; }
void main() {
  vec3 a = tap(vec2(-2.0, -2.0)), b = tap(vec2(0.0, -2.0)), c = tap(vec2(2.0, -2.0));
  vec3 d = tap(vec2(-1.0, -1.0)), e = tap(vec2(1.0, -1.0));
  vec3 f = tap(vec2(-2.0, 0.0)), g = tap(vec2(0.0, 0.0)), h = tap(vec2(2.0, 0.0));
  vec3 i = tap(vec2(-1.0, 1.0)), j = tap(vec2(1.0, 1.0));
  vec3 k = tap(vec2(-2.0, 2.0)), l = tap(vec2(0.0, 2.0)), m = tap(vec2(2.0, 2.0));
  vec3 col = (d + e + i + j) * 0.125 + (a + b + f + g) * 0.03125 + (b + c + g + h) * 0.03125
           + (f + g + k + l) * 0.03125 + (g + h + l + m) * 0.03125;
  gl_FragColor = vec4(col, 1.0);
}`;

export const UP_FRAG = /* glsl */ `
precision highp float;
varying vec2 vUv;
uniform sampler2D tLow;      // smaller level (already accumulated)
uniform sampler2D tHigh;     // this level's downsample
uniform vec2 uTexel;         // texel of tLow
uniform float uScatter;
vec3 tap(vec2 o) { return texture2D(tLow, vUv + o * uTexel).rgb; }
void main() {
  vec3 s = tap(vec2(-1.0, -1.0)) + tap(vec2(1.0, -1.0)) + tap(vec2(-1.0, 1.0)) + tap(vec2(1.0, 1.0))
         + 2.0 * (tap(vec2(0.0, -1.0)) + tap(vec2(0.0, 1.0)) + tap(vec2(-1.0, 0.0)) + tap(vec2(1.0, 0.0)))
         + 4.0 * tap(vec2(0.0));
  s /= 16.0;
  vec3 hi = texture2D(tHigh, vUv).rgb;
  gl_FragColor = vec4(mix(hi, s, uScatter), 1.0);
}`;

// ---------------------------------------------------------------------------
// 5. Final: vignette, paper grain, dither. Output alpha = 1.
export const FINAL_FRAG = /* glsl */ `
precision highp float;
varying vec2 vUv;
uniform sampler2D tColor;
uniform float uVigAmount;
uniform float uVigSoft;
uniform vec3 uVigColor;
uniform float uGrain;
uniform float uFrame;
uniform vec2 uRes;

float luma(vec3 c) { return dot(c, vec3(0.2126, 0.7152, 0.0722)); }
// Hash without Sine (c) 2014 David Hoskins, MIT; see THIRD_PARTY_NOTICES.md
float hash12(vec2 p) {
  vec3 p3 = fract(vec3(p.xyx) * 0.1031);
  p3 += dot(p3, p3.yzx + 33.33);
  return fract((p3.x + p3.y) * p3.z);
}
float vnoise(vec2 p) {
  vec2 i = floor(p), f = fract(p);
  vec2 u = f * f * (3.0 - 2.0 * f);
  return mix(mix(hash12(i), hash12(i + vec2(1, 0)), u.x), mix(hash12(i + vec2(0, 1)), hash12(i + vec2(1, 1)), u.x), u.y);
}
float fbm(vec2 p) {
  float s = 0.0, a = 0.5;
  for (int i = 0; i < 4; i++) { s += a * vnoise(p); p = p * 2.03 + 17.1; a *= 0.5; }
  return s;
}

void main() {
  vec3 c = texture2D(tColor, vUv).rgb;
  // vignette: radial in frame space, 0 at the center, 1 at the corners
  float rr = length((vUv - 0.5) * 2.0) / 1.41421;
  float v = smoothstep(1.0 - clamp(uVigSoft, 0.05, 1.0), 1.0, rr);
  c = mix(c, c * uVigColor, v * uVigAmount);
  // paper texture (static fibers, scaled to the frame) + fine grain (per frame)
  if (uGrain > 0.0) {
    vec2 px = vUv * vec2(1080.0, 1080.0 * uRes.y / uRes.x);
    float paper = fbm(px / 7.0) - 0.5 + 0.6 * (fbm(px / 38.0 + 3.7) - 0.5);
    float g = hash12(floor(vUv * uRes) + fract(uFrame * 0.6180339) * 913.0) - 0.5;
    float mid = 1.0 - abs(luma(c) - 0.5) * 1.3;
    c += (paper * 0.07 + g * 0.03) * uGrain * mid;
  }
  // dither against banding
  c += (hash12(gl_FragCoord.xy + uFrame * 7.0) - 0.5) / 255.0;
  gl_FragColor = vec4(clamp(c, 0.0, 1.0), 1.0);
}`;

// ---------------------------------------------------------------------------
// Normal-pass replacement for custom ShaderMaterials: keeps their vertex shader (so vertex
// displacement such as sea waves stays in place) and writes a camera-facing normal, so only
// depth silhouettes are drawn on them.
export const FLAT_NORMAL_FRAG = /* glsl */ `
void main() { gl_FragColor = vec4(0.5, 0.5, 1.0, 1.0); }`;
```
