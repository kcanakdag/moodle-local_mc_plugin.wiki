# Privacy & Data Handling

This page explains how MoodleConnect handles data and helps you maintain compliance with privacy regulations like GDPR.

## Data Flow Overview

```
┌─────────────────┐                    ┌──────────────────┐
│   Your Moodle   │───── HTTPS ───────▶│  MoodleConnect   │
│     Server      │                    │     Service      │
│                 │                    │                  │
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

The plugin transmits event data based on your configuration. This may include:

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

**Important**: Only events you explicitly enable are transmitted. If you don't enable `user_created`, no user creation data is sent.

To minimize data transmission:
1. Enable only necessary events
2. Review field mappings in triggers
3. Use filters in MoodleConnect dashboard

## Security Measures

### Encryption
- All communication uses TLS 1.2+ (HTTPS)
- Data encrypted in transit

### Authentication
- HMAC signatures verify request authenticity
- Site secrets never transmitted in plain text
- OAuth-style connection flow

### Access Control
- Only site administrators can configure the plugin
- MoodleConnect accounts are password-protected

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
| **Access** | Request data export via MoodleConnect dashboard |
| **Rectification** | Update data in Moodle; changes sync automatically |
| **Erasure** | Contact support@moodleconnect.com |
| **Portability** | Export from MoodleConnect dashboard |

### Data Retention

| Plan | Log Retention |
|------|---------------|
| Free | 7 days |
| Pro | 30 days |
| Scale | 90 days |
| Enterprise | 365 days |

After retention period, logs are automatically deleted.

## Third-Party Tools

When you configure triggers to external tools (Airtable, webhooks, etc.):

- **You are responsible** for compliance with those services
- Review their privacy policies
- Ensure appropriate data processing agreements
- Consider what data you're sending

## Data Processing Agreement

For enterprise customers requiring a DPA, contact kerem@moodleconnect.com.

## Recommendations

### For GDPR Compliance

1. **Document your data flows** — Record what events you're monitoring
2. **Update privacy policy** — Inform users about MoodleConnect integration
3. **Minimize data** — Only enable events you actually need
4. **Review regularly** — Audit your triggers and mappings periodically

### For Security

1. **Use strong passwords** — For MoodleConnect account
2. **Enable 2FA** — When available
3. **Limit admin access** — Only necessary staff should configure the plugin
4. **Monitor logs** — Review trigger execution logs for anomalies

## Contact

For privacy-related inquiries:
- **Email**: kerem@moodleconnect.com
- **DPO**: Available for enterprise customers

For the full privacy policy, visit [moodleconnect.com/privacy](https://moodleconnect.com/privacy).
