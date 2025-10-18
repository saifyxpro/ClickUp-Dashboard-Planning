# System Flowcharts

This document contains all the flowcharts for understanding the ClickUp Dashboard Integration System.

---

## 1. Main System Flow

```mermaid
flowchart TD
    Start([Start Application]) --> Init[Initialize Configuration]
    Init --> Auth[Authenticate All APIs]
    Auth --> AuthCheck{All APIs<br/>Connected?}
    
    AuthCheck -->|No| Error[Log Error & Retry]
    Error --> Auth
    
    AuthCheck -->|Yes| StartScheduler[Start Sync Scheduler]
    
    StartScheduler --> EmailSync[Email Sync Job<br/>Every 5 min]
    StartScheduler --> CalendarSync[Calendar Sync Job<br/>Every 5 min]
    StartScheduler --> TaskSync[Task Sync Job<br/>Every 5 min]
    StartScheduler --> FinancialSync[Financial Sync Job<br/>Every 15 min]
    StartScheduler --> CRMSync[CRM Sync Job<br/>Every 30 min]
    StartScheduler --> NightlyTasks[Nightly Tasks Job<br/>12:00 AM]
    
    EmailSync --> Monitor[Monitor & Log]
    CalendarSync --> Monitor
    TaskSync --> Monitor
    FinancialSync --> Monitor
    CRMSync --> Monitor
    NightlyTasks --> Monitor
    
    Monitor --> Running{System<br/>Running?}
    Running -->|Yes| Monitor
    Running -->|No| Stop([Stop Application])
    
    style Start fill:#90EE90
    style Stop fill:#FFB6C1
    style Monitor fill:#87CEEB
    style Error fill:#FFD700
```

---

## 2. Email Integration Flow

```mermaid
flowchart TD
    Start([Email Sync Triggered]) --> CheckOutlook[Fetch Flagged Emails<br/>from Outlook 365]
    Start --> CheckGmail[Fetch Flagged Emails<br/>from Gmail]
    
    CheckOutlook --> Outlook1["eric at singlepointit.com"]
    CheckOutlook --> Outlook2["amanda at singlepointit.com"]
    CheckOutlook --> Outlook3["amanda at bombshellbridal.com"]
    CheckOutlook --> Outlook4["contact at bombshellbridal.com"]
    
    CheckGmail --> Gmail1["econnelle at gmail"]
    
    Outlook1 --> ProcessEmails[Process All Emails]
    Outlook2 --> ProcessEmails
    Outlook3 --> ProcessEmails
    Outlook4 --> ProcessEmails
    Gmail1 --> ProcessEmails
    
    ProcessEmails --> CheckExists{Email Task<br/>Already Exists<br/>in ClickUp?}
    
    CheckExists -->|No| CreateTask[Create New Task in ClickUp]
    CheckExists -->|Yes| UpdateTask[Update Existing Task]
    
    CreateTask --> AddDetails[Add Email Details:<br/>- Subject<br/>- Sender<br/>- Preview<br/>- Link to Email]
    UpdateTask --> AddDetails
    
    AddDetails --> CheckUnflag{Task Marked<br/>Complete in<br/>ClickUp?}
    
    CheckUnflag -->|Yes| UnflagEmail[Unflag Email in Source<br/>Outlook/Gmail]
    CheckUnflag -->|No| KeepFlagged[Keep Email Flagged]
    
    UnflagEmail --> LogSync[Log Sync Results]
    KeepFlagged --> LogSync
    
    LogSync --> End([Sync Complete])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style CreateTask fill:#87CEEB
    style UnflagEmail fill:#FFD700
```

---

## 3. Calendar Integration Flow

