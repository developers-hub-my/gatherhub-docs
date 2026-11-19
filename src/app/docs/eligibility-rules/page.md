---
title: Eligibility Rules
nextjs:
  metadata:
    title: Eligibility Rules
    description: Decide who qualifies for a certificate based on session attendance, activities and kit collection in GatherHub.
---

Eligibility rules decide who qualifies for a certificate: how many sessions they attended, which activities they completed, what they collected. {% .lead %}

---

## Where to Set Them

1. Open your event and click **Certificates** (under **Wrap**)
2. Stay on the **Settings** tab and find **Eligibility Rules**
3. Click **Add Rule**, fill it in, then click **Save Settings**

{% callout title="No rules means everyone" %}
With no rules, every participant is eligible. Add at least one rule if the certificate should prove attendance.
{% /callout %}

---

## Building a Rule

Each rule has four fields:

| Field | What it means |
|-------|---------------|
| **Type** | What to count: **Session Attendance**, **Activity Completion** or **Kit Collection** |
| **Condition** | **Minimum Count**, **All Items** or **Specific Items**. Session Attendance also has **Percentage** |
| **Value** | The number for **Minimum Count**, or the percent for **Percentage** |
| **Which …?** | For **Specific Items**: tick the sessions, activities or kit items. The participant must complete every one ticked |
| **Description** | A short label, e.g. "Attend 3 sessions" |

A participant must pass **every** rule to be eligible.

### Examples

| Goal | Type | Condition | Value |
|------|------|-----------|-------|
| Attend at least 3 sessions | Session Attendance | Minimum Count | 3 |
| Attend 80% of sessions | Session Attendance | Percentage | 80 |
| Complete every activity | Activity Completion | All Items | — |
| Attend the keynote and the workshop | Session Attendance | Specific Items | tick both |
| Collect at least one kit item | Kit Collection | Minimum Count | 1 |

Attendance comes from session check-ins, activity completions and kit collection recorded during the event. See [Attendance Tracking](/docs/attendance-tracking).

---

## Scoring (Optional)

Under **Advanced** on the same tab you can turn on scoring:

| Setting | What it does |
|---------|--------------|
| Points per Session / Activity / Kit Item | Points a participant earns for each |
| Bonus rules | Extra points for **Full Attendance**, **Early Registration**, **All Activities** or **All Kit Items** |

The score appears next to each participant on the **Issue** and **Issued** tabs. It does not change who is eligible; only the rules above do.

**Expiry Days** (also under **Advanced**) makes certificates expire that many days after they are issued. Leave it empty for no expiry.

---

## Checking Who Qualifies

Open **Certificates → Issue**. Each participant's row shows whether they meet your rules, and the cards at the top show how many are pending. Issue from there. See [Generating Certificates](/docs/generating-certificates).

---

## Next Steps

- [Issue certificates](/docs/generating-certificates)
- [Design templates](/docs/certificate-templates)
- [Track attendance](/docs/attendance-tracking)
