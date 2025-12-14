# Triggers

Triggers are the automation engine of MoodleConnect — they define what happens when events occur in Moodle. This guide explains the complete trigger workflow.

## Understanding the Architecture

MoodleConnect uses a three-tier architecture:

```
Connections → Tools → Triggers
```

1. **Connections**: User-level reusable credentials (e.g., your Airtable API token)
2. **Tools**: Site-level configurations that reference a Connection (e.g., "Students Table")
3. **Triggers**: Event-to-Tool mappings with field mappings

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
- Base ID: The Airtable base to use

**For Webhooks:**
- Name: "Slack Notifications"
- Type: Webhook
- URL: Your webhook endpoint
- Method: POST, PUT, or PATCH
- Headers: Optional custom headers (e.g., Authorization)

5. Click **Test Connection** to verify
6. Save the connection

> **Security Note**: Credentials are encrypted at rest. You can use the same connection across multiple sites safely.

### Step 2: Create a Tool (Site Level)

Tools are site-specific configurations that reference your connections.

1. Select your site in the dashboard
2. Go to **Connections** tab (site-level)
3. Click **Add Tool**
4. Configure:

| Field | Description |
|-------|-------------|
| Name | Descriptive name (e.g., "Students Table") |
| Connection | Select from your saved connections |
| Tool Type | Auto-filled from connection |
| Destination Config | Tool-specific settings (see below) |

**Destination Config Examples:**

For Airtable:
```json
{
  "table_id": "tblXXXXXXXXXXXXXX",
  "table_name": "Students"
}
```

For Webhooks:
```json
{
  "url": "https://hooks.slack.com/services/YOUR/WEBHOOK/URL",
  "method": "POST"
}
```

5. Click **Test Tool** to send a test request
6. Save the tool

### Step 3: Create a Trigger

Triggers connect events to tools with field mappings.

1. Go to **Triggers** tab
2. Click **Create Trigger**
3. Configure:

| Field | Description |
|-------|-------------|
| Name | Descriptive name (e.g., "New Users to Students Table") |
| Event | Select from synced events (must sync schemas first!) |
| Tool | Select a configured tool |
| Enabled | Toggle on/off |

### Step 4: Map Fields

The field mapper connects event data to destination fields:

**Left side**: Destination fields (tool-specific)
- For Airtable: Column names from your table
- For Webhooks: JSON keys in the payload

**Right side**: Event fields (from synced schema)
- `user.firstname`
- `user.lastname`
- `user.email`
- `timecreated`

**Example mapping:**
```
First Name          ←  user.firstname
Last Name           ←  user.lastname
Email               ←  user.email
Registration Date   ←  timecreated
```

### Step 5: Save and Test

1. Click **Save Trigger**
2. Trigger a test event in Moodle (e.g., create a user)
3. Check the **Logs** tab to verify execution
4. Verify data appears in your destination tool

## Real-World Examples

### Example 1: New Users to Airtable

**Goal**: Automatically add new Moodle users to an Airtable CRM

**Setup:**
1. **Connection**: "My Airtable" (token + base ID)
2. **Tool**: "CRM - Students" (table: "Students")
3. **Trigger**: 
   - Event: `\core\event\user_created`
   - Mappings:
     - `First Name` ← `user.firstname`
     - `Last Name` ← `user.lastname`
     - `Email` ← `user.email`
     - `Student ID` ← `user.idnumber`
     - `Registered` ← `timecreated`

### Example 2: Course Completions to Webhook

**Goal**: Send completion notifications to an external system

**Setup:**
1. **Connection**: "Internal API" (webhook URL + auth header)
2. **Tool**: "Completion Webhook" (POST to /api/completions)
3. **Trigger**:
   - Event: `\core\event\course_completed`
   - Mappings:
     - `student_email` ← `user.email`
     - `course_name` ← `course.fullname`
     - `course_code` ← `course.idnumber`
     - `completed_at` ← `timecreated`

### Example 3: Assignment Submissions to Slack

**Goal**: Get Slack notifications when students submit assignments