```mermaid
flowchart TD
    Start([Calendar Sync Triggered]) --> FetchAll[Fetch Events from All Calendars]
    
    FetchAll --> MS365Cal[Microsoft 365 Calendars]
    FetchAll --> GoogleCal[Google Calendar]
    FetchAll --> BridalCal[BridalLive Calendar]
    
    MS365Cal --> MS1["eric at singlepointit.com"]
    MS365Cal --> MS2["amanda at singlepointit.com"]
    
    GoogleCal --> G1["econnelle at gmail"]
    
    BridalCal --> FilterBridal[Filter Next 7 Days]
    FilterBridal --> BridalData[Get Appointment Details:<br/>Contact Name, Appointment Type<br/>Wedding Date, Time, Fitting Room<br/>Assigned Associate, Notes]
    
    MS1 --> Merge[Merge All Calendar Events]
    MS2 --> Merge
    G1 --> Merge
    BridalData --> Merge
    
    Merge --> CheckClickUp{Event Exists<br/>in ClickUp?}
    
    CheckClickUp -->|No| CreateEvent[Create New Event]
    CheckClickUp -->|Yes| CheckChanges{Changes<br/>Detected?}
    
    CheckChanges -->|Yes| UpdateEvent[Update Event in ClickUp]
    CheckChanges -->|No| Skip[Skip - No Changes]
    
    CreateEvent --> TwoWayCheck[Check for ClickUp Changes]
    UpdateEvent --> TwoWayCheck
    Skip --> TwoWayCheck
    
    TwoWayCheck --> ClickUpChanged{Changes Made<br/>in ClickUp?}
    
    ClickUpChanged -->|Yes| SyncBack[Sync Changes Back to Source:<br/>- BridalLive<br/>- MS 365<br/>- Google]
    ClickUpChanged -->|No| NoSync[No Sync Needed]
    
    SyncBack --> UpdateBridal{BridalLive<br/>Appointment?}
    UpdateBridal -->|Yes| UpdateFields[Update Two-Way Fields:<br/>Appointment Type, Time<br/>Fitting Room, Associate, Notes]
    UpdateBridal -->|No| UpdateOther[Update Other Calendars]
    
    UpdateFields --> LogResults[Log Sync Results]
    UpdateOther --> LogResults
    NoSync --> LogResults
    
    LogResults --> End([Sync Complete])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style UpdateFields fill:#FFD700
    style TwoWayCheck fill:#87CEEB
```

---

## 4. Task Management Flow

