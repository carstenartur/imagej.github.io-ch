---
title: JavaPostScript Importer
description: Open PostScript and EPS as calibrated RGB pages in Fiji or inspect the samples of an embedded raster.
categories: [Import-Export]
name: JavaPostScript Importer
source-url: https://github.com/carstenartur/JavaPostScript/tree/main/fiji
license-label: MIT
license-url: https://github.com/carstenartur/JavaPostScript/blob/main/LICENSE
team-maintainers: 'Carsten Hammer | https://github.com/carstenartur'
update-site: JavaPostScript Importer
---

JavaPostScript Importer opens PostScript (PS) and Encapsulated PostScript
(EPS) in [Fiji](/software/fiji). Render a page to measure the printed
size of a feature, or extract an embedded raster to inspect its samples
before the page scales or rotates it.

**PostScript is executable.** Both commands labelled **Trusted** run
the program inside Fiji. Use them only with files you trust, even when
extracting a single image.

## Installation

Use [Fiji](/software/fiji/downloads) with Java 21 or later. Remove any
manually installed JavaPostScript ImageIO JAR first.

1. Choose **Help › Update... › Manage update sites**.
2. Enable **JavaPostScript Importer**. If it is missing, choose
   **Add Unlisted Site** and enter that name and the URL below.
3. Apply the changes and restart Fiji.

```text
https://carstenartur.github.io/JavaPostScript/fiji/postscript/
```

## Measure a printed feature

Open [ruler.eps](https://carstenartur.github.io/JavaPostScript/fiji/postscript/ruler.eps)
with **File › Import › Trusted PostScript or EPS...** at 144 dpi on white.
The black square is 36 points wide. A horizontal line across it should
measure 72 pixels, or 12.7 mm. The
[example macro](https://carstenartur.github.io/JavaPostScript/fiji/postscript/measure.ijm)
checks the width and calibration. Review the files before running them.

For a [two-page example](https://carstenartur.github.io/JavaPostScript/fiji/postscript/pages.ps),
set **Page** to 0 for a stack, or 2 for the blue page alone. A virtual
stack replays the program on demand and caches up to three pages within
64 MiB. Duplicate a slice before editing it. **Image › Show Info**
reports the source bounds and import settings.

## Inspect channels

Choose **File › Import › Trusted PS channels...**. Set **Image** to 0
for separate red, green, blue and alpha slices. Alpha 0 is transparent.
Positive numbers select decoded raster placements on the chosen page,
starting at 1. For the ruler example, image 1 is a 2 × 1 grayscale raster.
These samples have their own pixel dimensions. Use the rendered page
to measure distances on paper.

## Isolated import and limitations

**File › Import › Isolated PostScript or EPS...** renders one RGB page
on white in a Linux container. It requires local Docker and a preloaded
runtime image. Read the [setup and security notes](https://github.com/carstenartur/JavaPostScript/tree/main/fiji#isolated-import-on-linux)
first. If isolation is unavailable, the command stops.

The importer limits input to 8,000,000 bytes, 256 pages and 40 million
pixels per eager stack or virtual page. Font substitutions, unsupported
operators and bounding boxes may affect results. Check a known distance
before using a rendering for quantitative analysis.
