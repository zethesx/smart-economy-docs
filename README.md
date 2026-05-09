# Smart Economy Engine

Turn your static FiveM economy into a living economy.

Smart Economy Engine is a modular dynamic economy resource for FiveM RP servers. It helps existing scripts react to player activity with dynamic prices, job payout multipliers, economy health signals, admin reports, and a lightweight monitoring dashboard.

It is designed to enhance your current server stack, not replace it.

## Feature Highlights

- Dynamic item pricing
- Supply and demand tracking
- Dynamic job payout multipliers
- Economy state and trend labels
- Shop adapter exports
- Job adapter exports
- Optional QBCore bridge
- Text-based admin reports
- Lightweight NUI dashboard
- JSON persistence for the MVP

## Lightweight Dashboard

Smart Economy Engine includes a clean admin dashboard for monitoring economy status, inflation pressure, demand pressure, tracked purchases, tracked sales, job activity, top items, and top jobs.

The dashboard is built with plain HTML, CSS, and vanilla JavaScript. No React, Vue, npm, or build step is required.

## Modular Integration Philosophy

Smart Economy Engine does not create mining, garbage, taxi, police, EMS, mechanic, illegal, shop, or inventory systems from scratch.

Instead, your existing scripts call simple exports when they need:

- a dynamic item price
- a dynamic job payout
- to register a sale
- to register a purchase
- to register job activity
- an economy health report

## Screenshots

Screenshots will be added during marketplace preparation.

- Dashboard overview
- Economy metrics
- Admin tools
- Integration examples

See [SCREENSHOTS.md](SCREENSHOTS.md).

## Quick Start

1. Add `smart_economy_engine` to your server resources folder.
2. Add this to `server.cfg`:

```cfg
ensure smart_economy_engine
```

3. Restart the server.
4. Run:

```text
/smart_economy_version
```

5. Open the dashboard:

```text
/economy_dashboard
```

## Installation Summary

For beginner installation steps, see [INSTALL.md](INSTALL.md).

## Documentation

- [INSTALL.md](INSTALL.md)
- [FEATURES.md](FEATURES.md)
- [COMMANDS.md](COMMANDS.md)
- [FAQ.md](FAQ.md)
- [SCREENSHOTS.md](SCREENSHOTS.md)
- [ROADMAP.md](ROADMAP.md)

## Roadmap Preview

Planned future work includes:

- ESX bridge
- SQL storage support
- Discord alerts
- AI economy advisor
- Advanced dashboard charts

See [ROADMAP.md](ROADMAP.md).