```mermaid
flowchart TD
    Start([Task Sync Triggered]) --> FetchTasks[Fetch Tasks from All Sources]
    
    FetchTasks --> MSToDo[Microsoft To Do]
    FetchTasks --> GoogleTasks[Google Tasks]
    FetchTasks --> ClickUpTasks[ClickUp Tasks]
    
    MSToDo --> MSLists[Get All Lists:<br/>- Eric@singlepoint<br/>- Amanda@singlepoint<br/>- Bombshell Shared]
    
    GoogleTasks --> GLists[Get Tasks:<br/>- econnelle@<br/>- Housekeeper Tasks]
    
    MSLists --> ProcessTasks[Process All Tasks]
    GLists --> ProcessTasks
    
    ProcessTasks --> CheckSource{Task Source?}
    
    CheckSource -->|MS To Do| SyncToClickUp1[Sync to ClickUp]
    CheckSource -->|Google Tasks| SyncToClickUp2[Sync to ClickUp]
    CheckSource -->|ClickUp| SyncFromClickUp[Sync from ClickUp]
    
    SyncToClickUp1 --> CreateOrUpdate1{Task Exists<br/>in ClickUp?}
    SyncToClickUp2 --> CreateOrUpdate2{Task Exists<br/>in ClickUp?}
    
    CreateOrUpdate1 -->|No| CreateNew1[Create New Task]
    CreateOrUpdate1 -->|Yes| UpdateExisting1[Update Task]
    
    CreateOrUpdate2 -->|No| CreateNew2[Create New Task]
    CreateOrUpdate2 -->|Yes| UpdateExisting2[Update Task]
    
    CreateNew1 --> SyncDetails[Sync Task Details:<br/>- Title<br/>- Description/Notes<br/>- Due Date<br/>- Status<br/>- Assignment<br/>- Subtasks/Checklist]
    CreateNew2 --> SyncDetails
    UpdateExisting1 --> SyncDetails
    UpdateExisting2 --> SyncDetails
    
    SyncFromClickUp --> CheckChanges{Changes in<br/>ClickUp?}
    
    CheckChanges -->|Yes| PushToSource[Push Changes to Source:<br/>- MS To Do<br/>- Google Tasks]
    CheckChanges -->|No| NoChanges[No Sync Needed]
    
    PushToSource --> UpdateSource[Update Source Platform:<br/>- Completion Status<br/>- Notes<br/>- Assignment]
    
    SyncDetails --> CheckRecurring[Check Daily Recurring Tasks]
    UpdateSource --> CheckRecurring
    NoChanges --> CheckRecurring
    
    CheckRecurring --> DayOfWeek{What Day<br/>is Today?}
    
    DayOfWeek -->|Sunday| CreateSunday[Create Sunday Tasks]
    DayOfWeek -->|Monday| CreateMonday[Create Monday Tasks]
    DayOfWeek -->|Tuesday| CreateTuesday[Create Tuesday Tasks]
    DayOfWeek -->|Wednesday| CreateWednesday[Create Wednesday Tasks]
    DayOfWeek -->|Thursday| CreateThursday[Create Thursday Tasks]
    DayOfWeek -->|Friday| CreateFriday[Create Friday Tasks]
    DayOfWeek -->|Saturday| CreateSaturday[Create Saturday Tasks]
    
    CreateSunday --> LogResults[Log Sync Results]
    CreateMonday --> LogResults
    CreateTuesday --> LogResults
    CreateWednesday --> LogResults
    CreateThursday --> LogResults
    CreateFriday --> LogResults
    CreateSaturday --> LogResults
    
    LogResults --> End([Sync Complete])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style SyncDetails fill:#87CEEB
    style UpdateSource fill:#FFD700
```

---

## 5. Financial Data Flow

```mermaid
flowchart TD
    Start([Financial Sync Triggered]) --> CheckManual{Manual Refresh<br/>Requested?}
    
    CheckManual -->|Yes| ForceRefresh[Force Immediate Refresh]
    CheckManual -->|No| ScheduledRefresh[Scheduled Refresh]
    
    ForceRefresh --> FetchBridal[Fetch BridalLive Data]
    ScheduledRefresh --> FetchBridal
    
    FetchBridal --> BridalPayment[Get Daily Payment Journal:<br/>- Date<br/>- Payment Amount<br/>- Payment Method<br/>- Transaction Details<br/>- Customer Info]
    
    BridalPayment --> FetchQuickBooks[Fetch QuickBooks Data]
    
    FetchQuickBooks --> QBBombshell[Get Bombshell Accounts:<br/>- Account Names<br/>- Current Balances<br/>- Account Types]
    
    FetchQuickBooks --> QBSinglePoint[Get SinglePoint Accounts:<br/>- Account Names<br/>- Current Balances<br/>- Account Types]
    
    FetchQuickBooks --> QBAR[Get Accounts Receivable:<br/>- Outstanding Invoices<br/>- Invoice Numbers<br/>- Due Dates<br/>- Customer Names<br/>- Amounts]
    
    QBBombshell --> ProcessFinancial[Process Financial Data]
    QBSinglePoint --> ProcessFinancial
    QBAR --> ProcessFinancial
    BridalPayment --> ProcessFinancial
    
    ProcessFinancial --> FormatData[Format for ClickUp Display]
    
    FormatData --> CreateLists[Update ClickUp Lists]
    
    CreateLists --> BridalList[Update BridalLive<br/>Financial List]
    CreateLists --> QBList[Update QuickBooks List:<br/>- Bombshell Section<br/>- SinglePoint Section<br/>- AR Section]
    
    BridalList --> CreateWidgets[Create/Update Dashboard Widgets]
    QBList --> CreateWidgets
    
    CreateWidgets --> Widget1[Total Balances Widget]
    CreateWidgets --> Widget2[Daily Payments Widget]
    CreateWidgets --> Widget3[Outstanding AR Widget]
    
    Widget1 --> CacheData[Cache Data for Quick Access]
    Widget2 --> CacheData
    Widget3 --> CacheData
    
    CacheData --> SetRefreshTime[Set Next Refresh Time:<br/>15 minutes]
    
    SetRefreshTime --> LogResults[Log Sync Results:<br/>- Data Retrieved<br/>- Last Update Time<br/>- Any Errors]
    
    LogResults --> End([Sync Complete])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style ForceRefresh fill:#FFD700
    style CreateWidgets fill:#87CEEB
```

