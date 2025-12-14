# Events

MoodleConnect can capture any Moodle event. This page explains how events work and lists commonly used events.

## How Events Work

1. **Something happens in Moodle** (user enrolls, submits assignment, etc.)
2. **Moodle fires an event** with relevant data
3. **MoodleConnect plugin captures it** (if enabled in settings)
4. **Data is sent to MoodleConnect service** via secure API
5. **Triggers execute** based on your configuration

## Event Data Structure

Each event contains:

| Field | Description |
|-------|-------------|
| `eventname` | Full event class name (e.g., `\core\event\user_created`) |
| `timecreated` | Unix timestamp when event occurred |
| `userid` | User who triggered the event |
| `relateduserid` | User the event is about (if different) |
| `courseid` | Related course ID (if applicable) |
| `contextid` | Moodle context ID |
| `other` | Event-specific additional data |

Plus enriched data like full user profiles, course details, etc.

## Event Categories

### User Events

| Event | Fires When |
|-------|------------|
| `\core\event\user_created` | New user account created |
| `\core\event\user_updated` | User profile updated |
| `\core\event\user_deleted` | User account deleted |
| `\core\event\user_loggedin` | User logs in |
| `\core\event\user_loggedout` | User logs out |
| `\core\event\user_password_updated` | Password changed |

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

## Schema Sync

When you sync schemas, MoodleConnect learns:

- What fields each event contains
- Data types of each field
- Nested object structures (e.g., `user.email`, `course.fullname`)

This enables the visual field mapper in the dashboard.

## Finding More Events

Moodle has hundreds of events. To discover them:

1. Enable **Debug Mode** in plugin settings
2. Perform actions in Moodle
3. Check the debug log to see event names
4. Add desired events to your monitored list

Or browse the [Moodle Events Documentation](https://docs.moodle.org/dev/Events_API).

## Best Practices

1. **Start small** — Monitor only events you need
2. **Test first** — Use debug mode to verify events fire as expected
3. **Sync schemas** — Always sync after adding new events
4. **Consider volume** — High-frequency events (like `course_viewed`) generate lots of data
