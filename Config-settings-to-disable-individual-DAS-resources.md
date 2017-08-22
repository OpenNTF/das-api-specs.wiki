When you enable a REST API on a Domino server, you are really enabling a set of resources.  For example, when you enable the data API, you activate the database collection resource (/api/data), the document resource (/{db}/api/data/documents/unid/{unid}), the view collection resource (/{db}/api/data/collections), etc.  Previously, there was no way to selectively disable certain resources.  As of Domino 9.0.1 FP9, you can disable an individual resource by adding a configuration (Notes.ini) setting.

As an example, suppose you have enabled the data API, but you don't want applications browsing the list of databases on your server.  To disable the database collection resource, run the following console command:

```
set config DAS_DATA_DB_COLLECTION=0
```

Now if an application sends a GET request to /api/data, the response will be HTTP 403 (Forbidden).

> NOTE: For performance reasons, these configuration settings are cached in memory.  When you use `set config` to disable a resource, it may take up to 3 minutes for the setting to take effect.  If you want the setting to take effect immediately, you must restart the HTTP process.

The following table lists all the new configuration settings and the resources each setting controls.

| Setting                      | Resources                                                                    |
| ---------------------------- | ---------------------------------------------------------------------------- |
| DAS_CALENDAR_ROOT            | /api/calendar                                                                |
| DAS_CALENDAR_EVENT_LIST      | /{db}/api/calendar/events                                                    |
| DAS_CALENDAR_EVENT           | /{db}/api/calendar/event/{uid}, /{db}/api/calendar/event/{uid}/{recurrenceid}|
| DAS_CALENDAR_INVITATION_LIST | /{db}/api/calendar/invitations                                               |
| DAS_CALENDAR_NOTICE          | /{db}/api/calendar/notices/{id}                                              |
| DAS_DATA_DB_COLLECTION       | /api/data                                                                    |
| DAS_DATA_DOC_COLLECTION      | /{db}/api/data/documents                                                     |
| DAS_DATA_DOCUMENT            | /{db}/api/data/documents/unid/{unid}                                         |
| DAS_DATA_ATTACHMENT          | /{db}/api/data/documents/unid/{unid}/{item}/{attachment}                     |
| DAS_DATA_VIEW_COLLECTION     | /{db}/api/data/collections                                                   |
| DAS_DATA_VIEW_ENTRIES        | /{db}/api/data/collections/unid/{unid}, /{db}/api/data/collections/name/{name}|
| DAS_DATA_VIEW_DESIGN         | /{db}/api/data/collections/unid/{unid}/design, /{db}/api/data/collections/name/{name}/design|
| DAS_FREEBUSY_ROOT            | /api/freebusy                                                                |
| DAS_FREEBUSY_BUSY_TIME       | /api/freebusy/busytime                                                       |
| DAS_FREEBUSY_FREE_ROOMS      | /api/freebusy/freerooms                                                      |
| DAS_FREEBUSY_DIRECTORIES     | /api/freebusy/directories                                                    |
| DAS_FREEBUSY_SITES           | /api/freebusy/sites/{directory}                                              |
| DAS_MAIL_ROOT                | /api/mail                                                                    |
| DAS_MAIL_INBOX               | /{db}/api/mail/inbox                                                         |
| DAS_MAIL_OUTBOX              | /{db}/api/mail/outbox                                                        |
| DAS_MAIL_DRAFTS              | /{db}/api/mail/drafts                                                        |
| DAS_MAIL_SENT                | /{db}/api/mail/sent                                                          |
| DAS_MAIL_TRASH               | /{db}/api/mail/trash                                                         |
| DAS_MAIL_MESSAGE             | /{db}/api/mail/messages/{unid}                                               |
| DAS_MAIL_ATTACHMENT          | /{db}/api/mail/messages/{unid}/attachments/{attachment}                      |
| DAS_MAIL_FOLDER_LIST         | /{db}/api/mail/folders                                                       |
| DAS_MAIL_FOLDER              | /{db}/api/mail/folders/{unid]                                                |
| DAS_MAIL_FOLDER_MESSAGES     | /{db}/api/mail/folders/{unid}/messages                                       |
| DAS_MAIL_DELEGATES           | /{db}/api/mail/delegates, /{db}/api/mail/delegates/{delegate}                |
| DAS_MAIL_QUOTA               | /{db}/api/mail/quota                                                         |
