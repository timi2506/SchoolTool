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
- Response descriptions are intentionally high-level. The companion guide presents
  Swift-like response types based on the closest field-level definitions in
  `src/types/api-types`.

## Authentication and site discovery

| Method | Endpoint | Known inputs / behavior |
| --- | --- | --- |
| GET | `{site}/restapi/sites/all/organisations/v1` | Public site/organisation directory. ITSDU adds `sitesFilter=itslearning`; returns [OrganisationDirectoryResponse](docs/ITSLEARNING_API_TYPES.md#t-organisationdirectoryresponse). |
| GET | `https://sdu.itslearning.com/restapi/sites/{customerId}/v1` | Public site lookup used after selection; returns [SiteConfiguration](docs/ITSLEARNING_API_TYPES.md#t-siteconfiguration). |
| GET | `{site}/oauth2/authorize.aspx` | OAuth authorization-code sign-in. Query: `client_id`, random `state`, `response_type=code`, `scope=SCOPE`, `redirect_uri=itsl-itslearning://login`. On success, redirects with [OAuthCallback](docs/ITSLEARNING_API_TYPES.md#t-oauthcallback). |
| POST | `{site}/restapi/oauth2/token` | OAuth token exchange and refresh. Form fields: `grant_type`, `client_id`, plus `code` for `authorization_code` or `refresh_token` for `refresh_token`. Returns [OAuthTokenResponse](docs/ITSLEARNING_API_TYPES.md#t-oauthtokenresponse). |
| GET | `{site}/restapi/personal/sso/url/v1` | Request an SSO URL for a supplied `url`; returns [SSOUrlResponse](docs/ITSLEARNING_API_TYPES.md#t-ssourlresponse). |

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
| GET | `{site}/restapi/personal/person/v1` | Current user profile; returns [CurrentPerson](docs/ITSLEARNING_API_TYPES.md#t-currentperson). |
| GET | `{site}/restapi/personal/person/{personId}/v1` | Read a person by ID; returns [Person](docs/ITSLEARNING_API_TYPES.md#t-person). |
| GET | `{site}/restapi/personal/person/relations/{personId}/v1` | Read a person's relation list; returns [PersonRelations](docs/ITSLEARNING_API_TYPES.md#t-personrelations). |
| POST | `{site}/restapi/personal/person/image/v1` | Update profile image; multipart/form-data body. Returns [ProfileImageUpdateResponse](docs/ITSLEARNING_API_TYPES.md#t-profileimageupdateresponse). |

## Courses and course cards

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/courses/v3` | List course-card data. Query: `PageIndex`, `PageSize`, `filter`. Returns [CoursesV3Response](docs/ITSLEARNING_API_TYPES.md#t-coursesv3response). |
| GET | `{site}/restapi/personal/courses/{courseId}/v1` | Read basic course information; returns [CourseResponse](docs/ITSLEARNING_API_TYPES.md#t-courseresponse). |
| GET | `{site}/restapi/personal/courses/cards/starred/v1` | List starred course cards. Query: `PageIndex`, `PageSize`, `sortBy`, `searchText`, `isShowMore`. Returns [CourseCardsResponse](docs/ITSLEARNING_API_TYPES.md#t-coursecardsresponse). |
| GET | `{site}/restapi/personal/courses/cards/unstarred/v1` | List unstarred course cards; same query family and [CourseCardsResponse](docs/ITSLEARNING_API_TYPES.md#t-coursecardsresponse). |
| GET, POST | `{site}/restapi/personal/courses/cards/{courseId}/settings/v1` | Read or change course-card settings. POST body and both responses use [CourseCardSettings](docs/ITSLEARNING_API_TYPES.md#t-coursecardsettings). |
| POST | `{site}/restapi/personal/courses/cards/rank/v1` | Save course-card order. Body: array of `{CourseId, Rank}`. Returns [CourseCardRankUpdateResponse](docs/ITSLEARNING_API_TYPES.md#t-coursecardrankupdateresponse). |
| PUT | `{site}/RestApi/personal/courses/{courseId}/toggleFavorite/v1` | Toggle a course's favorite/starred state; returns [CourseFavoriteUpdateResponse](docs/ITSLEARNING_API_TYPES.md#t-coursefavoriteupdateresponse). |
| GET | `{site}/restapi/personal/courses/{courseId}/features/v2` | Read a course's enabled features and nested feature links; returns [CourseFeatures](docs/ITSLEARNING_API_TYPES.md#t-coursefeatures). |
| GET | `{site}/restapi/personal/courses/{courseId}/participants/v3` | List/search course participants. Query includes pagination, `courseProfileIds`, `groupIds`, `searchText`, `orderByField`, and `orderAscending` (the type also models `hierarchyIds`). Returns [CourseParticipantsResponse](docs/ITSLEARNING_API_TYPES.md#t-courseparticipantsresponse). |
| GET | `{site}/restapi/personal/course/{courseId}/assessmentrecord/assessmentrecordelements/v1` | Read assessment/grade records. Optional query: `termId`. Returns [CourseGrades](docs/ITSLEARNING_API_TYPES.md#t-coursegrades). |

Course resource and course-card lists generally return `EntityArray`, `Total`,
`CurrentPageIndex`, and `PageSize`; resource endpoints may instead wrap resources under
`Resources` and include `AddElementUrl`.

## Course resources and files

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/courses/{courseId}/resources/v1` | List resources at a course root. Query: pagination, `elementType`, `learningToolType`. Returns [CourseResourcesResponse](docs/ITSLEARNING_API_TYPES.md#t-courseresourcesresponse). |
| GET | `{site}/restapi/personal/courses/{courseId}/folders/{folderId}/resources/v1` | List a folder's resources. Same query family and [CourseResourcesResponse](docs/ITSLEARNING_API_TYPES.md#t-courseresourcesresponse). |
| POST | `{site}/restapi/personal/courses/{courseId}/resources/extended/v1` | Extended/paged resource listing. Query: `PageIndex`, `PageSize`. Body: `ElementType`, `LearningToolIds`, `LearningToolType`, `ElementPermissions`, `ElementIds`, `IncludeDeleted`, `IncludeExtraWorkElements`. Returns [ExtendedCourseResourcesResponse](docs/ITSLEARNING_API_TYPES.md#t-extendedcourseresourcesresponse). |
| GET | `{site}/restapi/personal/courses/{locationId}/resources/search/v1` | Search resources in a location. Query: `locationType`, `searchText`. Returns [CourseResourceSearchResponse](docs/ITSLEARNING_API_TYPES.md#t-courseresourcesearchresponse). |
| GET | `{site}/restapi/personal/courses/resources/{resourceId}/v1` | Read resource metadata/role, including its course and element information; returns [CourseResourceInfo](docs/ITSLEARNING_API_TYPES.md#t-courseresourceinfo). |
| GET | `{site}/restapi/personal/courses/{courseId}/resources/lastupdated/v1` | Read recently updated resources. Source models `elementType`, `numberOfElements`, and `excludeLearningPathSubElements`. Returns [LastUpdatedCourseResources](docs/ITSLEARNING_API_TYPES.md#t-lastupdatedcourseresources). |
| GET | `{site}/restapi/personal/courses/bulletins/{bulletinId}/elements/v1` | List resource/element links attached to a bulletin. Query: pagination. Returns [BulletinElementsResponse](docs/ITSLEARNING_API_TYPES.md#t-bulletinelementsresponse). |

Downloading a file is not represented by one stable REST endpoint in ITSDU. The client
requests an SSO URL for
`{site}/LearningToolElement/ViewLearningToolElement.aspx?LearningToolElementId={elementId}`,
loads it in a browser session, and reads the resulting page/iframe and cookies. The observed
resource host is `https://resource.itslearning.com`; file downloads use
`/Proxy/DownloadRedirect.ashx?LearningObjectId={id}&LearningObjectInstanceId={id}`. File
repository metadata and direct download URLs are discovered from page-provided URLs. Office
documents and media similarly use page/form/iframe URLs that vary by resource; they are not
fixed API routes in the source. The navigation returns [ResourcePageResponse](docs/ITSLEARNING_API_TYPES.md#t-resourcepageresponse);
the download route returns file bytes, which ITSDU exposes as [DownloadedFile](docs/ITSLEARNING_API_TYPES.md#t-downloadedfile).
File-repository metadata discovered from page-provided URLs is represented by
[FileRepository](docs/ITSLEARNING_API_TYPES.md#t-filerepository).

## Calendar and planner

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/calendar/events/v1` | List personal calendar events. Query: `fromDate`, `PageIndex`, `PageSize`. Returns [CalendarEventsResponse](docs/ITSLEARNING_API_TYPES.md#t-calendareventsresponse). |
| GET | `{site}/restapi/personal/calendar/events/{eventId}/v1` | Read event details, bookings, links, event type/location, and attendance summary; returns [CalendarEvent](docs/ITSLEARNING_API_TYPES.md#t-calendarevent). |
| GET | `{site}/restapi/personal/courses/{courseId}/calendarevents/v1` | List events for one course. Query: `PageIndex`, `PageSize`, `fromDate`, `toDate`. Returns [CourseCalendarEventsResponse](docs/ITSLEARNING_API_TYPES.md#t-coursecalendareventsresponse). |
| GET | `{site}/restapi/personal/planner/v1` | Read planner plans for a course/date range. Query: `courseId`, `startDate`, `stopDate`. Returns [CoursePlansResponse](docs/ITSLEARNING_API_TYPES.md#t-courseplansresponse). |
| GET | `{site}/restapi/personal/course/{courseId}/plans/counts/v1` | Counts of all/current/past/undated plans and topics; returns [CoursePlanCounts](docs/ITSLEARNING_API_TYPES.md#t-courseplancounts). |
| GET | `{site}/restapi/personal/course/{courseId}/plans/current/v1` | Current plans. Query: pagination and optional `ChildId`. Returns [CoursePlanPage](docs/ITSLEARNING_API_TYPES.md#t-courseplanpage). |
| GET | `{site}/restapi/personal/course/{courseId}/plans/past/v1` | Past plans. Query: pagination and optional `ChildId`. Returns [CoursePlanPage](docs/ITSLEARNING_API_TYPES.md#t-courseplanpage). |
| GET | `{site}/restapi/personal/course/{courseId}/plans/topics/v1` | Plan topics. Query: pagination and optional `ChildId`. Returns [CoursePlanTopics](docs/ITSLEARNING_API_TYPES.md#t-courseplantopics). |
| GET | `{site}/restapi/personal/course/{courseId}/plans/without-date/v1` | Plans without dates. Query: pagination and optional `ChildId`. Returns [CoursePlanPage](docs/ITSLEARNING_API_TYPES.md#t-courseplanpage). |

ITSDU's `GETcoursePlanElements` hook calls Electron scraping code rather than a typed REST
endpoint. It loads the legacy `/Planner/Planner.aspx?CourseID={courseId}&Filter=-1` page
through SSO and extracts [LegacyPlannerTopicList](docs/ITSLEARNING_API_TYPES.md#t-legacyplannertopiclist)
and [LegacyPlannerElements](docs/ITSLEARNING_API_TYPES.md#t-legacyplannerelements) from HTML.

ITSDU also issues a legacy cookie-authenticated request:

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| POST | `https://sdu.itslearning.com/RestApi/planner/plan/multiple/forTopic` | Fetch plans/elements for `courseId` and `topicId`. JSON body also includes `isSearching`, `searchText`, `pageNumber`, `pageSize`, `sort`, `filter`, chunk settings, `start`, `end`, `childId`, `dashboardHierarchyId`, `dashboardName`, and `currentDisplayMode`. The response is [LegacyPlannerForTopicResponse](docs/ITSLEARNING_API_TYPES.md#t-legacyplannerfortopicresponse) and its `gridData` is parsed into [LegacyPlannerElements](docs/ITSLEARNING_API_TYPES.md#t-legacyplannerelements). |

This legacy route uses browser-session cookies obtained after SSO, not the shared
`access_token` query convention. The path spelling/case is recorded as found in source.

## Tasks and daily workflow

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/tasks/v1` | List personal tasks. Query: pagination, `status`, `deadline`, `isHomework`. Returns [TasksResponse](docs/ITSLEARNING_API_TYPES.md#t-tasksresponse). |
| GET | `{site}/restapi/personal/tasks/followuptasks/v1` | List follow-up tasks. Query: pagination. Returns [FollowUpTasksResponse](docs/ITSLEARNING_API_TYPES.md#t-followuptasksresponse). |
| GET | `{site}/restapi/personal/tasklistdailyworkflow/v1` | Read the user's daily-workflow task sections. Query: pagination. Returns [DailyWorkflowResponse](docs/ITSLEARNING_API_TYPES.md#t-dailyworkflowresponse). |
| GET | `{site}/restapi/personal/tasklistdailyworkflow/{courseId}/v1` | Read a course's daily-workflow task sections. Query: pagination. Returns [CourseDailyWorkflowResponse](docs/ITSLEARNING_API_TYPES.md#t-coursedailyworkflowresponse). |
| GET | `{site}/restapi/personal/tasklistdailyworkflow/{courseId}/completed/v1` | Read completed course workflow tasks. Query: pagination. Returns [CompletedCourseDailyWorkflowResponse](docs/ITSLEARNING_API_TYPES.md#t-coursedailyworkflowresponse). |
| GET | `{site}/restapi/personal/tasklistdailyworkflow/{courseId}/viewas/v1` | Read course workflow sections in view-as mode. Query: pagination. Returns [ViewAsCourseDailyWorkflowResponse](docs/ITSLEARNING_API_TYPES.md#t-coursedailyworkflowresponse). |

Task list responses are modeled as paged `EntityArray` results. ITSDU notes in source that
its task status filter types may not match the API's actual documentation.

## Notifications, course stream, and bulletins

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/topmenu/notifications/v1` | Top-menu notification entries. Query: `FromId`, `PageSize`, `UseNewerThan`; source also sketches older/unread filters. Returns [TopMenuNotifications](docs/ITSLEARNING_API_TYPES.md#t-topmenunotifications). |
| GET | `{site}/restapi/personal/notifications/v2` | Paged personal notifications. Query: `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. Returns [NotificationsResponse](docs/ITSLEARNING_API_TYPES.md#t-notificationsresponse). |
| GET | `{site}/restapi/personal/notifications/{notificationId}/elements/v1` | List linked elements for a notification. Query: pagination. Returns [NotificationElementsResponse](docs/ITSLEARNING_API_TYPES.md#t-notificationelementsresponse). |
| GET | `{site}/restapi/personal/notifications/stream/v2` | Personal notification stream. Query: `showLightBulletins`, `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. Returns [NotificationsStreamResponse](docs/ITSLEARNING_API_TYPES.md#t-notificationsstreamresponse). |
| PUT | `{site}/restapi/personal/notifications/seenmark/all/v1` | Mark all notifications as seen/read; no response body type is declared ([NotificationMutationResponse](docs/ITSLEARNING_API_TYPES.md#t-notificationmutationresponse)). |
| PUT | `{site}/restapi/personal/notifications/v2` | Mark selected notifications read/unread. Body: array of `{NotificationId, IsRead}`. Returns [NotificationMutationResponse](docs/ITSLEARNING_API_TYPES.md#t-notificationmutationresponse). |
| GET | `{site}/restapi/personal/courses/{courseId}/stream/v1` | Course stream. Query: `showLightBulletins`, `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. Returns [CourseStreamResponse](docs/ITSLEARNING_API_TYPES.md#t-coursestreamresponse). |
| GET | `{site}/restapi/personal/courses/{courseId}/bulletins/v1` | List a course's light bulletins. Query: `timePeriod`, `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. Returns [CourseBulletinsResponse](docs/ITSLEARNING_API_TYPES.md#t-coursebulletinsresponse). |
| GET | `{site}/restapi/personal/bulletins/{bulletinId}/v2` | Read one bulletin; returns [Bulletin](docs/ITSLEARNING_API_TYPES.md#t-bulletin). |
| GET | `{site}/restapi/personal/lightbulletins/{lightBulletinId}/comments/v1` | List bulletin comments. Query: `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. Returns [BulletinCommentsResponse](docs/ITSLEARNING_API_TYPES.md#t-bulletincommentsresponse). |
| POST | `{site}/restapi/personal/lightbulletins/{lightBulletinId}/comments/v2` | Add a comment; JSON body is a light-bulletin comment update object. Returns [BulletinComment](docs/ITSLEARNING_API_TYPES.md#t-bulletincomment). |
| PUT | `{site}/restapi/personal/lightbulletins/comments/{commentId}/v2` | Update a comment; JSON body is a light-bulletin comment update object. Returns [BulletinCommentUpdateResponse](docs/ITSLEARNING_API_TYPES.md#t-bulletincommentupdateresponse). |
| DELETE | `{site}/restapi/personal/lightbulletins/comments/{commentId}/v1` | Delete a comment; returns [BulletinCommentUpdateResponse](docs/ITSLEARNING_API_TYPES.md#t-bulletincommentupdateresponse). |
| PUT | `{site}/restapi/personal/lightbulletins/{lightBulletinId}/comments/subscription/v1` | Set comment subscription; body: `{isSubscribed: Bool}`. Returns [BulletinSubscriptionResponse](docs/ITSLEARNING_API_TYPES.md#t-bulletinsubscriptionresponse). |

Stream and list responses are generally paged `EntityArray` objects. Some endpoints expose
`StreamItemV2` records; exact notification/bulletin schemas are represented in the
corresponding source types.

## Messages and instant messages

| Method | Endpoint | Known inputs / purpose |
| --- | --- | --- |
| GET | `{site}/restapi/personal/messages/v1` | List regular messages. Query: `UseNewerThan`, `FromId`, `PageIndex`, `PageSize`. Returns [MessagesResponse](docs/ITSLEARNING_API_TYPES.md#t-messagesresponse). |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/v2` | List message threads. Query: `maxThreadCount`, `threadPage`, `maxMessages`. Returns [MessageThreadsV2Response](docs/ITSLEARNING_API_TYPES.md#t-messagethreadsv2response). |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/v3` | List threads using sort-index pagination. Query: `fromSortIndex`, `pageSize`. Returns [MessageThreadsV3Response](docs/ITSLEARNING_API_TYPES.md#t-messagethreadsv3response). |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/v2` | Read a thread. Optional query: `maxMessages`, `upperBoundInstantMessageId`, `lowerBoundInstantMessageId`. Returns [MessageThread](docs/ITSLEARNING_API_TYPES.md#t-messagethread). |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/messages/v3` | Page messages in a thread. Query: `pageSize`, `fromId`. Returns [ThreadMessagesResponse](docs/ITSLEARNING_API_TYPES.md#t-threadmessagesresponse). |
| GET | `{site}/restapi/personal/instantmessages/recipients/search/v1` | Search recipients. Query: required `searchText`, optional `instantMessageThreadId` and `recipientRoles`. Returns [MessageRecipients](docs/ITSLEARNING_API_TYPES.md#t-messagerecipients). |
| GET | `{site}/restapi/personal/instantmessages/messagethreads/unread/count/v1` | Get unread instant-message count; returns [UnreadInstantMessageCount](docs/ITSLEARNING_API_TYPES.md#t-unreadinstantmessagecount). |
| POST | `{site}/restapi/personal/instantmessages/v2` | Create/send a message or thread. Body can include recipient/person IDs, course/project/file IDs, text, thread/reply/share references, and `SendAsIndividualMessages`. Returns [SentMessageThread](docs/ITSLEARNING_API_TYPES.md#t-sentmessagethread). |
| POST | `{site}/restapi/personal/instantmessages/attachment/v1` | Upload a message attachment; multipart/form-data. Returns [MessageAttachmentResponse](docs/ITSLEARNING_API_TYPES.md#t-messageattachmentresponse). |
| PUT | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/v1` | Update thread name/participants/reply settings; no response schema is declared ([MessageMutationResponse](docs/ITSLEARNING_API_TYPES.md#t-messagemutationresponse)). |
| PUT | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/updatelastread/{lastReadInstantMessageId}/v1` | Update the last-read message position for a thread; no response schema is declared ([MessageMutationResponse](docs/ITSLEARNING_API_TYPES.md#t-messagemutationresponse)). |
| DELETE | `{site}/restapi/personal/instantmessages/{instantMessageId}/v1` | Delete an instant message; no response schema is declared ([MessageMutationResponse](docs/ITSLEARNING_API_TYPES.md#t-messagemutationresponse)). |
| DELETE | `{site}/restapi/personal/instantmessages/messagethreads/{threadId}/v1` | Delete a thread; no response schema is declared ([MessageMutationResponse](docs/ITSLEARNING_API_TYPES.md#t-messagemutationresponse)). |
| PATCH | `{site}/restapi/personal/instantmessages/{instantMessageId}/restore/v1` | Restore a deleted instant message; no response schema is declared ([MessageMutationResponse](docs/ITSLEARNING_API_TYPES.md#t-messagemutationresponse)). |

## Other integrations (not itslearning REST endpoints)

ITSDU also calls services that are adjacent to the LMS but should not be mistaken for
itslearning APIs:

| Method | Endpoint | Owner / use |
| --- | --- | --- |
| GET | `https://if.oembeditslearning.com/iframely` | itslearning-branded oEmbed preview service. Query: `url`, `v=1`, `app=1`, `lazy=1`, `iframe=1`. Returns [LinkPreview](docs/ITSLEARNING_API_TYPES.md#t-linkpreview). |
| GET | `https://itsdu.danielz.dev/api/checkFile/{elementId}` | ITSDU-hosted file-check service; returns [CheckFileResponse](docs/ITSLEARNING_API_TYPES.md#t-checkfileresponse). |
| GET | `https://itsdu.danielz.dev/api/chats/{userId}` | ITSDU-hosted chat-history service. Query: `pageIndex`, `pageSize`. Returns [PreviousChatsResponse](docs/ITSLEARNING_API_TYPES.md#t-previouschatsresponse). |
| GET | `https://itsdu.danielz.dev/api/messages/{elementId}/{userId}` | ITSDU-hosted AI/chat message-history service. Query: `pageIndex`, `pageSize`. Returns [PreviousMessagesResponse](docs/ITSLEARNING_API_TYPES.md#t-previousmessagesresponse). |
| POST | `https://itsdu.danielz.dev/api/message/{elementId}` | ITSDU-hosted AI/chat service. JSON body: `{message, userId}`. The source declares no response type ([AIMessageResponse](docs/ITSLEARNING_API_TYPES.md#t-aimessageresponse)). |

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