**Setup:**
1. **Connection**: "Slack Webhook" (Slack incoming webhook URL)
2. **Tool**: "Assignment Alerts" (POST with custom payload)
3. **Trigger**:
   - Event: `\mod_assign\event\assessable_submitted`
   - Mappings:
     - `text` ← `user.fullname` (format: "Student Name submitted Assignment")
     - `course` ← `course.fullname`
     - `timestamp` ← `timecreated`

## Advanced Features

### Multiple Actions per Trigger

A single trigger can send data to multiple tools:

1. Create trigger with first tool
2. Click **Add Action**
3. Select another tool
4. Configure separate field mappings
5. Actions execute in order

**Use case**: Send new enrollments to both Airtable (for tracking) and Slack (for notifications).

### Conditional Logic (Coming Soon)

Filter which events trigger actions based on conditions:
- Only trigger for specific courses
- Only for users with certain roles
- Only during specific time periods

### Upsert Operations (Airtable)

For Airtable tools, you can configure upsert behavior:
- **Create only**: Always create new records
- **Update if exists**: Update existing record based on a unique field
- **Create or update**: Upsert based on match field

## Field Mapping Reference

### Source Field Syntax

Event fields use dot notation to access nested data:

| Syntax | Description | Example |
|--------|-------------|---------|
| `user.email` | User's email address | `student@example.com` |
| `user.firstname` | User's first name | `John` |
| `course.fullname` | Course full name | `Introduction to Python` |
| `course.idnumber` | Course ID number | `CS101` |
| `timecreated` | Event timestamp (Unix) | `1704067200` |
| `other.assignmentid` | Event-specific data | `42` |

### Destination Field Types

**Airtable:**
- Use exact column names from your table
- Supports all Airtable field types
- Dates: Send Unix timestamps or ISO 8601 strings

**Webhooks:**
- Use any JSON key names
- Nested objects supported: `{"user": {"email": "..."}}` ← `user.email`
- Arrays supported for multi-value fields

## Managing Triggers

### Enable/Disable

Toggle triggers without deleting:
- Useful for temporary maintenance
- Test new configurations safely
- Seasonal automations

### Viewing Logs

Check trigger execution in the **Logs** tab:
- Event received timestamp
- Processing status (pending, completed, failed)
- Tool request/response
- Error messages
- Retry attempts

### Editing Triggers

1. Click trigger name to edit
2. Modify event, tool, or mappings
3. Save changes
4. Existing queued events use old configuration
5. New events use updated configuration

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| "Tool not found" | Tool deleted or disabled | Recreate tool or select different one |
| "Event schema not found" | Schema not synced | Go to Moodle plugin, sync schemas |
| "Authentication failed" | Invalid credentials | Update connection credentials |
| "Field not found" | Mapping to non-existent field | Check destination field names |
| "Rate limited" | Too many requests | Reduce event frequency or upgrade plan |
| Trigger not firing | Event not enabled in Moodle | Check plugin settings, enable event |

### Debug Checklist

1. ✅ Event enabled in Moodle plugin settings?
2. ✅ Schema synced to MoodleConnect?
3. ✅ Connection credentials valid?
4. ✅ Tool configured correctly?
5. ✅ Trigger enabled?
6. ✅ Field mappings match destination fields?
7. ✅ Event actually occurring in Moodle?

Enable debug mode in the Moodle plugin to see events in real-time.

## Best Practices

1. **Name clearly**: Use descriptive names like "New Users → CRM" not "Trigger 1"
2. **Test first**: Always test with sample data before enabling
3. **Start simple**: Begin with one tool, add more actions later
4. **Monitor logs**: Check logs regularly for errors
5. **Use connections**: Reuse connections instead of inline credentials
6. **Document mappings**: Add notes about why fields are mapped certain ways

## Limits by Plan

| Plan | Triggers | Events/Month | Log Retention |
|------|----------|--------------|---------------|
| Free | 3 | 1,000 | 7 days |
| Pro | Unlimited | 10,000 | 30 days |
| Scale | Unlimited | 50,000 | 90 days |
| Enterprise | Unlimited | Unlimited | 365 days |

See [[FAQ]] for more about plans and limits.
