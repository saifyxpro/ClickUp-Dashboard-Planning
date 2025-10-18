# ClickUp Workspace Setup Guide

## 🎯 Purpose
This guide shows you EXACTLY how to set up your ClickUp workspace structure for the dashboard integration.

---

## 📊 Complete Workspace Structure

### Overview
```
Bombshell & SinglePoint Workspace
│
├── 📧 Space 1: EMAIL MANAGEMENT
│   └── List: Important Emails
│
├── 📅 Space 2: CALENDARS
│   ├── List: Combined Calendar View
│   ├── List: BridalLive Appointments
│   └── List: Personal Calendar Events
│
├── ✅ Space 3: TASK MANAGEMENT
│   ├── Folder: Personal Tasks
│   │   ├── List: Eric's To Do's
│   │   ├── List: Amanda's To Do's
│   │   └── List: Housekeeper Tasks (Private)
│   │
│   ├── Folder: Business Tasks
│   │   ├── List: SinglePoint To Do's
│   │   └── List: Bombshell To Do's
│   │
│   └── Folder: Recurring Tasks
│       ├── List: Sunday Tasks
│       ├── List: Monday Tasks
│       ├── List: Tuesday Tasks
│       ├── List: Wednesday Tasks
│       ├── List: Thursday Tasks
│       ├── List: Friday Tasks
│       └── List: Saturday Tasks
│
├── 💰 Space 4: FINANCIAL
│   ├── List: BridalLive Financial
│   ├── List: QuickBooks - Bombshell
│   ├── List: QuickBooks - SinglePoint
│   └── List: Accounts Receivable
│
├── 👥 Space 5: CRM & LEADS
│   ├── List: Unanswered Leads
│   └── List: Stale Leads (24h+)
│
└── 📄 Space 6: INVOICING
    └── List: Work Tracker
```

---

## 🔧 Step-by-Step Setup Instructions

### Step 1: Create the Main Workspace

1. Log into ClickUp
2. Click **"+ New Space"** in the sidebar
3. Create workspace: **"Bombshell & SinglePoint Dashboard"**

---

### Step 2: Create Space 1 - EMAIL MANAGEMENT

#### Create the Space:
1. Click **"+ New Space"**
2. Name: **"EMAIL MANAGEMENT"**
3. Icon: 📧

#### Create List: Important Emails
1. Inside the space, click **"+ New List"**
2. Name: **"Important Emails"**
3. Click the list to open it

#### Configure Custom Fields:
Click **"+ Add Custom Field"** for each:

| Field Name | Type | Options/Description |
|------------|------|---------------------|
| **Email From** | Text | Sender email address |
| **Email Subject** | Text | Email subject line |
| **Email Preview** | Long Text | First 100 characters |
| **Email Link** | URL | Link to open email |
| **Email Source** | Dropdown | Options: Outlook 365, Gmail |
| **Email Account** | Dropdown | Options: eric@singlepointit.com, amanda@singlepointit.com, amanda@bombshellbridal.com, contact@bombshellbridal.com, econnelle@ |
| **Flagged Date** | Date | When email was flagged |
| **Unflagged** | Checkbox | Mark to unflag email |

#### Configure Views:

**View 1: Active Emails (Default)**
- Type: List View
- Filter: Status = Open
- Sort: Flagged Date (newest first)
- Group by: Email Account

**View 2: By Source**
- Type: Board View
- Group by: Email Source
- Sort: Flagged Date

**View 3: All Emails**
- Type: Table View
- Show all fields
- Sort: Flagged Date

#### Set Up Statuses:
1. Click Status dropdown
2. Add these statuses:
   - 🟦 **New** (default)
   - 🟨 **Needs Response**
   - 🟩 **Responded**
   - ⬜ **Unflagged**

---

### Step 3: Create Space 2 - CALENDARS

#### Create the Space:
1. Click **"+ New Space"**
2. Name: **"CALENDARS"**
3. Icon: 📅

#### List 1: Combined Calendar View
1. Create list: **"Combined Calendar View"**

#### Custom Fields:
| Field Name | Type | Options |
|------------|------|---------|
| **Event Title** | Text | |
| **Event Date** | Date | With time |
| **Event End** | Date | With time |
| **Calendar Source** | Dropdown | Options: Eric 365, Amanda 365, econnelle Google, BridalLive |
| **Event Type** | Dropdown | Options: Meeting, Appointment, Personal, Business |
| **Location** | Text | |
| **Attendees** | Text | |
| **Notes** | Long Text | |

