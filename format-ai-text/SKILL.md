---
name: format-ai-text
description: Run when the user types /format-ai-text. Replaces garbled AI text on Midjourney posters with real copy via Higgsfield Nano Banana 3, keeping the design identical.
---

# /format-ai-text

Made by @justinbrazeau. Free to use and share.

Midjourney makes great typographic posters but fills them with gibberish text. This skill has Claude write real copy and swaps it in with Higgsfield's Nano Banana 3, leaving the layout, type sizes, imagery and grain untouched. Even tiny rotated table labels come out right.

**Requires:** Claude with code execution, the Higgsfield connector, and Higgsfield credits (about 2 per 4K edit; a 3-poster run is roughly 10 to 15).

## Inputs
- The poster images attached to the message.
- The brand and what it makes. If these are missing, ask one short question and nothing else.

## Fixed settings (tested, don't re-test)
- Model: `nano_banana_3`, `resolution: 4k`, `thinking_level: high`, `use_case: ads_social`. A 2:3 poster comes back at 3328x4992.
- Don't use GPT Image 2.6 for this: it garbles small and rotated text and enlarges body copy.
- Never run a second full-poster edit on an output. Each pass re-renders every letter and makes text that was correct worse.
- NB3 masks (`role: mask`) failed on Higgsfield in testing. Use the crop fix below instead.
- Never add text labelling the brand as fictional.

## Network
Results download from `d8j0ntlcm91z4.cloudfront.net`, uploads go to `upload.higgsfield.ai`, and uploaded media lives on `d2ol7oe51mr4n9.cloudfront.net`. If your Claude environment restricts network access and curl to these hosts is refused, tell the user in one line to allow all three.

## Steps
1. **Setup.** Copy the posters into a work folder and write `aitext.py` (below) there. Call Higgsfield `get_memory` once.
2. **Map the text.** Read each poster once, downscaled to about 900 px tall. Write `regions_N.json` with fractional boxes and a reading direction for every text block: headline, body columns, rotated blocks, tables, captions, tiny labels. Run `python3 aitext.py sheet poster.png regions_N.json sheet.png 1000` and Read the sheet once. It shows every block upright, so you can count lines and check that the boxes cover all the text.
3. **Write the copy.** For each block, write real copy that matches the original's line count and line length. Make the numbers and spec labels plausible and keep them consistent across the series.
4. **Upload.** `media_upload` with `files[]`. Then `curl -X PUT -H "Content-Type: image/png" -H "If-None-Match: *" --data-binary @file '<url>'` for each file, then `media_confirm`.
5. **First pass.** Submit 2 variants per poster in one `generate_image_batch` call, using the FULL prompt below and the poster's own aspect ratio. Run `sleep 120` before the first `jobs_wait`, and wait about 60 s between later checks.
6. **Pick.** curl each result down. Run `sheet` on every variant with the same regions file (the fractions still apply at the new size) and Read one sheet per variant at width 1000. Pick the best variant per poster and list the blocks that are still garbled or misspelled.
7. **Crop fix.** For each bad block, run `python3 aitext.py crop best.png <block> regions_N.json fix_in.png`. This rotates the crop upright and pads it to the nearest NB3 aspect ratio, saved in `fix_in.png.json`. Upload all the crops, then submit every fix in one batch: NB3 with the aspect ratio from the json and the CROP prompt below, 1 variant each (2 for dense rotated tables). Zoomed in and upright, tiny text comes out clean.
8. **Paste.** curl the fixes down, Read each one (they are small), then run `python3 aitext.py paste best.png fix_out.png fix_in.png.json final.png`. Chain it when a poster has several fixes. Run `sheet` on each final and Read it once to verify.
9. **Deliver.** Send the finals as `<Brand> poster 01.png` and so on, and give the credits used in one line. Don't open Higgsfield widgets for intermediate results.

## FULL prompt (pass 1)
```
Edit the attached poster. This is a TEXT-ONLY edit. Keep the image pixel-for-pixel identical everywhere except the letters themselves: same photograph, crop, colors, lighting, gradients, film grain, panels, hairlines, crosshair marks, grid, QR code, barcode, margins and composition. Every existing text element stays exactly where it is, with the same orientation (vertical/rotated text stays rotated the same way), font family, weight, size, color, letter spacing, alignment, line breaks, line count and column width. Do not add, remove, move or resize any text block. The only change: the garbled pseudo-text becomes crisp, correctly spelled, real English set in the same clean Swiss grotesk sans-serif, including the tiniest captions and table labels. Every line is a single clean layer, no overlapping or ghosted lines. No gibberish anywhere. The brand is [BRAND], a [WHAT THEY MAKE]. Use this copy:
1. [position, e.g. Top-left vertical block, rotated, reading top to bottom]: "..." / "..."
2. ...
```
Give the copy for every block, tiny ones included. Gibberish survives in the blocks left to the model's imagination.