---

## 6. CRM & Lead Management Flow

```mermaid
flowchart TD
    Start([CRM Sync Triggered]) --> FetchLeads[Fetch Leads from<br/>Go High Level]
    
    FetchLeads --> GetUnanswered[Get Unanswered Leads:<br/>- Lead Name<br/>- Contact Info<br/>- Lead Source<br/>- Date Created]
    
    FetchLeads --> GetStale[Get Stale Leads:<br/>No Communication<br/>in 24+ Hours]
    
    GetUnanswered --> ProcessLeads[Process All Leads]
    GetStale --> ProcessLeads
    
    ProcessLeads --> CheckExists{Lead Task<br/>Exists in<br/>ClickUp?}
    
    CheckExists -->|No| CreateLeadTask[Create Lead Follow-up Task]
    CheckExists -->|Yes| UpdateLeadTask[Update Existing Task]
    
    CreateLeadTask --> SetPriority{Lead Type?}
    UpdateLeadTask --> SetPriority
    
    SetPriority -->|Unanswered| HighPriority[Set HIGH Priority:<br/>Urgent Tag<br/>Assign to Sales Team]
    SetPriority -->|Stale 24h| MediumPriority[Set MEDIUM Priority:<br/>Follow-up Tag<br/>Assign to Sales Team]
    
    HighPriority --> AddLeadDetails[Add Lead Details:<br/>- Contact Information<br/>- Lead Source<br/>- Communication History<br/>- Link to GHL]
    MediumPriority --> AddLeadDetails
    
    AddLeadDetails --> SetDueDate[Set Due Date:<br/>- Unanswered: Today<br/>- Stale: Tomorrow]
    
    SetDueDate --> CheckResponse{Lead Responded<br/>in GHL?}
    
    CheckResponse -->|Yes| CompleteTask[Mark ClickUp Task Complete]
    CheckResponse -->|No| KeepOpen[Keep Task Open]
    
    CompleteTask --> Notification[Send Notification:<br/>Lead Successfully<br/>Contacted]
    
    KeepOpen --> CheckOverdue{Task<br/>Overdue?}
    
    CheckOverdue -->|Yes| Escalate[Escalate:<br/>Send Alert<br/>Increase Priority]
    CheckOverdue -->|No| Monitor[Continue Monitoring]
    
    Escalate --> LogResults[Log CRM Sync Results]
    Monitor --> LogResults
    Notification --> LogResults
    
    LogResults --> End([Sync Complete])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style HighPriority fill:#FF6B6B
    style MediumPriority fill:#FFD700
    style Escalate fill:#FF0000
```

---

## 7. Work Tracker & Invoicing Flow

