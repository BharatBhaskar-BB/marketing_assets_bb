# Email image links

Public links to use in marketing emails. Copy a link into the email's image `src`.

Each link points to a fixed version of the image, so emails that have already gone out keep showing the same picture even if the file is later replaced.

## Ready for email

| Image | File | Size | Set width to | Link |
|---|---|---|---|---|
| Hero (AirPods) | hero_airpods_tile_1200.jpg | 1200×1200, 127 KB | 600 | https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/hero_airpods_tile_1200.jpg |
| App image | app.jpg | 1104×791, 123 KB | 552 | https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/app.jpg |
| BundleBox logo | bundlebox-logo.png | 440×108, 17 KB | 220 | https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/bundlebox-logo.png |
| AB logo | ab-logo.png | 300×76, 22 KB | 150 | https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/ab-logo.png |
| Stars divider strip | stars.png | 1200×80, 3 KB | 600 | https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@c5684ee/asset/stars.png |

"Set width to" is half the image's real width. Displaying it at that size keeps it sharp on high-resolution phone and laptop screens.

## Original, not for email

| Image | File | Size | Link |
|---|---|---|---|
| Hero (AirPods), full size | hero_airpods_tile.png | 2000×2000, 1.1 MB | https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/hero_airpods_tile.png |

This file is too large for email, where it loads slowly. Use the 1200 px version above instead.

## Example

```html
<img src="https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/hero_airpods_tile_1200.jpg"
     width="600" alt="AirPods"
     style="display:block; max-width:100%; height:auto;">
```

Always fill in `alt` with a short description. Many email apps block images until the reader allows them, and the `alt` text shows in their place.

## Previews

**Hero (AirPods)**

<img src="https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/hero_airpods_tile_1200.jpg" width="300" alt="AirPods hero">

**App image**

<img src="https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/app.jpg" width="300" alt="App image">

**BundleBox logo**

<img src="https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/bundlebox-logo.png" width="220" alt="BundleBox logo">

**AB logo**

<img src="https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@d314c04/asset/ab-logo.png" width="150" alt="AB logo">

**Stars divider strip**

<img src="https://cdn.jsdelivr.net/gh/BharatBhaskar-BB/marketing_assets_bb@c5684ee/asset/stars.png" width="600" alt="Decorative stars divider">
