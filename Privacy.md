# Privacy & Data Handling

This page explains how MoodleConnect handles data and helps you maintain compliance with privacy regulations like GDPR.

## Data Flow Overview

```
┌─────────────────┐                    ┌──────────────────┐
│   Your Moodle   │───── HTTPS ───────▶│  MoodleConnect   │
│     Server      │◀──────────────────│     Service      │
│                 │   Reverse Sync     │                  │
│ Event occurs    │                    │ Routes to tools  │
│ Plugin captures │                    │ Logs activity    │
│ Sends to API    │                    │ Stores config    │
└─────────────────┘                    └────────┬─────────┘
                                                │
                                                ▼
                                       ┌─────────────────┐
                                       │ External Tools  │
                                       │ (Airtable, etc) │
                                       └─────────────────┘
```

## What Data is Transmitted?

The plugin transmits event data based on your trigger configuration. This may include:

### User Information
- User ID
- Username
- Email address
- First and last name
- ID number (if set)

### Course Information
- Course ID
- Course name
- Category

### Activity Data
- Submissions
- Grades
- Completions
- Timestamps

### Event Metadata
- Event type
- Timestamp
- Context information

## You Control What's Sent

**Important**: Only events with active triggers are transmitted. If you don't have a trigger for `user_created`, no user creation data is sent.

The reverse sync feature means:
- Events are only sent when you have a trigger configured
- Disabling a trigger stops that event from being sent
- No manual event selection needed — triggers control everything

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
|-------|-----------------|
| **Access** | Contact kerem@moodleconnect.com to request data export |
| **Rectification** | Update data in Moodle; changes sync via events |
| **Erasure** | Contact kerem@moodleconnect.com for data deletion |
| **Portability** | Contact kerem@moodleconnect.com for data export |

### Data Retention

| Plan | Log Retention |
|------|---------------|
| Free | 7 days |
| Pro | 30 days |
| Scale | 90 days |
| Enterprise | 365 days |

Event logs are automatically deleted after the retention period. Trigger configurations are retained until you delete them.

## Event Limit Notifications

MoodleConnect sends email notifications when you approach your monthly event limit:

| Threshold | Notification |
|-----------|--------------|
| 80% | Warning email |
| 100% | Limit reached email |
| 110% | Events blocked email |

These emails are sent to your account email address only.

## Third-Party Tools

When you configure triggers to external tools (Airtable, webhooks, etc.):

- **You are responsible** for compliance with those services
- Review their privacy policies
- Ensure appropriate data processing agreements
- Consider what data you're sending via field mappings

## Data Processing Agreement

For enterprise customers requiring a DPA, contact kerem@moodleconnect.com.

## Recommendations

### For GDPR Compliance

1. **Document your data flows** — Record what triggers you've configured
2. **Update privacy policy** — Inform users about MoodleConnect integration
3. **Minimize data** — Only map fields you actually need
4. **Use course filters** — Limit events to relevant courses
5. **Review regularly** — Audit your triggers periodically

### For Security

1. **Use strong passwords** — For MoodleConnect account
2. **Limit admin access** — Only necessary staff should configure the plugin
3. **Monitor logs** — Review trigger execution logs for anomalies
4. **Keep plugin updated** — Install security updates promptly

## What MoodleConnect Does NOT Store

- Moodle admin passwords
- Full event payloads (only logged temporarily)
- User passwords or authentication tokens
- Credit card numbers (handled by Stripe)

## Contact

For privacy-related inquiries and data requests:
- **Email**: kerem@moodleconnect.com
- **Response Time**: Typically within 48 hours

For the full privacy policy, visit [moodleconnect.com/privacy](https://moodleconnect.com/privacy).