```mermaid
flowchart TD
    Start([Invoicing Sync Triggered]) --> FetchWorkTracker[Fetch Work Tracker Data<br/>from SinglePoint]
    
    FetchWorkTracker --> GetWorkItems[Get All Work Items:<br/>- Project Name<br/>- Client<br/>- Description<br/>- Status<br/>- Hours<br/>- Assigned To]
    
    GetWorkItems --> ProcessItems[Process Work Items]
    
    ProcessItems --> CheckClickUp{Work Item<br/>Exists in<br/>ClickUp?}
    
    CheckClickUp -->|No| CreateWorkItem[Create New Work Item Task]
    CheckClickUp -->|Yes| CheckChanges{Changes<br/>Detected?}
    
    CheckChanges -->|Yes| UpdateWorkItem[Update Work Item]
    CheckChanges -->|No| SkipUpdate[Skip - No Changes]
    
    CreateWorkItem --> AddWorkDetails[Add Work Details:<br/>- Project Info<br/>- Client<br/>- Description<br/>- Hours Tracked<br/>- Completion Status<br/>- QB Invoice #]
    UpdateWorkItem --> AddWorkDetails
    
    AddWorkDetails --> TwoWaySync[Check for ClickUp Changes]
    SkipUpdate --> TwoWaySync
    
    TwoWaySync --> ClickUpChanged{Changes Made<br/>in ClickUp?}
    
    ClickUpChanged -->|Yes| SyncFields{Which Fields<br/>Changed?}
    ClickUpChanged -->|No| NoSync[No Sync Needed]
    
    SyncFields -->|Completion| UpdateCompletion[Update Completion<br/>in Work Tracker]
    SyncFields -->|Invoice #| UpdateInvoice[Update QuickBooks<br/>Invoice Number]
    SyncFields -->|Notes| UpdateNotes[Update Notes/Description]
    
    UpdateCompletion --> PushToSource[Push Changes to SinglePoint]
    UpdateInvoice --> PushToSource
    UpdateNotes --> PushToSource
    
    PushToSource --> CheckInvoiceStatus{Work Item<br/>Completed?}
    
    CheckInvoiceStatus -->|Yes| HasInvoice{Has QB<br/>Invoice #?}
    CheckInvoiceStatus -->|No| Monitor[Continue Monitoring]
    
    HasInvoice -->|No| CreateAlert[Create Alert:<br/>Completed but Not Invoiced]
    HasInvoice -->|Yes| VerifyInvoice[Verify Invoice in QuickBooks]
    
    CreateAlert --> NotifyTeam[Notify Team:<br/>Ready for Invoicing]
    
    VerifyInvoice --> InvoiceExists{Invoice<br/>Exists in QB?}
    
    InvoiceExists -->|Yes| LinkInvoice[Link Invoice to Work Item]
    InvoiceExists -->|No| CreateInvoiceTask[Create Task:<br/>Generate Invoice]
    
    LinkInvoice --> MarkComplete[Mark as Fully Complete]
    CreateInvoiceTask --> LogResults[Log Sync Results]
    NotifyTeam --> LogResults
    Monitor --> LogResults
    NoSync --> LogResults
    MarkComplete --> LogResults
    
    LogResults --> End([Sync Complete])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style CreateAlert fill:#FFD700
    style TwoWaySync fill:#87CEEB
    style MarkComplete fill:#90EE90
```

---

## 8. Two-Way Sync Logic

```mermaid
flowchart TD
    Start([Two-Way Sync Triggered]) --> GetSourceData[Get Data from Source Platform]
    Start --> GetClickUpData[Get Data from ClickUp]
    
    GetSourceData --> SourceTimestamp[Check Source Last Modified Time]
    GetClickUpData --> ClickUpTimestamp[Check ClickUp Last Modified Time]
    
    SourceTimestamp --> Compare{Compare<br/>Timestamps}
    ClickUpTimestamp --> Compare
    
    Compare -->|Source Newer| SourceNewer[Source has Latest Changes]
    Compare -->|ClickUp Newer| ClickUpNewer[ClickUp has Latest Changes]
    Compare -->|Same Time| NoChanges[No Changes Needed]
    
    SourceNewer --> UpdateClickUp[Update ClickUp with Source Data]
    ClickUpNewer --> UpdateSource[Update Source with ClickUp Data]
    
    UpdateClickUp --> ValidateFields{All Required<br/>Fields Valid?}
    UpdateSource --> ValidateFields
    
    ValidateFields -->|No| LogError[Log Validation Error]
    ValidateFields -->|Yes| ApplyChanges[Apply Changes]
    
    LogError --> RetryLater[Schedule Retry]
    
    ApplyChanges --> VerifySync{Sync<br/>Successful?}
    
    VerifySync -->|Yes| UpdateTimestamp[Update Last Sync Timestamp]
    VerifySync -->|No| HandleError[Handle Sync Error]
    
    HandleError --> CheckRetries{Retry Count<br/>< 3?}
    
    CheckRetries -->|Yes| RetrySync[Retry Sync]
    CheckRetries -->|No| AlertAdmin[Alert Administrator]
    
    RetrySync --> GetSourceData
    
    UpdateTimestamp --> LogSuccess[Log Successful Sync]
    NoChanges --> LogSuccess
    RetryLater --> LogSuccess
    AlertAdmin --> LogSuccess
    
    LogSuccess --> End([Sync Complete])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style ApplyChanges fill:#87CEEB
    style LogError fill:#FFD700
    style AlertAdmin fill:#FF6B6B
```

