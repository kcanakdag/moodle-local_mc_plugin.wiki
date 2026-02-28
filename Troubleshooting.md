# Troubleshooting

This guide helps you diagnose and fix common issues with the MoodleConnect plugin.

## Connection Issues

### "Failed to connect to MoodleConnect"

Causes & Solutions:

1. **Firewall blocking outbound requests**
   - Ensure your server can reach `https://moodleconnect.com`
   - Test: `curl -I https://moodleconnect.com`

2. **Invalid SSL certificate on Moodle**
   - MoodleConnect requires HTTPS for callbacks
   - Verify your SSL cert is valid and not expired

3. **Plugin version too old**
   - Version 5.2.0+ is recommended
   - Check your version in plugin settings
   - Update to the latest release

4. **Connection times out**
   - Check server timeout settings
   - Verify no proxy is interfering
   - Try during off-peak hours

### "Plugin update required" error

Your plugin version is below the minimum required. Update to the latest version:
1. Download from [GitHub Releases](https://github.com/kcanakdag/moodle-local_mc_plugin/releases)
2. Replace the plugin files
3. Run Moodle upgrade

## Events Not Sending

### No events appearing in MoodleConnect

1. **Check connection status**
   - Go to plugin settings in Moodle
   - Should show green "Connected" status
   - If not, click "Reconnect"

2. **Verify you have active automations**
   - Events only send when there's an automation for that event type
   - Check MoodleConnect dashboard → Automations tab
   - Ensure automations are enabled (not disabled)

3. **Check plugin version**
   - Must be v5.2.0 or higher for all features
   - Older versions may lack reverse sync support

4. **Enable Debug Mode**
   ```
   Site administration → Plugins → Local plugins → MoodleConnect
   Check "Enable Debug Mode" → Save
   ```

5. **Check the debug log**
   ```
   moodledata/moodleconnect_debug.log
   ```

6. **Purge Moodle caches**
   ```
   Site administration → Development → Purge caches
   ```
   Or via CLI:
   ```bash
   php admin/cli/purge_caches.php
   ```

### Actions blocked due to limit exceeded

If you see "Event blocked (limit exceeded)" in the debug log:
- You've exceeded 110% of your monthly action limit
- Actions are paused until next month
- Upgrade your plan or wait for the monthly reset

### Events filtered by course filter

If you see "Event filtered by course filter" in the debug log:
- The event's course doesn't match your automation's course filter
- Check automation settings in the dashboard
- Adjust course filter or set to "All courses"

## Moodle Actions Issues

### "Requires plugin v5.2.0+"

- Update the MoodleConnect plugin to v5.2.0 or later
- Purge Moodle caches after upgrading
- Trigger a health check from the MoodleConnect dashboard

### Moodle Action shows as unavailable

- The required plugin isn't installed on your Moodle site
- For example, "Issue Certificate" requires `mod_customcert`
- Install the dependency, then trigger a health check to refresh capabilities

### Moodle Action fails with "User not found"

- The event payload doesn't contain a valid user ID
- Ensure the triggering event includes user data
- Check the Logs tab for detailed error information

### Moodle Action fails with "Manual enrolment not enabled"

- The manual enrolment plugin isn't enabled for the target course
- Go to Course → Participants → Enrolment methods → Enable "Manual enrolments"

### Moodle Action fails with "Already enrolled" / "Already member"

- The user is already enrolled in the course or already a member of the group
- This is not retried (permanent error) — the desired state already exists

### Pending claims stuck

In rare cases (server crash during execution), action claims may get stuck:
```bash
# List orphaned pending claims
php local/mc_plugin/cli/cleanup_pending_claims.php --list

# Delete orphaned claims older than 1 hour
php local/mc_plugin/cli/cleanup_pending_claims.php --delete --yes --age=3600
```

## Debug Mode

### Enabling Debug Mode
1. Go to plugin settings
2. Check **Enable Debug Mode**
3. Save changes

### Reading the Debug Log

Location: `{moodledata}/moodleconnect_debug.log`

Log format:
```
2025-01-15 10:30:45 | Event received: \core\event\user_created
2025-01-15 10:30:45 | Event filtered by course filter: \core\event\course_completed (courseid=5)
2025-01-15 10:30:46 | Event blocked (limit exceeded): \core\event\user_enrolment_created
```

What the log shows:

| Message | Meaning |
|---------|---------|
| Event received | Event fired in Moodle |
| Event filtered by course filter | Event didn't match automation's course filter |
| Event blocked (limit exceeded) | Monthly action limit exceeded, event not sent |
| Sending to MoodleConnect | Event being transmitted |
| Response: 200 OK | Successfully received |

### Disable After Debugging

> **Important:** Debug mode generates log files. Always disable in production.

## Health Check Issues

### Health check fails

1. **Check Moodle URL is accessible**
   - MoodleConnect needs to reach your Moodle site
   - Verify firewall allows inbound connections

2. **Check plugin API endpoint**
   - URL: `https://your-moodle.com/local/mc_plugin/api.php`
   - Should return JSON response

3. **Verify site credentials**
   - Try reconnecting to regenerate credentials

### "Authentication failed" in health check
- Site key or secret may be invalid
- Click "Reconnect" in plugin settings to regenerate

## Performance Issues

### Moodle slowing down after installing plugin

The plugin uses asynchronous event handling and shouldn't impact performance. If you notice slowdowns:

1. **Check debug mode** — Disable if enabled in production
2. **Check event volume** — High-frequency events generate more traffic
3. **Verify MoodleConnect API** — Should respond quickly
4. **Check server resources** — CPU, memory, network

### High API usage
- Review your automations — disable unnecessary ones
- Use course filters to reduce event volume
- Consider upgrading plan for higher limits

## Error Messages

| Error | Meaning | Solution |
|-------|---------|----------|
| Plugin update required | Version too old | Update to v5.2.0+ |
| Invalid site_key | Credentials corrupted | Reconnect to MoodleConnect |
| HMAC signature mismatch | Secret key mismatch | Reconnect to MoodleConnect |
| Rate limit exceeded | Too many requests | Reduce actions or upgrade plan |
| Connection refused | Can't reach API | Check firewall/network |
| Action limit exceeded | Over 110% of quota | Upgrade plan or wait for reset |

## Common Scenarios

### Automation created but no events
- Verify the event actually occurs in Moodle
- Check automation is enabled
- Check course filter isn't excluding the event
- Enable debug mode to see if events are received

### Events received but not processed
- Check the Logs tab in MoodleConnect dashboard
- Look for error messages in log entries
- Verify destination credentials are valid
- Check field mappings are correct

### Duplicate records in Airtable
- Use "Upsert" mode instead of "Create"
- Set a unique key field (e.g., email)
- Check for multiple automations for same event

## Getting Help

If you can't resolve an issue:

1. **Gather information:**
   - Moodle version
   - PHP version
   - Plugin version (must be 5.2.0+)
   - Debug log excerpt
   - Steps to reproduce

2. **Check existing issues:** [GitHub Issues](https://github.com/kcanakdag/moodle-local_mc_plugin/issues)

3. **Open a new issue** with gathered information

4. **Contact support:** kerem@moodleconnect.com
