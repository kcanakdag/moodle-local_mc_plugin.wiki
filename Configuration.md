# Configuration

This guide walks you through connecting your Moodle site to MoodleConnect. The process is simple — just one click to connect!

## Prerequisites

Before configuring the plugin, you need:
- A **MoodleConnect account** — [Sign up free](https://moodleconnect.com)
- **Administrator access** to your Moodle site
- **Plugin version 5.2.0** or higher installed

## Step 1: Access Plugin Settings

1. Log in to Moodle as an administrator
2. Navigate to **Site administration → Plugins → Local plugins → MoodleConnect**

You'll see the plugin settings page with a connection interface.

## Step 2: Connect to MoodleConnect (One Click!)

The plugin uses a secure OAuth-style flow to connect:

1. Click the **Connect to MoodleConnect** button
2. A new tab opens to the MoodleConnect website
3. Log in to your MoodleConnect account (if not already logged in)
4. Choose to create a new site or connect to an existing one
5. Click **Authorize** to confirm the connection
6. The tab closes automatically and you're connected!

Once connected, you'll see:
- ✅ Green "Connected" status indicator
- Site name and connection details
- Health check information (Moodle version, plugin version)

That's it! Your Moodle site is now connected. No need to manually select events or sync schemas — everything is handled automatically.

## Step 3: Create Automations (in MoodleConnect Dashboard)

Now switch to the MoodleConnect web dashboard to set up your automations:

1. Go to [moodleconnect.com](https://moodleconnect.com) and log in
2. Select your connected site
3. Go to **Automations** tab
4. In the Destinations section, add your external services (Airtable, Google Sheets, Webhooks)
5. In the Automation Rules section, create automations:
   - Select an event type (e.g., "User Created")
   - Choose a destination (external service or Moodle Action)
   - Map event fields to destination fields (for external destinations)
   - Configure action parameters (for Moodle Actions)
6. Save your automation

**Reverse Sync Magic:** When you save an automation, MoodleConnect automatically tells your Moodle plugin to start sending that event type. No manual configuration needed in Moodle!

## How Reverse Sync Works

Traditional plugins require you to:
- Select events in Moodle ❌
- Sync schemas manually ❌
- Hope everything matches up ❌

MoodleConnect's reverse sync:
- You create an automation in the dashboard ✅
- MoodleConnect notifies your Moodle plugin ✅
- Plugin automatically starts sending those events ✅

This means:
- Less configuration in Moodle
- No sync issues between Moodle and dashboard
- Events are only sent when you have active automations (saves action quota)

## Health Checks

The plugin performs automatic health checks to ensure connectivity:

- **Plugin Version**: Displayed in dashboard (must be v5.2.0+)
- **Moodle Version**: Displayed for compatibility reference
- **Last Health Check**: Timestamp of last successful check
- **Site Capabilities**: Detected Moodle Actions availability (which actions your site supports)

You can manually trigger a health check from the site detail page in the dashboard.

## Advanced Settings

### Debug Mode

Debug mode provides detailed logging for troubleshooting:

1. In plugin settings, check **Enable Debug Mode**
2. Save changes
3. Check the debug log at `moodledata/moodleconnect_debug.log`

The debug log shows:
- Events received and whether they're being sent
- Events filtered by course filter
- Events blocked due to action limit exceeded
- API communication details

> **Warning:** Debug mode generates log files. Disable in production after troubleshooting.

### Custom API URL (Development Only)

For local development, you can override the API URL in Moodle's `config.php`:

```php
$CFG->local_mc_plugin_moodleconnect_url = 'http://localhost:5000/api';
$CFG->local_mc_plugin_moodleconnect_frontend_url = 'http://localhost:5173';
```

## Reconnecting

If you need to reconnect (e.g., changed MoodleConnect account or regenerate credentials):
1. Click **Reconnect** in the plugin settings
2. Follow the OAuth flow again
3. Your existing automations remain intact

## Disconnecting a Site

If a Moodle admin connects their site to a different MoodleConnect account:
- The previous connection is automatically disconnected
- The previous site in MoodleConnect shows as "disconnected"
- Automations and configuration are preserved (can reconnect later)

## Next Steps

- [Events](Events) — Learn about available Moodle events and processing
- [Automations](Automations) — Create powerful automations
- [Moodle Actions](Moodle-Actions) — Execute actions inside Moodle
- [Troubleshooting](Troubleshooting) — Fix common issues
