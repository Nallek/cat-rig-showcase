# Mackerel — Procedural Rigged & Animated 3D Cat

Built 100% from scratch in Blender 5.2.3 LTS with **zero pre-existing assets** (no downloaded meshes, rigs, textures, or mocap).

## Highlights
- **Anatomy & Modeling**: Seamless lofted torso/neck/skull/limbs/tail, thin-shell cupped ears with rolled rims and Henry's pocket, sculpted almond eye sockets, scalloped nose leather, 4-toe paws with recessed toe beans, inner tongue & teeth, curved 3D whiskers & ear tufts.
- **Topology**: Symmetrical adaptive decimation (`22,080` verts / `36,539` faces) keeping dense resolution at face/ears/joints/paws and sleek weight elsewhere.
- **Textures (Procedural, Baked to 2K PBR)**: Ginger mackerel tabby coat (`2048×2048` albedo, roughness, directional micro-fur normal, ray-traced AO) painted in seamless 3D rest space + `1024×1024` radial emerald-amber slit-pupil iris texture.
- **Rigging**: 43-bone feline skeleton (`root`, `pelvis`, 3-bone spine, 2-bone neck, `head`, `jaw`, 2-bone tongue, aimable eyes, 2-bone ears, sliding scapulae, digitigrade fore/hind limbs, 8-bone tail) with exact analytical region-aware weights (max 4 influences/vertex, glTF 2.0 compliant) + upper/lower eyelid `blink` & `squint` morph targets.
- **6 Animations (30 fps)**: `idle`, `walk` (4-beat lateral sequence), `trot` (2-beat diagonal pair), `gallop` (rotary spine flexion/extension), `pounce` (butt-wiggle crouch + spring leap), `stretch` (bow stretch + slow squint).

Live interactive viewer: https://nallek.github.io/cat-rig-showcase/
