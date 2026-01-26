# Automations

Automations are the engine of MoodleConnect — they define what happens when events occur in Moodle. This guide explains the complete automation workflow.

## Dashboard Structure

When you select a site in MoodleConnect, you'll see four tabs:

| Tab | Description |
|-----|-------------|
| **Overview** | Dashboard with metrics, recent activity, and quick actions |
| **Automations** | Destinations and automation rules (this is where you set things up) |
| **Events** | Available Moodle events synced from your site |
| **Logs** | Event processing history and debugging |

## Understanding the Architecture

MoodleConnect uses a simple architecture:

```
Destinations → Automations
```

1. **Destinations**: Site-level connections to external services (Airtable, Google Sheets, Webhooks)
2. **Automations**: Event-to-Destination mappings with field mappings and filters

Each automation can have multiple actions, sending data to multiple destinations.

## The Complete Workflow

### Step 1: Add a Destination

Destinations are configured in the **Automations** tab under the "Destinations" section.

1. Log in to [MoodleConnect dashboard](https://moodleconnect.com)
2. Select your site
3. Go to **Automations** tab
4. In the **Destinations** section, click **Add Destination**
5. Choose your destination type:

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

6. Click **Save** to add the destination

### Step 2: Create an Automation

Automations are in the **Automations** tab under "Automation Rules".

1. Click **New Automation**
2. The automation wizard opens with these steps:

**Step 1 - Select Event:**
- Choose which Moodle event triggers this automation
- Events are synced from your Moodle site automatically

**Step 2 - Add Actions:**
- Select one or more destinations
- Each action sends data to a different destination
- Click **Add Action** to send to multiple destinations

**Step 3 - Configure Each Action:**
- Select the specific table/sheet for each destination
- Map event fields to destination fields
- Configure action mode (Create or Upsert)

**Step 4 - Review & Save:**
- Give your automation a name
- Optionally set course filters
- Review the configuration
- Click **Save**

### Step 3: Map Fields

The field mapper connects event data to destination fields:

**Left side**: Destination fields
- For Airtable: Column names from your table
- For Google Sheets: Column headers from your sheet
- For Webhooks: JSON keys in the payload

**Right side**: Event fields (from Moodle)
- `{{user.email}}`
- `{{user.firstname}}`
- `{{course.fullname}}`
- `{{timecreated}}`

**Example mapping:**
```
Email               ←  {{user.email}}
First Name          ←  {{user.firstname}}
Last Name           ←  {{user.lastname}}
Registration Date   ←  {{timecreated}}
```

## Multiple Actions per Automation

A single automation can send data to multiple destinations:

1. In the automation wizard, go to Step 2 (Actions)
2. Add your first action (select destination)
3. Click **Add Action**
4. Select another destination
5. Each action has its own field mappings
6. Actions execute in order

**Use case**: Send new enrollments to both Airtable (for tracking) and a webhook (for Slack notifications).

## Course Filtering

Filter which courses trigger events:

| Mode | Behavior |
|------|----------|
| All courses | Events from any course (default) |
| Include only | Only events from selected courses |
| Exclude | Events from all courses except selected |

**Use cases:**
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

## Real-World Examples

### Example 1: New Users to Airtable

**Goal**: Automatically add new Moodle users to an Airtable CRM

**Setup:**
1. **Destination**: Add Airtable with your token and base
2. **Automation**: 
   - Event: User Created
   - Action: Select your Airtable destination
   - Table: Select your "Students" table
   - Mappings:
     - `First Name` ← `{{user.firstname}}`
     - `Last Name` ← `{{user.lastname}}`
     - `Email` ← `{{user.email}}`
     - `Registered` ← `{{timecreated}}`

### Example 2: Course Completions to Google Sheets

**Goal**: Track course completions in a spreadsheet

**Setup:**
1. **Destination**: Add Google Sheets, share spreadsheet with service account
2. **Automation**:
   - Event: Course Completed
   - Action: Select your Google Sheets destination
   - Sheet: "Completions"
   - Mappings:
     - `Student Email` ← `{{user.email}}`
     - `Student Name` ← `{{user.firstname}} {{user.lastname}}`
     - `Course` ← `{{course.fullname}}`
     - `Completed At` ← `{{timecreated}}`

### Example 3: Enrollments to Webhook

**Goal**: Send enrollment notifications to an external system

**Setup:**
1. **Destination**: Add Webhook with your endpoint URL
2. **Automation**:
   - Event: User Enrolled
   - Course Filter: Include only "Certification" courses
   - Action: Select your webhook destination
   - Mappings:
     - `student_email` ← `{{user.email}}`
     - `course_name` ← `{{course.fullname}}`
     - `enrolled_at` ← `{{timecreated}}`

### Example 4: Multi-Action Automation

**Goal**: Send new users to both CRM and notification system

**Setup:**
1. **Automation**: User Created
2. **Action 1**: Airtable CRM
   - Map user fields to CRM columns
3. **Action 2**: Slack Webhook
   - Send notification with user details

## Managing Automations

### Enable/Disable

Toggle automations without deleting:
- Click the toggle switch on the automation card
- Useful for temporary maintenance
- Test new configurations safely
- Seasonal automations

When disabled, the event is removed from Moodle's monitored list (reverse sync).

### Viewing Logs

Check automation execution in the **Logs** tab:
- Event received timestamp
- Processing status (pending, queued, completed, failed)
- Destination request/response details
- Error messages and retry attempts

### Editing Automations

1. Click the automation card to edit
2. Modify event, destinations, mappings, or filters
3. Save changes
4. Reverse sync updates Moodle automatically

### Deleting Automations

1. Click the delete icon on the automation card
2. Confirm deletion
3. The automation and its actions are removed
4. Reverse sync updates Moodle to stop sending that event (if no other automations use it)

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Automation not firing | Event not occurring | Verify action happens in Moodle |
| "Destination not found" | Destination deleted | Recreate destination or select different one |
| "Authentication failed" | Invalid credentials | Update destination credentials |
| "Field not found" | Wrong field name | Check destination field names |
| Events filtered | Course filter active | Check course filter settings |

### Debug Checklist

1. ✅ Automation enabled?
2. ✅ Destination configured correctly?
3. ✅ Destination credentials valid?
4. ✅ Field mappings match destination?
5. ✅ Course filter not excluding the event?
6. ✅ Event actually occurring in Moodle?

Enable debug mode in the Moodle plugin to see events in real-time.

## Best Practices

1. **Name clearly**: Use descriptive names like "New Users → CRM" not "Automation 1"
2. **Test first**: Create a test record before enabling for production
3. **Use course filters**: Reduce noise and save quota
4. **Monitor logs**: Check logs regularly for errors
5. **Start simple**: Begin with one action, add more later
6. **Use upsert wisely**: Prevents duplicate records when events may fire multiple times

## Limits by Plan

| Plan | Automations | Events/Month | Log Retention |
|------|-------------|--------------|---------------|
| Free | Unlimited | 1,000 | 7 days |
| Pro | Unlimited | 10,000 | 30 days |
| Scale | Unlimited | 50,000 | 90 days |
| Enterprise | Unlimited | Unlimited | 365 days |

See [[FAQ]] for more about plans and limits.
