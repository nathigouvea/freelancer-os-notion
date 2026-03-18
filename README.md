# Freelancer OS — Notion Dashboard Template

The complete operating system for freelancers. Six interconnected databases, one unified dashboard. Stop hunting through spreadsheets and inboxes — run your entire business from a single Notion workspace.

---

## What's Inside

### 1. Client CRM
Track every client relationship from first contact to final invoice.

**Properties:**
| Property | Type | Description |
|---|---|---|
| Client Name | Title | Company or individual name |
| Status | Select | Lead / Active / On Hold / Completed / Archived |
| Contract Value | Number (currency) | Total project value |
| Primary Contact | Text | Name of your main point of contact |
| Contact Email | Email | Direct email |
| Contact Phone | Phone | Optional phone number |
| Industry | Select | Fintech / SaaS / E-commerce / Health / Other |
| Source | Select | Referral / Cold Outreach / Inbound / Network |
| Start Date | Date | When work began |
| Notes | Text | Free-form notes, key context |
| Projects | Relation | Linked to Project Tracker |
| Invoices | Relation | Linked to Invoice Log |
| Lifetime Value | Formula | `sum(prop("Invoices").prop("Amount"))` |

**Views included:**
- Board view by Status (drag-and-drop pipeline)
- Table view sorted by Contract Value
- Gallery view with status color coding
- Filter: Active Clients only

---

### 2. Project Tracker
Never miss a deadline. Know exactly what's due, what's in progress, and what's waiting on a client.

**Properties:**
| Property | Type | Description |
|---|---|---|
| Project Name | Title | Descriptive project title |
| Client | Relation | Linked to Client CRM |
| Status | Select | Not Started / In Progress / In Review / Awaiting Feedback / Complete |
| Priority | Select | Low / Medium / High / Urgent |
| Start Date | Date | Project kick-off |
| Deadline | Date | Final delivery date |
| Days Remaining | Formula | `dateBetween(prop("Deadline"), now(), "days")` |
| Deliverables | Text | Comma-separated list of project deliverables |
| Brief | Files | Attach project brief / contract |
| Rate Type | Select | Hourly / Fixed / Retainer |
| Budget | Number | Project budget in your currency |
| Time Logged | Rollup | Sum of hours from Time Tracker |
| Notes | Text | Internal project notes |

**Views included:**
- Board view by Status
- Timeline/Gantt view by deadline
- Table view sorted by deadline (ascending)
- Filter: Active projects this month

---

### 3. Invoice Log
A clean, auditable record of every invoice you've ever sent.

**Properties:**
| Property | Type | Description |
|---|---|---|
| Invoice # | Title | e.g. INV-2024-001 |
| Client | Relation | Linked to Client CRM |
| Project | Relation | Linked to Project Tracker |
| Amount | Number (currency) | Invoice total before tax |
| Tax | Number (%) | Tax percentage |
| Total | Formula | `prop("Amount") * (1 + prop("Tax") / 100)` |
| Issue Date | Date | Date invoice was sent |
| Due Date | Date | Payment due date |
| Paid | Checkbox | Mark when payment received |
| Payment Date | Date | When payment actually arrived |
| Payment Method | Select | Bank Transfer / PayPal / Stripe / Crypto / Other |
| Notes | Text | Any relevant notes |
| Overdue | Formula | `and(not prop("Paid"), dateBetween(now(), prop("Due Date"), "days") > 0)` |

**Views included:**
- Table view sorted by Issue Date
- Filter: Unpaid invoices
- Filter: Overdue invoices (red highlight)
- Summary: Total earned (all time), Total outstanding

---

### 4. Time Tracker
Know exactly where your hours go. Essential for hourly billing and understanding project profitability.

**Properties:**
| Property | Type | Description |
|---|---|---|
| Description | Title | What you worked on |
| Project | Relation | Linked to Project Tracker |
| Client | Relation | Linked to Client CRM |
| Date | Date | Work date |
| Hours | Number | Hours spent (use decimals: 1.5 = 1h 30m) |
| Hourly Rate | Number (currency) | Your rate for this session |
| Total | Formula | `prop("Hours") * prop("Hourly Rate")` |
| Billable | Checkbox | Is this time billable to client? |
| Category | Select | Design / Development / Strategy / Admin / Revision / Meeting |
| Notes | Text | What specifically did you do? |

