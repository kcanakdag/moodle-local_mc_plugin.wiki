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

### Connection times out

- Check server timeout settings
- Verify no proxy is interfering
- Try during off-peak hours

## Events Not Sending

### Events enabled but not appearing in MoodleConnect

1. **Enable Debug Mode**
   ```
   Site administration → Plugins → Local plugins → MoodleConnect
   Check "Enable Debug Mode" → Save
   ```

2. **Trigger a test event** (e.g., create a user)

3. **Check the debug log**
   ```
   moodledata/moodleconnect_debug.log
   ```

4. **Verify event is actually firing**
   - Log should show "Event received: \core\event\user_created"
   - If not, the event isn't occurring or observers aren't registered

5. **Purge Moodle caches**
   ```
   Site administration → Development → Purge caches
   ```
   Or via CLI:
   ```bash
   php admin/cli/purge_caches.php
   ```

### Events firing but not reaching MoodleConnect

Check debug log for:
- "Failed to send event" messages
- HTTP error codes
- Connection timeouts

Common causes:
- Site key/secret mismatch — try reconnecting
- API endpoint unreachable — check firewall
- Invalid payload — re-sync schemas

## Schema Sync Issues

### Sync fails with error

1. **Verify connection status** — must show "Connected"
2. **Check events are selected** — can't sync unselected events
3. **Try syncing one event** — identify problematic events
4. **Check PHP error logs** — look for exceptions

### Fields missing after sync

- Some events have dynamic fields
- Re-sync after Moodle upgrades
- Check event actually contains expected data (use debug mode)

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
2025-01-15 10:30:45 | Sending to MoodleConnect...
2025-01-15 10:30:46 | Response: 200 OK
```

### Debug Page

Visit `/local/mc_plugin/debug.php` for:
- Current configuration
- Registered event observers
- Recent log entries

### Disable After Debugging

> **Important**: Debug mode may generate large log files. Always disable in production.

## Performance Issues

### Moodle slowing down after installing plugin

The plugin uses asynchronous event handling and shouldn't impact performance. If you notice slowdowns:

1. Check which events are monitored — reduce high-frequency events
2. Verify MoodleConnect API is responding quickly
3. Check server resources (CPU, memory)
4. Review Moodle performance settings

### High API usage

- Review monitored events — disable unnecessary ones
- Check for event loops (triggers causing events)
- Consider upgrading MoodleConnect plan for higher limits

## Error Messages

| Error | Meaning | Solution |
|-------|---------|----------|
| `Invalid site_key format` | Site key corrupted | Reconnect to MoodleConnect |
| `HMAC signature mismatch` | Secret key mismatch | Reconnect to MoodleConnect |
| `Event schema not found` | Schema not synced | Sync schemas |
| `Rate limit exceeded` | Too many requests | Reduce events or upgrade plan |
| `Connection refused` | Can't reach API | Check firewall/network |

## Getting Help

If you can't resolve an issue:

1. **Gather information**:
   - Moodle version
   - PHP version
   - Plugin version
   - Debug log excerpt
   - Steps to reproduce

2. **Check existing issues**: [GitHub Issues](https://github.com/kcanakdag/moodle-local_mc_plugin/issues)

3. **Open a new issue** with gathered information

4. **Contact support**: kerem@moodleconnect.com
