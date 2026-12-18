LONDON'S DRAGONS — JESSE ANIMATED ART BUILD

This build uses the supplied RGBA PNG sprite artwork as its source.
The character frames were extracted using the source alpha channel; no white-key removal or background colour masking was applied.

Included frame groups:
- Jesse: idle (4), run (7), jump (4), cast magic (6), Ruby Blade attack (6)
- Corrupted officer: idle (4), run (4), attack (4), defeat (3)
- Kobold: idle (4), run (4), attack (4), defeat (3)
- Beholder: idle (4), charge (4), beam attack (4), defeat (2)

The HTML game uses the Jesse frame sequences for the playable character, the officer and kobold run cycles for enemies, and the beholder idle/charge/beam sequences for the boss. Additional action/defeat frames are included as separate PNGs for subsequent combat-state wiring.

All sprite PNGs are RGBA and retain transparent pixels. The game is a static HTML project; keep index.html and all PNGs in the same folder when hosting.
Controls: arrows or on-screen buttons; Space to jump; X for magic; Z for Ruby Blade.
