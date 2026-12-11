---
name: altimate-snowflake-teams
description: Team cost on a Snowflake tenant (reports without the databricks_ prefix) - what a team spent in total, per day or on average, which team pays, unattributed spend, whether each team can see what it pays for, and how an Admin or Owner changes a team's rules. Use when a question names a team or asks about team cost, attribution rules or access rules on Snowflake.
---

# Snowflake team attribution with the Altimate MCP

Use the call rules in the `altimate-mcp` skill and the catalog in `altimate-snowflake`. Run each report named below with `run_report(report=..., arguments=...)` (if `list_reports` is not listed, call the report as a tool with the same arguments). Choose `team` as in the `altimate-mcp` skill ("Choose the team") and keep the same scope on every call of one workflow; owner-only steps run without `team`.

## Two bases

A team's cost can be read two ways, and they need not agree (see "Two ways to read a team" in `altimate-snowflake`):

- Attribution, the attributed spend per team: `team_cost_by_team`, and the owner-only `team` filter on `warehouse_cost_trend`, `warehouse_cost_by_warehouse`, `query_cost_trend` and the `query_cost_by_*` reports, called without the `team` argument.
- The team's view: the `team` argument on `total_cost` and `overall_cost_trend`, recomputed from the team's rules. It is refused for a rule type it cannot apply.

Answer "what did team X spend" through attribution. Use the view only when the user wants what the team's members see. Say which basis answered; never mix the two in one comparison.

## What did one team spend, per day or on average? (owner)

1. `warehouse_cost_trend`, `granularity: "day"`, `filters: {"team": ["<name>"]}`, no `team` argument, over complete days (end yesterday, or on `provenance.data_through` when earlier). The mean is the sum of the rows divided by the number of days; give the dates.
2. `team_cost_by_team` with `team` over the same window for the total; the daily rows sum to it.
3. Per warehouse or per user inside that team: `warehouse_cost_by_warehouse` or `query_cost_by_user` with the same `team` filter.

A member reads their own team's total with `team_cost_by_team` without `team`; the `team` filter is owner-only. `overall_cost_trend` with `team` gives the team's view per day, a different basis, and can be refused for the team's rule types.

Example, "mean daily spend of data-products over the last seven days", asked on 2026-10-21:

```json
{"report": "warehouse_cost_trend", "arguments": {"start_date": "2026-10-14", "end_date": "2026-10-20", "granularity": "day", "filters": {"team": ["data-products"]}}}
```

## Which team pays?

`team_cost_by_team` gives each team's attributed spend, per warehouse or per query as the tenant is configured. The owner calling without `team` sees every team; a member calling without `team` sees their own teams; a call with `team` returns only that team's row, for an owner and a member alike. Never add those per-team figures into one total, because attribution can overlap.

1. `team_cost_by_team` over the window. Compare with `total_cost` for the same window (owner without `team`) to show how much of the bill teams cover.
2. To explain a team's figure (owner): `run_report(report="team_attribution_rules", arguments={"filters": {"team": ["<name>"]}})` lists the warehouses, users, tags and other resources it is charged for. Rules marked `excluded_from_attribution` are not used.

## Unattributed spend (owner)

1. `warehouse_cost_by_warehouse`, `limit: 1000`.
2. `team_attribution_rules` with no filter; page through `next_cursor`. Collect every warehouse named in an active rule that is not excluded.
3. Warehouses in step 1 that no rule names are unattributed. Sum their cost and list the largest.

## Can each team see what it pays for? (owner)

Compare `team_access_rules` with `team_attribution_rules`, team by team. A resource a team is charged for but has no access rule for is a gap worth reporting.

## Change a team's rules (Admin or Owner)

Team changes are actions, not reports. List them with `list_team_actions` (optionally `actions`, to get input schemas) and run one with `run_team_action(action=..., arguments=...)`, without `team`. The team an action changes is `team_name` inside `arguments`; `arguments` never holds `team`. If `list_team_actions` is not listed, the tenant cannot change teams through the MCP: send the user to the Altimate app.

Actions: `team_create`, `team_update`, `team_attribution_rule_create`, `team_attribution_rule_update`, `team_attribution_rule_delete`, `team_access_rule_create`, `team_access_rule_update`, `team_access_rule_delete`, `snowflake_team_sync`.

Only run an action when the user asked for that change. Demonstrate team rule changes only on an internal test tenant, never on a customer tenant.

1. Before an update or delete, read the current group: `run_report(report="team_attribution_rules", arguments={"filters": {"team": ["<name>"]}})` (or `team_access_rules`). Build `conditions` from every record of the team that shares one `rule_group`: each record's `resource_type`, `attribute`, `condition`, `value` and `tag_key` as listed, never `rule_group`. The reports are Owner only: an Admin who is not an Owner is refused, so ask the user for the exact conditions and never guess a group. A rule group is changed or deleted whole. Update also takes `new_conditions`; create takes `conditions`. `team_update` takes `team_name` and optional `new_name`, `description`, `add_members`, `remove_members`; `team_create` takes `team_name`, `description`, `members`.
2. Dry run. Every action except `snowflake_team_sync` dry-runs by default (`dry_run` is true): nothing is saved, and the result has before, after, matches, kept and a `preview`. Member emails without an account are invited on apply; say so.
3. Show the user the dry-run result and ask before applying.
4. Apply: the same action with the same arguments, `dry_run` false, `confirm` true and that `preview`, within 15 minutes. Any other change to the arguments or the team needs a new dry run.

Example dry run, charging a team for every warehouse whose name starts with `FIN_`:

```json
{"action": "team_attribution_rule_create", "arguments": {"team_name": "Finance", "conditions": [{"resource_type": "warehouse", "attribute": "name", "condition": "startWith", "value": "FIN_"}]}}
```

`snowflake_team_sync` is tenant-wide and has no `dry_run` and no preview token. `operation` `preview` (the default, no `run_id`) returns a `run_id`; call `operation` `status` with that `run_id` until the preview is ready (`search`, `offset` and `limit` page through it) and show it. Apply only after the user confirms, with `operation` `apply`, the same `run_id` and `confirm` true; `confirm` is true only with `apply`.
