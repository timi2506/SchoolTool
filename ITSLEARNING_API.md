# itslearning API inventory

This guide catalogs the itslearning endpoints that ITSDU is known to use, as observed in
[DanielZ1337/ITSDU](https://github.com/DanielZ1337/ITSDU/tree/32821814ee68f7bc7fdb39ff90a892f235d0914a)
at commit `32821814ee68f7bc7fdb39ff90a892f235d0914a`. It is an implementation inventory,
not an official or exhaustive itslearning API specification. itslearning is not affiliated
with ITSDU or SchoolTool. These private/undocumented endpoints, their versions, parameters,
and response shapes may change or be unavailable on another site.

## Reading this guide

- `{site}` means the selected site's `BaseUrl` (ITSDU defaults to `https://sdu.itslearning.com`).
- `{id}`-style values are path parameters; the tables mention known query/body inputs.
- Unless called out as public, REST calls use the OAuth access token as an `access_token`
  query parameter. The app's shared request helper adds it to GETs and mutations.
- `PageIndex`/`PageSize` generally use zero-based page indexes; the client allows page sizes
  up to 100. Follow the endpoint's own behavior because not all routes paginate the same way.
- Response descriptions are intentionally high-level. The source repository's
  `src/types/api-types` files contain the closest available field-level TypeScript shapes.

## Authentication and site discovery

| Method | Endpoint | Known inputs / behavior |
| --- | --- | --- |
| GET | `{site}/restapi/sites/all/organisations/v1` | Public site/organisation directory. ITSDU adds `sitesFilter=itslearning`; response is an `EntityArray` with site entries such as `CustomerId`, `SiteName`, `SchoolName`, and `IsSite`. |
| GET | `https://sdu.itslearning.com/restapi/sites/{customerId}/v1` | Public site lookup used after selection. Response includes site configuration such as `BaseUrl`, `OrgApiBaseUrl`, `Title`, `ShortName`, locale, and feature flags. |
| GET | `{site}/oauth2/authorize.aspx` | OAuth authorization-code sign-in. Query: `client_id`, random `state`, `response_type=code`, `scope=SCOPE`, `redirect_uri=itsl-itslearning://login`. ITSDU verifies the returned state. |
| POST | `{site}/restapi/oauth2/token` | OAuth token exchange and refresh. Form fields: `grant_type`, `client_id`, plus `code` for `authorization_code` or `refresh_token` for `refresh_token`. Response fields used: `access_token`, `refresh_token`, and optionally `expires_in`. |

The authorization code is returned through the `itsl-itslearning://login` redirect. The
token request uses `application/x-www-form-urlencoded`. ITSDU stores tokens using OS-backed
encryption and refreshes them with the same token endpoint. A commented sample authorization
URL in the source lists scopes `Calendar`, `Children`, `CkEditor`, `Courses`, `Hierarchies`,
`LearningObjectiveRepository`, `LearningObjectivesReports`, `LightBulletin`, `Messages`,
`Notifications`, `Person`, `Planner`, `Sso`, `Statistics`, `StudentPlan`, `Supervisor`,
`TaskListDailyWorkflow`, `Tasks`, and `Workload`; however, current code actually sends the
literal scope `SCOPE`, not that list.

## People and profile

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/person/v1` | Current user profile and capability flags. Fields modeled include `PersonId`, names, language, profile image, calendar/message capability flags, time zone, and iCal URLs. |
| GET | `{site}/restapi/personal/person/{personId}/v1` | Read a person by ID; returns a simple-person record. |
| GET | `{site}/restapi/personal/person/relations/{personId}/v1` | Read a person's relation list. |
| POST | `{site}/restapi/personal/person/image/v1` | Update profile image; multipart/form-data body. Modelled response has `success` and `message`. |

## Courses and course cards

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/courses/v3` | List course-card data. Query: `PageIndex`, `PageSize`, `filter`. |
| GET | `{site}/restapi/personal/courses/{courseId}/v1` | Read basic course information. |
| GET | `{site}/restapi/personal/courses/cards/starred/v1` | List starred course cards. Query: `PageIndex`, `PageSize`, `sortBy`, `searchText`, `isShowMore`. |
| GET | `{site}/restapi/personal/courses/cards/unstarred/v1` | List unstarred course cards; same query family as starred cards. |
| GET, POST | `{site}/restapi/personal/courses/cards/{courseId}/settings/v1` | Read or change course-card settings. POST body is a course-card-settings object. |
| POST | `{site}/restapi/personal/courses/cards/rank/v1` | Save course-card order. Body: array of `{CourseId, Rank}`. |
| PUT | `{site}/RestApi/personal/courses/{courseId}/toggleFavorite/v1` | Toggle a course's favorite/starred state. |
| GET | `{site}/restapi/personal/courses/{courseId}/features/v2` | Read a course's enabled features and nested feature links. |
| GET | `{site}/restapi/personal/courses/{courseId}/participants/v3` | List/search course participants. Query includes pagination, `courseProfileIds`, `groupIds`, `searchText`, `orderByField`, and `orderAscending` (the type also models `hierarchyIds`). |
| GET | `{site}/restapi/personal/course/{courseId}/assessmentrecord/assessmentrecordelements/v1` | Read course assessment/grade records. Optional query: `termId`. Response model includes assessment items, final items, scales, counts, and `IsScoreInUse`. |

Course resource and course-card lists generally return `EntityArray`, `Total`,
`CurrentPageIndex`, and `PageSize`; resource endpoints may instead wrap resources under
`Resources` and include `AddElementUrl`.

## Course resources and files

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/courses/{courseId}/resources/v1` | List resources at a course root. Query: pagination, `elementType`, `learningToolType`. |
| GET | `{site}/restapi/personal/courses/{courseId}/folders/{folderId}/resources/v1` | List a folder's resources. Same query family as course-root resources. |
| POST | `{site}/restapi/personal/courses/{courseId}/resources/extended/v1` | Extended/paged resource listing. Query: `PageIndex`, `PageSize`. Body: `ElementType`, `LearningToolIds`, `LearningToolType`, `ElementPermissions`, `ElementIds`, `IncludeDeleted`, `IncludeExtraWorkElements`. |
| GET | `{site}/restapi/personal/courses/{locationId}/resources/search/v1` | Search resources in a location. Query: `locationType`, `searchText`. |
| GET | `{site}/restapi/personal/courses/resources/{resourceId}/v1` | Read resource metadata/role, including its course and element information. |
| GET | `{site}/restapi/personal/courses/{courseId}/resources/lastupdated/v1` | Read recently updated resources. Source models `elementType`, `numberOfElements`, and `excludeLearningPathSubElements`. |
| GET | `{site}/restapi/personal/courses/bulletins/{bulletinId}/elements/v1` | List resource/element links attached to a bulletin. Query: pagination. |

Downloading a file is not represented by one stable REST endpoint in ITSDU. The client
requests an SSO URL for
`{site}/LearningToolElement/ViewLearningToolElement.aspx?LearningToolElementId={elementId}`,
loads it in a browser session, and reads the resulting page/iframe and cookies. The observed
resource host is `https://resource.itslearning.com`; file downloads use
`/Proxy/DownloadRedirect.ashx?LearningObjectId={id}&LearningObjectInstanceId={id}`. File
repository metadata and direct download URLs are discovered from page-provided URLs. Office
documents and media similarly use page/form/iframe URLs that vary by resource; they are not
fixed API routes in the source.

## Calendar and planner

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/calendar/events/v1` | List personal calendar events. Query: `fromDate`, `PageIndex`, `PageSize`. |
| GET | `{site}/restapi/personal/calendar/events/{eventId}/v1` | Read event details, bookings, links, event type/location, and attendance summary. |
| GET | `{site}/restapi/personal/courses/{courseId}/calendarevents/v1` | List events for one course. Query: `PageIndex`, `PageSize`, `fromDate`, `toDate`. |
| GET | `{site}/restapi/personal/planner/v1` | Read planner plans for a course/date range. Query: `courseId`, `startDate`, `stopDate`. |
| GET | `{site}/restapi/personal/course/{courseId}/plans/counts/v1` | Counts of all/current/past/undated plans and topics. |
| GET | `{site}/restapi/personal/course/{courseId}/plans/current/v1` | Current plans. Query: pagination and optional `ChildId`. |
| GET | `{site}/restapi/personal/course/{courseId}/plans/past/v1` | Past plans. Query: pagination and optional `ChildId`. |
| GET | `{site}/restapi/personal/course/{courseId}/plans/topics/v1` | Plan topics. Query: pagination and optional `ChildId`. |
| GET | `{site}/restapi/personal/course/{courseId}/plans/without-date/v1` | Plans without dates. Query: pagination and optional `ChildId`. |

ITSDU's `GETcoursePlanElements` hook calls Electron scraping code rather than a typed REST
endpoint. It loads the legacy `/Planner/Planner.aspx?CourseID={courseId}&Filter=-1` page
through SSO and extracts topic and plan content from HTML.

ITSDU also issues a legacy cookie-authenticated request:

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| POST | `https://sdu.itslearning.com/RestApi/planner/plan/multiple/forTopic` | Fetch plans/elements for `courseId` and `topicId`. JSON body also includes `isSearching`, `searchText`, `pageNumber`, `pageSize`, `sort`, `filter`, chunk settings, `start`, `end`, `childId`, `dashboardHierarchyId`, `dashboardName`, and `currentDisplayMode`. The response's `gridData` is parsed as HTML-like markup. |

This legacy route uses browser-session cookies obtained after SSO, not the shared
`access_token` query convention. The path spelling/case is recorded as found in source.

## Tasks and daily workflow

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/tasks/v1` | List personal tasks. Query: pagination, `status`, `deadline`, `isHomework`. |
| GET | `{site}/restapi/personal/tasks/followuptasks/v1` | List follow-up tasks. Query: pagination. |
| GET | `{site}/restapi/personal/tasklistdailyworkflow/v1` | Read the user's daily-workflow task sections. Query: pagination. |
| GET | `{site}/restapi/personal/tasklistdailyworkflow/{courseId}/v1` | Read a course's daily-workflow task sections. Query: pagination. |
| GET | `{site}/restapi/personal/tasklistdailyworkflow/{courseId}/completed/v1` | Read completed course workflow tasks. Query: pagination. |
| GET | `{site}/restapi/personal/tasklistdailyworkflow/{courseId}/viewas/v1` | Read course workflow sections in view-as mode. Query: pagination. |

Task list responses are modeled as paged `EntityArray` results. ITSDU notes in source that
its task status filter types may not match the API's actual documentation.

## Notifications, course stream, and bulletins

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/topmenu/notifications/v1` | Top-menu notification entries. Query: `FromId`, `PageSize`, `UseNewerThan`; source also sketches older/unread filters. |
| GET | `{site}/restapi/personal/notifications/v2` | Paged personal notifications. Query: `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. |
| GET | `{site}/restapi/personal/notifications/{notificationId}/elements/v1` | List linked elements for a notification. Query: pagination. |
| GET | `{site}/restapi/personal/notifications/stream/v2` | Personal notification stream. Query: `showLightBulletins`, `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. |
| PUT | `{site}/restapi/personal/notifications/seenmark/all/v1` | Mark all notifications as seen/read. |
| PUT | `{site}/restapi/personal/notifications/v2` | Mark selected notifications read/unread. Body: array of `{NotificationId, IsRead}`. |
| GET | `{site}/restapi/personal/courses/{courseId}/stream/v1` | Course stream. Query: `showLightBulletins`, `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. |
| GET | `{site}/restapi/personal/courses/{courseId}/bulletins/v1` | List a course's light bulletins. Query: `timePeriod`, `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. |
| GET | `{site}/restapi/personal/bulletins/{bulletinId}/v2` | Read one bulletin. |
| GET | `{site}/restapi/personal/lightbulletins/{lightBulletinId}/comments/v1` | List bulletin comments. Query: `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. |
| POST | `{site}/restapi/personal/lightbulletins/{lightBulletinId}/comments/v2` | Add a comment; JSON body is a light-bulletin comment update object. |
| PUT | `{site}/restapi/personal/lightbulletins/comments/{commentId}/v2` | Update a comment; JSON body is a light-bulletin comment update object. |
| DELETE | `{site}/restapi/personal/lightbulletins/comments/{commentId}/v1` | Delete a comment. |
| PUT | `{site}/restapi/personal/lightbulletins/{lightBulletinId}/comments/subscription/v1` | Set comment subscription; body: `{isSubscribed: boolean}`. |

Stream and list responses are generally paged `EntityArray` objects. Some endpoints expose
`StreamItemV2` records; exact notification/bulletin schemas are represented in the
corresponding source types.

## Messages and instant messages

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/messages/v1` | List regular messages. Query: `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/v2` | List message threads. Query: `maxThreadCount`, `threadPage`, `maxMessages`. |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/v3` | List threads using sort-index pagination. Query: `fromSortIndex`, `pageSize`. |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/v2` | Read a thread. Optional query: `maxMessages`, `upperBoundInstantMessageId`, `lowerBoundInstantMessageId`. |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/messages/v3` | Page messages in a thread. Query: `pageSize`, `fromId`. |
| GET | `{site}/restapi/personal/instantmessages/recipients/search/v1` | Search recipients. Query: required `searchText`, optional `instantMessageThreadId` and `recipientRoles`. |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/unread/count/v1` | Get unread instant-message count. |
| POST | `{site}/restapi/personal/instantmessages/v2` | Create/send a message or thread. Body can include recipient/person IDs, course/project/file IDs, text, thread/reply/share references, and `SendAsIndividualMessages`. |
| POST | `{site}/restapi/personal/instantmessages/attachment/v1` | Upload a message attachment; multipart/form-data. |
| PUT | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/v1` | Update thread name/participants/reply settings. |
| PUT | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/updatelastread/{lastReadInstantMessageId}/v1` | Update the last-read message position for a thread. |
| DELETE | `{site}/restapi/personal/instantmessages/{instantMessageId}/v1` | Delete an instant message. |
| DELETE | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/v1` | Delete a thread. |
| PATCH | `{site}/restapi/personal/instantmessages/{instantMessageId}/restore/v1` | Restore a deleted instant message. |

## Other integrations (not itslearning REST endpoints)

ITSDU also calls services that are adjacent to the LMS but should not be mistaken for
itslearning APIs:

| Method | Endpoint | Owner / use |
| --- | --- | --- |
| GET | `https://if.oembeditslearning.com/iframely` | itslearning-branded oEmbed preview service. Query: `url`, `v=1`, `app=1`, `lazy=1`, `iframe=1`. |
| GET | `https://itsdu.danielz.dev/api/checkFile/{elementId}` | ITSDU-hosted file-check service. |
| GET | `https://itsdu.danielz.dev/api/chats/{userId}` | ITSDU-hosted chat-history service. Query: `pageIndex`, `pageSize`. |
| GET | `https://itsdu.danielz.dev/api/messages/{elementId}/{userId}` | ITSDU-hosted AI/chat message-history service. Query: `pageIndex`, `pageSize`. |
| POST | `https://itsdu.danielz.dev/api/message/{elementId}` | ITSDU-hosted AI/chat service. JSON body: `{message, userId}`. |

These entries are included to make the upstream app's known integrations explicit; they are
not operated or specified by itslearning.

## Source map and maintenance

The primary endpoint definitions live in `src/types/api-types/` in the upstream repository.
Authentication/site discovery are in `electron/services/itslearning/auth/auth-service.ts`,
`electron/services/itslearning/itslearning-service.ts`, and `src/login.tsx`. File resolution
and legacy planner scraping are in `electron/services/itslearning/resources/resources.ts`
and `electron/handlers/download-handler.ts`. These files are the source of truth when an
endpoint or its behavior changes.

SchoolTool's own itslearning implementation is a smaller subset: site discovery, OAuth token
exchange/refresh, current-person lookup, and SSO URL lookup in
`Shared/ItslearningManager.swift`.
