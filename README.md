# Azure Monitor KQL queries

Ready-to-use KQL queries for Azure Monitor and Log Analytics, grouped by what they answer. They use standard tables (`Heartbeat`, `Perf`, `Event`, `SigninLogs`) so they work in any workspace that collects that data. Each query file starts with a short comment explaining what it does and which table it needs.

## Prerequisites

- A Log Analytics workspace
- Machines sending data to it: the Azure Monitor Agent, or Azure Arc-enabled servers with the agent installed
- For `SigninLogs`: Microsoft Entra diagnostic settings sending sign-in logs to the workspace

## How to use a query

1. Open your Log Analytics workspace in the Azure portal
2. Select **Logs**
3. Paste the contents of a `.kql` file and select **Run**
4. To alert on it, select **New alert rule** from the query results page

## Queries

| File | What it does |
|---|---|
| [low-disk-space.kql](queries/low-disk-space.kql) | Servers with less than a set percentage of free disk space |
| [missing-heartbeat.kql](queries/missing-heartbeat.kql) | Machines that stopped reporting in the last hour |
| [high-cpu-memory.kql](queries/high-cpu-memory.kql) | Machines with sustained high CPU or low available memory |
| [failed-signins.kql](queries/failed-signins.kql) | Users with repeated failed sign-ins in the last 24 hours |

## Notes

- Counter names differ between Windows and Linux and between agent types, so check which counters your workspace collects
- Thresholds in the queries are examples. Tune them before using one as an alert
- Never paste real query results into this repo

## Status

These queries have not yet been run against a workspace. Test each one in your own environment before relying on it.
