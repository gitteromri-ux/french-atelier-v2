# French Atelier — v2 Changelog

Forked from v1 (tag: `v1-locked-original` on the `french-atelier` repo).
v1 site remains live & untouched at: https://gitteromri-ux.github.io/french-atelier/

## Two surgical fixes — no other changes

### 1. Mapstr — real place photos (replaces the 72 low-quality Wikimedia thumbs)
- All 72 place photos (the "real-place" card that pops to the left of every map pin)
  have been re-curated from Wikimedia Commons.
- Each new photo is:
  - A real, high-resolution photograph (≥1600 px on the long edge, most ≥3000 px)
  - The iconic / postcard view of that exact place
  - Landscape-oriented (matches the 16:10 card ratio)
- Patch applied to `js/mapstr.js` only. Map logic, geometry, animations, all unchanged.

### 2. Homepage "Meet our teachers" fold — consistent portraits
- All non-Philippe teacher images in `assets/teachers/upscaled/` re-rendered with
  AI img2img (identity preserved) to match Philippe's portrait style:
  - Clean light-grey/white studio background
  - Head-and-shoulders crop with eyes ~1/3 from top
  - Soft even front lighting
  - Light-blue collared shirt
  - Slight gentle smile, looking into camera
- Original aspect (3:4, 600×800 JPG) and filenames preserved.
- Philippe image untouched (it's the reference).
- Only the homepage fold's images are swapped. The dedicated `teachers.html`
  page and the individual `juliane.html` style pages use the non-upscaled
  source images and are intentionally left as-is per scope.