#### Configure Views:

**View 1: Today**
- Type: Calendar View
- Date Range: Today only
- Group by: Calendar Source

**View 2: This Week**
- Type: Calendar View
- Date Range: Week
- Sort: Event Date

**View 3: Upcoming 7 Days**
- Type: List View
- Filter: Event Date is in next 7 days
- Sort: Event Date

---

#### List 2: BridalLive Appointments
1. Create list: **"BridalLive Appointments"**

#### Custom Fields (IMPORTANT - Two-Way Sync):
| Field Name | Type | Two-Way? | Options |
|------------|------|----------|---------|
| **Contact Name** | Text | Read-only | From BridalLive |
| **Appointment Type** | Dropdown | ✅ YES | Options: Fitting, Consultation, Pickup, Alteration |
| **Wedding Date** | Date | Read-only | From BridalLive |
| **Appointment Time** | Date | ✅ YES | With time |
| **Assigned Fitting Room** | Dropdown | ✅ YES | Options: Room 1, Room 2, Room 3, Room 4 |
| **Assigned Associate** | Dropdown | ✅ YES | Options: Amanda, [Other Associates] |
| **Notes** | Long Text | ✅ YES | Syncs both ways |
| **Phone** | Phone | Read-only | From BridalLive |
| **Email** | Email | Read-only | From BridalLive |

#### Configure Views:

**View 1: Next 7 Days (Default)**
- Type: Calendar View
- Filter: Appointment Time is in next 7 days
- Group by: Assigned Associate

**View 2: Today's Appointments**
- Type: Board View
- Filter: Appointment Time = Today
- Group by: Assigned Fitting Room

**View 3: This Week by Associate**
- Type: Table View
- Filter: Appointment Time is this week
- Group by: Assigned Associate
- Sort: Appointment Time

---

### Step 4: Create Space 3 - TASK MANAGEMENT

#### Create the Space:
1. Click **"+ New Space"**
2. Name: **"TASK MANAGEMENT"**
3. Icon: ✅

#### Create Folder: Personal Tasks
1. Click **"+ New Folder"**
2. Name: **"Personal Tasks"**

#### List 1: Eric's To Do's
1. Inside folder, create list: **"Eric's To Do's"**

#### Custom Fields:
| Field Name | Type | Options |
|------------|------|---------|
| **Source** | Dropdown | Options: ClickUp, MS To Do, Manual |
| **Priority** | Dropdown | Options: High, Medium, Low |
| **Due Date** | Date | |
| **Has Subtasks** | Checkbox | |
| **Recurring** | Dropdown | Options: No, Daily, Weekly, Custom |
| **MS To Do ID** | Text | For sync tracking |

#### Statuses:
- 📝 **To Do** (default)
- 🏃 **In Progress**
- ⏸️ **On Hold**
- ✅ **Complete**

#### Enable Subtasks/Checklists:
1. Settings → ClickApps
2. Enable: **Checklists**
3. Enable: **Subtasks**

---

#### List 2: Amanda's To Do's
1. Create list: **"Amanda's To Do's"**
2. Copy all settings from Eric's list
3. Change default assignee to Amanda

---

#### List 3: Housekeeper Tasks (Private)
1. Create list: **"Housekeeper Tasks"**
2. **IMPORTANT - Make Private:**
   - Click list settings (⚙️)
   - Click **"Sharing & Permissions"**
   - Change to **Private**
   - Add only housekeeper as member
   - Remove everyone else

#### Custom Fields:
Same as above, plus:
| Field Name | Type | Notes |
|------------|------|-------|
| **Instructions** | Long Text | Detailed task instructions |
| **Supplies Needed** | Text | List of required items |

---

#### Create Folder: Business Tasks

#### List 1: SinglePoint To Do's
1. Create list: **"SinglePoint To Do's"**

#### Custom Fields:
| Field Name | Type | Two-Way? | Options |
|------------|------|----------|---------|
| **Source** | Dropdown | | Options: ClickUp, MS To Do, SharePoint, Manual |
| **Project** | Dropdown | | Options: [Your Projects] |
| **Client** | Text | | |
| **Priority** | Dropdown | | Options: Urgent, High, Medium, Low |
| **Due Date** | Date | | |
| **Completion Status** | Dropdown | ✅ YES | Syncs with MS To Do |
| **SharePoint ID** | Text | | For sync tracking |
| **Notes** | Long Text | ✅ YES | Syncs both ways |
| **Assigned To** | User | ✅ YES | Syncs with MS To Do |

