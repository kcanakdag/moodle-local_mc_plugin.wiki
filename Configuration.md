# Configuration

This guide walks you through connecting your Moodle site to MoodleConnect and configuring the plugin.

## Prerequisites

Before configuring the plugin, you need:

1. A MoodleConnect account — [Sign up free](https://moodleconnect.com)
2. A site created in your MoodleConnect dashboard
3. Administrator access to your Moodle site

## Step 1: Access Plugin Settings

1. Log in to Moodle as an administrator
2. Navigate to **Site administration → Plugins → Local plugins → MoodleConnect**

You'll see the plugin settings page with a connection interface.

## Step 2: Connect to MoodleConnect

The plugin uses a secure OAuth-style flow to connect:

1. Click the **Connect to MoodleConnect** button
2. A new tab opens to the MoodleConnect website
3. Log in to your MoodleConnect account (if not already)
4. Select the site you want to connect
5. Click **Authorize** to confirm the connection
6. You'll be redirected back to Moodle

Once connected, you'll see:
- ✅ Green "Connected" status indicator
- Your Site Key (automatically configured)

## Step 3: Select Events to Monitor

Scroll down to the **Monitored Events** section:

1. Browse or search for events you want to track
2. Check the boxes next to desired events
3. Click **Save changes**

### Popular Events

| Event | Description |
|-------|-------------|
| `\core\event\user_created` | New user registration |
| `\core\event\user_enrolment_created` | Course enrollment |
| `\core\event\course_completed` | Course completion |
| `\mod_assign\event\assessable_submitted` | Assignment submission |
| `\core\event\user_graded` | Grade assigned |
| `\core\event\course_viewed` | Course page viewed |

See [[Events]] for a complete list.

## Step 4: Sync Event Schemas

After selecting events, sync their schemas to MoodleConnect:

Click **Sync Events to MoodleConnect** button (or navigate to the Sync Schema page)

This tells MoodleConnect what data fields are available in each event, enabling smart field mapping.

## Step 5: Configure Triggers (in MoodleConnect Dashboard)

Now switch to the MoodleConnect web dashboard:

1. Go to [moodleconnect.com](https://moodleconnect.com) and log in
2. Select your connected site
3. Go to **Connections** tab — add your external tool credentials (e.g., Airtable API key)
4. Go to **Triggers** tab — create automations:
   - Select an event
   - Choose a destination tool
   - Map event fields to tool fields
5. Save your trigger

## Advanced Settings

### Debug Mode

Debug mode provides detailed logging and visual feedback for troubleshooting. When enabled, it:

- **Logs all events** to a file (even non-monitored ones)
- **Shows browser notifications** when monitored events are sent
- **Adds console logs** with event details and API responses
- **Provides a debug page** with configuration and log viewer

#### Enabling Debug Mode

1. In plugin settings, check **Enable Debug Mode**
2. Save changes
3. Trigger an event (e.g., create a test user)
4. Check the debug log at `moodledata/moodleconnect_debug.log`

#### What Gets Logged

The debug log shows all events that occur in Moodle:

```
2025-01-15 10:30:45 | Event received: \core\event\user_created
2025-01-15 10:30:46 | Event received: \core\event\user_enrolment_created
2025-01-15 10:30:47 | Event received: \core\event\course_viewed
```

This helps you:
- Discover available events
- Verify events are firing
- Identify event names for monitoring

#### Browser Feedback

For monitored events that are sent to MoodleConnect, you'll see:

- **Success notification**: Green banner showing "Event sent successfully"
- **Error notification**: Red banner if sending failed
- **Console log**: Detailed JSON in browser console with event data and API response

#### Debug Page

Visit `/local/mc_plugin/debug.php` (admin only) to view:

- Current configuration (API URL, site key, monitored events)
- Registered event observers
- Last 20 lines of the debug log

> **Warning**: Debug mode may generate large log files. Always disable in production after troubleshooting.

### Custom API URL (Development Only)

For local development, you can override the API URL in Moodle's `config.php`:

```php
$CFG->local_mc_plugin_moodleconnect_url = 'http://localhost:5000/api';
$CFG->local_mc_plugin_moodleconnect_frontend_url = 'http://localhost:5173';
```

## Reconnecting

If you need to reconnect (e.g., changed MoodleConnect account):

1. Click **Reconnect** in the plugin settings
2. Follow the OAuth flow again
3. Your existing triggers remain intact if connecting to the same site

If you have changed sites, you may need to sync events again

## Next Steps

- [[Events]] — Learn about available Moodle events
- [[Triggers]] — Create powerful automations
- [[Troubleshooting]] — Fix common issues
