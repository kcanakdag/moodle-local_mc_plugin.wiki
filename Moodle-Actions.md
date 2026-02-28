# Moodle Actions

Moodle Actions let your automations trigger actions _inside_ Moodle — enroll users, send messages, issue certificates, and more. When an event fires, MoodleConnect dispatches the action back to your Moodle plugin, which executes it inline and returns the result.

> **Requires plugin v5.2.0 or higher.**

## How It Works

```
Event fires in Moodle
        │
        ▼
MoodleConnect receives event
        │
        ▼
Automation matches → Local Action configured
        │
        ▼
MoodleConnect dispatches action back to Moodle plugin
        │
        ▼
Plugin executes action inline (synchronously)
        │
        ▼
Result returned to MoodleConnect → EventLog updated
```

Unlike external destinations (Airtable, Google Sheets, Webhooks), Moodle Actions execute directly on your Moodle instance. The plugin handles the action synchronously in the same HTTP request — no cron jobs or adhoc tasks needed.

## Supported Actions

| Action | Description | Dependency |
|--------|-------------|------------|
| **Issue Certificate** | Issue a PDF certificate to the user | `mod_customcert` plugin |
| **Award Badge** | Award a badge to the user | Core (badges must be enabled) |
| **Send Message** | Send a Moodle notification to the user | None (core feature) |
| **Enroll User** | Enroll the user in a course with a role | `enrol_manual` plugin |
| **Suspend Enrolment** | Suspend or unsuspend a user's enrolment | None (core feature) |
| **Add to Group** | Add the user to a course group | None (core feature) |
| **Add to Cohort** | Add the user to a site-wide cohort | None (core feature) |

Actions that depend on optional plugins (like `mod_customcert`) will only appear as available if the plugin is installed on your Moodle site. MoodleConnect detects this automatically via health checks.

## Setting Up a Moodle Action

### 1. Ensure Plugin v5.2.0+

Update your MoodleConnect plugin to v5.2.0 or later. After upgrading, purge Moodle caches:

```
Site administration → Development → Purge caches
```

### 2. Create an Automation

1. Go to MoodleConnect dashboard → your site → **Automations** tab
2. Click **New Automation**
3. **Step 1**: Select the triggering event (e.g., "Course Completed")
4. **Step 2**: Click **Add Action** → under **Moodle Actions**, select the action type (e.g., "Issue Certificate")
5. **Step 3**: Configure the action (select certificate, course, role, etc.)
6. **Step 4**: Review and save

### 3. Action Configuration

Each action type has its own configuration:

**Issue Certificate**
- Select the certificate template from a dropdown (fetched from your Moodle site)
- Optionally send the certificate via email

**Award Badge**
- Select the badge from a dropdown
- Only site-level badges are listed

**Send Message**
- Enter subject and message body
- Supports `{{variable}}` placeholders (e.g., `{{user.firstname}}`, `{{course.fullname}}`)
- Choose sender: System (no-reply) or Course teacher

**Enroll User**
- Select the target course
- Select the role (Student, Teacher, etc.)

**Suspend Enrolment**
- Select the course
- Choose suspend or unsuspend

**Add to Group**
- Select the course and group

**Add to Cohort**
- Select the cohort from a dropdown

## Combining with External Destinations

A single automation can include both Moodle Actions and external destinations. For example:

- **Event**: Course Completed
- **Action 1**: Issue Certificate (Moodle Action)
- **Action 2**: Add row to Google Sheets (external)
- **Action 3**: Send webhook to Slack (external)

All actions execute when the event fires.

## Idempotency

Moodle Actions use claim-based idempotency to prevent duplicate side effects. Each action + event combination is tracked with a unique fingerprint. If the same action is dispatched twice (e.g., due to a retry), the plugin detects the duplicate and skips execution.

## Error Handling

Actions return structured error codes:

| Error Type | Retryable | Example |
|------------|-----------|---------|
| `invalid_payload` | No | User ID not found in event |
| `user_not_found` | No | Target user doesn't exist |
| `course_not_found` | No | Target course doesn't exist |
| `already_enrolled` | No | User already enrolled |
| `already_member` | No | User already in group |
| `execution_exception` | Yes | Temporary Moodle error |
| `connection_error` | Yes | Network issue reaching Moodle |

Retryable errors follow the same exponential backoff as external destinations (up to 5 retries).

## Capability Detection

MoodleConnect automatically detects which actions your Moodle site supports during health checks. If a required plugin is missing (e.g., `mod_customcert` for certificates), the action appears as unavailable in the automation wizard with an explanation of what's needed.

To refresh capabilities, trigger a health check from the site detail page in the dashboard.

## Real-World Examples

### Auto-Enroll in Follow-Up Course
- **Event**: Course Completed (Course: "Intro to Safety")
- **Action**: Enroll User → "Advanced Safety" course as Student

### Welcome Message on Enrollment
- **Event**: User Enrolled
- **Action**: Send Message → "Welcome to {{course.fullname}}! Check the course overview to get started."

### Certificate + Spreadsheet on Completion
- **Event**: Course Completed
- **Action 1**: Issue Certificate → "Completion Certificate"
- **Action 2**: Google Sheets → Log completion in tracking spreadsheet

### Group Assignment on Enrollment
- **Event**: User Enrolled (Course: "Workshop 2026")
- **Action**: Add to Group → "Team A"

## Troubleshooting

**"Requires plugin v5.2.0+"**
- Update the plugin and purge Moodle caches

**Action shows as unavailable**
- The required plugin isn't installed (e.g., `mod_customcert` for certificates)
- Install the dependency and trigger a health check

**Action fails with "User not found"**
- The event payload doesn't contain a valid user ID
- Check that the triggering event includes user data

**Action fails with "Manual enrolment not enabled"**
- Enable the manual enrolment plugin for the target course
- Go to Course → Participants → Enrolment methods → Enable "Manual enrolments"

## Pending Claim Recovery

In rare cases (e.g., server crash during execution), action claims may get stuck in a pending state. A CLI tool is available for administrators:

```bash
# List orphaned pending claims
php local/mc_plugin/cli/cleanup_pending_claims.php --list

# Delete orphaned claims older than 1 hour
php local/mc_plugin/cli/cleanup_pending_claims.php --delete --yes --age=3600
```
