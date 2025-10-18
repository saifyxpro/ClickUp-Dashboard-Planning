# Quick Reference Guide

## 🚀 Essential Commands

### Project Setup
```powershell
# Navigate to project
cd C:\Users\SaifyXPRO\Desktop\CLIKUPDASH

# Install dependencies
npm install

# Copy environment file
Copy-Item .env.example .env

# Edit environment file
notepad .env
```

### Running the App
```powershell
# Start application
npm start

# Start with auto-restart (development)
npm run dev

# Stop application
Ctrl + C
```

### Testing
```powershell
# Test specific file
node filename.js

# Test ClickUp connection
node test-connection.js

# Get ClickUp IDs
node get-ids.js
```

### Viewing Logs
```powershell
# View logs in real-time
Get-Content logs\app.log -Wait -Tail 50

# View last 100 lines
Get-Content logs\app.log -Tail 100
```

---

## 📊 ClickUp API Quick Reference

### Base URL
```
https://api.clickup.com/api/v2
```

### Authentication Header
```javascript
headers: {
  'Authorization': 'YOUR_API_KEY',
  'Content-Type': 'application/json'
}
```

### Common Endpoints
```javascript
// Get teams
GET /team

// Get spaces
GET /team/{team_id}/space

// Get lists
GET /space/{space_id}/list

// Get tasks
GET /list/{list_id}/task

// Create task
POST /list/{list_id}/task

// Update task
PUT /task/{task_id}

// Delete task
DELETE /task/{task_id}
```

### Create Task Example
```javascript
const clickup = require('./src/integrations/clickup/clickup-client');

await clickup.createTask('list_id', {
  name: 'Task name',
  description: 'Task description',
  status: 'to do',
  priority: 2, // 1=Urgent, 2=High, 3=Normal, 4=Low
  due_date: Date.now(), // milliseconds
  assignees: [123456] // user IDs
});
```

---

## 🔑 Environment Variables

### Required Variables
```env
# ClickUp
CLICKUP_API_KEY=pk_your_key
CLICKUP_TEAM_ID=your_team_id

# Microsoft 365
MICROSOFT_CLIENT_ID=your_client_id
MICROSOFT_CLIENT_SECRET=your_secret
MICROSOFT_TENANT_ID=your_tenant_id

# Google
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_secret

# QuickBooks
QUICKBOOKS_CLIENT_ID=your_client_id
QUICKBOOKS_CLIENT_SECRET=your_secret

# BridalLive
BRIDALLIVE_API_KEY=your_key

# Go High Level
GHL_API_KEY=your_key
```

### Sync Intervals (minutes)
```env
SYNC_INTERVAL_EMAIL=5
SYNC_INTERVAL_CALENDAR=5
SYNC_INTERVAL_TASKS=5
SYNC_INTERVAL_FINANCIAL=15
SYNC_INTERVAL_CRM=30
```

---

## 📁 Important File Locations

### Configuration
```
.env                    ← Your API keys (DON'T COMMIT!)
.env.example            ← Template
package.json            ← Dependencies
```

### Documentation
```
START-HERE.md           ← Start here!
README.md               ← Project overview
GETTING-STARTED.md      ← Beginner guide
HOW-TO-RUN.md          ← How to run
```

### Code
```
index.js                           ← Main entry point
src/integrations/clickup/          ← ClickUp integration
src/sync/                          ← Sync modules
src/automation/                    ← Automation
src/utils/                         ← Utilities
```

### Logs
```
logs/app.log            ← Application logs
```

---

## 🐛 Common Errors & Fixes

### "Cannot find module"
```powershell
npm install
```

### "CLICKUP_API_KEY is not defined"
1. Check `.env` file exists
2. Restart application

### "401 Unauthorized"
- Check API key is correct
- Check API key has permissions

### "429 Too Many Requests"
- Rate limit exceeded
- Add delays between requests
- Reduce sync frequency

### "ENOENT: no such file or directory"
- File doesn't exist
- Check file path
- Use absolute paths

---

## 📚 Documentation Quick Links

| Topic | File |
|-------|------|
| **Getting Started** | docs/guides/GETTING-STARTED.md |
| **How to Run** | docs/guides/HOW-TO-RUN.md |
| **ClickUp Setup** | CLICKUP-WORKSPACE-SETUP.md |
| **API Documentation** | API-DOCUMENTATION.md |
| **Implementation Plan** | IMPLEMENTATION-TIMELINE.md |
| **System Overview** | SYSTEM-OVERVIEW.md |
| **Flowcharts** | docs/flowcharts/MAIN-FLOW.md |

---

## 🔄 Sync Module Functions