**Views included:**
- Table view sorted by Date (this week)
- Group by Project
- Group by Category (see where time leaks)
- Summary: Total hours this week, Total billable value

---

### 5. Content Calendar
Plan, track, and publish your personal brand content without losing your mind.

**Properties:**
| Property | Type | Description |
|---|---|---|
| Post Title / Idea | Title | Brief description of the post |
| Platform | Multi-select | Twitter/X / LinkedIn / Instagram / Newsletter / Blog |
| Status | Select | Idea / Drafting / Scheduled / Published / Archived |
| Due Date | Date | When it needs to go out |
| Published Date | Date | When it actually went out |
| Content Type | Select | Thread / Short Post / Article / Video / Image / Story |
| Copy | Text | The actual post copy |
| Link | URL | Published URL or reference link |
| Engagement Notes | Text | Performance notes after publishing |
| Pillar | Select | Expertise / Behind-the-Scenes / Social Proof / Offers / Personal |

**Views included:**
- Calendar view by Due Date
- Board view by Status
- Filter: This week's content
- Filter: By platform

---

### 6. Weekly Dashboard
Your Monday morning command center. Everything you need in one view, updated automatically from your other databases.

**Sections:**
- **This Week's Projects** — Linked view of Project Tracker filtered by current week deadlines
- **Overdue Invoices** — Linked view of Invoice Log filtered to unpaid + past due
- **Active Clients** — Linked view of Client CRM filtered to Active status
- **Time This Week** — Linked view of Time Tracker filtered to current week
- **Upcoming Content** — Linked view of Content Calendar filtered to this week
- **Weekly Goals** — Simple bulleted list block for your 3 priorities this week
- **Quick Notes** — Free-form block for capturing anything during the week
- **Revenue Summary** — Callout block with formulas showing MTD invoiced, YTD invoiced, outstanding

---

## Setup Instructions

### Step 1: Duplicate the Template
1. Open the template link (provided in your purchase confirmation)
2. Click the **Duplicate** button in the top-right corner of the Notion page
3. Choose which workspace to duplicate it into
4. Wait for duplication to complete (usually 10-30 seconds)

### Step 2: Set Up Your Workspace Structure
1. Move the "Freelancer OS" page to your workspace root or a dedicated folder
2. Rename the top-level page to whatever you'd like (e.g., your name + "HQ")
3. Add it to your Notion favorites for quick access

### Step 3: Configure Your Databases
1. **Client CRM first:** Add your existing clients. This unlocks the relations in other databases.
2. **Project Tracker:** Add active and upcoming projects, link to clients
3. **Invoice Log:** Add any outstanding invoices
4. **Time Tracker:** Start logging from today forward
5. **Content Calendar:** Add any planned content

### Step 4: Customize Properties
- Edit the **Source** options in Client CRM to match how you actually get clients
- Adjust the **Industry** options to match your niche
- Update **Hourly Rate** defaults in Time Tracker
- Customize **Content Pillars** in Content Calendar

### Step 5: Set the Weekly Dashboard as Your Homepage
1. Go to **Settings** → **My Notifications & Settings**
2. Find **Startup page**
3. Set it to your Weekly Dashboard page

---

## Pro Tips

**Use templates within databases:** Each database supports page templates. Create a "New Client" template with pre-filled checkboxes for your onboarding steps.

**Link Time Tracker to invoices:** When creating an invoice, use the Time Tracker rollup to quickly calculate hours x rate.

**Weekly review ritual:** Every Friday, spend 15 minutes updating statuses, moving completed projects to "Complete," and setting next week's goals in the Weekly Dashboard.

**Formula for profit margin:** In Project Tracker, add a formula: `(prop("Budget") - prop("Time Logged") * [your rate]) / prop("Budget") * 100`

**Export for tax time:** Filter Invoice Log to a date range → export as CSV → hand to your accountant.

---

## Compatibility

Requires a **Notion Free** account or higher. Some advanced features (synced databases, full history) require Notion Plus or above.

Tested on Notion web app, macOS desktop app, and iOS mobile app.

---

## Support

Questions about setup? Email support@[yourdomain].com or check the FAQ page included in your purchase.

---

*Freelancer OS — Stop juggling, start building.*
