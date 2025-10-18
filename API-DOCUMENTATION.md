# API Documentation & Resources

## 📚 Complete API Documentation Links

This file contains all the API documentation links you'll need for this project.

---

## 1. ClickUp API

### Official Documentation
- **Main Docs**: https://clickup.com/api
- **API Reference**: https://clickup.com/api/clickupreference/operation/GetTasks/
- **Authentication**: https://clickup.com/api/developer-portal/authentication/

### Key Endpoints You'll Use:

#### Authentication
```
Authorization: YOUR_API_TOKEN
```

#### Spaces
- **Get All Spaces**: `GET https://api.clickup.com/api/v2/team/{team_id}/space`

#### Lists
- **Get Lists in Space**: `GET https://api.clickup.com/api/v2/space/{space_id}/list`
- **Get List**: `GET https://api.clickup.com/api/v2/list/{list_id}`

#### Tasks
- **Get Tasks**: `GET https://api.clickup.com/api/v2/list/{list_id}/task`
- **Create Task**: `POST https://api.clickup.com/api/v2/list/{list_id}/task`
- **Update Task**: `PUT https://api.clickup.com/api/v2/task/{task_id}`
- **Delete Task**: `DELETE https://api.clickup.com/api/v2/task/{task_id}`

#### Custom Fields
- **Set Custom Field Value**: `POST https://api.clickup.com/api/v2/task/{task_id}/field/{field_id}`

#### Webhooks
- **Create Webhook**: `POST https://api.clickup.com/api/v2/team/{team_id}/webhook`
- **Get Webhooks**: `GET https://api.clickup.com/api/v2/team/{team_id}/webhook`

### Rate Limits
- **100 requests per minute** per token
- Use batch operations when possible

---

## 2. BridalLive API

### Official Documentation
- **Main Website**: https://www.bridallive.com/
- **Support**: https://support.bridallive.com/

### API Access
⚠️ **Note**: BridalLive API documentation is not publicly available. You need to:

1. **Contact BridalLive Support**
   - Email: support@bridallive.com
   - Request API documentation
   - Ask for:
     - API endpoints for calendar/appointments
     - API endpoints for financial data (Daily Payment Journal)
     - Authentication method (API key, OAuth, etc.)

2. **Alternative Methods** (if API not available):
   - **Export Integration**: Check if BridalLive has CSV/Excel export
   - **Zapier Integration**: Use Zapier as middleware
   - **Database Access**: Ask if direct database queries are possible
   - **Webhook Support**: Check if they send webhooks for new appointments

### Expected Endpoints (Ask Support):
```
# Appointments
GET /api/v1/appointments?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD

# Financial Data
GET /api/v1/financial/daily-journal?date=YYYY-MM-DD

# Update Appointment
PUT /api/v1/appointments/{appointment_id}
```

### Data You Need Access To:
1. **Appointments/Calendar**:
   - Contact Name
   - Appointment Type
   - Wedding Date
   - Appointment Time
   - Assigned Fitting Room
   - Assigned Associate
   - Notes
   - Phone
   - Email

2. **Financial**:
   - Daily Payment Journal
   - Payment amount
   - Payment method
   - Transaction details
   - Customer info

---

## 3. Microsoft 365 API (Outlook, Calendar, To Do)

### Official Documentation
- **Microsoft Graph API**: https://learn.microsoft.com/en-us/graph/overview
- **Quick Start**: https://developer.microsoft.com/en-us/graph/quick-start
- **API Explorer**: https://developer.microsoft.com/en-us/graph/graph-explorer

### Setup
1. **Register App**: https://portal.azure.com/#blade/Microsoft_AAD_RegisteredApps
2. **Get Credentials**: Client ID and Client Secret
3. **Set Permissions**: Mail.Read, Calendar.ReadWrite, Tasks.ReadWrite

### Key Endpoints:

#### Authentication (OAuth 2.0)
```
# Authorization URL
https://login.microsoftonline.com/common/oauth2/v2.0/authorize

# Token URL
https://login.microsoftonline.com/common/oauth2/v2.0/token
```

