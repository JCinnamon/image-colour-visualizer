# image-colour-visualizer — Image Colour Visualizer

A browser-based tool for visualizing colour data.
Paste hex/RGB/HSL/HSV values or upload a CSV; colours are grouped using k-means
and displayed across multiple visualization types.

**[Live →](https://www.jonathancinnamon.com/image-colour-visualizer/)**

---

## Features

- **Multiple input formats** — hex, RGB, HSL, HSV (one per line), or CSV upload with flexible column mapping. Quoted cells can safely contain commas, tabs or line breaks. If a file can't be read, or rows have the wrong number of columns, the page says so
- **K-means clustering** — groups colours perceptually using LAB or HSL colour space, 2–30 clusters
- **Sort options** — by cluster, hue, saturation, lightness, or perceptual luminance
- **Four views** — Colour Strip, Colour Grid, Scatter (H×L, H×S, 3D H/S/L), and Colour Wheel
- **Separated clusters** — the strip leaves a gap between clusters with a band in each cluster's average colour; the grid starts each cluster on its own row
- **Strip scale with a colour ramp** — when the strip is sorted by a channel, a ramp under it shows what each value looks like (the hue itself, grey for lightness, green–red for a*), and scale labels never overlap
- **Cluster statistics** — per-cluster stats panel
- **Export** — PNG or CSV, including PNGs of Scatter and the 3D wheel

## Usage

1. Paste colour values (one per line) or upload a CSV and map the colour column(s)
2. Adjust clustering settings and click Visualize
3. Switch between Strip, Grid, Scatter, and Wheel views
4. Export as PNG or CSV

## License

MIT. Free to use and adapt with attribution.

---

*Jonathan Cinnamon · [jonathancinnamon.com](https://www.jonathancinnamon.com) · UBC Okanagan*
