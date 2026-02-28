# Privacy & Data Handling

This page explains how MoodleConnect handles data and helps you maintain compliance with privacy regulations like GDPR.

## Data Flow Overview

```
┌─────────────────┐                    ┌──────────────────┐
│   Your Moodle   │───── HTTPS ───────▶│  MoodleConnect   │
│     Server      │◀──────────────────│     Service      │
│                 │   Reverse Sync     │                  │
│ Event occurs    │   + Local Actions  │ Routes to dest.  │
│ Plugin captures │                    │ Logs activity    │
│ Sends to API    │                    │ Stores config    │
└─────────────────┘                    └────────┬─────────┘
                                                │
                                                ▼
                                       ┌─────────────────┐
                                       │  Destinations   │
                                       │ • Airtable      │
                                       │ • Google Sheets │
                                       │ • Webhooks      │
                                       └─────────────────┘
```

## What Data is Transmitted?

The plugin transmits event data based on your automation configuration. This may include:

**User Information**
- User ID
- Username
- Email address
- First and last name
- ID number (if set)

**Course Information**
- Course ID
- Course name
- Category

**Activity Data**
- Submissions
- Grades
- Completions
- Timestamps

**Event Metadata**
- Event type
- Timestamp
- Context information

### You Control What's Sent

**Important:** Only events with active automations are transmitted. If you don't have an automation for `user_created`, no user creation data is sent.

The reverse sync feature means:
- Events are only sent when you have an automation configured
- Disabling an automation stops that event from being sent
- No manual event selection needed — automations control everything

### Moodle Actions

For [Moodle Actions](Moodle-Actions), MoodleConnect dispatches action instructions _back_ to your Moodle plugin. The action executes on your own Moodle instance — the actual operation (enrolling a user, sending a message, etc.) happens entirely within your infrastructure. MoodleConnect only receives the success/failure result.

## Security Measures

### Encryption
- All communication uses TLS 1.2+ (HTTPS)
- Data encrypted in transit
- Credentials encrypted at rest in MoodleConnect

### Authentication
- HMAC-SHA256 signatures verify request authenticity
- Site secrets never transmitted in plain text
- OAuth-style connection flow with one-time credential retrieval
- Connection tokens expire after 10 minutes

### Access Control
- Only site administrators can configure the plugin
- MoodleConnect accounts are password-protected
- Optional two-factor authentication

## GDPR Compliance

### Privacy API Implementation

The plugin implements Moodle's Privacy API:

```php
// Declares external data transmission
$collection->add_external_location_link(
    'moodleconnect_api',
    [
        'userid' => 'privacy:metadata:moodleconnect_api:userid',
        'email' => 'privacy:metadata:moodleconnect_api:email',
        // ... other fields
    ],
    'privacy:metadata:moodleconnect_api'
);
```

### Data Subject Rights

| Right | How to Exercise |
|-------|----------------|
| Access | Use the data export feature in MoodleConnect Settings |
| Rectification | Update data in Moodle; changes sync via events |
| Erasure | Use the data deletion feature in MoodleConnect Settings |
| Portability | Export your data in standard format from Settings |

MoodleConnect provides self-service tools for data export and erasure:
- **Data Export**: Download all your data including account info, sites, automations, and event logs
- **Data Erasure**: Permanently delete your account and all associated data

## Data Retention

| Plan | Log Retention |
|------|--------------|
| Free | 7 days |
| Pro | 30 days |
| Scale | 90 days |
| Enterprise | 365 days |

Event logs are automatically deleted after the retention period. Automation configurations are retained until you delete them.

## Action Limit Notifications

MoodleConnect sends email notifications when you approach your monthly action limit:

| Threshold | Notification |
|-----------|-------------|
| 80% | Warning email |
| 100% | Limit reached email |
| 110% | Actions blocked email |

These emails are sent to your account email address only.

## Third-Party Destinations

When you configure automations to external destinations (Airtable, Google Sheets, webhooks, etc.):

- **You** are responsible for compliance with those services
- Review their privacy policies
- Ensure appropriate data processing agreements
- Consider what data you're sending via field mappings

### Destination-Specific Notes

**Airtable:**
- Data stored in Airtable's cloud infrastructure
- Review [Airtable's Privacy Policy](https://airtable.com/privacy)

**Google Sheets:**
- Data stored in Google's cloud infrastructure
- MoodleConnect uses a service account (no user OAuth)
- Review [Google's Privacy Policy](https://policies.google.com/privacy)

**Webhooks:**
- Data sent to your specified endpoint
- You control where data goes
- Ensure your endpoint is secure (HTTPS recommended)

**Moodle Actions:**
- Actions execute on your own Moodle instance
- No data leaves your infrastructure for the action itself
- Only the result status is reported back to MoodleConnect

## Data Processing Agreement

For enterprise customers requiring a DPA, contact kerem@moodleconnect.com.

## Recommendations

### For GDPR Compliance
1. **Document your data flows** — Record what automations you've configured
2. **Update privacy policy** — Inform users about MoodleConnect integration
3. **Minimize data** — Only map fields you actually need
4. **Use course filters** — Limit events to relevant courses
5. **Review regularly** — Audit your automations periodically

### For Security
1. **Use strong passwords** — For MoodleConnect account
2. **Limit admin access** — Only necessary staff should configure the plugin
3. **Monitor logs** — Review automation execution logs for anomalies
4. **Keep plugin updated** — Install security updates promptly

## What MoodleConnect Does NOT Store

- Moodle admin passwords
- Full event payloads (only logged temporarily per retention period)
- User passwords or authentication tokens
- Credit card numbers (handled by Stripe)

## Contact

For privacy-related inquiries:
- **Email**: kerem@moodleconnect.com
- **Response Time**: Typically within 48 hours

For data export and erasure, use the self-service tools in your MoodleConnect Settings page.

For the full privacy policy, visit [moodleconnect.com/privacy](https://moodleconnect.com/privacy).
