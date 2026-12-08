# Forever Mana Tick

Mana and energy timing indicators for the default player power bar and personal resource display in **WoW Forever**.

## Features

- A spark moves from right to left for five seconds after a readable mana-cost cast or observed mana spending. Known periodic mana channels hold the countdown until the channel stops.
- A second spark moves from left to right over an estimated two-second mana or energy regeneration cycle.
- Mana gains appear in blue, energy gains in yellow, and losses in purple, then fade.
- The spark size matches the default power bar. Adjust it under **Esc > Options > AddOns > Forever Mana Tick**.
- The display follows the active mana or energy resource. Other resources hide the indicators.
- In druid cat form, the personal resource display can also show a separate mana timer on its alternate bar.
- The selected spark size is saved account-wide. No external runtime dependencies are required.
- With Leatrix Plus, the **Show druid power bar** option adds a mana bar in cat and bear form. When that bar is present, the mana countdown and regeneration sweep also appear on it. Leatrix Plus is optional.

## Installation

Download a versioned ZIP from [GitHub Releases](https://github.com/TylerAkins/forever-mana-tick/releases). Extract the `ForeverManaTick` folder into the Forever client's `Interface/AddOns` directory, then enable **Forever Mana Tick** at character selection.

The installed layout must be `Interface/AddOns/ForeverManaTick/ForeverManaTick.toc`. Remove or disable ManaTickTrackerPlus to avoid duplicate indicators.

## Compatibility and limitations

This port targets WoW Forever beta build **1.60.1.70338**, Interface **16001**. Retail, Era, and other Classic clients are outside the supported scope. The personal resource display was tested in game; the full client verification checklist remains pending.

The addon follows Blizzard's default player power bar and, when available, the personal resource display's primary power bar and a druid's alternate mana bar in cat form. If Leatrix Plus is loaded with **Show druid power bar** enabled, its player-frame mana bar also receives the indicators in cat and bear form. The addon finds compatible player mana bars without a Leatrix Plus dependency. Replacement unit frames that hide the default bar can stop timing updates.

When power values are restricted, successful casts with readable mana costs can still start an estimated five-second countdown. The regeneration spark uses a native mana or energy percentage curve for opacity at full resource and a public clock for the sweep. Gain and loss text pauses until values become readable, then starts from a fresh baseline.

Tick timing is an estimate that can synchronize to readable resource gains. Potions, refunds, and other gains can reset the cycle. Observed mana losses start the five-second countdown; events do not identify whether every loss suppresses regeneration. A spell-cost countdown can also differ from actual spending after discounts or refunds. If spell information is restricted too, that cast cannot start the countdown. At full mana or energy the regeneration spark disappears. The addon does not predict or change regeneration.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for local checks, builds, and release preparation. [Development notes](docs/DEVELOPMENT.md) cover source analysis and the in-game verification checklist.

## Credits and license

The installed addon is derived from ManaTickTrackerPlus by Dustin Checketts and distributed under the preserved [MIT license](LICENSE). Development tooling adapted from forever-quest-markers is GPL-3.0-or-later. See [ATTRIBUTION.md](ATTRIBUTION.md).
