# VMS+

**A faster way to staff FIRST events in VMS.** VMS+ is a free Chrome extension for *FIRST* Volunteer Coordinators. It adds a dashboard on top of the Volunteer Management System (`my.firstinspires.org/VMS`) that puts all your events side by side and lets you assign, check and contact volunteers in bulk.

This repository hosts the downloads. **[Get the latest version →](../../releases/latest)**

> Unofficial and not affiliated with *FIRST*. Screenshots use made-up events and volunteers.

![Staffing: the Judge role across Saturday and Sunday, with two people staged for both days](docs/staffing-dark.png)

## What it does

- **One screen for a whole weekend.** Saturday and Sunday are separate events in VMS, but VMS+ shows and staffs them side by side, with a column per day.
- **Assign in bulk.** Stage assignments across events and days, review them, then apply them all at once. Minimum ages and Youth Protection are checked as you go.
- **See what's short.** Assigned versus target for every role at every event, with a tickbox to show only the roles still short. Edit or copy targets, add roles, copy invite links and QR codes.
- **Real shift times.** Set one time per event, or per role, and apply it to every assigned shift. No more 6am–10pm.
- **Bulk notify and messaging.** Send assignment emails across all your events at once, or message people by role and status.
- **Know your volunteers.** Flags for clearance, minors, training, consent, unnotified and partial assignments; one-click reminder drafts; roster export and emails for BCC; a details pane for every person.
- **Find any volunteer,** including applicants who were never assigned, whom VMS's own search can't find.
- **Headcounts** for food (people on site each day) and shirts (different people across events, with sizes).

![Roles: only the roles still short of target](docs/roles-dark.png)

![Find volunteers: partial names match applicants and assigned people across events](docs/find-dark.png)

## Install

1. Download `vms-plus-<version>.zip` from the [latest release](../../releases/latest) and unzip it.
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the unzipped folder.
4. Open any page on `my.firstinspires.org/VMS` and click the **VMS+** button in the bottom-right corner.

**To update:** download the new zip, replace the folder's files with the new ones, then click the reload icon on the VMS+ card in `chrome://extensions`.

## Safe by design

- **Read-only until you confirm.** Loading only reads from VMS. Every change (assignments, targets, shift times, emails) is previewed first and happens only when you confirm it.
- **It uses your own VMS login.** VMS+ can only see and do what your VMS account already can.
- **No servers.** Everything runs in your browser. Nothing is sent anywhere except VMS itself and the email drafts you choose to open. Volunteer details stay in memory; the browser saves only your settings and staged changes, as ID numbers without names or emails.
- **Gentle on VMS.** It limits how fast it sends requests, retries when VMS is slow, and backs off if VMS asks it to.

## Feedback

Bug reports and feature requests are welcome: [open an issue](../../issues). Small quality-of-life improvements are the whole point. The only thing I won't add is a feature that applies to a single event or one person's workflow.

If something goes wrong, click **Copy diagnostics** in VMS+ and paste it into the issue. It includes the version, what loaded and recent errors, without names or emails.
