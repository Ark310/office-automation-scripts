# Flow: Ticket Due Responses - Daily Reminder (Power Automate)

A Power Automate flow that tells the support team, once a day, how many tickets are waiting on a reply from us. It is the delivery half of [tickets-due-response-monitor](https://github.com/Ark310/tickets-due-response-monitor). That Python script logs into the portal, exports the *due response* queue and prints a formatted message. This flow schedules it and posts the result.

> Only a desktop run-shortcut (`.url`) existed in the source folder. The flow definition itself lives in the Power Automate tenant and is not exported here. The shortcut's environment and workflow IDs are intentionally omitted.

## Steps

```mermaid
flowchart LR
    A[Daily trigger] --> B[Power Automate Desktop<br/>Run Python script]
    B --> C{Script output}
    C -- "count < 15" --> D[Do nothing]
    C -- "15-20" --> E[Post mild update<br/>to team channel]
    C -- "> 20" --> F[Post urgent alert<br/>to team channel]
```

1. **Trigger:** a daily run (the exact schedule was not exported). The flow can also be started on demand from a desktop shortcut that opens `ms-powerautomate:/console/flow/run?...`.
2. **Run the monitor:** a Power Automate Desktop action runs `tickets_due_monitor.py` headless and captures stdout.
3. **Branch on the message:** the script already applies the thresholds (silent below 15, mild update from 15 to 20, urgent above 20), so the flow only forwards non-empty output.
4. **Deliver:** post the message to the team's Teams channel.

## Configuration (placeholders)

| Setting | Value |
|---|---|
| Schedule | `YOUR_SCHEDULE_HERE` (e.g. Mon–Fri 09:00 local) |
| Script path | `YOUR_SCRIPT_PATH_HERE\tickets_due_monitor.py` |
| Teams team / channel | `YOUR_TEAM_HERE` / `YOUR_CHANNEL_HERE` |

## Known limitation

In Sep 2026 an investigation found that the queue behind this flow silently omits tickets whose client emailed from an address with no portal user record. So the daily count can be **under-stated**. See [support-portal-dashboard-widgets → Tickets Due Response](https://github.com/Ark310/support-portal-dashboard-widgets/tree/main/widgets/tickets-due-response).

## History

- **28 Jan 2026:** a throwaway script (it prints a random number and a timestamp) sits next to the shortcut. It looks like a smoke test of running Python from the flow. It is not included here.
- **29 Jan 2026:** the desktop run-shortcut for the daily reminder flow was created.
