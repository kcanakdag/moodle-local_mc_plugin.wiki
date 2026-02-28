# Automations

Automations are the engine of MoodleConnect — they define what happens when events occur in Moodle. This guide explains the complete automation workflow.

## Dashboard Structure

When you select a site in MoodleConnect, you'll see four tabs:

| Tab | Description |
|-----|-------------|
| Overview | Dashboard with metrics, recent activity, and quick actions |
| Automations | Destinations and automation rules (this is where you set things up) |
| Events | Available Moodle events synced from your site |
| Logs | Event processing history and debugging |

## Understanding the Architecture

MoodleConnect uses a simple architecture:

**Destinations → Automations**

- **Destinations**: Site-level connections to external services (Airtable, Google Sheets, Webhooks) or Moodle Actions
- **Automations**: Event-to-Destination mappings with field mappings and filters

Each automation can have multiple actions, sending data to multiple destinations and/or executing Moodle Actions.

## The Complete Workflow

### Step 1: Add a Destination

Destinations are configured in the Automations tab under the "Destinations" section.

1. Log in to MoodleConnect dashboard
2. Select your site
3. Go to **Automations** tab
4. In the Destinations section, click **Add Destination**

Choose your destination type:

**For Airtable:**
- Enter your Airtable personal access token
- Select a Base from the dropdown
- The destination is ready to use

**For Google Sheets:**
- Share your spreadsheet with the MoodleConnect service account email (shown in the setup)
- Select the spreadsheet from the dropdown
- The destination is ready to use

**For Webhooks:**
- Enter your webhook URL
- Select HTTP method (POST, PUT, or PATCH)
- Add optional custom headers (e.g., Authorization)

Click **Save** to add the destination.

> **Moodle Actions** don't require a separate destination setup — they're available directly in the automation wizard if your plugin is v5.2.0+. See [Moodle Actions](Moodle-Actions) for details.

### Step 2: Create an Automation

Automations are in the Automations tab under "Automation Rules".

1. Click **New Automation**
2. The automation wizard opens with these steps:

**Step 1 - Select Event:**
- Choose which Moodle event triggers this automation
- Events are synced from your Moodle site automatically

**Step 2 - Add Actions:**
- Select one or more destinations (external or Moodle Actions)
- Each action sends data to a different destination
- Click **Add Action** to send to multiple destinations

**Step 3 - Configure Each Action:**
- For external destinations: select the specific table/sheet, map event fields to destination fields, configure action mode (Create or Upsert)
- For Moodle Actions: select the action type and configure parameters (course, role, message, etc.)

**Step 4 - Review & Save:**
- Give your automation a name
- Optionally set course filters
- Review the configuration
- Click **Save**

### Step 3: Map Fields

The field mapper connects event data to destination fields:

**Left side:** Destination fields
- For Airtable: Column names from your table
- For Google Sheets: Column headers from your sheet
- For Webhooks: JSON keys in the payload

**Right side:** Event fields (from Moodle)
- `{{user.email}}`
- `{{user.firstname}}`
- `{{course.fullname}}`
- `{{timecreated}}`

Example mapping:
```
Email               ←  {{user.email}}
First Name          ←  {{user.firstname}}
Last Name           ←  {{user.lastname}}
Registration Date   ←  {{timecreated}}
```

> **Note:** Moodle Actions don't use field mappings. They use action-specific configuration (course, role, message body, etc.) and pull user data directly from the event payload.

## Multiple Actions per Automation

A single automation can send data to multiple destinations and execute Moodle Actions:

1. In the automation wizard, go to Step 2 (Actions)
2. Add your first action (select destination or Moodle Action)
3. Click **Add Action**
4. Select another destination or Moodle Action
5. Each action has its own configuration
6. Actions execute in order

**Use case:** When a user completes a course, issue a certificate (Moodle Action), log it to Airtable, and send a Slack notification via webhook — all in one automation.

## Course Filtering

Filter which courses trigger events:

| Mode | Behavior |
|------|----------|
| All courses | Events from any course (default) |
| Include only | Only events from selected courses |
| Exclude | Events from all courses except selected |

Use cases:
- Only track completions for specific training courses
- Exclude test/sandbox courses from notifications
- Filter enrollments to production courses only

## Destination-Specific Features

### Airtable

**Action Modes:**

| Mode | Behavior |
|------|----------|
| Create | Always create new records |
| Upsert | Create or update based on unique field |

**Unique Key Field** (for upsert mode):
- Specify which field identifies unique records
- Email for user records
- Course ID + User ID for enrollment records

**Field Behaviors** (for upsert mode):

| Behavior | Description |
|----------|-------------|
| Always | Always update the field (default) |
| Only if empty | Only update if existing field is empty |
| Never update | Never update on existing rows, only set on create |

### Google Sheets

