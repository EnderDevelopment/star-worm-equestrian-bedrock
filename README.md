# Star Worm Equestrian for Bedrock — Minecraft Bedrock Add-on

Star Worm Equestrian for Bedrock is a Minecraft Bedrock Edition add-on that brings custom tameable and rideable horses to your worlds, inspired by the gameplay style of the Java mod Star Worm Equestrian while using entirely original Bedrock-native models, animations and behaviors. The add-on implements custom horse entities (Friesian Horse and Quarter Horse) as behavior pack and resource pack definitions with custom geometry, idle/walk/eat animations, taming by feeding apples, saddling and riding, natural surface spawning in plains biomes, and spawn eggs for creative use. It is an original adaptation for the Bedrock engine, not a copy of the original mod's assets.

## Install

1. Download or clone this repository.
2. Open the `EquestrianHorses_RP` and `EquestrianHorses_BP` folders and check both `manifest.json` files: replace every `uuid-placeholder` with your own generated UUIDs (UUID v4), unique for the header and each module.
3. Add the horse texture by hand: place a 64x64 PNG at `EquestrianHorses_RP/textures/entity/equestrian/friesian_horse.png` matching the UV layout of `geometry.equestrian.friesian_horse` (and optionally one for the Quarter Horse). No texture PNG ships with the pack.
4. Zip the two folders separately as `.mcpack` files (or both together as a `.mcaddon`), or import the folders directly.
5. Open the file(s) with Minecraft Bedrock Edition (min engine version 1.26.40; tested target 1.26.62).
6. In your world settings, activate both "Equestrian Horses BP" (behavior) and "Equestrian Horses RP" (resource). Enable the Beta APIs experiment if your version requires it.

## Use

1. Create or open a world with both packs active.
2. Find horses: Friesian and Quarter Horses spawn naturally in herds of 2–4 on the surface in plains biomes (light level 7+). You can also use their spawn eggs from the creative inventory, or summon them:
   - `/summon equestrian:friesian_horse`
   - `/summon equestrian:quarter_horse`
3. Tame a horse: hold an apple and interact with the horse. Feeding tames it (hearts particle on success). Apples, golden apples and wheat also tempt untamed horses toward you.
4. Saddle the tamed horse with a saddle.
5. Ride: interact with the saddled, tamed horse. Each breed has distinct stats once tamed:
   - Friesian Horse: 30 health, movement 0.32, jump strength 1.1
   - Quarter Horse: 28 health, movement 0.38, jump strength 1.3
6. Untamed horses can be leashed (soft 4 / hard 6 / max 10 blocks), named with a name tag, and follow you when tempted with food. Horses panic when hurt and avoid water when pathing.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/6f49a550-90fd-4ac8-b766-d46a5238c31a?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=6f49a550-90fd-4ac8-b766-d46a5238c31a
