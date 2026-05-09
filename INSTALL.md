# Installation

This guide explains the basic setup for Smart Economy Engine.

## 1. Add The Resource

Place the `smart_economy_engine` folder inside your FiveM server resources folder.

Recommended path:

```text
resources/[standalone]/smart_economy_engine
```

## 2. Add server.cfg Line

Open `server.cfg` and add:

```cfg
ensure smart_economy_engine
```

## 3. Recommended Start Order

Without QBCore:

```cfg
ensure smart_economy_engine
```

With QBCore:

```cfg
ensure qb-core
ensure smart_economy_engine
```

If you are integrating shops or jobs, start those scripts after the economy engine:

```cfg
ensure qb-core
ensure smart_economy_engine
ensure qb-shops
ensure your-job-resource
```

## 4. Test The Resource

In game chat, run:

```text
/smart_economy_version
```

Then try:

```text
/economy_health
/economy_report
/economy_dashboard
```

## 5. Open The Dashboard

Run:

```text
/economy_dashboard
```

The dashboard is a lightweight admin panel for monitoring economy status and tracked activity.

## 6. Integrate Existing Scripts

Existing scripts can call Smart Economy Engine exports for dynamic prices and payouts.

Example:

```lua
local price = exports['smart_economy_engine']:GetItemPrice('water', 10)
```

```lua
local payout = exports['smart_economy_engine']:GetJobPayout('mining', 100)
```
