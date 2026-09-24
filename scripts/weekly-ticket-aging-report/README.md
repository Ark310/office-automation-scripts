# Weekly ticket aging report

A small Tkinter tool that turns two ticket exports into the weekly aging summary for management.

**Inputs**

1. **Main report file:** all tickets (CSV / XLS / XLSX; CSV is tried as UTF-8, then Latin-1, then cp1252).
2. **Overdue file:** the overdue-tickets export.
3. **Last week's five numbers**, typed into the form.

**Logic**

- Drop parked tickets (column AA = `Y`).
- Days delayed = today minus Internal Target Date (column Z), bucketed as *On Track, 1–14, 15–30, 31–60, 61–90, 91–150, 151–200, 201+ days*, or *No Internal Target Date*.
- Exclude early and waiting-on-client statuses (New, Clarification Required, Pending Client Approval, Pending Client UAT) and the internal organization.
- Tickets with no date that are still in scoping count as *Pending Assignment*, not *No Date*.

**Output:** an Excel workbook with four sheets:

| Sheet | Content |
|---|---|
| Part1 | Delayed / On time / Pending assignment / No date / Total: last week, this week, % change, % of total |
| Part2 | Pivot by project: On Track, Delayed, No Date |
| Part3 | Open tickets per organization |
| Part4 | Status counts from the overdue file |

```bash
pip install -r ../../requirements.txt
python weekly_report.py
```

> The column positions (3, 4, 10, 25, 26) match the portal's export layout at the time. If your export differs, adjust them.
