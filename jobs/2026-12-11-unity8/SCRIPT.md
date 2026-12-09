# Unity Tips #8 — SerializeField vs public — SCRIPT

**Topic:** Beginners make fields `public` just to see them in the
Inspector; `[SerializeField] private` gives the same Inspector control
without letting every other script change the value.
**Slot:** Fri 11 Dec 2026 21:00 WIB, personal FB profile.
**World:** CRYSTAL CAVE (new; used: green hills, desert, night
spaceship, rainy neon city, snowy dawn, autumn forest, coral reef).
**Voice:** MAI_03 `avocado_v2:MAI_03` speed 108, per-line,
0.3s head + 0.35s gaps, loudnorm −16 LUFS pre-mix, total 46.94s.
**Hook:** spoken 10 words; on-screen "STOP MAKING IT PUBLIC".

## Lines
1. Making everything public just to see it in the Inspector?
2. Public means every other script can change that value.
3. One stray line, and your speed, health, or score silently breaks.
4. You do not need public. You need SerializeField.
5. Mark a private field, and Unity still shows it in the Inspector.
6. You tweak it in the editor. Other scripts cannot touch it.
7. Same Inspector control, none of the open-door risk.
8. Private by default, visible only where you choose. Save this.
9. One catch: SerializeField works on fields Unity can serialize, not everything.
10. For those, use a property, and expose only what others need.
11. Show it in the Inspector. Keep it private in code.

## Caption (≤5 hashtags)
Stop making fields public just to see them in the Inspector.
[SerializeField] private gives you the same control, without letting
every script change your values. Save this for your next build.
#Unity #GameDev #IndieDev #UnityTips #CleanCode
