# Select effects by the problem they solve

Identify the visible deficiency first. Work through lighting, material, camera and finishing in order. Review with each expensive layer toggled. Prefer a pre-rendered still for a fixed viewpoint. Use live rendering when interaction changes the view, time or material. Consult [materials](materials.md) for the delivery path.

## Photos and 3D look development

| Visual problem | Treatment and constraint |
| --- | --- |
| Object floats | Cast a soft shadow from a finite light. Tighten contact shadows at the feet. Use ambient occlusion (AO) for restricted indirect light, cavity darkening for small recesses and specular occlusion in sheltered cavities. Check for doubled baked shadows. |
| Disconnected objects | Establish a shared HDRI environment map, exposure and horizon. Use linear high dynamic range lighting, including 32-bit EXR when the pipeline benefits. Global illumination (GI) supplies bounce light and local color bleed. Investigate leaks through thin walls. |
| Plastic-looking stone or metal | Start with physically based (PBR) material response. Vary roughness by handling and exposure. Align anisotropy with brushing, micro-scratches with use and edge wear with exposed edges. Check under a moving highlight. |
| Painted, woven or translucent objects | Clearcoat produces a second reflection on lacquer. Sheen catches grazing light on fabric. Subsurface scattering (SSS) softens thin wax or petals. Check physical scale and thickness. |
| Glass or water | Use transmission and thickness for transparent solids. Reserve spectral dispersion for visible wavelength separation and caustics for concentrated light on a receiver. Check the background through the object. |
| Tiling, flat relief or terrain | Blend triplanar projection on steep surfaces. Use Perlin noise for broad variation, Voronoi for cell boundaries and ridged fractal terrain for crests. Use displacement mapping for silhouettes, parallax occlusion mapping for shallow interior relief and normals for fine detail. Inspect grazing angles. |
| Uniform outdoor surfaces | Combine vertex color blending with slope, moisture and shelter masks. Restrict moss to plausible shaded areas. A wetness mask changes roughness and diffuse response. Spline-based decals can follow tracks or joints. |
| Repetitive planting | Scatter procedural foliage by light, slope and moisture. Instance repeated meshes with varied scale and orientation. Check alpha-cut foliage at distance for shimmer and hard silhouettes. |
| Reflections break | Use planar reflection on a dominant flat mirror or water plane. Screen space reflections (SSR) lose offscreen objects. Supply an environment fallback. Use animated normals for small ripples and keep the horizon stable. |
| Flat distance or artificial glow | Separate depth with restrained volumetric fog. God rays or crepuscular rays require a light path through haze and occluders. Use emissive materials plus bloom around bright sources and preserve the emitter's core. |
| Camera feels synthetic | Choose a focal plane and aperture for depth of field (DoF) and bokeh. Preserve architectural verticals. Use lens distortion, vignetting, chromatic aberration, halation or anamorphic lens flare only when the camera reference calls for them. Apply highlight roll-off before clipping. Keep live UI outside lens effects. |

## Video and motion

- Block the shot around an action. Use dolly or crane parallax for depth and camera momentum for believable stops. Handheld micro-shake belongs to an observer's viewpoint. Rack focus between subjects when attention changes. Keep text stationary during reading.
- Start cinematic motion blur at a 180-degree shutter, exposure time 1/(2 × frame rate). Inspect moving edges. Temporal anti-aliasing (TAA) can leave trails. Check optical flow retiming at occlusions. Cut on matched position or gesture for a match cut. Place a speed ramp away from the essential action.
- Let secondary motion settle after its cause. Drive particle simulation with plausible wind, gravity and drag. Match animated normals to the same wind. Motivate illumination with visible practical lights and align light shafts through haze.
- Correct exposure before creative grading. Separate technical transforms from creative LUTs. Compare split-tone grading, desaturated midtones and crushed versus lifted blacks against shadow detail. Apply organic film grain at delivery size and gate weave only to film footage. Check compression and loops.

## Web interaction

| Intent | Technique | Fallback or review |
| --- | --- | --- |
| Preserve location during navigation | View Transitions API with unique shared-element names for layout morphs, or FLIP by measuring first and last bounds, inverting and animating to rest | Keep ordinary navigation and focus restoration. Skip animation for reduced motion. |
| Give input weight | Tune spring stiffness for speed, damping for settling and mass for inertia. Use magnetic cursor or hover pull only on decorative children for fine pointers | Keep the clickable target fixed. Handle rapid reversal and keyboard use. |
| Explain scroll progression | Use scroll-driven keyframes and small scroll-linked parallax on decorative planes. Consider Lenis smooth scroll only for a specific choreographed experience | Keep native scrolling by default. Test anchors, find, touch and keyboard. Reveal all content without scripting. |
| Direct attention | Use staggered micro-reveals for related items, kinetic typography for a short expressive line or a progressive blur mask at a scroll boundary | Keep the main message visible immediately. Preserve accessible reading order and a static version. |
| Animate art | Try dynamic mesh gradients for changing color fields or shader-backed hero distortion via a custom GLSL fragment shader in WebGL | Keep text in the DOM. Supply a still when unsupported. Avoid sampling outside image edges. |
| Process many objects | Consider WebGPU compute particles after profiling. Use OffscreenCanvas for worker-rendered transitions when main-thread contention is measured | Detect capabilities before transferring canvas ownership. Limit pixel cost, stop hidden loops and recover on device loss. |
