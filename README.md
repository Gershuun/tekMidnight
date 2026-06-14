# tekticles — WoW Midnight Fix

This is a patched version of `tekticles.lua` for **World of Warcraft: Midnight** (and any future versions where global font objects may be nil).

## The Problem

The original addon crashes on load with:

```
tekticles/tekticles.lua:2: attempt to index local 'obj' (a nil value)
```

This happens because WoW Midnight removed or renamed several global font objects (e.g. `AchievementFont_Small`, `BossEmoteNormalHuge`, etc.) that the addon passes directly to `SetFont`. When those globals don't exist, `obj` is `nil`, and calling `obj:SetFont(...)` throws a Lua error.

## The Fix

A single nil-guard was added at the top of the internal `SetFont` function:

```lua
local function SetFont(obj, font, size, style, r, g, b, sr, sg, sb, sox, soy)
    if not obj then return end  -- guard: font object may not exist in this WoW version
    ...
end
```

This makes the addon silently skip any font object that doesn't exist in the current game version, instead of throwing an error and halting execution. Font objects that *do* exist continue to be styled normally.

## Installation

Replace the existing `tekticles.lua` in your `Interface/AddOns/tekticles/` folder with the patched version from this repo. All other addon files remain unchanged.

## Compatibility

- ✅ WoW Midnight
- ✅ WoW Retail (tested against Interface 110207 / 120000 / 120001)
- ✅ Should be forward-compatible — new versions that remove further font globals will be handled gracefully

## Original Addon

- **Author:** tekkub, Crabby654  
- **Version:** 7.0  
- **Project:** [tekticles on CurseForge](https://www.curseforge.com/wow/addons/tekticles)

This patch only modifies `tekticles.lua`. Credit for the original addon belongs entirely to its authors.
