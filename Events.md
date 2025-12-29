# Events

MoodleConnect can capture any Moodle event. This page explains how events work and lists commonly used events.

## How Events Work

1. **Something happens in Moodle** (user enrolls, submits assignment, etc.)
2. **Moodle fires an event** with relevant data
3. **MoodleConnect plugin checks** if this event has an active trigger
4. **If yes, data is sent** to MoodleConnect via secure API
5. **Triggers execute** and data flows to your configured tools

## Automatic Event Selection

You don't need to manually select events in Moodle! Here's how it works:

1. You create a trigger in MoodleConnect dashboard for "User Created"
2. MoodleConnect sends a **reverse sync** to your Moodle plugin
3. Plugin automatically starts capturing `\core\event\user_created`
4. When you delete the trigger, the plugin stops sending that event

This means:
- **No manual event selection** in Moodle settings
- **No schema sync buttons** to click
- **Events only sent when needed** (saves your monthly quota)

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

MoodleConnect supports filtering events by course. When creating a trigger, you can:

- **All courses**: Send events from any course (default)
- **Include only**: Only send events from specific courses
- **Exclude**: Send events from all courses except specific ones

Course filters are applied at both the Moodle plugin level (to save bandwidth) and the MoodleConnect backend (for reliability).

## Custom Events

If your Moodle has custom plugins that fire standard Moodle events, MoodleConnect can capture them too. Just create a trigger for the custom event type in the dashboard.

## Finding Event Names

To discover available events:

1. Enable **Debug Mode** in plugin settings
2. Perform actions in Moodle
3. Check the debug log to see event names
4. Use those event names when creating triggers

Or browse the [Moodle Events Documentation](https://docs.moodle.org/dev/Events_API).

## Best Practices

1. **Start with common events** — User created, enrollment, completion
2. **Use course filters** — Reduce noise by filtering to relevant courses
3. **Consider volume** — High-frequency events (like `course_viewed`) use more quota
4. **Test first** — Use debug mode to verify events fire as expected
