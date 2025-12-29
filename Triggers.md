# Triggers

Triggers are the automation engine of MoodleConnect — they define what happens when events occur in Moodle. This guide explains the complete trigger workflow.

## Understanding the Architecture

MoodleConnect uses a three-tier architecture:

```
Connections → Tools → Triggers
```

1. **Connections**: User-level reusable credentials (e.g., your Airtable API token)
2. **Tools**: Site-level configurations that reference a Connection
3. **Triggers**: Event-to-Tool mappings with field mappings and filters

This separation allows you to:
- Reuse credentials across multiple sites
- Configure multiple tools using the same connection
- Create multiple triggers using the same tool

## The Complete Workflow

### Step 1: Create a Connection (User Level)

Connections store your external service credentials and can be reused across all your sites.

1. Log in to [MoodleConnect dashboard](https://moodleconnect.com)
2. Go to **Connections** (top navigation)
3. Click **Add Connection**
4. Configure based on type:

**For Airtable:**
- Name: "My Airtable Account"
- Type: Airtable
- Access Token: Your Airtable personal access token
- Select a Base from the dropdown

**For Webhooks:**
- Name: "Slack Notifications"
- Type: Webhook
- URL: Your webhook endpoint
- Method: POST, PUT, or PATCH
- Headers: Optional custom headers (e.g., Authorization)

5. Click **Test Connection** to verify
6. Save the connection

### Step 2: Add Tool to Site (Site Level)

Tools connect your site to your connections.

1. Select your site in the dashboard
2. Go to **Connections** tab (site-level)
3. Click **Add Tool**
4. Select from your saved connections
5. The tool is now available for triggers

### Step 3: Create a Trigger

Triggers connect events to tools with field mappings.

1. Go to **Triggers** tab
2. Click **Create Trigger**
3. Configure:

| Field | Description |
|-------|-------------|
| Name | Descriptive name (e.g., "New Users to CRM") |
| Event | Select event type (e.g., User Created) |
| Tool | Select a configured tool |
| Course Filter | Optional: filter by specific courses |

### Step 4: Map Fields

The field mapper connects event data to destination fields:

**Left side**: Destination fields (from your tool)
- For Airtable: Column names from your table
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

### Step 5: Save and Test

1. Click **Save Trigger**
2. **Reverse sync happens automatically** — Moodle plugin is notified to start sending this event type
3. Trigger a test event in Moodle (e.g., create a user)
4. Check the **Logs** tab to verify execution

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

## Multiple Actions per Trigger

A single trigger can send data to multiple tools:

1. Create trigger with first action
2. Click **Add Action**
3. Select another tool
4. Configure separate field mappings
5. Actions execute in order

**Use case**: Send new enrollments to both Airtable (for tracking) and a webhook (for notifications).

## Real-World Examples

### Example 1: New Users to Airtable

**Goal**: Automatically add new Moodle users to an Airtable CRM

**Setup:**
1. **Connection**: "My Airtable" (token + base)
2. **Tool**: Add connection to your site
3. **Trigger**: 
   - Event: User Created
   - Table: Select your "Students" table
   - Mappings:
     - `First Name` ← `{{user.firstname}}`
     - `Last Name` ← `{{user.lastname}}`
     - `Email` ← `{{user.email}}`
     - `Registered` ← `{{timecreated}}`

### Example 2: Course Completions to Webhook

**Goal**: Send completion notifications to an external system

**Setup:**
1. **Connection**: "Internal API" (webhook URL)
2. **Tool**: Add to site
3. **Trigger**:
   - Event: Course Completed
   - Course Filter: Include only "Certification" courses
   - Mappings:
     - `student_email` ← `{{user.email}}`
     - `course_name` ← `{{course.fullname}}`
     - `completed_at` ← `{{timecreated}}`

### Example 3: Filtered Enrollments

**Goal**: Track enrollments only for production courses

**Setup:**
1. **Trigger**: User Enrolled
2. **Course Filter**: Exclude test courses (IDs: 5, 12, 15)
3. **Mappings**: Student info + course info

## Airtable-Specific Features

### Action Modes

| Mode | Behavior |
|------|----------|
| Create | Always create new records |
| Update | Update existing record (requires unique field) |
| Upsert | Create or update based on unique field |

### Unique Key Field

For update/upsert modes, specify which field identifies unique records:
- Email for user records
- Course ID + User ID for enrollment records

### Field Behaviors

Control how fields are updated:
- **Replace**: Overwrite existing value
- **Append**: Add to existing value (for text fields)
- **Skip if exists**: Only set if field is empty

## Managing Triggers

### Enable/Disable

Toggle triggers without deleting:
- Useful for temporary maintenance
- Test new configurations safely
- Seasonal automations

When disabled, the event is removed from Moodle's monitored list (reverse sync).

### Viewing Logs

Check trigger execution in the **Logs** tab:
- Event received timestamp
- Processing status (pending, queued, completed, failed)
- Tool request/response details
- Error messages and retry attempts

### Editing Triggers

1. Click trigger name to edit
2. Modify event, tool, mappings, or filters
3. Save changes
4. Reverse sync updates Moodle automatically

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Trigger not firing | Event not occurring | Verify action happens in Moodle |
| "Tool not found" | Tool deleted | Recreate tool or select different one |
| "Authentication failed" | Invalid credentials | Update connection credentials |
| "Field not found" | Wrong field name | Check destination field names |
| Events filtered | Course filter active | Check course filter settings |

### Debug Checklist

1. ✅ Trigger enabled?
2. ✅ Tool configured correctly?
3. ✅ Connection credentials valid?
4. ✅ Field mappings match destination?
5. ✅ Course filter not excluding the event?
6. ✅ Event actually occurring in Moodle?

Enable debug mode in the Moodle plugin to see events in real-time.

## Best Practices

1. **Name clearly**: Use descriptive names like "New Users → CRM" not "Trigger 1"
2. **Test first**: Create a test record before enabling for production
3. **Use course filters**: Reduce noise and save quota
4. **Monitor logs**: Check logs regularly for errors
5. **Start simple**: Begin with one action, add more later

## Limits by Plan

| Plan | Triggers | Events/Month | Log Retention |
|------|----------|--------------|---------------|
| Free | Unlimited | 1,000 | 7 days |
| Pro | Unlimited | 10,000 | 30 days |
| Scale | Unlimited | 50,000 | 90 days |
| Enterprise | Unlimited | Unlimited | 365 days |

See [[FAQ]] for more about plans and limits.
