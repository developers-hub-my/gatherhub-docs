---
title: Generating Certificates
nextjs:
  metadata:
    title: Generating Certificates
    description: Issue certificates to eligible participants, download them, and revoke them in GatherHub.
---

Issue certificates to participants who met your eligibility rules, one at a time or in bulk. {% .lead %}

---

## Where Certificates Live

**Certificates** is one entry in the event menu, under **Wrap**. It has four tabs:

| Tab | What it's for |
|-----|---------------|
| **Settings** | Turn on **Issue certificates for this event** (this also shows Certificates to attendees in the app), set the certificate number prefix and public QR verification, and add **Eligibility Rules**. Expiry, scoring and bonus points, and the verification QR's position sit under **Advanced** |
| **Templates** | Design the certificate |
| **Issue** | See who is eligible and issue certificates |
| **Issued** | See, download or revoke what was issued |

Crew who can only issue certificates see the **Issue** and **Issued** tabs.

{% figure src="/images/features/certificates-settings.jpg" alt="Certificates page with the Settings, Templates, Issue and Issued tabs, the Issue certificates for this event switch on, General Settings and Eligibility Rules" caption="Certificates → Settings." /%}

---

## Before You Issue

1. **Settings**: switch on **Issue certificates for this event** and click **Save Settings**
2. **Settings → Eligibility Rules**: add the rules participants must meet. With no rules, every participant is eligible. See [Eligibility Rules](/docs/eligibility-rules)
3. **Templates**: create at least one template. The **Issue** tab asks you to create one first if there are none. See [Certificate Templates](/docs/certificate-templates)

---

## Issuing Certificates

Open **Certificates → Issue**. The cards at the top show **Total Participants**, **Certificates Issued** and **Pending**. Filter the list by status (**All Status**, **Not Issued**, **Already Issued**) and by template.

### One Participant

Click **Issue** on the participant's row and confirm.

### Several Participants

1. Tick the participants you want
2. Click **Issue N Certificates**
3. Check the count in **Confirm Bulk Issuance** and click **Issue Certificates**

### Automatically

Switch on **Auto-issue when eligible** in **Settings** and save. Once the event has ended, GatherHub issues a certificate every hour to each participant who meets your rules and doesn't have one yet. It runs for 7 days after the event ends. You can still issue by hand at any time.

Each participant gets an email with their certificate as soon as it is issued. They can also find it under [My Certificates](/docs/my-certificates) in the app, once certificates are switched on for the event.

{% callout title="Already issued" %}
A participant who already has a certificate shows **View** instead of **Issue**. It takes you to the **Issued** tab.
{% /callout %}

---

## Issued Certificates

Open **Certificates → Issued** to see every certificate for the event, with **Total Certificates**, **Active** and **Revoked** counts. Filter by **Active** or **Revoked**.

For each certificate you can:

| Icon | What it does |
|------|--------------|
| Eye (**Preview**) | Open the certificate in a new tab |
| Download arrow | **Download PDF** or **Download PNG** |
| Red cross (**Revoke**) | Withdraw it (see below) |

**Issue More** takes you back to the **Issue** tab.

---

## Revoking a Certificate

1. In **Issued**, click the red cross (**Revoke**) on the certificate's row
2. Enter the **Reason for revocation**
3. Click **Revoke Certificate**

A revoked certificate stays in the list under **Revoked**, and verifying it by QR or certificate number shows it as no longer valid.

---

## Certificate Numbers

Every certificate gets a unique number that starts with your **Certificate Number Prefix** (set in **Settings**, default `CERT`). Anyone can check a number or scan the QR on the certificate when **Public verification** is on. See [Certificate Verification](/docs/certificate-verification).

---

## Troubleshooting

| Problem | Check |
|---------|-------|
| The **Issue** tab says **No certificate templates** | Create a template under **Templates** first |
| Participants don't see Certificates in the app | **Issue certificates for this event** is off. Switch it on in **Settings** and save |
| Auto-issue didn't send anything | The event must have ended, the switch must be saved on, a template must exist, and participants must meet the rules. Events that sell certificates issue only to buyers |
| A participant isn't eligible | Compare their attendance with your **Eligibility Rules**. Remove or relax a rule, then issue again |
| A participant didn't get the email | Ask them to check spam, or download the certificate from **Issued** and send it yourself |

---

## Next Steps

- [Set up verification](/docs/certificate-verification)
- [Configure eligibility](/docs/eligibility-rules) rules
- [Design templates](/docs/certificate-templates)
