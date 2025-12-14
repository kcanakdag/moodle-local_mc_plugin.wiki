# Frequently Asked Questions

## General

### What is MoodleConnect?

MoodleConnect is a service that connects your Moodle LMS to external tools like Airtable, webhooks, and more. It captures Moodle events and routes them to your configured destinations based on triggers you define.

### Is MoodleConnect free?

MoodleConnect offers a free tier with:
- 1 connected site
- 3 triggers
- 1,000 events/month
- 7-day log retention

Paid plans offer more sites, unlimited triggers, higher event limits, and longer retention.

### Do I need coding skills?

No! MoodleConnect is designed for administrators without programming experience. The visual interface lets you:
- Select events with checkboxes
- Map fields with click-and-add
- Configure tools with simple forms

### Is my data secure?

Yes. MoodleConnect uses:
- HTTPS encryption for all communication
- HMAC signatures for request authentication
- No storage of sensitive credentials in Moodle
- SOC 2 compliant infrastructure

## Installation

### Which Moodle versions are supported?

Moodle 4.0 and higher. The plugin is tested against:
- Moodle 4.0 (PHP 7.4, 8.0)
- Moodle 4.5 LTS (PHP 8.1, 8.3)
- Moodle 5.0 (PHP 8.2, 8.4)

### Can I install on Moodle Cloud?

It depends on your Moodle Cloud plan. Some plans allow plugin installation, others don't. Check with your Moodle Cloud provider.

### Does it work with Totara?

The plugin is designed for standard Moodle. It may work with Totara but isn't officially tested or supported.

## Configuration

### Can I connect multiple Moodle sites?

Yes! Each Moodle site connects independently. In your MoodleConnect dashboard, create a separate site for each Moodle instance.

### What if I change my Moodle URL?

You'll need to reconnect. The site URL is part of the connection identity. Click "Reconnect" in plugin settings after changing your URL.

## Events

### Which events can I capture?

Any Moodle event! The plugin uses a wildcard observer that can capture all events. You select which ones to monitor in the settings.

### Are custom events supported?

Yes, if your custom plugin fires standard Moodle events, MoodleConnect can capture them. Sync schemas after adding custom events.

### How often are events sent?

Events are sent in real-time as they occur. There's no batching or delay.

### What data is included in events?

Each event includes:
- Event metadata (type, timestamp, IDs)
- Related user information
- Related course information
- Event-specific data (varies by event type)

## Triggers

### How many triggers can I create?

Depends on your plan:
- Free: 3 triggers
- Pro: Unlimited
- Scale: Unlimited

### Can one event trigger multiple actions?

Yes! Create multiple triggers for the same event, each sending to different tools or with different field mappings.

### What tools are supported?

Currently:
- Airtable
- Webhooks (any HTTP endpoint)
- More coming soon!

Webhooks let you integrate with virtually any service (Zapier, Make, custom APIs, etc.).

## Troubleshooting

### Events aren't being sent

See [[Troubleshooting#Events Not Sending]]

### How do I test if it's working?

1. Enable debug mode
2. Create a test user in Moodle
3. Check the debug log for the event
4. Check MoodleConnect dashboard for received events

### Where are the logs?

- **Plugin debug log**: `{moodledata}/moodleconnect_debug.log`
- **Trigger execution logs**: MoodleConnect dashboard → Site → Logs

## Privacy & Compliance

### Is MoodleConnect GDPR compliant?

Yes. The plugin includes a Privacy API implementation that:
- Declares what data is transmitted externally
- Provides export/deletion guidance
- Documents data handling practices

### What data leaves my Moodle server?

Only data from events you explicitly enable. You control exactly what's transmitted. See [[Privacy]] for details.

### Can I delete transmitted data?

Data deletion requests should be made by contacting kerem@moodleconnect.com.

## Billing

### How do I upgrade my plan?

Log in to [moodleconnect.com](https://moodleconnect.com), go to Settings → Billing, and select a new plan.

### What happens if I exceed my event limit?

Currently, events continue to be processed with a warning displayed in your dashboard. However, we recommend upgrading before reaching your limit to ensure uninterrupted service. Future updates may enforce stricter limits.

### Can I cancel anytime?

Yes, you can cancel or downgrade at any time. Changes take effect at the next billing cycle.