**Action Modes:**

| Mode | Behavior |
|------|----------|
| Create | Append new row to sheet |
| Upsert | Update existing row or append new |

**Field Behaviors** (same as Airtable):
- `always`: Always update
- `only_if_empty`: Only update empty cells
- `never_update`: Never update existing rows

**Setup Notes:**
- Share your spreadsheet with the MoodleConnect service account
- First row must contain column headers
- Headers are auto-detected when configuring the automation

### Webhooks

**HTTP Methods:**
- POST (default)
- PUT
- PATCH

**Custom Headers:**
- Add authentication headers
- Set content type
- Include API keys

**Payload Format:**
- JSON object with mapped fields
- Field names become JSON keys

### Moodle Actions

See the dedicated [Moodle Actions](Moodle-Actions) page for full details on supported actions, configuration, and examples.

## Real-World Examples

### Example 1: New Users to Airtable
**Goal:** Automatically add new Moodle users to an Airtable CRM

1. **Destination:** Add Airtable with your token and base
2. **Automation:**
   - Event: User Created
   - Action: Select your Airtable destination
   - Table: Select your "Students" table
   - Mappings: First Name ← `{{user.firstname}}`, Email ← `{{user.email}}`, etc.

### Example 2: Course Completions to Google Sheets
**Goal:** Track course completions in a spreadsheet

1. **Destination:** Add Google Sheets, share spreadsheet with service account
2. **Automation:**
   - Event: Course Completed
   - Action: Select your Google Sheets destination
   - Sheet: "Completions"
   - Mappings: Student Email ← `{{user.email}}`, Course ← `{{course.fullname}}`, etc.

### Example 3: Auto-Enroll on Completion (Moodle Action)
**Goal:** Enroll users in a follow-up course when they complete a prerequisite

1. **Automation:**
   - Event: Course Completed
   - Course Filter: Include only "Intro to Safety"
   - Action: Moodle Action → Enroll User → "Advanced Safety" as Student

### Example 4: Multi-Action Automation
**Goal:** Issue certificate, log to spreadsheet, and notify Slack on course completion

1. **Automation:** Course Completed
   - **Action 1:** Moodle Action → Issue Certificate
   - **Action 2:** Google Sheets → Log completion
   - **Action 3:** Webhook → Slack notification

## Managing Automations

### Enable/Disable
Toggle automations without deleting:
- Click the toggle switch on the automation card
- Useful for temporary maintenance
- When disabled, the event is removed from Moodle's monitored list (reverse sync)

### Viewing Logs
Check automation execution in the Logs tab:
- Event received timestamp
- Processing status (pending, queued, completed, failed)
- Destination request/response details
- Error messages and retry attempts

### Editing Automations
- Click the automation card to edit
- Modify event, destinations, mappings, or filters
- Save changes
- Reverse sync updates Moodle automatically

### Deleting Automations
- Click the delete icon on the automation card
- Confirm deletion
- The automation and its actions are removed
- Reverse sync updates Moodle to stop sending that event (if no other automations use it)

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Automation not firing | Event not occurring | Verify action happens in Moodle |
| "Destination not found" | Destination deleted | Recreate destination or select different one |
| "Authentication failed" | Invalid credentials | Update destination credentials |
| "Field not found" | Wrong field name | Check destination field names |
| Events filtered | Course filter active | Check course filter settings |
| Moodle Action unavailable | Plugin too old or dependency missing | Update plugin to v5.2.0+ or install required plugin |

**Debug Checklist:**
- ✅ Automation enabled?
- ✅ Destination configured correctly?
- ✅ Destination credentials valid?
- ✅ Field mappings match destination?
- ✅ Course filter not excluding the event?
- ✅ Event actually occurring in Moodle?
- ✅ For Moodle Actions: plugin v5.2.0+ installed?

Enable debug mode in the Moodle plugin to see events in real-time.

## Best Practices

- **Name clearly**: Use descriptive names like "New Users → CRM" not "Automation 1"
- **Test first**: Create a test record before enabling for production
- **Use course filters**: Reduce noise and save action quota
- **Monitor logs**: Check logs regularly for errors
- **Start simple**: Begin with one action, add more later
- **Use upsert wisely**: Prevents duplicate records when events may fire multiple times

## Limits by Plan

| Plan | Automations | Actions/Month | Log Retention |
|------|-------------|---------------|---------------|
| Free | Unlimited | 100 | 7 days |
| Pro | Unlimited | 5,000 | 30 days |
| Scale | Unlimited | 25,000 | 90 days |
| Enterprise | Unlimited | Unlimited | 365 days |

Actions are counted per outgoing action (each destination or Moodle Action in an automation counts as one action). A single event triggering 3 actions = 3 actions counted.

See [FAQ](FAQ) for more about plans and limits.
