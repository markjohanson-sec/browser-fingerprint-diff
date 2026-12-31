# browser-fingerprint-diff

Changing your IP address does not change your browser. This page shows what a browser reveals to every site it opens, then compares two browsers signal by signal.

**[Try it in your browser](https://markjohanson-sec.github.io/browser-fingerprint-diff/)**

One HTML file. No dependencies, no build step, no server.

## Why

VPNs, proxies and network namespaces hide where traffic comes from. The browser still reports its graphics hardware, screen, timezone, CPU thread count and fonts. If those match across two sessions, a site can link them without a cookie.

The compare view answers one question: which signals did my setup change, and which came through untouched?

## Results: does a tunnel change the fingerprint?

I compared two Helium profiles on one Arch Linux laptop. One ran normally. The other ran inside a network namespace that only allows traffic through an SSH tunnel.

| Comparison | Signals that matched |
|---|---|
| Normal on Wayland, confined on X11 | 15 of 26 |
| Both on X11 | 21 of 26 |

The first run made the tunnel look effective. It was not the cause. My launcher dropped `WAYLAND_DISPLAY` and `XDG_SESSION_TYPE`, so the confined browser fell back to X11. With both on X11, touch points, graphics renderer, WebGL limits, color depth, color gamut and HDR all matched.

Five signals still differed:

- **Canvas and audio.** Helium adds noise to both by default, seeded separately for each profile. That happens with or without a tunnel.
- **Screen size, usable screen and pixel ratio.** These follow the monitor, display scaling and page zoom, which I did not hold constant in every run.

Timezone, fonts, exact browser version, memory and graphics hardware were the same in both. The tunnel hid the IP address and left those alone.

## Results: does switching browsers on Windows help?

Same Windows 11 laptop. The first three comparisons used the page as a local file. The last one compared the local file in a normal window with the live site in a private window.

| Comparison | Signals that matched |
|---|---|
| Chrome and Edge | 25 of 28 |
| Chrome and Firefox | 15 of 28 |
| Firefox and a Firefox private window | 22 of 24 |
| Firefox, local file and live site in a private window | 22 of 25 |

- **Edge** changed the user agent, the exact browser version and one font: Edge also exposed Roboto. Canvas, audio, WebGL limits and every core signal matched Chrome.
- **Firefox** did not expose memory, architecture, OS version or exact browser version. It reported 5 touch points where Chrome reported 10, and sRGB without HDR where Chrome reported P3 with HDR. Timezone, languages, CPU threads, screen size and fonts still matched.
- **A Firefox private window** changed the font list and turned on Global Privacy Control. Nothing else moved.

### In these runs, Firefox changed the canvas file but not the pixels

As a local file, the canvas image hash was identical in normal and private Firefox windows. On the live site it changed, so testing from a local file hides that protection.

The raw pixels did not change. The page hashes the canvas twice: once as the PNG a site can export, and once as the pixels behind it. Only the PNG hash moved. A script that hashes the exported file gets a new value, while a script that reads the pixels gets the same one.

## Baseline: two different machines

Chrome on the Arch laptop and Chrome on the Windows laptop matched on 11 of 22 comparable signals. Most of those were common values such as language and dark mode, so a match count alone does not link two browsers.

## Use

1. Open the [live page](https://markjohanson-sec.github.io/browser-fingerprint-diff/), or `index.html`, in the first browser.
2. Name the result and select **Save full JSON**.
3. Open the same page in the second browser.
4. Load the saved JSON under **Compare**.

Load two files to compare two saved results from any machine.

## What it reads

| Group | Signals |
|---|---|
| Browser and system | User agent, platform, client hints (OS version, architecture, exact browser version), automation flag |
| Locale | Languages, timezone, locale |
| Hardware | CPU threads, memory, touch points, graphics vendor and renderer |
| Display | Screen size, pixel ratio, usable area, color depth, gamut, HDR |
| Rendering | Canvas image, canvas pixels, WebGL limits, audio, fonts |
| Preferences | Dark mode, reduced motion, Global Privacy Control |

**Full ID** is a SHA-256 over every signal. **Core ID** covers memory, touch, graphics, screen and timezone, so it is meant to outlast a browser update.

## Privacy

- The page sends nothing. Its Content-Security-Policy sets `default-src 'none'`, which blocks network requests. The live copy is hosted on GitHub Pages, so GitHub sees the visit itself, as with any website.
- It stores nothing: no cookies and no local storage.
- A full JSON export is a fingerprint. Do not commit or post one. The redacted export removes the hashes, both IDs, the graphics strings and the font list.
- Imported files are untrusted input. They are size limited, checked, and rendered as text only.

## Limits

- It cannot see your IP address or test for WebRTC leaks. Either would need an outside server.
- It does not say how rare your fingerprint is. That takes a population to compare against, which [Cover Your Tracks](https://coveryourtracks.eff.org) and [AmIUnique](https://amiunique.org) have.
- A matching core ID does not prove two sessions share a machine. Identical laptops in the same timezone can match.
- A different core ID does not prove two machines. Changing monitors, switching between X11 and Wayland, or using another browser engine can change it. Read the table, not only the ID.
- CPU thread count is left out of the core ID because Helium randomizes it.
- "Canvas repeats exactly" catches noise added on every read. It does not catch noise that stays fixed for a whole session.
- The font check can report a substitute. On Linux, a lookalike mapped to Calibri shows up as Calibri.
- SHA-256 needs a secure context: a local file, `https://` or `localhost`.
- Local files can behave differently from websites. Use the live page when you test a browser's own protections.
- Most results above were recorded with 28 signals. Version 1.2.0 added the canvas pixel hash, so newer runs count up to 29.

## Credit

Idea from [Build a page that shows people everything their browser silently leaks about them](https://eva-georgieva.medium.com/build-a-page-that-shows-people-everything-their-browser-silently-leaks-about-them-0c6da96a8898) by h@shtalk.
