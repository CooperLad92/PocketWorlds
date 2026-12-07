# Pocket Worlds

Interactive AR picture-book worlds. Each printed page shows an illustrated scene and a QR code; scanning it opens the **same scene in 3D** in the browser.

**Live site:** https://cooperlad92.github.io/PocketWorlds/  ·  QR deep links: `#dino`, `#village`, `#reef`

- **Book page** – every printed page is rendered from the exact same 3D world (same layout, same dinosaurs), inked like a storybook illustration, with a real QR code. Open a world and tap *Book page* to save it for printing.
- **Pop-up opening** – the page lifts into 3D, then the creatures drop in.
- **Scan & Play** – spin and zoom the diorama, tap creatures, find three hidden treasures per page.
- **Live AR** – the world sits on the camera view of the book page.
- **Add creature** – pick a dinosaur, colour, pattern and name, drop it in, then walk it with the joystick (or WASD / tap-to-walk), feed it, roar and jump. Your creatures are saved per page.

## 3D models (`models/`)

| File | Model | Animations |
|---|---|---|
| `trex.glb` | T. rex | idle, walk, run, attack, jump, death |
| `raptor.glb` | Velociraptor | same |
| `stego.glb` | Stegosaurus | same |
| `trike.glb` | Triceratops | same |
| `brachio.glb` | Apatosaurus | same |
| `para.glb` | Parasaurolophus | same |

Models: **Animated Dinosaur Pack by Quaternius** (https://quaternius.com/packs/animateddinosaurs.html), **CC0** public domain – free for commercial use, no credit required. GLB conversions from the J-992/GGStudio repository.

Drop more `.glb` files into `models/` named `trex`, `raptor`, `stego`, `trike`, `brachio`, `para`, `hen`, `cat`, `fish`, `turtle`, `shark`, or a whole page diorama as `world-dino`, `world-village`, `world-reef` (name the floor mesh `ground`). Missing files fall back to the built-in models.