---

#### List 2: Bombshell To Do's
1. Create list: **"Bombshell To Do's"**
2. Copy settings from SinglePoint list

---

#### Create Folder: Recurring Tasks

For each day, create a list:

#### List 1: Sunday Tasks
1. Create list: **"Sunday Tasks"**
2. Description: "Tasks that repeat every Sunday"

#### Custom Fields:
| Field Name | Type | Options |
|------------|------|---------|
| **Template Task** | Checkbox | Mark if this is template |
| **Auto-Create** | Checkbox | Should auto-create? |
| **Time** | Time | What time to create |
| **Instructions** | Long Text | Task details |

Repeat for:
- Monday Tasks
- Tuesday Tasks
- Wednesday Tasks
- Thursday Tasks
- Friday Tasks
- Saturday Tasks

---

### Step 5: Create Space 4 - FINANCIAL

#### Create the Space:
1. Click **"+ New Space"**
2. Name: **"FINANCIAL"**
3. Icon: 💰

#### List 1: BridalLive Financial
1. Create list: **"BridalLive Financial"**

#### Custom Fields:
| Field Name | Type | Options |
|------------|------|---------|
| **Date** | Date | Payment date |
| **Payment Amount** | Currency | USD |
| **Payment Method** | Dropdown | Options: Cash, Credit Card, Check, Other |
| **Transaction Type** | Dropdown | Options: Sale, Refund, Deposit |
| **Customer Name** | Text | |
| **Invoice Number** | Text | |
| **Notes** | Long Text | |
| **Last Refresh** | Date | When data was last updated |

#### Configure Views:

**View 1: Daily Payment Journal (Default)**
- Type: List View
- Sort: Date (newest first)
- Show: Today's payments

**View 2: This Week**
- Type: Table View
- Filter: Date is this week
- Show total amount

**View 3: Summary Widget**
- Type: Card View
- Show: Total payments today

**Add Refresh Button:**
1. Add custom button: **"Refresh Data"**
2. This will trigger manual refresh

---

#### List 2: QuickBooks - Bombshell
1. Create list: **"QuickBooks - Bombshell Accounts"**

#### Custom Fields:
| Field Name | Type | Options |
|------------|------|---------|
| **Account Name** | Text | |
| **Account Type** | Dropdown | Options: Checking, Savings, Credit Card, Asset, Liability |
| **Current Balance** | Currency | USD |
| **Last Updated** | Date | Auto-updated |
| **QB Account ID** | Text | For tracking |

---

#### List 3: QuickBooks - SinglePoint
1. Create list: **"QuickBooks - SinglePoint Accounts"**
2. Copy settings from Bombshell list

---

#### List 4: Accounts Receivable
1. Create list: **"Accounts Receivable"**

#### Custom Fields:
| Field Name | Type | Options |
|------------|------|---------|
| **Company** | Dropdown | Options: Bombshell, SinglePoint |
| **Invoice Number** | Text | |
| **Customer Name** | Text | |
| **Invoice Date** | Date | |
| **Due Date** | Date | |
| **Amount** | Currency | USD |
| **Status** | Dropdown | Options: Current, Overdue 1-30, Overdue 31-60, Overdue 60+ |
| **Notes** | Long Text | |

#### Configure Views:

**View 1: Overdue Invoices**
- Type: List View
- Filter: Status contains "Overdue"
- Sort: Due Date (oldest first)

---

### Step 6: Create Space 5 - CRM & LEADS

#### Create the Space:
1. Click **"+ New Space"**
2. Name: **"CRM & LEADS"**
3. Icon: 👥

#### List 1: Unanswered Leads
1. Create list: **"Unanswered Leads"**

#### Custom Fields:
| Field Name | Type | Options |
|------------|------|---------|
| **Lead Name** | Text | |
| **Phone** | Phone | |
| **Email** | Email | |
| **Lead Source** | Dropdown | Options: Website, Phone, Referral, Social Media, Other |
| **Date Received** | Date | |
| **Days Waiting** | Number | Auto-calculated |
| **Priority** | Dropdown | Options: Hot, Warm, Cold |
| **GHL Link** | URL | Link to Go High Level |
| **GHL Lead ID** | Text | For tracking |

#### Statuses:
- 🔴 **New - Urgent** (default)
- 🟠 **Needs Contact**
- 🟡 **Attempted Contact**
- 🟢 **Contacted**

---

#### List 2: Stale Leads (24h+)
1. Create list: **"Stale Leads (24h+ No Contact)"**
2. Copy settings from Unanswered Leads
3. Add field:

