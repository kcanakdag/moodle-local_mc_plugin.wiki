# MoodleConnect Plugin Wiki

Welcome to the MoodleConnect plugin documentation! This wiki provides comprehensive guides for installing, configuring, and using the MoodleConnect plugin to bridge your Moodle LMS with external tools.

## What is MoodleConnect?

MoodleConnect is a micro-SaaS platform that enables Moodle administrators to automatically sync events (user creation, course enrollment, assignment submissions, etc.) to external services like Airtable, Google Sheets, webhooks, and more — and execute actions back in Moodle — without writing any code.

## Quick Links

| Page | Description |
|------|-------------|
| [Installation](Installation) | How to install the plugin |
| [Configuration](Configuration) | Setting up and connecting to MoodleConnect |
| [Events](Events) | Understanding Moodle events and processing |
| [Automations](Automations) | Creating automations in the dashboard |
| [Moodle Actions](Moodle-Actions) | Local actions that execute inside Moodle |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |
| [FAQ](FAQ) | Frequently asked questions |
| [Privacy](Privacy) | Data handling and GDPR compliance |

## How It Works

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Moodle LMS    │◀───▶│  MoodleConnect   │────▶│  Destinations   │
│                 │     │     Service      │     │                 │
│ • User created  │     │ • Event routing  │     │ • Airtable      │
│ • Enrollment    │     │ • Field mapping  │     │ • Google Sheets │
│ • Completion    │     │ • Automation     │     │ • Webhooks      │
│ • Grades        │     │ • Course filters │     │ • Custom APIs   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        ▲                       │
        │    Reverse Sync       │
        │    + Local Actions    │
        └───────────────────────┘
```

**Reverse Sync**: When you create automations in MoodleConnect, the service automatically tells your Moodle plugin which events to capture. No manual event selection needed!

**Local Actions**: MoodleConnect can also dispatch actions _back_ to Moodle — enroll users, send messages, issue certificates, and more — all triggered by events.

## Key Features

- **One-Click Connection**: Connect your Moodle site with a single click
- **Automatic Event Sync**: Events flow from Moodle to your destinations in real-time
- **Reverse Sync**: MoodleConnect automatically configures which events Moodle sends based on your automations
- **Moodle Actions**: Trigger actions inside Moodle (enroll users, send messages, issue certificates, award badges, and more)
- **Course Filtering**: Filter events by course (include/exclude specific courses)
- **Multiple Actions**: One automation can send data to multiple destinations
- **Field Mapping**: Visual mapper connects event fields to destination fields
- **Automatic Retries**: Failed actions are automatically retried with exponential backoff

## Getting Started

1. **Create a MoodleConnect account** at [moodleconnect.com](https://moodleconnect.com)
2. **Install the plugin** in your Moodle site
3. Click **"Connect to MoodleConnect"** in plugin settings
4. Add destinations in the **Automations** tab (Airtable, Google Sheets, Webhooks, or Moodle Actions)
5. Create automations to map events to destinations
6. **Done!** Events automatically flow based on your automations.

That's it! The plugin handles everything else automatically.

## Requirements

| Component | Minimum Version |
|-----------|----------------|
| Moodle | 4.0+ |
| PHP | 7.4+ |
| Plugin | v5.2.0+ |
| HTTPS | Required for secure communication |

## Support

- **Documentation**: This wiki
- **Issues**: [GitHub Issues](https://github.com/kcanakdag/moodle-local_mc_plugin/issues)
- **Email**: kerem@moodleconnect.com