## CROP prompt (fix pass)
```
This is a crop of a poster: [white] text on a [color] background. Edit ONLY the letters. Keep everything else identical: same background, grain, rules, cell grid, font (clean grotesk sans-serif), sizes, weights, colors, line positions and line breaks. Every line stays exactly where it is now. Correct the text so it reads exactly, line by line:
[line 1]
[line 2]
...
Keep these items exactly as they are: [already-correct items in the crop]. Crisp, correctly spelled, no gibberish.
```
Write the lines to match how the variant currently breaks them, so the fix pastes back without shifting.

## aitext.py
```python
#!/usr/bin/env python3
# regions json: [{"name", "box": [x0,y0,x1,y1] as fractions, "read": "h"|"down"|"up"}]
# down = rotated text reading top-to-bottom, up = bottom-to-top
import json, math, sys
import numpy as np
from PIL import Image, ImageDraw, ImageFilter
ASPECTS = ["1:1","3:2","2:3","4:3","3:4","4:5","5:4","9:16","16:9","21:9","4:1","1:4","8:1","1:8"]
UPRIGHT = {"h": 0, "down": 90, "up": -90}
def load_regions(p): return {r["name"]: r for r in json.load(open(p))}
def px_box(img, b):
    W, H = img.size; return [int(b[0]*W), int(b[1]*H), int(b[2]*W), int(b[3]*H)]
def sheet(img_path, regions_path, out, width=1400):
    width = int(width); img = Image.open(img_path).convert("RGB"); tiles = []
    for r in load_regions(regions_path).values():
        t = img.crop(px_box(img, r["box"])).rotate(UPRIGHT[r["read"]], expand=True)
        s = min(width / t.width, 2.0); t = t.resize((int(t.width*s), int(t.height*s)), Image.LANCZOS)
        lab = Image.new("RGB", (t.width, 28), (0, 200, 0)); ImageDraw.Draw(lab).text((6, 6), r["name"], fill=(0, 0, 0))
        tiles += [lab, t]
    o = Image.new("RGB", (width, sum(t.height for t in tiles)), (20, 20, 20)); y = 0
    for t in tiles: o.paste(t, (0, y)); y += t.height
    o.save(out); print(out, o.size)
def nearest_aspect(w, h):
    return min(ASPECTS, key=lambda a: abs(math.log(w/h) - math.log(int(a.split(":")[0]) / int(a.split(":")[1]))))
def crop(img_path, name, regions_path, out):
    img = Image.open(img_path).convert("RGB"); W, H = img.size; r = load_regions(regions_path)[name]
    x0, y0, x1, y1 = px_box(img, r["box"]); rot = UPRIGHT[r["read"]]; w, h = x1-x0, y1-y0
    uw, uh = (h, w) if rot else (w, h); a = nearest_aspect(uw, uh); an, ad = map(int, a.split(":"))
    if uw/uh < an/ad: uw = round(uh*an/ad)
    else: uh = round(uw*ad/an)
    nw, nh = (uh, uw) if rot else (uw, uh); cx, cy = (x0+x1)/2, (y0+y1)/2
    x0 = int(min(max(cx-nw/2, 0), W-nw)); y0 = int(min(max(cy-nh/2, 0), H-nh))
    box = [x0, y0, x0+min(nw, W), y0+min(nh, H)]
    img.crop(box).rotate(rot, expand=True).save(out)
    meta = {"box": box, "rot": rot, "aspect": a, "base": img_path}; json.dump(meta, open(out+".json", "w")); print(json.dumps(meta))
def gray(a): return a[..., 0]*0.3 + a[..., 1]*0.59 + a[..., 2]*0.11
def paste(base_path, fixed_path, meta_path, out, R=8, feather=10):
    meta = json.load(open(meta_path)); base = Image.open(base_path).convert("RGB")
    x0, y0, x1, y1 = meta["box"]; w, h = x1-x0, y1-y0
    uw, uh = (h, w) if meta["rot"] else (w, h)
    fix = Image.open(fixed_path).convert("RGB").resize((uw, uh), Image.LANCZOS).rotate(-meta["rot"], expand=True)
    B = gray(np.asarray(base.crop((x0-R, y0-R, x1+R, y1+R)), dtype=np.float32))
    F = gray(np.asarray(fix, dtype=np.float32))[R:-R:2, R:-R:2]; best = (1e30, 0, 0)
    for dy in range(-R, R+1):
        for dx in range(-R, R+1):
            Bc = B[2*R+dy:dy+h:2, 2*R+dx:dx+w:2][:F.shape[0], :F.shape[1]]
            s = float(((Bc-F)**2).mean())
            if s < best[0]: best = (s, dx, dy)
    _, dx, dy = best
    m = Image.new("L", (w, h), 0); ImageDraw.Draw(m).rectangle([feather, feather, w-feather, h-feather], fill=255)
    base.paste(fix, (x0+dx, y0+dy), m.filter(ImageFilter.GaussianBlur(feather/2))); base.save(out)
    print(out, {"shift": [dx, dy], "rms": round(best[0]**0.5, 1)})
if __name__ == "__main__":
    cmd, *a = sys.argv[1:]; {"sheet": sheet, "crop": crop, "paste": paste}[cmd](*a)
```