### Email Sync
```javascript
const emailSync = require('./src/sync/email-sync');

// Sync all emails
await emailSync.syncAll();
```

### Calendar Sync
```javascript
const calendarSync = require('./src/sync/calendar-sync');

// Sync all calendars
await calendarSync.syncAll();
```

### Task Sync
```javascript
const taskSync = require('./src/sync/task-sync');

// Sync all tasks
await taskSync.syncAll();
```

### Financial Sync
```javascript
const financialSync = require('./src/sync/financial-sync');

// Sync financial data
await financialSync.syncAll();
```

---

## ⏰ Cron Schedule Format

```
* * * * *
│ │ │ │ │
│ │ │ │ └─ Day of week (0-7, Sunday = 0 or 7)
│ │ │ └─── Month (1-12)
│ │ └───── Day of month (1-31)
│ └─────── Hour (0-23)
└───────── Minute (0-59)
```

### Examples
```javascript
'*/5 * * * *'    // Every 5 minutes
'0 * * * *'      // Every hour
'0 0 * * *'      // Every day at midnight
'0 9 * * 1'      // Every Monday at 9 AM
'*/15 9-17 * * 1-5'  // Every 15 min, 9-5, Mon-Fri
```

---

## 🎯 Testing Checklist

### Before Running in Production
- [ ] All API keys obtained
- [ ] ClickUp workspace set up
- [ ] All List IDs in .env
- [ ] Connection test successful
- [ ] Each sync module tested
- [ ] Logs working
- [ ] Error handling tested
- [ ] Client approved

---

## 📊 Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Success |
| 201 | Created - Resource created |
| 400 | Bad Request - Invalid data |
| 401 | Unauthorized - Bad API key |
| 403 | Forbidden - No permission |
| 404 | Not Found - Resource doesn't exist |
| 429 | Too Many Requests - Rate limited |
| 500 | Internal Server Error - API problem |

---

## 💡 Best Practices

### Code
- ✅ Use async/await for API calls
- ✅ Add try/catch for error handling
- ✅ Log all important actions
- ✅ Comment your code
- ✅ Test frequently

### Security
- ✅ Never commit .env
- ✅ Use environment variables
- ✅ Different keys for test/prod
- ✅ Rotate keys regularly

### Development
- ✅ Start with one integration
- ✅ Test before moving on
- ✅ Save work frequently (git)
- ✅ Check logs regularly
- ✅ Document changes

---

## 🔍 Debugging Tips

### Check These First
1. Is app running?
2. Are API keys correct?
3. Are List IDs correct?
4. Check logs for errors
5. Test API with Postman

### Add Debug Logging
```javascript
logger.debug('Variable value:', myVariable);
logger.debug('API response:', response.data);
```

### Test Individual Functions
```javascript
// test.js
require('dotenv').config();
const clickup = require('./src/integrations/clickup/clickup-client');

async function test() {
  const teams = await clickup.getTeams();
  console.log(teams);
}

test();
```

---

## 📞 Getting Help

### 1. Check Documentation
- Read relevant guide
- Check flowcharts
- Review code comments

### 2. Check Logs
```powershell
Get-Content logs\app.log -Tail 100
```

### 3. Google Error
- Copy exact error message
- Search: "[error] node.js"

### 4. Test Simpler Version
- Simplify code
- Test one thing at a time

### 5. Ask for Help
Include:
- What you're trying to do
- Full error message
- Code snippet
- What you've tried

---

## ⚡ Performance Tips

### Reduce API Calls
```javascript
// BAD: Multiple individual calls
for (const id of ids) {
  await api.get(id);
}

// GOOD: Batch request
await api.batchGet(ids);
```

### Add Delays
```javascript
// Wait between requests
await new Promise(resolve => setTimeout(resolve, 100));
```

### Cache Data
```javascript
// Store frequently accessed data
const cache = {};
if (!cache[id]) {
  cache[id] = await api.get(id);
}
return cache[id];
```

---

## 🎓 Learning Path

### Week 1
- [ ] Learn JavaScript basics
- [ ] Understand APIs
- [ ] Set up environment
- [ ] Test ClickUp API

### Week 2
- [ ] Build email integration
- [ ] Build calendar integration
- [ ] Test everything

### Week 3
- [ ] Add financial data
- [ ] Add automation
- [ ] Deploy to production

---

## 📝 Daily Workflow

### Morning
1. Check logs from overnight
2. Review what you'll build today
3. Read relevant documentation

### Afternoon
1. Write code
2. Test immediately
3. Fix any errors

### Evening
1. Commit your work
2. Document what you did
3. Plan tomorrow

---

**Keep this file handy - you'll use it often!** 📌
