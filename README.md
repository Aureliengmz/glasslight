# Glasslight

Real-time caustics from a glass of water in the late sun, in a single HTML file. WebGL 2, no libraries, no build step, no external assets.

**Size:** one `index.html` of **68.0 KB**, about **27 KB** gzipped. The engine itself (the `<script>` block: shaders, light tracing, water simulation and interaction) is **46.7 KB**, **16.2 KB** gzipped. Nothing else is loaded: no scripts, fonts, images or textures. The video and images in `media/` are only for this README.

**[Live demo](https://aureliengmz.github.io/glasslight/)** · drag the glass · slide the sun to change the hour

[![Glasslight: click to watch the video](media/landscape.jpg)](media/glasslight.mp4)

▶ [Watch the video](media/glasslight.mp4) (moving the glass, turning it, changing the hour)

## Run

Open `index.html` in a recent browser (Chrome, Edge, Firefox or Safari 15+), from disk or any static host. Works on desktop and phones. Needs WebGL 2.

| Gesture | Effect |
| --- | --- |
| Drag the glass | Slide it on the table; the water sloshes and the caustics follow |
| Tap the glass | A drop falls into the water |
| Two fingers on the glass, or scroll wheel | Turn the glass on itself |
| Drag the table | Orbit around the scene |
| Slide the sun (top) | Change the time of day |

## How it works

**Light tracing.** The caustics are computed, not painted. A dense grid of sun rays is refracted through the actual geometry: the outer wall of the glass, the water with its moving surface, the thick base, and out onto the table. Each ray lands on the table and adds its light there, so the bright spot at the foot of the glass, the fan of filaments and the dancing net all come out of the physics. Red, green and blue use slightly different refractive indices, which gives the faint warm fringes. Rays that hit the glass are taken out of the direct sunlight, which draws the shadow.

**Water.** A small wave simulation runs on the GPU inside the glass. Moving the glass makes it slosh, taps drop ripples, and a gentle hand-held motion keeps it alive at rest.

**Glass.** Ray-traced in the fragment shader: tapered walls, thick base, Fresnel reflections, refraction of the lit table behind it, and droplets on the inner wall.

**Table.** Procedural wood with grain, stains, dents and scratches, a varnish glint, and soft contact shadows. The caustics are blurred a little more far from the glass, as the sun's size does in real life.

**Post.** Filmic tone mapping, bloom on the hot spot, edge anti-aliasing, vignette and a touch of grain.

**Performance.** The number of light rays and the resolution adapt to the device to hold the frame rate.

![Glasslight on a phone](media/portrait.jpg)

## Credits

<a href="https://x.com/Aurelien_Gz"><img src="media/aurelien.jpg" width="20" height="20" alt=""></a> Made by [Aurélien](https://x.com/Aurelien_Gz) at
<a href="https://lumaris.works"><picture><source media="(prefers-color-scheme: dark)" srcset="media/lumaris-dark.svg"><img src="media/lumaris-light.svg" width="14" height="14" alt=""></picture></a> [Lumaris](https://lumaris.works).

MIT License, see [LICENSE](LICENSE).
