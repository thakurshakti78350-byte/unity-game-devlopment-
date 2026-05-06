---
name: unity-game-dev
description: Build and optimize Unity 2023 LTS Android tactical shooter systems with modular C# architecture and Photon PUN2 multiplayer. Use when creating shooter gameplay scripts, networking logic, mobile optimization for low-end devices, PUBG/FreeFire-style mechanics, Unity script attachment guidance, or common Unity mistake prevention.
disable-model-invocation: true
---

# Unity Game Dev (Operation Strike Back)

Use this skill when the user is building or improving the Unity mobile tactical shooter project "Operation Strike Back" (PUBG/FreeFire benchmark) on Unity 2023 LTS with Android + Photon PUN2.

## Output Rules (Always Follow)

1. Provide complete, copy-paste ready code (no pseudo-code).
2. Use C# scripts compatible with Unity 2023 LTS.
3. Add practical Hindi comments in code for key logic.
4. After each script, state exactly where to attach it in Unity.
5. Include required Inspector setup (serialized fields, components, tags/layers, prefabs).
6. Warn about common mistakes specific to the provided code.
7. Prefer modular architecture: one script = one clear responsibility.
8. Keep mobile-first performance constraints for Android low-end devices (2GB RAM target).
9. For multiplayer features, use Photon PUN2 patterns that are authority-safe and bandwidth-aware.
10. When using PUBG/FreeFire references, treat them as mechanic benchmarks, not exact clones.

## Project Defaults

- Engine: Unity 2023 LTS
- Platform: Android
- Networking: Photon PUN2
- Game type: Mobile tactical shooter (PUBG/FreeFire-level benchmark)
- Performance tier: 2GB RAM phones, unstable network tolerance, battery-sensitive

## Architecture Standard

Use this modular structure whenever possible:

- `Core`: bootstrap, service registration, game flow states
- `Gameplay`: shooting, recoil, movement, stance, health, looting
- `Multiplayer`: room flow, spawn sync, RPC events, network ownership rules
- `UI`: HUD, minimap, inventory, kill feed, hit markers
- `Optimization`: pooling, LOD, adaptive quality, tick throttling

Preferred script style:

- Small focused `MonoBehaviour` scripts
- Shared interfaces for contracts (`IDamageable`, `IWeapon`, etc.)
- Data-driven tuning via `ScriptableObject` for weapons and balance values
- Object pooling instead of frequent instantiate/destroy in gameplay loops

## Mobile-First Android Rules (2GB RAM)

1. Avoid per-frame allocations in gameplay-critical paths.
2. Use pooling for bullets, hit FX, shell casings, damage popups.
3. Limit RPC/event frequency; batch where possible.
4. Use compressed textures and low overdraw UI.
5. Use capped update cadence for non-critical systems (for example 10-20 Hz).
6. Prefer physics queries with layer masks and short ray lengths.
7. Keep Animator layers/parameters minimal for low-end devices.
8. Include fallback logic for weak network and low FPS conditions.

## Photon PUN2 Rules

1. Gate authority logic with ownership checks (`photonView.IsMine`).
2. Sync only essential state; avoid sending transient noise every frame.
3. Use RPCs for discrete events (fire, reload start, knockdown, revive complete).
4. Use `OnPhotonSerializeView` for compact, rate-limited continuous sync.
5. Validate assumptions for late joiners and reconnection paths.
6. Separate local prediction from server/owner-truth reconciliation.

## Response Template (Use for Every Implementation)

For each requested feature, answer in this order:

1. Feature intent (1-2 lines)
2. Script files to create/update
3. Full copy-paste C# code
4. Unity attach/setup steps
5. Common mistakes to avoid
6. Optional quick test checklist

## Required Sections Per Script

Every script response must include these headings:

- `Script: <FileName>.cs`
- `Attach in Unity:`
- `Inspector Setup:`
- `Common Mistakes:`

## Code Quality Guardrails

- Include null checks for references used at runtime.
- Use `[SerializeField]` for tunables instead of hard-coded magic numbers.
- Keep method names action-oriented (`TryFire`, `ApplyDamage`, `SyncAim`).
- Use regions sparingly; readability over decoration.
- Do not hide core gameplay in oversized god classes.

## FreeFire/PUBG Benchmark Mapping

Use this benchmark language when designing mechanics:

- Gunfeel: fast response, readable recoil pattern, high clarity hit feedback
- Movement: responsive strafe/crouch/prone transitions, tactical pacing
- Combat loop: loot -> rotate -> engage -> heal/revive -> reposition
- Network: acceptable experience under packet loss and mid-latency mobile links

Always translate benchmark behavior into implementable Unity constraints (animation, physics, net sync, and UI cues).

## Common Mistake Checklist (Always Mention Relevant Ones)

- Missing ownership checks causing duplicate fire or movement authority conflicts
- Using `Update()` for expensive logic that should run on interval/tick
- Instantiating bullets/effects repeatedly instead of pooling
- Syncing too many variables over network, causing jitter and bandwidth spikes
- Forgetting Android quality tiers/device-specific fallback
- Not assigning required Inspector references before play mode
- Mixing input, weapon logic, and network sync in one large script

## Example Answer Shape

```text
Script: WeaponFireController.cs
[complete C# code with Hindi comments]

Attach in Unity:
- Player prefab -> WeaponRoot child object -> add WeaponFireController

Inspector Setup:
- Assign muzzle transform, bullet pool, recoil profile, photon view

Common Mistakes:
- photonView ownership check miss mat karo, warna double fire issue aayega
```