#### Outlook Mail
- **Get Flagged Emails**: `GET https://graph.microsoft.com/v1.0/me/messages?$filter=flag/flagStatus eq 'flagged'`
- **Update Flag**: `PATCH https://graph.microsoft.com/v1.0/me/messages/{message_id}`
- **Get Message**: `GET https://graph.microsoft.com/v1.0/me/messages/{message_id}`

#### Calendar
- **Get Events**: `GET https://graph.microsoft.com/v1.0/me/events`
- **Create Event**: `POST https://graph.microsoft.com/v1.0/me/events`
- **Update Event**: `PATCH https://graph.microsoft.com/v1.0/me/events/{event_id}`
- **Delete Event**: `DELETE https://graph.microsoft.com/v1.0/me/events/{event_id}`

#### Microsoft To Do
- **Get Task Lists**: `GET https://graph.microsoft.com/v1.0/me/todo/lists`
- **Get Tasks**: `GET https://graph.microsoft.com/v1.0/me/todo/lists/{list_id}/tasks`
- **Create Task**: `POST https://graph.microsoft.com/v1.0/me/todo/lists/{list_id}/tasks`
- **Update Task**: `PATCH https://graph.microsoft.com/v1.0/me/todo/lists/{list_id}/tasks/{task_id}`

#### SharePoint (for shared channel)
- **Get Sites**: `GET https://graph.microsoft.com/v1.0/sites`
- **Get Lists**: `GET https://graph.microsoft.com/v1.0/sites/{site_id}/lists`
- **Get Items**: `GET https://graph.microsoft.com/v1.0/sites/{site_id}/lists/{list_id}/items`

### Webhooks
- **Subscriptions**: `POST https://graph.microsoft.com/v1.0/subscriptions`
- Documentation: https://learn.microsoft.com/en-us/graph/webhooks

### Rate Limits
- **2000 requests per user per tenant per minute**
- Use $batch for multiple operations

---

## 4. Google APIs (Gmail, Calendar, Tasks)

### Official Documentation
- **Google Cloud Console**: https://console.cloud.google.com/
- **API Library**: https://console.cloud.google.com/apis/library
- **Gmail API**: https://developers.google.com/gmail/api
- **Calendar API**: https://developers.google.com/calendar/api
- **Tasks API**: https://developers.google.com/tasks

### Setup
1. **Create Project**: https://console.cloud.google.com/projectcreate
2. **Enable APIs**:
   - Gmail API
   - Google Calendar API
   - Google Tasks API
3. **Create OAuth Credentials**
4. **Get Client ID and Secret**

### Key Endpoints:

#### Authentication (OAuth 2.0)
```
# Authorization URL
https://accounts.google.com/o/oauth2/v2/auth

# Token URL
https://oauth2.googleapis.com/token

# Scopes needed:
- https://www.googleapis.com/auth/gmail.modify
- https://www.googleapis.com/auth/calendar
- https://www.googleapis.com/auth/tasks
```

#### Gmail
- **List Messages**: `GET https://gmail.googleapis.com/gmail/v1/users/me/messages?q=is:starred`
- **Get Message**: `GET https://gmail.googleapis.com/gmail/v1/users/me/messages/{message_id}`
- **Modify Labels**: `POST https://gmail.googleapis.com/gmail/v1/users/me/messages/{message_id}/modify`
- **Remove Star**: Send `{"removeLabelIds": ["STARRED"]}`

#### Google Calendar
- **List Events**: `GET https://www.googleapis.com/calendar/v3/calendars/primary/events`
- **Get Event**: `GET https://www.googleapis.com/calendar/v3/calendars/primary/events/{event_id}`
- **Create Event**: `POST https://www.googleapis.com/calendar/v3/calendars/primary/events`
- **Update Event**: `PUT https://www.googleapis.com/calendar/v3/calendars/primary/events/{event_id}`
- **Delete Event**: `DELETE https://www.googleapis.com/calendar/v3/calendars/primary/events/{event_id}`

#### Google Tasks
- **List Task Lists**: `GET https://tasks.googleapis.com/tasks/v1/users/@me/lists`
- **List Tasks**: `GET https://tasks.googleapis.com/tasks/v1/lists/{taskList}/tasks`
- **Get Task**: `GET https://tasks.googleapis.com/tasks/v1/lists/{taskList}/tasks/{task}`
- **Create Task**: `POST https://tasks.googleapis.com/tasks/v1/lists/{taskList}/tasks`
- **Update Task**: `PUT https://tasks.googleapis.com/tasks/v1/lists/{taskList}/tasks/{task}`
- **Delete Task**: `DELETE https://tasks.googleapis.com/tasks/v1/lists/{taskList}/tasks/{task}`

