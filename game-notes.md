# School Under Siege: build notes (25 Dec 2026)

Playable version 1: https://claude.ai/artifact/F7RFhBQx1jcQy6DoH9FoTF (private until shared from its Share menu).
Source: delivered in chat as school-under-siege-source.zip (Three.js, bundled with esbuild into one HTML file).

## What is in it
- Desktop browser, keyboard and mouse. Third-person overhead camera.
- Three floors plus playground. Five chapters: Lockdown, Held Back, The Quiet Floor, The Principal, Evacuation.
- 13 people to rescue. Stealth, cover, hiding, vents, keys, escort, checkpoints, three difficulty levels.
- All textures and sound are generated in code.

## Design decisions made without asking
- Violence is non-graphic. Civilians can be seized but not shot.
- The protagonist is Alex Reyes, a former army medic working as a PE teacher.

## Testing status
- Automated runs finish all five chapters; control, stealth and save checks pass.
- Not yet tested by a person: difficulty balance, pacing, sound mix, frame rate on real hardware.
