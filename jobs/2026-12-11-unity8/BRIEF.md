# Unity Tips #8 — SerializeField vs public — BUILD BRIEF (Antigravity)

Slot Fri 11 Dec 2026 21:00 WIB, personal FB. Same pipeline/quality bar
as #6/#7: big main character (35–45% frame height), frame filled,
whooshes, final −14 LUFS, TP ≤ −1.0 dBTP, 1080×1920, 30fps,
+faststart. Narration + timing.json provided (46.94s), do not retime.
File name: unity-tips-8-serializefield.mp4. Report URL/duration/
loudness/TP/caveats after self-QC (ffprobe + loudness + 6–8 frames).

## World (new, not used before)
CRYSTAL CAVE — layered violet/indigo rock, glowing cyan + magenta
crystals, god-ray shaft from cave mouth, drifting dust sparkles,
9-layer parallax (0.25/0.5/0.75/1.0). Robot MINER (same robot family,
headlamp + pickaxe) walks right. Accent: crystal cyan #37E0FF,
title chip "UNITY TIPS #8" y=122; panel zone y=200..660; character
center y=1005..1140; caption zone below.

## Text standard (all text is yours — Antigravity karaoke recipe)
Plus Jakarta Sans ExtraBold 800, 56–58px (hype 62–64 UPPERCASE),
center y≈69–71%, chunks 2–4 words max 1.5–2.2s, pill
rgba(12,12,18,0.82) radius 30, active word gold pill #FFD426 dark
text pop 1.00→1.15→1.07/90ms, inactive white stroke 6–7px, enter
120ms easeOutBack, exit fade 80ms, word timing clamp min 120ms,
lead-in 30–50ms. Code panels: JetBrains Mono, dark rgba panel,
semantic border (red = wrong, green/cyan = right), radius 26–30,
easeOutBack 0.42s. Hook at t=0, pop 0.92→1.00/0.35s, in motion.
Cuts at silence midpoints (timing.json spans). Integer-cycle periodic
motion; final line lerps back to opening pose (loop ending).

## Storyboard (sync timing.json)
- L1 HOOK in motion: miner walks, cave mouth wide OPEN behind him,
  crystals exposed; hook text "STOP MAKING IT PUBLIC".
- L2: Code panel `public float speed;` red border; three small
  script-gremlins reach in and grab the crystal.
- L3: Speed/health/score crystals crack and flicker, miner stumbles,
  values jitter (speed 5 → 999).
- L4: Miner slams a glass vault door over the crystals; panel
  `[SerializeField]` stamps in, cyan glow.
- L5: Code panel types in:
  `[SerializeField] private float speed;`
  Inspector window beside it shows "Speed 5" slider.
- L6: Miner adjusts the Inspector slider himself; gremlins bounce off
  the glass vault.
- L7: Same slider moves smoothly, vault intact, crystals calm glow.
- L8: "SAVE THIS" chip, miner thumbs up, vault key on his belt.
- L9: Caution panel: a non-serializable crystal (dictionary icon)
  does not fit the vault slot, label "not everything serializes".
- L10: Code panel `public float Speed => speed;` green border;
  one small read-only window opens in the vault.
- L11: Loop ending matching opening pose, text
  "SHOW IT. KEEP IT PRIVATE."

Code exactly as written. Verify before upload; fix obvious defects.
