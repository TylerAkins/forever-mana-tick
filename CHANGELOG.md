# Changelog

## 1.2.2 - 2026-12-16

- Update WoW Forever compatibility for game build 1.60.2.71347 (Interface 16002).

## 1.2.1 - 2026-11-21

- Skip forbidden frames during the Leatrix Plus mana bar scan so a protected aura button cannot abort the display refresh.

## 1.2.0 - 2026-11-14

- Show the mana countdown and regeneration sweep on Leatrix Plus's optional druid power bar in cat and bear form.
- Follow every visible player mana bar in shapeshift forms, including bars that become available or change after login.
- Ignore restricted visibility, unit, texture, and atlas values while locating compatible bars.
- No sparks are added when no compatible mana bar is present.

## 1.1.0 - 2026-11-11

- Add synchronized countdown and regeneration sparks to the personal resource display's primary power bar when available.
- Show separate energy and mana timers on the personal resource display in druid cat form.
- Apply the spark size setting to each power bar.

Targets WoW Forever Interface 16001. The personal resource display was tested in game; the full client verification checklist remains pending.

## 1.0.0 - 2026-11-04

- Preserve the mana five-second countdown and periodic channel tracking when maximum mana changes.
- Ignore capacity changes for inactive resources so they cannot reset the active display.
- Exclude Go development tools and local build directories from CurseForge packages.

Prepared for the November 4 launch, targeting WoW Forever Interface 16001. Gain/loss text requires readable power values. Tick timing and spell-based mana countdowns are estimates. In-game verification is pending.

## 0.2.0 - 2026-10-17

- Add a persistent spark size slider, with the previous 150% size as the new 100% default.
- Synchronize rogue and cat-form druid energy estimates with observed energy ticks.
- Add a local addon compiler with an option to install directly into the Forever beta client.

Targets the WoW Forever beta client. Gain/loss text requires readable power values. Tick timing and spell-based mana countdowns are estimates. In-game verification is pending.

## 0.1.1 - 2026-10-10

- Fix missing mana indicators on the Forever client's default player frame.
- Keep an estimated mana countdown and regeneration sweep available when power values are restricted, using readable spell costs and native display APIs.
- Add energy tick estimates and energy-change text for rogues and cat form.

Targets the WoW Forever beta client. Gain/loss text requires readable power values. Tick timing and spell-based mana countdowns are estimates. In-game verification is pending.

## 0.1.0 - 2026-10-10

- Add a five-second-rule countdown spark to the default player mana bar.
- Show an estimated two-second mana tick spark and fading mana gains and losses.
- Hide mana indicators while another resource is active, including druid forms.

Targets the WoW Forever beta client. Tick timing is an estimate; potions and other mana gains can reset it. In-game verification is pending.
