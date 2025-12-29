# Troubleshooting

This guide helps you diagnose and fix common issues with the MoodleConnect plugin.

## Connection Issues

### "Failed to connect to MoodleConnect"

**Causes & Solutions:**

1. **Firewall blocking outbound requests**
   - Ensure your server can reach `https://moodleconnect.com`
   - Test: `curl -I https://moodleconnect.com`

2. **Invalid SSL certificate on Moodle**
   - MoodleConnect requires HTTPS for callbacks
   - Verify your SSL cert is valid and not expired

3. **Plugin version too old**
   - Version 5.0.0+ is required
   - Check your version in plugin settings
   - Update to the latest release

### Connection times out

- Check server timeout settings
- Verify no proxy is interfering
- Try during off-peak hours

### "Plugin update required" error

Your plugin version is below 5.0.0. Update to the latest version:
1. Download from [GitHub Releases](https://github.com/kcanakdag/moodle-local_mc_plugin/releases)
2. Replace the plugin files
3. Run Moodle upgrade

## Events Not Sending

### No events appearing in MoodleConnect

1. **Check connection status**
   - Go to plugin settings in Moodle
   - Should show green "Connected" status
   - If not, click "Reconnect"

2. **Verify you have active triggers**
   - Events only send when there's a trigger for that event type
   - Check MoodleConnect dashboard → Triggers tab
   - Ensure triggers are enabled (not disabled)

3. **Check plugin version**
   - Must be v5.0.0 or higher for reverse sync
   - Older versions require manual event selection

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

### Events blocked due to limit exceeded

If you see "Event blocked (limit exceeded)" in the debug log:
- You've exceeded 110% of your monthly event limit
- Events are paused until next month
- Upgrade your plan or wait for the monthly reset

### Events filtered by course filter

If you see "Event filtered by course filter" in the debug log:
- The event's course doesn't match your trigger's course filter
- Check trigger settings in the dashboard
- Adjust course filter or set to "All courses"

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

### What the log shows

| Message | Meaning |
|---------|---------|
| Event received | Event fired in Moodle |
| Event filtered by course filter | Event didn't match trigger's course filter |
| Event blocked (limit exceeded) | Monthly limit exceeded, event not sent |
| Sending to MoodleConnect | Event being transmitted |
| Response: 200 OK | Successfully received |

### Disable After Debugging

> **Important**: Debug mode generates log files. Always disable in production.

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

- Review your triggers — disable unnecessary ones
- Use course filters to reduce event volume
- Consider upgrading plan for higher limits

## Error Messages

| Error | Meaning | Solution |
|-------|---------|----------|
| `Plugin update required` | Version too old | Update to v5.0.0+ |
| `Invalid site_key` | Credentials corrupted | Reconnect to MoodleConnect |
| `HMAC signature mismatch` | Secret key mismatch | Reconnect to MoodleConnect |
| `Rate limit exceeded` | Too many requests | Reduce events or upgrade plan |
| `Connection refused` | Can't reach API | Check firewall/network |
| `Event limit exceeded` | Over 110% of quota | Upgrade plan or wait for reset |

## Common Scenarios

### Trigger created but no events

1. Verify the event actually occurs in Moodle
2. Check trigger is enabled
3. Check course filter isn't excluding the event
4. Enable debug mode to see if events are received

### Events received but not processed

1. Check the Logs tab in MoodleConnect dashboard
2. Look for error messages in log entries
3. Verify tool credentials are valid
4. Check field mappings are correct

### Duplicate records in Airtable

1. Use "Upsert" mode instead of "Create"
2. Set a unique key field (e.g., email)
3. Check for multiple triggers for same event

## Getting Help

If you can't resolve an issue:

1. **Gather information**:
   - Moodle version
   - PHP version
   - Plugin version (must be 5.0.0+)
   - Debug log excerpt
   - Steps to reproduce

2. **Check existing issues**: [GitHub Issues](https://github.com/kcanakdag/moodle-local_mc_plugin/issues)

3. **Open a new issue** with gathered information

4. **Contact support**: kerem@moodleconnect.com