---

## 9. Error Handling & Recovery Flow

```mermaid
flowchart TD
    Start([Error Detected]) --> IdentifyError{Error Type?}
    
    IdentifyError -->|API Failure| APIError[API Connection Error]
    IdentifyError -->|Auth Failure| AuthError[Authentication Error]
    IdentifyError -->|Data Error| DataError[Data Validation Error]
    IdentifyError -->|Rate Limit| RateLimit[Rate Limit Exceeded]
    IdentifyError -->|Network| NetworkError[Network Timeout]
    
    APIError --> CheckRetries{Retry<br/>Attempts?}
    NetworkError --> CheckRetries
    
    CheckRetries -->|< 3| WaitAndRetry[Wait with Exponential Backoff:<br/>1st: 5 sec<br/>2nd: 15 sec<br/>3rd: 60 sec]
    CheckRetries -->|≥ 3| LogCritical[Log Critical Error]
    
    WaitAndRetry --> RetryOperation[Retry Failed Operation]
    
    RetryOperation --> Success{Retry<br/>Successful?}
    
    Success -->|Yes| LogRecovery[Log Successful Recovery]
    Success -->|No| CheckRetries
    
    AuthError --> RefreshToken[Attempt Token Refresh]
    
    RefreshToken --> TokenRefreshed{Token<br/>Refreshed?}
    
    TokenRefreshed -->|Yes| RetryOperation
    TokenRefreshed -->|No| ReAuthenticate[Re-authenticate Required]
    
    ReAuthenticate --> AlertUser[Alert User:<br/>Manual Re-auth Needed]
    
    DataError --> ValidateData[Validate Data Format]
    
    ValidateData --> CanFix{Data<br/>Repairable?}
    
    CanFix -->|Yes| FixData[Auto-fix Data]
    CanFix -->|No| SkipRecord[Skip Record & Log]
    
    FixData --> RetryOperation
    
    RateLimit --> WaitForReset[Wait for Rate Limit Reset]
    
    WaitForReset --> CheckTime{Reset Time<br/>< 5 min?}
    
    CheckTime -->|Yes| WaitAndContinue[Wait and Continue]
    CheckTime -->|No| QueueForLater[Queue for Later Processing]
    
    WaitAndContinue --> RetryOperation
    
    LogCritical --> NotifyAdmin[Send Notification:<br/>- Email<br/>- Dashboard Alert]
    AlertUser --> NotifyAdmin
    SkipRecord --> NotifyAdmin
    QueueForLater --> NotifyAdmin
    
    LogRecovery --> UpdateMetrics[Update System Metrics]
    
    UpdateMetrics --> End([Resume Normal Operation])
    NotifyAdmin --> End
    
    style Start fill:#FF6B6B
    style End fill:#90EE90
    style LogRecovery fill:#87CEEB
    style NotifyAdmin fill:#FFD700
```

---

## 10. Daily Automation Flow