| Field Name | Type | Options |
|------------|------|---------|
| **Last Contact Date** | Date | |
| **Hours Since Contact** | Number | Auto-calculated |

---

### Step 7: Create Space 6 - INVOICING

#### Create the Space:
1. Click **"+ New Space"**
2. Name: **"INVOICING"**
3. Icon: 📄

#### List: Work Tracker
1. Create list: **"Work Tracker"**

#### Custom Fields:
| Field Name | Type | Two-Way? | Options |
|------------|------|----------|---------|
| **Project Name** | Text | | |
| **Client** | Text | | |
| **Description** | Long Text | ✅ YES | |
| **Status** | Dropdown | | Options: Not Started, In Progress, Completed, Invoiced |
| **Assigned To** | User | ✅ YES | |
| **Hours Tracked** | Number | | |
| **Hourly Rate** | Currency | | |
| **Total Amount** | Formula | | Hours * Rate |
| **Completion Status** | Checkbox | ✅ YES | Syncs to SharePoint |
| **QB Invoice Number** | Text | ✅ YES | Syncs to QuickBooks |
| **Date Completed** | Date | | |
| **Date Invoiced** | Date | | |
| **Notes** | Long Text | ✅ YES | |

#### Configure Views:

**View 1: Need Invoicing**
- Type: Board View
- Filter: Status = Completed AND QB Invoice Number is empty
- Sort: Date Completed

---

## 🔑 Getting ClickUp API Access

### Step 1: Get Your API Token

1. Click your profile picture (bottom left)
2. Click **"Settings"**
3. Click **"Apps"** in left sidebar
4. Scroll to **"API Token"**
5. Click **"Generate"** or **"Regenerate"**
6. **Copy the token** - you'll need this!
7. Save it in your `.env` file:
   ```
   CLICKUP_API_KEY=pk_your_token_here
   ```

### Step 2: Get Space/List IDs

You'll need these IDs for the code:

1. **Get Space ID:**
   - Open any list in a space
   - Look at URL: `https://app.clickup.com/XXXXX/v/li/YYYYY`
   - `XXXXX` = Team ID
   - Use API to get space IDs from team

2. **Get List ID:**
   - Open any list
   - Look at URL: `https://app.clickup.com/XXXXX/v/li/YYYYY`
   - `YYYYY` = List ID

3. **Easy Way - Use API:**
   ```javascript
   // Get all spaces
   GET https://api.clickup.com/api/v2/team/TEAM_ID/space
   
   // Get all lists in a space
   GET https://api.clickup.com/api/v2/space/SPACE_ID/list
   ```

---

## ✅ Setup Checklist

Use this checklist as you set up:

- [ ] Main Workspace created
- [ ] Space 1: EMAIL MANAGEMENT
  - [ ] List: Important Emails
  - [ ] Custom fields configured
  - [ ] Views set up
- [ ] Space 2: CALENDARS
  - [ ] List: Combined Calendar View
  - [ ] List: BridalLive Appointments
  - [ ] Two-way fields configured
- [ ] Space 3: TASK MANAGEMENT
  - [ ] Folder: Personal Tasks
    - [ ] Eric's To Do's
    - [ ] Amanda's To Do's
    - [ ] Housekeeper Tasks (PRIVATE)
  - [ ] Folder: Business Tasks
    - [ ] SinglePoint To Do's
    - [ ] Bombshell To Do's
  - [ ] Folder: Recurring Tasks (7 lists for each day)
- [ ] Space 4: FINANCIAL
  - [ ] BridalLive Financial
  - [ ] QuickBooks - Bombshell
  - [ ] QuickBooks - SinglePoint
  - [ ] Accounts Receivable
- [ ] Space 5: CRM & LEADS
  - [ ] Unanswered Leads
  - [ ] Stale Leads
- [ ] Space 6: INVOICING
  - [ ] Work Tracker
- [ ] API Token obtained
- [ ] All List IDs collected

---

## 📝 Notes

- **Two-Way Fields:** These fields sync changes back to source platform
- **Read-Only Fields:** Data comes from source but can't be changed in ClickUp
- **Private Lists:** Only visible to assigned members
- **Custom Fields:** Add more as needed for your workflow

---

## Next Steps

1. ✅ Complete this setup
2. Collect all List IDs
3. Save API token in `.env` file
4. Move to API integration guides
5. Start coding!

This structure is your foundation - everything builds on this! 🏗️
