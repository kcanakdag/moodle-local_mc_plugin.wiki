# Frequently Asked Questions

## General

### What is MoodleConnect?
MoodleConnect is a service that connects your Moodle LMS to external tools like Airtable, Google Sheets, webhooks, and more. It captures Moodle events and routes them to your configured destinations — and can also execute actions back inside Moodle — based on automations you define.

### Is MoodleConnect free?
MoodleConnect offers a free tier with:
- Unlimited automations
- 100 actions/month
- 7-day log retention

Paid plans offer higher action limits and longer retention. All plans have unlimited automations.

### Do I need coding skills?
No! MoodleConnect is designed for administrators without programming experience. The visual interface lets you:
- Connect with one click
- Map fields with drag-and-drop
- Configure destinations with simple forms

### Is my data secure?
Yes. MoodleConnect uses:
- HTTPS encryption for all communication
- HMAC-SHA256 signatures for request authentication
- Encrypted credential storage
- No sensitive data stored in Moodle

## Installation & Setup

### Which Moodle versions are supported?
Moodle 4.0 and higher. The plugin is tested against:
- Moodle 4.0 (PHP 7.4, 8.0)
- Moodle 4.5 LTS (PHP 8.1, 8.3)
- Moodle 5.0 (PHP 8.2, 8.4)

### What plugin version do I need?
Version **5.2.0** or higher is recommended for full functionality including:
- Reverse sync (automatic event configuration)
- Action limit management
- Health checks
- **Moodle Actions** (enroll users, send messages, issue certificates, etc.)

### Can I install on Moodle Cloud?
It depends on your Moodle Cloud plan. Some plans allow plugin installation, others don't. Check with your Moodle Cloud provider.

### Does it work with Totara?
The plugin is designed for standard Moodle. It may work with Totara but isn't officially tested or supported.

## Configuration

### Do I need to select events in Moodle?
No! MoodleConnect uses **reverse sync** — when you create an automation in the dashboard, the plugin is automatically told which events to send. No manual event selection needed.

### Can I connect multiple Moodle sites?
Yes! Each Moodle site connects independently. In your MoodleConnect dashboard, each site appears separately with its own automations and logs.

### What if I change my Moodle URL?
You'll need to reconnect. Click "Reconnect" in plugin settings after changing your URL. Your automations and configuration are preserved.

### What happens if someone else connects my Moodle site?
If a Moodle admin connects the site to a different MoodleConnect account, the previous connection is automatically disconnected. The Moodle admin controls where the plugin sends data.

## Events

### Which events can I capture?
Any Moodle event! Common ones include:
- User created/updated/deleted
- Course enrollments
- Course completions
- Assignment submissions
- Quiz attempts
- Grade changes

### Are custom events supported?
Yes, if your custom plugin fires standard Moodle events, MoodleConnect can capture them.

### How often are events sent?
Events are sent in real-time as they occur. There's no batching or delay.

### Can I filter events by course?
Yes! When creating an automation, you can:
- Send events from all courses (default)
- Include only specific courses
- Exclude specific courses

### What happens if an action fails?
MoodleConnect automatically retries failed actions with exponential backoff:
- 1st retry: 30 seconds
- 2nd retry: 2 minutes
- 3rd retry: 10 minutes
- 4th retry: 30 minutes
- 5th retry: 1 hour

After 5 attempts, the action is marked as failed. You can see all attempts in the Logs tab.

## Automations

### How many automations can I create?
Unlimited on all plans! Create as many automations as you need.

### Can one event trigger multiple actions?
Yes! A single automation can have multiple actions, each sending to different destinations or executing different Moodle Actions with different configurations.

### What destinations are supported?
Currently:
- **Airtable** — Full support with create/upsert modes and field behaviors
- **Google Sheets** — Full support with create/upsert modes and field behaviors
- **Webhooks** — Any HTTP endpoint (Zapier, Make, n8n, custom APIs, etc.)
- **Moodle Actions** — Execute actions inside Moodle (enroll users, send messages, issue certificates, award badges, suspend enrolments, add to groups, add to cohorts)

