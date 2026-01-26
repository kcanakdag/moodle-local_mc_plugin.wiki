# Events

MoodleConnect can capture any Moodle event. This page explains how events work, their processing lifecycle, and lists commonly used events.

## How Events Work

1. **Something happens in Moodle** (user enrolls, submits assignment, etc.)
2. **Moodle fires an event** with relevant data
3. **MoodleConnect plugin checks** if this event has an active automation
4. **If yes, data is sent** to MoodleConnect via secure API
5. **Event is queued** for processing by background workers
6. **Automations execute** and data flows to your configured destinations

## Automatic Event Selection

You don't need to manually select events in Moodle! Here's how it works:

1. You create an automation in MoodleConnect dashboard for "User Created"
2. MoodleConnect sends a **reverse sync** to your Moodle plugin
3. Plugin automatically starts capturing `\core\event\user_created`
4. When you delete the automation, the plugin stops sending that event

This means:
- **No manual event selection** in Moodle settings
- **No schema sync buttons** to click
- **Events only sent when needed** (saves your monthly quota)

## Event Processing Lifecycle

When an event is received from Moodle, it goes through several stages:

```
received → pending → queued → processing → completed
                                    ↓
                              retrying → failed
```

### Event Statuses

| Status | Description |
|--------|-------------|
| `received` | Event arrived from Moodle, base log created |
| `pending` | Event matched automations, awaiting job queue |
| `queued` | Job enqueued, waiting for worker |
| `processing` | Worker is executing the job |
| `completed` | Success! Data sent to destination |
| `retrying` | Failed with retryable error, scheduled for retry |
| `failed` | Exhausted retries or non-retryable error |
| `blocked` | Event rejected due to limit exceeded (110%+) |

### Retry Logic

MoodleConnect automatically retries failed events with exponential backoff:

| Attempt | Delay |
|---------|-------|
| 1st retry | 30 seconds |
| 2nd retry | 2 minutes |
| 3rd retry | 10 minutes |
| 4th retry | 30 minutes |
| 5th retry | 1 hour |

After 5 failed attempts, the event is marked as `failed`.

**Retryable errors** (will be retried):
- Server errors (5xx responses)
- Timeouts
- Connection errors
- Rate limit exceeded (429)

**Non-retryable errors** (fail immediately):
- Authentication failures (401, 403)
- Invalid requests (400)
- Not found errors (404)

### Rate Limiting

MoodleConnect respects external API rate limits:

| Destination | Rate Limit |
|-------------|------------|
| Airtable | 5 requests/second per base |
| Google Sheets | 60 requests/minute per spreadsheet |
| Webhooks | 10 requests/second per domain |

When rate limited, jobs are re-queued with precise delays (up to 50 re-queues before failing).

## Event Data Structure

Each event contains:

| Field | Description |
|-------|-------------|
| `eventname` | Full event class name (e.g., `\core\event\user_created`) |
| `timecreated` | Unix timestamp when event occurred |
| `user` | Full user object with email, name, etc. |
| `course` | Course object (if applicable) |
| `other` | Event-specific additional data |

The plugin enriches events with full user profiles, course details, and related data automatically.

## Event Categories

### User Events

| Event | Fires When |
|-------|------------|
| `\core\event\user_created` | New user account created |
| `\core\event\user_updated` | User profile updated |
| `\core\event\user_deleted` | User account deleted |
| `\core\event\user_loggedin` | User logs in |
| `\core\event\user_loggedout` | User logs out |

### Enrollment Events

| Event | Fires When |
|-------|------------|
| `\core\event\user_enrolment_created` | User enrolled in course |
| `\core\event\user_enrolment_deleted` | User unenrolled from course |
| `\core\event\user_enrolment_updated` | Enrollment modified |
| `\core\event\role_assigned` | Role assigned to user |
| `\core\event\role_unassigned` | Role removed from user |

### Course Events

| Event | Fires When |
|-------|------------|
| `\core\event\course_created` | New course created |
| `\core\event\course_updated` | Course settings changed |
| `\core\event\course_deleted` | Course deleted |
| `\core\event\course_viewed` | User views course page |
| `\core\event\course_completed` | User completes course |

### Activity Events

| Event | Fires When |
|-------|------------|
| `\mod_assign\event\assessable_submitted` | Assignment submitted |
| `\mod_quiz\event\attempt_submitted` | Quiz attempt submitted |
| `\mod_forum\event\post_created` | Forum post created |
| `\mod_forum\event\discussion_created` | Forum discussion started |
| `\core\event\course_module_completion_updated` | Activity completion changed |

### Grade Events

| Event | Fires When |
|-------|------------|
| `\core\event\user_graded` | Grade assigned to user |
| `\core\event\grade_deleted` | Grade deleted |

### Group Events

| Event | Fires When |
|-------|------------|
| `\core\event\group_member_added` | User added to group |
| `\core\event\group_member_removed` | User removed from group |
| `\core\event\group_created` | New group created |

## Course Filtering

MoodleConnect supports filtering events by course. When creating an automation, you can:

- **All courses**: Send events from any course (default)
- **Include only**: Only send events from specific courses
- **Exclude**: Send events from all courses except specific ones

Course filters are applied at both the Moodle plugin level (to save bandwidth) and the MoodleConnect backend (for reliability).

## Custom Events

If your Moodle has custom plugins that fire standard Moodle events, MoodleConnect can capture them too. Just create an automation for the custom event type in the dashboard.

## Finding Event Names

To discover available events:

1. Enable **Debug Mode** in plugin settings
2. Perform actions in Moodle
3. Check the debug log to see event names
4. Use those event names when creating automations

Or browse the [Moodle Events Documentation](https://docs.moodle.org/dev/Events_API).

## Viewing Event Logs

In the MoodleConnect dashboard, go to your site's **Logs** tab to see:

- All received events
- Processing status and timestamps
- Error messages for failed events
- Request/response details for debugging

## Best Practices

1. **Start with common events** — User created, enrollment, completion
2. **Use course filters** — Reduce noise by filtering to relevant courses
3. **Consider volume** — High-frequency events (like `course_viewed`) use more quota
4. **Test first** — Use debug mode to verify events fire as expected
5. **Monitor logs** — Check the Logs tab regularly for failed events
