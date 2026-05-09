# Features

## Dynamic Pricing

Smart Economy Engine can return a dynamic item price based on tracked purchase and sale activity.

Use this when an existing shop, market, crafting, or selling script needs a price that can react to server activity.

## Economy States

The economy state layer provides simple labels such as:

- stable
- growing
- inflated
- hyperinflated
- deflated
- recovering

These labels help admins understand the current economy direction without reading raw numbers only.

## Shop Adapter

The shop adapter gives existing shop scripts helper exports for dynamic pricing and activity tracking.

It does not overwrite `qb-shops`, `ox_inventory`, or any other shop resource.

## Job Adapter

The job adapter helps existing job scripts use dynamic payouts.

It does not create jobs. It can enhance mining, garbage, taxi, mechanic, EMS, police, illegal jobs, custom jobs, and more.

## QBCore Bridge

The optional QBCore bridge provides QBCore-friendly callbacks and events.

Existing scripts can still use direct exports if preferred.

## Dashboard

The dashboard is a lightweight NUI admin panel for viewing:

- economy state
- economy trend
- inflation pressure
- demand pressure
- total purchases
- total sales
- total job activity
- top tracked items
- top tracked jobs

It uses plain HTML, CSS, and vanilla JavaScript.

## Admin Reports

Admins can use a text-based report command to quickly inspect economy status without opening a dashboard.

This is useful for debugging, balancing, and early server testing.