### Webhooks (Push Notifications)
- **Watch**: `POST https://www.googleapis.com/calendar/v3/calendars/primary/events/watch`
- Documentation: https://developers.google.com/calendar/api/guides/push

### Rate Limits
- **Varies by API** (typically 1000-10000 requests per 100 seconds per user)
- Use exponential backoff for retries

---

## 5. QuickBooks API

### Official Documentation
- **Developer Portal**: https://developer.intuit.com/
- **API Explorer**: https://developer.intuit.com/app/developer/qbo/docs/api/accounting/all-entities/account
- **OAuth 2.0 Guide**: https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0

### Setup
1. **Create App**: https://developer.intuit.com/app/developer/myapps
2. **Get Keys**: Client ID and Client Secret
3. **Set Redirect URI**
4. **Choose Scopes**: accounting

### Key Endpoints:

#### Authentication (OAuth 2.0)
```
# Authorization URL
https://appcenter.intuit.com/connect/oauth2

# Token URL
https://oauth.platform.intuit.com/oauth2/v1/tokens/bearer

# Scopes:
com.intuit.quickbooks.accounting
```

#### Base URL
```
https://quickbooks.api.intuit.com/v3/company/{realmId}
```

#### Accounts
- **Query Accounts**: `GET /query?query=SELECT * FROM Account`
- **Get Account**: `GET /account/{account_id}`

#### Invoices
- **Query Invoices**: `GET /query?query=SELECT * FROM Invoice WHERE Balance > '0'`
- **Get Invoice**: `GET /invoice/{invoice_id}`
- **Create Invoice**: `POST /invoice`

#### Customer
- **Query Customers**: `GET /query?query=SELECT * FROM Customer`

### Example Queries:

#### Get All Account Balances
```sql
SELECT Name, AccountType, CurrentBalance FROM Account WHERE Active = true
```

#### Get Outstanding Invoices
```sql
SELECT * FROM Invoice WHERE Balance > '0' ORDER BY DueDate
```

#### Get Accounts Receivable
```sql
SELECT CustomerRef, DocNumber, DueDate, Balance FROM Invoice WHERE Balance > '0'
```

### Webhooks
- **Enable Webhooks**: https://developer.intuit.com/app/developer/qbo/docs/develop/webhooks
- Receive notifications for data changes

### Rate Limits
- **500 requests per minute per app per realm (company)**
- **5000 requests per day for Sandbox**

---

## 6. Go High Level API

### Official Documentation
- **Main Docs**: https://highlevel.stoplight.io/
- **API Reference**: https://highlevel.stoplight.io/docs/integrations/

### Setup
1. **Get API Key**: Settings → Integrations → API Key
2. **Location ID**: You'll need your location/account ID

### Key Endpoints:

#### Authentication
```
Authorization: Bearer YOUR_API_KEY
```

#### Base URL
```
https://rest.gohighlevel.com/v1
```

#### Contacts/Leads
- **Get Contacts**: `GET /contacts/`
- **Get Contact**: `GET /contacts/{contact_id}`
- **Search Contacts**: `GET /contacts/search?q={query}`

#### Conversations
- **Get Conversations**: `GET /conversations/`
- **Get Messages**: `GET /conversations/{conversation_id}/messages`

### Finding Unanswered Leads

You'll need to:
1. Get all contacts
2. Check conversation status
3. Filter by:
   - No reply from business
   - Last message timestamp > 24 hours

### Example Logic:
```javascript
// Get contacts without replies
GET /contacts/?tags=lead&status=open

// Check last conversation
GET /conversations/?contactId={contact_id}

// Filter by time
if (lastMessage.from !== 'business' && hoursSince > 24) {
  // Mark as unanswered or stale
}
```

### Webhooks
- **Available**: Yes, through GHL settings
- **Events**: New leads, messages, status changes

### Rate Limits
- Check documentation (typically generous for paid accounts)

---

## 7. SharePoint API (Microsoft Graph)

