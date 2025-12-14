# MoodleConnect Plugin Wiki

Welcome to the MoodleConnect plugin documentation! This wiki provides comprehensive guides for installing, configuring, and using the MoodleConnect plugin to bridge your Moodle LMS with external tools.

## What is MoodleConnect?

MoodleConnect is a micro-SaaS platform that enables Moodle administrators to automatically sync events (user creation, course enrollment, assignment submissions, etc.) to external services like Airtable, webhooks, and more — without writing any code.

## Quick Links

| Page | Description |
|------|-------------|
| [[Installation]] | How to install the plugin |
| [[Configuration]] | Setting up and connecting to MoodleConnect |
| [[Events]] | Understanding and selecting Moodle events |
| [[Triggers]] | Creating automations in the dashboard |
| [[Troubleshooting]] | Common issues and solutions |
| [[FAQ]] | Frequently asked questions |
| [[Privacy]] | Data handling and GDPR compliance |

## How It Works

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Moodle LMS    │────▶│  MoodleConnect   │────▶│  External Tools │
│                 │     │     Service      │     │                 │
│ • User created  │     │ • Event routing  │     │ • Airtable      │
│ • Enrollment    │     │ • Field mapping  │     │ • Webhooks      │
│ • Completion    │     │ • Trigger logic  │     │ • Zapier        │
│ • Grades        │     │                  │     │ • Custom APIs   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

## Getting Started

1. **Create a MoodleConnect account** at [moodleconnect.com](https://moodleconnect.com)
2. **Install the plugin** in your Moodle site
3. **Connect your site** using the one-click OAuth flow
4. **Select events** to monitor
5. **Create triggers** in the MoodleConnect dashboard

Ready? Head to the [[Installation]] page to begin!

## Requirements

| Component | Minimum Version |
|-----------|-----------------|
| Moodle | 4.0+ |
| PHP | 7.4+ |
| HTTPS | Required for secure communication |

## Support

- **Documentation**: [moodleconnect.com/docs](https://moodleconnect.com/docs)
- **Issues**: [GitHub Issues](https://github.com/kcanakdag/moodle-local_mc_plugin/issues)
- **Email**: support@moodleconnect.com