More integrations coming soon!

### What are Moodle Actions?
Moodle Actions let your automations trigger actions _inside_ Moodle. Instead of sending data to an external service, the action is dispatched back to your Moodle plugin for execution. See [Moodle Actions](Moodle-Actions) for full details.

## Action Limits

### What are actions?
An "action" is any outgoing operation triggered by an automation — sending a row to Airtable, appending to Google Sheets, firing a webhook, or executing a Moodle Action. Each destination in an automation counts as one action.

For example: one event triggering an automation with 3 actions (Airtable + Google Sheets + Moodle Action) = 3 actions counted.

### What happens if I exceed my action limit?
MoodleConnect uses a tiered approach:

| Usage | What Happens |
|-------|-------------|
| 80% | Email warning sent |
| 100% | Email notification, actions continue (grace period) |
| 110% | Actions blocked until next month |

When blocked, the Moodle plugin is notified and stops sending events to save resources.

### When does my action count reset?
Monthly, based on your account creation date.

### Do failed actions count against my limit?
Yes, all actions that are enqueued count regardless of processing outcome.

### Do retries count against my limit?
No, only the initial action counts. Retries don't consume additional quota.

## Billing

### What are the plan limits?

| Plan | Actions/Month | Log Retention | Price |
|------|---------------|---------------|-------|
| Free | 100 | 7 days | $0 |
| Pro | 5,000 | 30 days | $29/mo ($23/mo yearly) |
| Scale | 25,000 | 90 days | $79/mo ($63/mo yearly) |
| Enterprise | Unlimited | 365 days | Contact us |

All plans include unlimited automations and sites.

### Is there a money-back guarantee?
Yes! First-time paid subscribers get a 14-day money-back guarantee. If you're not satisfied, request a full refund within 14 days of your first subscription.

### How do I upgrade my plan?
Log in to moodleconnect.com, go to Settings, and click "Manage Subscription" to access the billing portal.

### Can I cancel anytime?
Yes, you can cancel at any time. Your subscription continues until the end of the billing period.

## Troubleshooting

### Events aren't being sent
1. Check plugin is connected (green status in Moodle)
2. Verify you have active automations in the dashboard
3. Enable debug mode and check the log
4. Ensure plugin version is 5.2.0+

See [Troubleshooting](Troubleshooting) for detailed steps.

### How do I test if it's working?
1. Create an automation for "User Created"
2. Create a test user in Moodle
3. Check the Logs tab in MoodleConnect dashboard
4. Verify data appears in your destination

### Where are the logs?
- **Plugin debug log**: `{moodledata}/moodleconnect_debug.log`
- **Automation execution logs**: MoodleConnect dashboard → Site → Logs

### What do the event statuses mean?

| Status | Meaning |
|--------|---------|
| received | Event arrived from Moodle |
| pending | Matched automation, awaiting queue |
| queued | In job queue, waiting for worker |
| processing | Worker is executing |
| completed | Successfully sent to destination |
| retrying | Failed, scheduled for retry |
| failed | Exhausted all retries |
| blocked | Rejected due to limit exceeded |

## Privacy & Compliance

### Is MoodleConnect GDPR compliant?
Yes. The plugin includes a Privacy API implementation that:
- Declares what data is transmitted externally
- Documents data handling practices
- Supports data subject requests

### What data leaves my Moodle server?
Only data from events that have active automations. You control exactly what's transmitted through your automation configuration. For Moodle Actions, the action is dispatched back to your own Moodle instance — data stays within your infrastructure.

### Can I delete transmitted data?
Contact kerem@moodleconnect.com for data deletion requests, or use the self-service data export and erasure tools in your MoodleConnect Settings page.

See [Privacy](Privacy) for full details.