```mermaid
flowchart TD
    Start([12:00 AM - Nightly Job]) --> CheckDay[Check Current Day of Week]
    
    CheckDay --> DaySwitch{What Day?}
    
    DaySwitch -->|Sunday| SundayTasks[Load Sunday Task Template]
    DaySwitch -->|Monday| MondayTasks[Load Monday Task Template]
    DaySwitch -->|Tuesday| TuesdayTasks[Load Tuesday Task Template]
    DaySwitch -->|Wednesday| WednesdayTasks[Load Wednesday Task Template]
    DaySwitch -->|Thursday| ThursdayTasks[Load Thursday Task Template]
    DaySwitch -->|Friday| FridayTasks[Load Friday Task Template]
    DaySwitch -->|Saturday| SaturdayTasks[Load Saturday Task Template]
    
    SundayTasks --> CreateTasks[Create Tasks in ClickUp]
    MondayTasks --> CreateTasks
    TuesdayTasks --> CreateTasks
    WednesdayTasks --> CreateTasks
    ThursdayTasks --> CreateTasks
    FridayTasks --> CreateTasks
    SaturdayTasks --> CreateTasks
    
    CreateTasks --> PersonalTasks[Create Personal Tasks:<br/>- Eric's Tasks<br/>- Amanda's Tasks<br/>- Housekeeper's Tasks]
    CreateTasks --> BusinessTasks[Create Business Tasks:<br/>- SinglePoint Tasks<br/>- Bombshell Tasks]
    
    PersonalTasks --> SetDetails[Set Task Details:<br/>- Title<br/>- Description<br/>- Assignee<br/>- Due Date: Today<br/>- Checklist Items]
    BusinessTasks --> SetDetails
    
    SetDetails --> CheckRecurrence{Has<br/>Subtasks?}
    
    CheckRecurrence -->|Yes| AddSubtasks[Add Subtasks/Checklist:<br/>Step-by-step items]
    CheckRecurrence -->|No| SkipSubtasks[No Subtasks]
    
    AddSubtasks --> SetReminders[Set Reminders:<br/>- Morning: 8 AM<br/>- Afternoon: 2 PM]
    SkipSubtasks --> SetReminders
    
    SetReminders --> NotifyAssignees[Send Notifications:<br/>Tasks Created for Today]
    
    NotifyAssignees --> CheckHousekeeper{Housekeeper<br/>Tasks?}
    
    CheckHousekeeper -->|Yes| SecureAccess[Ensure Secure Access:<br/>Only Show<br/>Housekeeper's Tasks]
    CheckHousekeeper -->|No| SkipSecurity[No Special Security]
    
    SecureAccess --> RunCleanup[Run Daily Cleanup:<br/>- Archive Completed Tasks<br/>- Remove Old Tasks<br/>- Clean Cache]
    SkipSecurity --> RunCleanup
    
    RunCleanup --> GenerateReport[Generate Daily Report:<br/>- Tasks Created<br/>- Tasks Completed Yesterday<br/>- Upcoming Calendar<br/>- Financial Summary]
    
    GenerateReport --> SendReport[Send Report to Team]
    
    SendReport --> LogAutomation[Log Automation Results]
    
    LogAutomation --> End([Automation Complete<br/>Resume Normal Operations])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style CreateTasks fill:#87CEEB
    style SecureAccess fill:#FFD700
```

---

## How to Read These Flowcharts

### Symbols:
- **Rounded Rectangle** (Start/End): Starting or ending point
- **Rectangle**: Process or action
- **Diamond**: Decision point (Yes/No question)
- **Parallelogram**: Input/Output operation

### Colors:
- **Green**: Start/Success/Complete
- **Blue**: Main processes
- **Yellow**: Important actions or warnings
- **Red**: Errors or critical paths

### Follow the Arrows:
- Each arrow shows the flow of data or logic
- Follow from top to bottom
- Decision diamonds have multiple paths

---

## Next Steps

1. Study each flowchart to understand how data moves
2. Refer to these when writing code
3. Use these to explain the system to your client
4. Update flowcharts if you change the logic

These flowcharts are your **roadmap** for building the system! 🗺️