### Documentation
- **SharePoint Sites**: https://learn.microsoft.com/en-us/graph/api/resources/sharepoint
- **Lists and Items**: https://learn.microsoft.com/en-us/graph/api/resources/list

### Key Endpoints:

#### Sites
- **Get Site**: `GET https://graph.microsoft.com/v1.0/sites/{site_id}`
- **Search Sites**: `GET https://graph.microsoft.com/v1.0/sites?search={query}`

#### Lists
- **Get Lists**: `GET https://graph.microsoft.com/v1.0/sites/{site_id}/lists`
- **Get List**: `GET https://graph.microsoft.com/v1.0/sites/{site_id}/lists/{list_id}`

#### Items (Tasks/Work Tracker)
- **Get Items**: `GET https://graph.microsoft.com/v1.0/sites/{site_id}/lists/{list_id}/items`
- **Create Item**: `POST https://graph.microsoft.com/v1.0/sites/{site_id}/lists/{list_id}/items`
- **Update Item**: `PATCH https://graph.microsoft.com/v1.0/sites/{site_id}/lists/{list_id}/items/{item_id}`

### For Work Tracker:
You'll need to know:
- Site ID (where work tracker lives)
- List ID (the work tracker list)
- Field names (columns in the list)

---

## 📊 API Testing Tools

### Postman
- Download: https://www.postman.com/downloads/
- Use for testing API calls before coding
- Import collections for each API

### Insomnia
- Download: https://insomnia.rest/download
- Alternative to Postman
- Good for GraphQL APIs

### cURL (Command Line)
```bash
# Test ClickUp API
curl -H "Authorization: YOUR_TOKEN" https://api.clickup.com/api/v2/team

# Test Microsoft Graph
curl -H "Authorization: Bearer YOUR_TOKEN" https://graph.microsoft.com/v1.0/me
```

---

## 🔐 Authentication Summary

| Platform | Auth Type | What You Need |
|----------|-----------|---------------|
| **ClickUp** | API Token | API Token from settings |
| **BridalLive** | TBD | Contact support |
| **Microsoft 365** | OAuth 2.0 | Client ID, Client Secret, Tenant ID |
| **Google** | OAuth 2.0 | Client ID, Client Secret |
| **QuickBooks** | OAuth 2.0 | Client ID, Client Secret, Realm ID |
| **Go High Level** | API Key | API Key from settings |
| **SharePoint** | OAuth 2.0 | Same as Microsoft 365 |

---

## 📝 Getting Started Checklist

- [ ] ClickUp: Get API token
- [ ] BridalLive: Contact support for API docs
- [ ] Microsoft 365: Register app in Azure Portal
- [ ] Google: Create project in Google Cloud Console
- [ ] QuickBooks: Register app in Intuit Developer Portal
- [ ] Go High Level: Get API key from settings
- [ ] Test each API with Postman/cURL
- [ ] Save all credentials in `.env` file

---

## 🚨 Important Notes

### Security
- **NEVER** commit API keys to GitHub
- Store all credentials in `.env` file
- Add `.env` to `.gitignore`
- Use different keys for testing and production

### Rate Limiting
- Implement exponential backoff
- Cache frequently accessed data
- Use batch operations when available
- Monitor your usage

### Error Handling
- Always check response status codes
- Log all API errors
- Implement retry logic
- Handle token expiration

---

## 📖 Additional Resources

### OAuth 2.0 Guides
- **OAuth.net**: https://oauth.net/2/
- **Understanding OAuth**: https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2

### Node.js Libraries
- **ClickUp**: Search npm for "clickup" packages
- **Microsoft Graph**: `@microsoft/microsoft-graph-client`
- **Google APIs**: `googleapis`
- **QuickBooks**: `intuit-oauth`, `node-quickbooks`
- **Axios**: For HTTP requests

### Tutorials
- **YouTube**: Search for each API + "tutorial"
- **Dev.to**: Many integration tutorials
- **Medium**: API integration articles

---

## Next Steps

1. Start with ClickUp API (easiest)
2. Contact BridalLive support for API access
3. Set up Microsoft 365 OAuth
4. Set up Google OAuth
5. Set up QuickBooks OAuth
6. Get Go High Level API key
7. Test all connections with Postman
8. Start coding!

This documentation is your reference - bookmark this file! 📚
