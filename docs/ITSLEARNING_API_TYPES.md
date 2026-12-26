# itslearning API response types

This is the response-type companion to [`ITSLEARNING_API.md`](../ITSLEARNING_API.md).
Type names and known fields are taken from ITSDU's API type definitions at commit
[`32821814ee68f7bc7fdb39ff90a892f235d0914a`](https://github.com/DanielZ1337/ITSDU/tree/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types).

These are observed client types, not guarantees about every itslearning installation.
`unknown` means the repository imports a vendor entity whose complete fields are not
declared inline in the endpoint type. Consult the linked upstream definition for its
current structural model. An endpoint that does not return a useful body is marked `void`;
the service may still send an empty success response or an HTTP status body.

## Shared response helpers

```ts
type Page<T> = {
  EntityArray: T[];
  Total: number;
  CurrentPageIndex: number;
  PageSize: number;
};

type PageLowercase<T> = {
  entityArray: T[];
  total: number;
  currentPageIndex: number;
  pageSize: number;
};

type EntityList<T> = { EntityArray: T[] };

type HttpResponseMessage = unknown; // .NET response envelope; its fields are not modeled here.
```

### T-ResourcePageResponse

```ts
type ResourcePageResponse = string; // HTML document body loaded through the authenticated browser session.
```

## Authentication and site discovery

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`OrganisationDirectoryResponse`](#t-organisationdirectoryresponse) | `Page<Organisation>` | [`src/login.tsx`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/login.tsx) |
| [`Organisation`](#t-organisation) | `CustomerId`, `SiteName`, `SchoolName`, `IsSite` | [`src/login.tsx`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/login.tsx) |
| [`SiteConfiguration`](#t-siteconfiguration) | Site URL, identity, culture, country and feature flags | [`electron/services/itslearning/itslearning-service.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/electron/services/itslearning/itslearning-service.ts) |
| [`OAuthCallback`](#t-oauthcallback) | `code` and `state` query values on the redirect URI | [`electron/services/itslearning/auth/auth-service.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/electron/services/itslearning/auth/auth-service.ts) |
| [`OAuthTokenResponse`](#t-oauthtokenresponse) | OAuth access/refresh token response | [`electron/services/itslearning/auth/auth-service.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/electron/services/itslearning/auth/auth-service.ts) |
| [`SSOUrlResponse`](#t-ssourlresponse) | SSO URL in `Url` | [`GETssoUrl.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/sso/GETssoUrl.ts) |

### T-OrganisationDirectoryResponse

```ts
type OrganisationDirectoryResponse = Page<Organisation>;
```

### T-Organisation

```ts
type Organisation = {
  CustomerId: number;
  SiteName: string;
  SchoolName: string;
  IsSite: boolean;
};
```

### T-SiteConfiguration

```ts
type SiteConfiguration = {
  IsFronterUpgradedSite: boolean;
  IsParentAppEnabled: boolean;
  OrgApiBaseUrl: string;
  CustomerId: number;
  Title: string;
  ShortName: string;
  CultureName: string;
  BaseUrl: string;
  IsPersonalRestApiEnabled: boolean;
  ShowCustomerInDropdownList: boolean;
  CountryCode: string;
  StateCode: string;
  Segment: number;
};
```

### T-OAuthCallback

```ts
type OAuthCallback = {
  code: string;
  state: string;
};
```

### T-OAuthTokenResponse

```ts
type OAuthTokenResponse = {
  access_token: string;
  token_type?: string;
  refresh_token: string;
  expires_in?: number;
};
```

### T-SSOUrlResponse

```ts
type SSOUrlResponse = {
  Url: string;
};
```

## People and profile

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`CurrentPerson`](#t-currentperson) | Current-person profile and capability flags | [`GETcurrentUser.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/person/GETcurrentUser.ts) |
| [`Person`](#t-person) | `PersonSimple` | [`GETperson.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/person/GETperson.ts) |
| [`PersonRelations`](#t-personrelations) | Array of `Relation` | [`GETpersonsRelations.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/person/GETpersonsRelations.ts) |
| [`ProfileImageUpdateResponse`](#t-profileimageupdateresponse) | `success`, `message` | [`POSTpersonUpdateProfileImage.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/person/POSTpersonUpdateProfileImage.ts) |

### T-CurrentPerson

```ts
type CurrentPerson = {
  PersonId: number;
  FirstName: string;
  LastName: string;
  FullName: string;
  Language: string;
  ProfileImageUrl: string;
  iCalUrl: string;
  CanAccessMessageSystem: boolean;
  CanAccessCalendar: boolean;
  CanAccessPersonalSettings: boolean;
  CanAccessInstantMessageSystem: boolean;
  TimeZoneId: string;
  Use12TimeFormat: boolean;
  SyncKey: string;
  CanAccessCourse: boolean;
  iCalFavoriteOnlyUrl: string;
  HasHigherEducationLanguage: boolean;
};
```

### T-Person

```ts
type Person = PersonSimple; // Vendor entity; see linked source model.
```

### T-PersonRelations

```ts
type PersonRelations = Relation[]; // Vendor entity; see linked source model.
```

### T-ProfileImageUpdateResponse

```ts
type ProfileImageUpdateResponse = {
  success: boolean;
  message: string;
};
```

## Courses and course cards

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`CoursesV3Response`](#t-coursesv3response) | Paged `PersonCourseCardData` | [`GETcoursesv3.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcoursesv3.ts) |
| [`CourseResponse`](#t-courseresponse) | `Course` | [`GETcourseBasic.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseBasic.ts) |
| [`CourseCardsResponse`](#t-coursecardsresponse) | Paged `CourseCard` | [`GETstarredCourses.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/course-cards/GETstarredCourses.ts) |
| [`CourseCardSettings`](#t-coursecardsettings) | `ItslearningRestApiEntitiesCourseCardSettings` | [`GETcourseCardSettings.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/course-cards/GETcourseCardSettings.ts) |
| [`CourseCardRankUpdateResponse`](#t-coursecardrankupdateresponse) | HTTP response object | [`POSTcourseCardsRank.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/course-cards/POSTcourseCardsRank.ts) |
| [`CourseFavoriteUpdateResponse`](#t-coursefavoriteupdateresponse) | HTTP response object | [`PUTcourseFavorite.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/PUTcourseFavorite.ts) |
| [`CourseFeatures`](#t-coursefeatures) | Named feature tree | [`GETcourseFeatures.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/course-features/GETcourseFeatures.ts) |
| [`CourseParticipantsResponse`](#t-courseparticipantsresponse) | Paged `CourseParticipant` | [`GETcourseParticipants.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseParticipants.ts) |
| [`CourseGrades`](#t-coursegrades) | Assessment items, scales and score flag | [`GETcourseGrades.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseGrades.ts) |

### T-CoursesV3Response

```ts
type CoursesV3Response = Page<PersonCourseCardData>;
```

### T-CourseResponse

```ts
type CourseResponse = Course; // Vendor entity; see linked source model.
```

### T-CourseCardsResponse

```ts
type CourseCardsResponse = Page<CourseCard>;
```

Starred and unstarred endpoints return this same response type.

### T-CourseCardSettings

```ts
type CourseCardSettings = ItslearningRestApiEntitiesCourseCardSettings; // Vendor entity.
```

GET returns this type; POST accepts the same shape and returns this type.

### T-CourseCardRankUpdateResponse

```ts
type CourseCardRankUpdateResponse = HttpResponseMessage;
```

### T-CourseFavoriteUpdateResponse

```ts
type CourseFavoriteUpdateResponse = HttpResponseMessage;
```

### T-CourseFeatures

```ts
type CourseFeatures = {
  Name: string;
  Url: string;
  Features: {
    Name: string;
    Url: string;
    Features: unknown;
  }[];
};
```

### T-CourseParticipantsResponse

```ts
type CourseParticipantsResponse = Page<CourseParticipant>;
```

### T-CourseGrades

```ts
type CourseGrades = {
  AssessmentRecordItems: AssessmentRecordItem[];
  AssessmentRecordItemsCount: number;
  FinalAssessmentRecordItems: AssessmentRecordItem[];
  AssessmentScales: AssessmentScale[];
  IsScoreInUse: boolean;
};
```

## Course resources and files

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`CourseResourcesResponse`](#t-courseresourcesresponse) | `{Resources: EntityList<CourseResource>, AddElementUrl}` | [`GETcourseRootResources.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseRootResources.ts) |
| [`ExtendedCourseResourcesResponse`](#t-extendedcourseresourcesresponse) | Paged `CourseResource` | [`POSTcourseAllResources.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/POSTcourseAllResources.ts) |
| [`CourseResourceSearchResponse`](#t-courseresourcesearchresponse) | `{Resources: EntityList<CourseResource>, AddElementUrl}` | [`GETcourseResourcesBySearch.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseResourcesBySearch.ts) |
| [`CourseResourceInfo`](#t-courseresourceinfo) | `CourseResourceWithRole` | [`GETcourseResourceInfo.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseResourceInfo.ts) |
| [`LastUpdatedCourseResources`](#t-lastupdatedcourseresources) | `EntityList<CourseResource>` | [`GETcourseLastThreeUpdatedResources.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseLastThreeUpdatedResources.ts) |
| [`BulletinElementsResponse`](#t-bulletinelementsresponse) | Paged `ElementLink` | [`GETlightbulletinResources.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/lightbulletin/GETlightbulletinResources.ts) |
| [`SSOUrlResponse`](#t-ssourlresponse) | `{Url: string}` | [`GETssoUrl.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/sso/GETssoUrl.ts) |
| [`FileRepository`](#t-filerepository) | File metadata and direct URL | [`resources.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/electron/services/itslearning/resources/resources.ts) |
| [`DownloadedFile`](#t-downloadedfile) | Bytes, file name, MIME type and size | [`resources.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/electron/services/itslearning/resources/resources.ts) |

### T-CourseResourcesResponse

```ts
type CourseResourcesResponse = {
  Resources: EntityList<CourseResource>;
  AddElementUrl: string;
};
```

Returned by both course-root and folder-resource GETs.

### T-ExtendedCourseResourcesResponse

```ts
type ExtendedCourseResourcesResponse = Page<CourseResource>;
```

### T-CourseResourceSearchResponse

```ts
type CourseResourceSearchResponse = CourseResourcesResponse;
```

### T-CourseResourceInfo

```ts
type CourseResourceInfo = CourseResourceWithRole; // Vendor entity; fields include course/resource metadata.
```

### T-LastUpdatedCourseResources

```ts
type LastUpdatedCourseResources = EntityList<CourseResource>;
```

### T-BulletinElementsResponse

```ts
type BulletinElementsResponse = Page<ElementLink>;
```

### T-FileRepository

```ts
type FileRepository = {
  fileId: string;
  bucket: string;
  filePath: string;
  fileName: string;
  fileSize: number;
  mimeType: string;
  created: string;
  createdPersonId: number;
  createdCustomerId: number;
  modified: string;
  modifiedPersonId: number;
  modifiedCustomerId: number;
  anonymousRead: boolean;
  isTempFile: boolean;
  directUrl: string;
  status: string;
};
```

### T-DownloadedFile

```ts
type DownloadedFile = {
  arrayBuffer: ArrayBuffer;
  size: number;
  name: string;
  type: string; // MIME type
};
```

The file-resource REST route itself returns `CourseResourceInfo`; downloads follow
SSO/browser redirects and return bytes, not a stable JSON response.

## Calendar and planner

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`CalendarEventsResponse`](#t-calendareventsresponse) | Paged `CalendarEventV2` | [`GETcalendarEvents.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/calendar/GETcalendarEvents.ts) |
| [`CalendarEvent`](#t-calendarevent) | Event detail record, bookings and links | [`GETcalenderEvent.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/calendar/GETcalenderEvent.ts) |
| [`CourseCalendarEventsResponse`](#t-coursecalendareventsresponse) | Paged `PersonalCalendarEvent` | [`GETcourseCalenderEvents.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseCalenderEvents.ts) |
| [`CoursePlansResponse`](#t-courseplansresponse) | Paged `PlannerPlanPreview` | [`GETcoursePlans.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcoursePlans.ts) |
| [`CoursePlanCounts`](#t-courseplancounts) | String counts for plans and topics | [`GETcoursePlansCount.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcoursePlansCount.ts) |
| [`CoursePlanPage`](#t-courseplanpage) | Lowercase-keyed page of `Plan` | [`GETcoursePlansCurrent.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcoursePlansCurrent.ts) |
| [`CoursePlanTopics`](#t-courseplantopics) | Array of plan topics | [`GETcoursePlansTopics.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcoursePlansTopics.ts) |
| [`LegacyPlannerTopicList`](#t-legacyplannertopiclist) | Scraped topic summary objects | [`download-handler.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/electron/handlers/download-handler.ts) |
| [`LegacyPlannerElements`](#t-legacyplannerelements) | Scraped plan rows with resource/activity links | [`download-handler.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/electron/handlers/download-handler.ts) |

### T-CalendarEventsResponse

```ts
type CalendarEventsResponse = Page<CalendarEventV2>;
```

### T-CalendarEvent

```ts
type CalendarEvent = {
  EventUrl: string;
  HasMoreContent: boolean;
  Bookings: { Name: string }[];
  ElementLinks: ElementLink[];
  PlanLinks: PlanLink[];
  EventId: number;
  FromDate: string;
  ToDate: string;
  EventTitle: string;
  Description: string;
  ImportDescription: string;
  EventType: CalendarEventType;
  LocationId: number;
  LocationGroupId: number;
  LocationColor: string;
  LocationFillColor: string;
  LocationTitle: string;
  LocationFriendlyName: string;
  HidePersonalWordForPersonalEvent: boolean;
  AttendanceDetails: {
    KeepAttendancePageUrl: string;
    AttendanceStatistics: { Present: number; Absent: number; Excluded: number };
  };
};
```

### T-CourseCalendarEventsResponse

```ts
type CourseCalendarEventsResponse = Page<PersonalCalendarEvent>;
```

### T-CoursePlansResponse

```ts
type CoursePlansResponse = Page<PlannerPlanPreview>;
```

### T-CoursePlanCounts

```ts
type CoursePlanCounts = {
  allPlansCount: string;
  currentPlansCount: string;
  pastPlansCount: string;
  withoutDatePlansCount: string;
  topicsCount: string;
};
```

### T-CoursePlanPage

```ts
type CoursePlanPage = PageLowercase<Plan>;

type Plan = {
  id: number;
  isActive: boolean;
  title: string;
  url: string;
  description: string;
  displayDescription: string;
  isDescriptionPlainText: boolean;
  imageUrl: string;
  start: string;
  stop: string;
  activeFromDT: unknown;
  elements: ToolElement[];
  learningObjectives: unknown[];
  topic?: Topic;
  customFields: unknown;
  fields: unknown;
  orderNumber: number;
  orderNumberInTopic: number;
  pinned: boolean;
  classHours: number;
};

type ToolElement = {
  id: number;
  title: string;
  planPageUrl: string;
  url: string;
  type: string;
  typeName: string;
  learningToolId: number;
  isHomework: boolean;
  isActive: boolean;
  iconUrl: string;
  isResource: boolean;
  isCompleted: boolean;
  isFolder: boolean;
  doneCount: number;
  totalCount: number;
};

type Topic = {
  name: string;
  description: string;
  color: string;
  borderColor: unknown;
  id: number;
  url: string;
  planCount: number;
  start: unknown;
  stop: unknown;
  customFields: unknown;
};
```

The upstream author explicitly notes that these plan fields are inferred because the API
is not public.

### T-CoursePlanTopics

```ts
type CoursePlanTopics = Topic[];
```

### T-LegacyPlannerTopicList

```ts
type LegacyPlannerTopicList = {
  dataTopicId: number | string;
  planTitle: string;
  plansCount: number;
  fromDate: string | null;
  toDate: string | null;
  attributes: {
    id: string;
    class: string;
    "data-topic-id": string;
  };
}[];
```

### T-LegacyPlannerElements

```ts
type LegacyPlannerElements = {
  title: string;
  date: { from: Date | null; to: Date | null };
  description: string | null;
  resourcesAndActivities: {
    planId: string | undefined;
    elementId: string | undefined;
    link: string | undefined;
    title: string | undefined;
    parentFolder: string | undefined;
    img: string | undefined;
  }[];
}[];
```

`gridData` is scraped into `LegacyPlannerElements`; it is not returned as that JSON shape
directly by the legacy HTTP endpoint.

### T-LegacyPlannerForTopicResponse

```ts
type LegacyPlannerForTopicResponse = {
  gridData: string;
};
```

## Tasks and daily workflow

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`TasksResponse`](#t-tasksresponse) | Paged `Task` | [`GETpersonalTasks.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/tasks/GETpersonalTasks.ts) |
| [`FollowUpTasksResponse`](#t-followuptasksresponse) | Paged `FollowUpTask` | [`GETpersonalFollowUpTasks.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/tasks/GETpersonalFollowUpTasks.ts) |
| [`DailyWorkflowResponse`](#t-dailyworkflowresponse) | Paged `TaskDailyWorkflowSection` | [`GETpersonalTasklistDailyWorkflow.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/tasks/GETpersonalTasklistDailyWorkflow.ts) |
| [`CourseDailyWorkflowResponse`](#t-coursedailyworkflowresponse) | Paged workflow sections or tasks | [`GETcourseTasklistDailyWorkflow.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseTasklistDailyWorkflow.ts) |

### T-TasksResponse

```ts
type TasksResponse = Page<Task>;
```

### T-FollowUpTasksResponse

```ts
type FollowUpTasksResponse = Page<FollowUpTask>;
```

### T-DailyWorkflowResponse

```ts
type DailyWorkflowResponse = Page<TaskDailyWorkflowSection>;
```

### T-CourseDailyWorkflowResponse

```ts
type CourseDailyWorkflowResponse = Page<TaskDailyWorkflowSection>;
type CompletedCourseDailyWorkflowResponse = Page<TaskDailyWorkflow>;
type ViewAsCourseDailyWorkflowResponse = Page<TaskDailyWorkflowSection>;
```

## Notifications, course stream, and bulletins

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`TopMenuNotifications`](#t-topmenunotifications) | Array of top-menu notification entries | [`GETnotifcationsTopMenu.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/notifications/GETnotifcationsTopMenu.ts) |
| [`NotificationsResponse`](#t-notificationsresponse) | Paged `Notification` | [`GETnotifications.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/notifications/GETnotifications.ts) |
| [`NotificationElementsResponse`](#t-notificationelementsresponse) | Paged `ElementLink` | [`GETnotificationElements.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/notifications/GETnotificationElements.ts) |
| [`NotificationsStreamResponse`](#t-notificationsstreamresponse) | Paged `StreamItemV2` | [`GETnotificationsStream.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/notifications/GETnotificationsStream.ts) |
| [`CourseStreamResponse`](#t-coursestreamresponse) | Paged `StreamItemV2` | [`GETcourseNotifications.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseNotifications.ts) |
| [`CourseBulletinsResponse`](#t-coursebulletinsresponse) | Paged `LightBulletinV2` | [`GETlightbulletinsForCourse.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/lightbulletin-course/GETlightbulletinsForCourse.ts) |
| [`Bulletin`](#t-bulletin) | `LightBulletinV2` | [`GETbulletin.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/lightbulletin/GETbulletin.ts) |
| [`BulletinCommentsResponse`](#t-bulletincommentsresponse) | Paged `Comment` | [`GETlightbulletinAllComments.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/lightbulletin/GETlightbulletinAllComments.ts) |
| [`BulletinComment`](#t-bulletincomment) | `Comment` | [`POSTlightbulletinAddComment.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/lightbulletin/POSTlightbulletinAddComment.ts) |
| [`BulletinCommentUpdateResponse`](#t-bulletincommentupdateresponse) | HTTP response object | [`PUTlightbulletinUpdateComment.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/lightbulletin/PUTlightbulletinUpdateComment.ts) |
| [`BulletinSubscriptionResponse`](#t-bulletinsubscriptionresponse) | HTTP response object | [`PUTlightbulletinNotifications.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/lightbulletin/PUTlightbulletinNotifications.ts) |
| [`NotificationMutationResponse`](#t-notificationmutationresponse) | No structured body shape declared by the endpoint type | [`PUTnotificationsMarkAsRead.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/notifications/PUTnotificationsMarkAsRead.ts) |

### T-TopMenuNotifications

```ts
type TopMenuNotifications = {
  notificationId: number;
  text: string;
  notificationUrl: string;
  publishedDateTooltip: string;
  publishedDate: string;
  publishedBy: string;
  iconUrl: string;
  isRead: boolean;
}[];
```

### T-NotificationsResponse

```ts
type NotificationsResponse = Page<Notification>;
```

### T-NotificationElementsResponse

```ts
type NotificationElementsResponse = Page<ElementLink>;
```

### T-NotificationsStreamResponse

```ts
type NotificationsStreamResponse = Page<StreamItemV2>;
```

### T-CourseStreamResponse

```ts
type CourseStreamResponse = Page<StreamItemV2>;
```

### T-CourseBulletinsResponse

```ts
type CourseBulletinsResponse = Page<LightBulletinV2>;
```

### T-Bulletin

```ts
type Bulletin = LightBulletinV2;
```

### T-BulletinCommentsResponse

```ts
type BulletinCommentsResponse = Page<Comment>;
```

### T-BulletinComment

```ts
type BulletinComment = Comment;
```

### T-BulletinCommentUpdateResponse

```ts
type BulletinCommentUpdateResponse = HttpResponseMessage;
```

### T-BulletinSubscriptionResponse

```ts
type BulletinSubscriptionResponse = HttpResponseMessage;
```

### T-NotificationMutationResponse

```ts
type NotificationMutationResponse = unknown; // No response-body model is declared.
```

The add-comment endpoint returns `Comment`; update/delete/subscription endpoints are
declared as `HttpResponseMessage`. The body for add/update is
`UpdatableLightBulletinCommentUpdateV1`; subscription body is `{isSubscribed: boolean}`.

## Messages and instant messages

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`MessagesResponse`](#t-messagesresponse) | Paged regular message records | [`GETmessages.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages/GETmessages.ts) |
| [`MessageThreadsV2Response`](#t-messagethreadsv2response) | Paged `InstantMessageThread` | [`GETinstantMessagesv2.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages/GETinstantMessagesv2.ts) |
| [`MessageThreadsV3Response`](#t-messagethreadsv3response) | Thread page plus `HasMore` | [`GETinstantMessagesv3.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages/GETinstantMessagesv3.ts) |
| [`MessageThread`](#t-messagethread) | `InstantMessageThread` | [`GETinstantMessageThread.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages/GETinstantMessageThread.ts) |
| [`ThreadMessagesResponse`](#t-threadmessagesresponse) | Message entity list and `HasMore` | [`GETinstantMessagesForThread.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages/GETinstantMessagesForThread.ts) |
| [`MessageRecipients`](#t-messagerecipients) | Array of `InstantMessageRecipient` | [`GETinstantMessagesRecipientsSearch.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages/GETinstantMessagesRecipientsSearch.ts) |
| [`UnreadInstantMessageCount`](#t-unreadinstantmessagecount) | Number | [`GETunreadInstantMessagesCount.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages/GETunreadInstantMessagesCount.ts) |
| [`SentMessageThread`](#t-sentmessagethread) | `InstantMessageThread` | [`POSTinstantMessagev2.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages/POSTinstantMessagev2.ts) |
| [`MessageAttachmentResponse`](#t-messageattachmentresponse) | Array of string pairs | [`POSTmessageAttachment.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages/POSTmessageAttachment.ts) |
| [`MessageMutationResponse`](#t-messagemutationresponse) | No structured body declared for thread edits/deletes/restore | Endpoint type definitions in [`messages`](https://github.com/DanielZ1337/ITSDU/tree/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/messages) |

### T-MessagesResponse

```ts
type MessagesResponse = Page<{
  MessageId: number;
  From: PersonSimple;
  DateReceived: Date;
  Subject: string;
  PreviewText: string;
  MessageUrl: string;
  ContentUrl: string;
  HasAttachments: boolean;
  IsRead: boolean;
  IsForwarded: boolean;
  LastForwardedDate: Date;
  IsReplied: boolean;
  LastRepliedDate: Date;
}>;
```

### T-MessageThreadsV2Response

```ts
type MessageThreadsV2Response = Page<InstantMessageThread>;
```

### T-MessageThreadsV3Response

```ts
type MessageThreadsV3Response = {
  Threads: Page<InstantMessageThread>;
  HasMore: boolean;
};
```

### T-MessageThread

```ts
type MessageThread = InstantMessageThread;
```

### T-ThreadMessagesResponse

```ts
type ThreadMessagesResponse = {
  Messages: EntityList<InstantMessage>;
  HasMore: boolean;
};
```

### T-MessageRecipients

```ts
type MessageRecipients = InstantMessageRecipient[];
```

### T-UnreadInstantMessageCount

```ts
type UnreadInstantMessageCount = number;
```

### T-SentMessageThread

```ts
type SentMessageThread = InstantMessageThread;
```

### T-MessageAttachmentResponse

```ts
type MessageAttachmentResponse = {
  m_Item1: string;
  m_Item2: string;
}[];
```

### T-MessageMutationResponse

```ts
type MessageMutationResponse = void; // No response-body type declared by ITSDU.
```

## External and ITSDU-owned integrations

These are catalogued in the main guide for context but are not itslearning API responses.

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`LinkPreview`](#t-linkpreview) | Iframely metadata and links | [`GETLinkOGPreview.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/extra/GETLinkOGPreview.ts) |
| [`CheckFileResponse`](#t-checkfileresponse) | File existence metadata | [`GETcheckElementID.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/AI/GETcheckElementID.ts) |
| [`PreviousChatsResponse`](#t-previouschatsresponse) | Paged file/chat index records | [`GETpreviousChats.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/AI/GETpreviousChats.ts) |
| [`PreviousMessagesResponse`](#t-previousmessagesresponse) | Paged chat messages | [`GETpreviousMessages.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/AI/GETpreviousMessages.ts) |
| [`AIMessageResponse`](#t-aimessageresponse) | No response body type declared | [`POSTnewAIMessage.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/AI/POSTnewAIMessage.ts) |

### T-LinkPreview

```ts
type LinkPreview = {
  meta: {
    description: string;
    title: string;
    site: string;
    author: string;
    keywords: string;
    canonical: string;
  };
  links: {
    thumbnail: { href: string; type: string; rel: string[]; media: { width: number; height: number } }[];
    icon: { href: string; rel: string[]; type: string; media: { width: number; height: number } }[];
  };
  rel: [];
};
```

### T-CheckFileResponse

```ts
type CheckFileResponse = {
  files: { elementId: number; timestamp: unknown; filename: string | null }[];
  pageIndex: number;
  pageSize: number;
};
```

This endpoint is hosted by ITSDU, not itslearning.

### T-PreviousChatsResponse

```ts
type PreviousChatsResponse = {
  files: { elementId: number; timestamp: Date; filename: string | null }[];
  pageIndex: number;
  pageSize: number;
  totalFiles: number;
};
```

### T-PreviousMessagesResponse

```ts
type PreviousMessagesResponse = {
  previousMessages: {
    id: number;
    content: string;
    userId: number;
    elementId: number;
    role: "user" | "system";
    timestamp: Date;
  }[];
  totalMessages: number;
  pageSize: number;
  pageIndex: number;
};
```

### T-AIMessageResponse

```ts
type AIMessageResponse = unknown; // The caller declares no response type.
```

## Opaque vendor entities

The following named entities are referenced by endpoint response types. ITSDU declares
their fields in shared `utils/` models rather than repeating them in each endpoint
definition. Their exact shapes can be followed from this
[upstream entity-model directory](https://github.com/DanielZ1337/ITSDU/tree/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/utils):

`PersonSimple`, `Relation`, `Course`, `PersonCourseCardData`, `CourseCard`,
`CourseCardSettingsEntity`, `CourseParticipant`, `AssessmentRecordItem`, `AssessmentScale`,
`CourseResource`, `CourseResourceWithRole`, `ElementLink`, `CalendarEventV2`,
`PersonalCalendarEvent`, `PlanLink`, `CalendarEventType`, `PlannerPlanPreview`, `Task`,
`FollowUpTask`, `TaskDailyWorkflowSection`, `TaskDailyWorkflow`, `Notification`,
`StreamItemV2`, `LightBulletinV2`, `Comment`, `UpdatableLightBulletinCommentUpdateV1`,
`HttpResponseMessage`, `InstantMessageThread`, `InstantMessage`, and
`InstantMessageRecipient`.

`void` and `unknown` are deliberate where the endpoint definition does not declare a
response schema. They should not be read as a claim that the server returns no data.
