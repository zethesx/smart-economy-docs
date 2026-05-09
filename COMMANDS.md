# Commands

Commands can be used from in-game chat. Some commands can also be run from the server console.

## General

```text
/smart_economy_version
```

Shows the resource version and enabled modules.

```text
/economy_health
```

Shows the basic economy health status.

```text
/economy_report
```

Shows a short admin economy report.

```text
/economy_dashboard
```

Opens the lightweight NUI dashboard.

## Developer Test Commands

These are useful for server testing and integration checks.

```text
/see_price itemName basePrice
```

Example:

```text
/see_price water 10
```

```text
/see_payout jobName baseAmount
```

Example:

```text
/see_payout mining 100
```

```text
/register_purchase itemName amount
```

Example:

```text
/register_purchase water 5
```

```text
/register_sale itemName amount
```

Example:

```text
/register_sale iron 3
```

```text
/register_job jobName
```

Example:

```text
/register_job mining
```

## Notes

Test commands can be disabled in the resource configuration for live servers.
