# itslearning API response types

This is the response-type companion to [`ITSLEARNING_API.md`](../ITSLEARNING_API.md).
Type names and known fields are taken from ITSDU's API type definitions at commit
[`32821814ee68f7bc7fdb39ff90a892f235d0914a`](https://github.com/DanielZ1337/ITSDU/tree/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types).

These are observed client types, not guarantees about every itslearning installation.
`Any` means the repository imports a vendor entity whose complete fields are not
declared inline in the endpoint type. Consult the linked upstream definition for its
current structural model. An endpoint that does not return a useful body is marked `Void`;
the service may still send an empty success response or an HTTP status body. These are
illustrative Swift-like schemas; `?` means the field may be absent or null in the source
shape. Live responses can omit fields that ITSDU's static types mark as required; observed
omissions are marked optional here. `Any` fields are intentionally opaque and are not
directly `Decodable`.

## Shared response helpers

```swift
struct Page<Element: Decodable>: Decodable {
  let EntityArray: [Element]
  let Total: Int
  let CurrentPageIndex: Int
  let PageSize: Int
}

struct PageLowercase<Element: Decodable>: Decodable {
  let entityArray: [Element]
  let total: Int
  let currentPageIndex: Int
  let pageSize: Int
}

struct EntityList<Element: Decodable>: Decodable {
  let EntityArray: [Element]
}

typealias HttpResponseMessage = Any // .NET response envelope; its fields are not modeled here.
```

<a id="t-resourcepageresponse"></a>
### ResourcePageResponse

```swift
typealias ResourcePageResponse = String // HTML loaded through the authenticated browser session.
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

<a id="t-organisationdirectoryresponse"></a>
### OrganisationDirectoryResponse

```swift
typealias OrganisationDirectoryResponse = Page<Organisation>
```

<a id="t-organisation"></a>
### Organisation

```swift
struct Organisation: Decodable {
  let CustomerId: Int
  let SiteName: String
  let SchoolName: String
  let IsSite: Bool
}
```

<a id="t-siteconfiguration"></a>
### SiteConfiguration

```swift
struct SiteConfiguration: Decodable {
  let IsFronterUpgradedSite: Bool
  let IsParentAppEnabled: Bool
  let OrgApiBaseUrl: String
  let CustomerId: Int
  let Title: String
  let ShortName: String
  let CultureName: String
  let BaseUrl: String
  let IsPersonalRestApiEnabled: Bool
  let ShowCustomerInDropdownList: Bool
  let CountryCode: String
  let StateCode: String
  let Segment: Int
}
```

<a id="t-oauthcallback"></a>
### OAuthCallback

```swift
struct OAuthCallback: Decodable {
  let code: String
  let state: String
}
```

<a id="t-oauthtokenresponse"></a>
### OAuthTokenResponse

```swift
struct OAuthTokenResponse: Decodable {
  let access_token: String
  let token_type: String?
  let refresh_token: String
  let expires_in: Int?
}
```

<a id="t-ssourlresponse"></a>
### SSOUrlResponse

```swift
struct SSOUrlResponse: Decodable {
  let Url: String
}
```

## People and profile

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`CurrentPerson`](#t-currentperson) | Current-person profile and capability flags | [`GETcurrentUser.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/person/GETcurrentUser.ts) |
| [`Person`](#t-person) | `PersonSimple` | [`GETperson.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/person/GETperson.ts) |
| [`PersonRelations`](#t-personrelations) | Array of `Relation` | [`GETpersonsRelations.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/person/GETpersonsRelations.ts) |
| [`ProfileImageUpdateResponse`](#t-profileimageupdateresponse) | `success`, `message` | [`POSTpersonUpdateProfileImage.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/person/POSTpersonUpdateProfileImage.ts) |

<a id="t-currentperson"></a>
### CurrentPerson

```swift
struct CurrentPerson: Decodable {
  let PersonId: Int
  let FirstName: String
  let LastName: String
  let FullName: String
  let Language: String
  let ProfileImageUrl: String
  let iCalUrl: String
  let CanAccessMessageSystem: Bool
  let CanAccessCalendar: Bool
  let CanAccessPersonalSettings: Bool
  let CanAccessInstantMessageSystem: Bool
  let TimeZoneId: String
  let Use12TimeFormat: Bool?
  let SyncKey: String
  let CanAccessCourse: Bool
  let iCalFavoriteOnlyUrl: String
  let HasHigherEducationLanguage: Bool
}
```

`Use12TimeFormat` is optional even though ITSDU's TypeScript type declares it required:
live itslearning responses have been observed omitting this key, which otherwise causes
`DecodingError.keyNotFound`.

<a id="t-person"></a>
### Person

```swift
typealias Person = PersonSimple // Vendor entity; see linked source model.
```

<a id="t-personrelations"></a>
### PersonRelations

```swift
typealias PersonRelations = [Relation] // Vendor entity; see linked source model.
```

<a id="t-profileimageupdateresponse"></a>
### ProfileImageUpdateResponse

```swift
struct ProfileImageUpdateResponse: Decodable {
  let success: Bool
  let message: String
}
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

<a id="t-coursesv3response"></a>
### CoursesV3Response

```swift
typealias CoursesV3Response = Page<PersonCourseCardData>
```

<a id="t-courseresponse"></a>
### CourseResponse

```swift
typealias CourseResponse = Course // Vendor entity; see linked source model.
```

<a id="t-coursecardsresponse"></a>
### CourseCardsResponse

```swift
typealias CourseCardsResponse = Page<CourseCard>
```

Starred and unstarred endpoints return this same response type.

<a id="t-coursecardsettings"></a>
### CourseCardSettings

```swift
typealias CourseCardSettings = ItslearningRestApiEntitiesCourseCardSettings // Vendor entity.
```

GET returns this type; POST accepts the same shape and returns this type.

<a id="t-coursecardrankupdateresponse"></a>
### CourseCardRankUpdateResponse

```swift
typealias CourseCardRankUpdateResponse = HttpResponseMessage
```

<a id="t-coursefavoriteupdateresponse"></a>
### CourseFavoriteUpdateResponse

```swift
typealias CourseFavoriteUpdateResponse = HttpResponseMessage
```

<a id="t-coursefeatures"></a>
### CourseFeatures

```swift
struct CourseFeatures: Decodable {
  let Name: String
  let Url: String
  let Features: [CourseFeature]
}

struct CourseFeature: Decodable {
    let Name: String
    let Url: String
    let Features: Any
}
```

<a id="t-courseparticipantsresponse"></a>
### CourseParticipantsResponse

```swift
typealias CourseParticipantsResponse = Page<CourseParticipant>
```

<a id="t-coursegrades"></a>
### CourseGrades

```swift
struct CourseGrades: Decodable {
  let AssessmentRecordItems: [AssessmentRecordItem]
  let AssessmentRecordItemsCount: Int
  let FinalAssessmentRecordItems: [AssessmentRecordItem]
  let AssessmentScales: [AssessmentScale]
  let IsScoreInUse: Bool
}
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
| [`SSOUrlResponse`](#t-ssourlresponse) | `Url: String` | [`GETssoUrl.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/sso/GETssoUrl.ts) |
| [`FileRepository`](#t-filerepository) | File metadata and direct URL | [`resources.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/electron/services/itslearning/resources/resources.ts) |
| [`DownloadedFile`](#t-downloadedfile) | Bytes, file name, MIME type and size | [`resources.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/electron/services/itslearning/resources/resources.ts) |

<a id="t-courseresourcesresponse"></a>
### CourseResourcesResponse

```swift
struct CourseResourcesResponse: Decodable {
  let Resources: EntityList<CourseResource>
  let AddElementUrl: String
}
```

Returned by both course-root and folder-resource GETs.

<a id="t-extendedcourseresourcesresponse"></a>
### ExtendedCourseResourcesResponse

```swift
typealias ExtendedCourseResourcesResponse = Page<CourseResource>
```

<a id="t-courseresourcesearchresponse"></a>
### CourseResourceSearchResponse

```swift
typealias CourseResourceSearchResponse = CourseResourcesResponse
```

<a id="t-courseresourceinfo"></a>
### CourseResourceInfo

```swift
typealias CourseResourceInfo = CourseResourceWithRole // Vendor entity; fields include course/resource metadata.
```

<a id="t-lastupdatedcourseresources"></a>
### LastUpdatedCourseResources

```swift
typealias LastUpdatedCourseResources = EntityList<CourseResource>
```

<a id="t-bulletinelementsresponse"></a>
### BulletinElementsResponse

```swift
typealias BulletinElementsResponse = Page<ElementLink>
```

<a id="t-filerepository"></a>
### FileRepository

```swift
struct FileRepository: Decodable {
  let fileId: String
  let bucket: String
  let filePath: String
  let fileName: String
  let fileSize: Int
  let mimeType: String
  let created: String
  let createdPersonId: Int
  let createdCustomerId: Int
  let modified: String
  let modifiedPersonId: Int
  let modifiedCustomerId: Int
  let anonymousRead: Bool
  let isTempFile: Bool
  let directUrl: String
  let status: String
}
```

<a id="t-downloadedfile"></a>
### DownloadedFile

```swift
struct DownloadedFile {
  let arrayBuffer: Data
  let size: Int
  let name: String
  let type: String // MIME type
}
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

<a id="t-calendareventsresponse"></a>
### CalendarEventsResponse

```swift
typealias CalendarEventsResponse = Page<CalendarEventV2>
```

<a id="t-calendarevent"></a>
### CalendarEvent

```swift
struct CalendarEvent: Decodable {
  let EventUrl: String
  let HasMoreContent: Bool
  let Bookings: [Booking]
  let ElementLinks: [ElementLink]
  let PlanLinks: [PlanLink]
  let EventId: Int
  let FromDate: String
  let ToDate: String
  let EventTitle: String
  let Description: String
  let ImportDescription: String
  let EventType: CalendarEventType
  let LocationId: Int
  let LocationGroupId: Int
  let LocationColor: String
  let LocationFillColor: String
  let LocationTitle: String
  let LocationFriendlyName: String
  let HidePersonalWordForPersonalEvent: Bool
  let AttendanceDetails: AttendanceDetails
}

struct Booking: Decodable {
  let Name: String
}

struct AttendanceDetails: Decodable {
  let KeepAttendancePageUrl: String
  let AttendanceStatistics: AttendanceStatistics
}

struct AttendanceStatistics: Decodable {
  let Present: Int
  let Absent: Int
  let Excluded: Int
}
```

<a id="t-coursecalendareventsresponse"></a>
### CourseCalendarEventsResponse

```swift
typealias CourseCalendarEventsResponse = Page<PersonalCalendarEvent>
```

<a id="t-courseplansresponse"></a>
### CoursePlansResponse

```swift
typealias CoursePlansResponse = Page<PlannerPlanPreview>
```

<a id="t-courseplancounts"></a>
### CoursePlanCounts

```swift
struct CoursePlanCounts: Decodable {
  let allPlansCount: String
  let currentPlansCount: String
  let pastPlansCount: String
  let withoutDatePlansCount: String
  let topicsCount: String
}
```

<a id="t-courseplanpage"></a>
### CoursePlanPage

```swift
typealias CoursePlanPage = PageLowercase<Plan>

struct Plan: Decodable {
  let id: Int
  let isActive: Bool
  let title: String
  let url: String
  let description: String
  let displayDescription: String
  let isDescriptionPlainText: Bool
  let imageUrl: String
  let start: String
  let stop: String
  let activeFromDT: Any
  let elements: [ToolElement]
  let learningObjectives: [Any]
  let topic: Topic?
  let customFields: Any
  let fields: Any
  let orderNumber: Int
  let orderNumberInTopic: Int
  let pinned: Bool
  let classHours: Int
}

struct ToolElement: Decodable {
  let id: Int
  let title: String
  let planPageUrl: String
  let url: String
  let type: String
  let typeName: String
  let learningToolId: Int
  let isHomework: Bool
  let isActive: Bool
  let iconUrl: String
  let isResource: Bool
  let isCompleted: Bool
  let isFolder: Bool
  let doneCount: Int
  let totalCount: Int
}

struct Topic: Decodable {
  let name: String
  let description: String
  let color: String
  let borderColor: Any
  let id: Int
  let url: String
  let planCount: Int
  let start: Any
  let stop: Any
  let customFields: Any
}
```

The upstream author explicitly notes that these plan fields are inferred because the API
is not public.

<a id="t-courseplantopics"></a>
### CoursePlanTopics

```swift
typealias CoursePlanTopics = [Topic]
```

<a id="t-legacyplannertopiclist"></a>
### LegacyPlannerTopicList

```swift
struct LegacyPlannerTopic: Decodable {
  let dataTopicId: TopicID
  let planTitle: String
  let plansCount: Int
  let fromDate: String?
  let toDate: String?
  let attributes: Attributes
}

enum TopicID {
  case number(Int)
  case string(String)
}

struct Attributes: Decodable {
  let id: String
  let `class`: String
  let dataTopicId: String

  enum CodingKeys: String, CodingKey {
    case id
    case `class`
    case dataTopicId = "data-topic-id"
  }
}

typealias LegacyPlannerTopicList = [LegacyPlannerTopic]
```

<a id="t-legacyplannerelements"></a>
### LegacyPlannerElements

```swift
struct LegacyPlannerElement: Decodable {
  let title: String
  let date: PlannerDateRange
  let description: String?
  let resourcesAndActivities: [PlannerResourceActivity]
}

struct PlannerDateRange: Decodable {
  let from: Date?
  let to: Date?
}

struct PlannerResourceActivity: Decodable {
  let planId: String?
  let elementId: String?
  let link: String?
  let title: String?
  let parentFolder: String?
  let img: String?
}

typealias LegacyPlannerElements = [LegacyPlannerElement]
```

`gridData` is scraped into `LegacyPlannerElements`; it is not returned as that JSON shape
directly by the legacy HTTP endpoint.

<a id="t-legacyplannerfortopicresponse"></a>
### LegacyPlannerForTopicResponse

```swift
struct LegacyPlannerForTopicResponse: Decodable {
  let gridData: String
}
```

## Tasks and daily workflow

| Type | Shape observed in ITSDU | Source definition |
| --- | --- | --- |
| [`TasksResponse`](#t-tasksresponse) | Paged `Task` | [`GETpersonalTasks.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/tasks/GETpersonalTasks.ts) |
| [`FollowUpTasksResponse`](#t-followuptasksresponse) | Paged `FollowUpTask` | [`GETpersonalFollowUpTasks.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/tasks/GETpersonalFollowUpTasks.ts) |
| [`DailyWorkflowResponse`](#t-dailyworkflowresponse) | Paged `TaskDailyWorkflowSection` | [`GETpersonalTasklistDailyWorkflow.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/tasks/GETpersonalTasklistDailyWorkflow.ts) |
| [`CourseDailyWorkflowResponse`](#t-coursedailyworkflowresponse) | Paged workflow sections or tasks | [`GETcourseTasklistDailyWorkflow.ts`](https://github.com/DanielZ1337/ITSDU/blob/32821814ee68f7bc7fdb39ff90a892f235d0914a/src/types/api-types/courses/GETcourseTasklistDailyWorkflow.ts) |

<a id="t-tasksresponse"></a>
### TasksResponse

```swift
typealias TasksResponse = Page<Task>
```

<a id="t-followuptasksresponse"></a>
### FollowUpTasksResponse

```swift
typealias FollowUpTasksResponse = Page<FollowUpTask>
```

<a id="t-dailyworkflowresponse"></a>
### DailyWorkflowResponse

```swift
typealias DailyWorkflowResponse = Page<TaskDailyWorkflowSection>
```

<a id="t-coursedailyworkflowresponse"></a>
### CourseDailyWorkflowResponse

```swift
typealias CourseDailyWorkflowResponse = Page<TaskDailyWorkflowSection>
typealias CompletedCourseDailyWorkflowResponse = Page<TaskDailyWorkflow>
typealias ViewAsCourseDailyWorkflowResponse = Page<TaskDailyWorkflowSection>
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

<a id="t-topmenunotifications"></a>
### TopMenuNotifications

```swift
struct TopMenuNotification: Decodable {
  let notificationId: Int
  let text: String
  let notificationUrl: String
  let publishedDateTooltip: String
  let publishedDate: String
  let publishedBy: String
  let iconUrl: String
  let isRead: Bool
}

typealias TopMenuNotifications = [TopMenuNotification]
```

<a id="t-notificationsresponse"></a>
### NotificationsResponse

```swift
typealias NotificationsResponse = Page<Notification>
```

<a id="t-notificationelementsresponse"></a>
### NotificationElementsResponse

```swift
typealias NotificationElementsResponse = Page<ElementLink>
```

<a id="t-notificationsstreamresponse"></a>
### NotificationsStreamResponse

```swift
typealias NotificationsStreamResponse = Page<StreamItemV2>
```

<a id="t-coursestreamresponse"></a>
### CourseStreamResponse

```swift
typealias CourseStreamResponse = Page<StreamItemV2>
```

<a id="t-coursebulletinsresponse"></a>
### CourseBulletinsResponse

```swift
typealias CourseBulletinsResponse = Page<LightBulletinV2>
```

<a id="t-bulletin"></a>
### Bulletin

```swift
typealias Bulletin = LightBulletinV2
```

<a id="t-bulletincommentsresponse"></a>
### BulletinCommentsResponse

```swift
typealias BulletinCommentsResponse = Page<Comment>
```

<a id="t-bulletincomment"></a>
### BulletinComment

```swift
typealias BulletinComment = Comment
```

<a id="t-bulletincommentupdateresponse"></a>
### BulletinCommentUpdateResponse

```swift
typealias BulletinCommentUpdateResponse = HttpResponseMessage
```

<a id="t-bulletinsubscriptionresponse"></a>
### BulletinSubscriptionResponse

```swift
typealias BulletinSubscriptionResponse = HttpResponseMessage
```

<a id="t-notificationmutationresponse"></a>
### NotificationMutationResponse

```swift
typealias NotificationMutationResponse = Any // No response-body model is declared.
```

The add-comment endpoint returns `Comment`; update/delete/subscription endpoints are
declared as `HttpResponseMessage`. The body for add/update is
`UpdatableLightBulletinCommentUpdateV1`; subscription body is `{isSubscribed: Bool}`.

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

<a id="t-messagesresponse"></a>
### MessagesResponse

```swift
struct Message: Decodable {
  let MessageId: Int
  let From: PersonSimple
  let DateReceived: Date
  let Subject: String
  let PreviewText: String
  let MessageUrl: String
  let ContentUrl: String
  let HasAttachments: Bool
  let IsRead: Bool
  let IsForwarded: Bool
  let LastForwardedDate: Date
  let IsReplied: Bool
  let LastRepliedDate: Date
}

typealias MessagesResponse = Page<Message>
```

<a id="t-messagethreadsv2response"></a>
### MessageThreadsV2Response

```swift
typealias MessageThreadsV2Response = Page<InstantMessageThread>
```

<a id="t-messagethreadsv3response"></a>
### MessageThreadsV3Response

```swift
struct MessageThreadsV3Response: Decodable {
  let Threads: Page<InstantMessageThread>
  let HasMore: Bool
}
```

<a id="t-messagethread"></a>
### MessageThread

```swift
typealias MessageThread = InstantMessageThread
```

<a id="t-threadmessagesresponse"></a>
### ThreadMessagesResponse

```swift
struct ThreadMessagesResponse: Decodable {
  let Messages: EntityList<InstantMessage>
  let HasMore: Bool
}
```

<a id="t-messagerecipients"></a>
### MessageRecipients

```swift
typealias MessageRecipients = [InstantMessageRecipient]
```

<a id="t-unreadinstantmessagecount"></a>
### UnreadInstantMessageCount

```swift
typealias UnreadInstantMessageCount = Int
```

<a id="t-sentmessagethread"></a>
### SentMessageThread

```swift
typealias SentMessageThread = InstantMessageThread
```

<a id="t-messageattachmentresponse"></a>
### MessageAttachmentResponse

```swift
struct MessageAttachment: Decodable {
  let m_Item1: String
  let m_Item2: String
}

typealias MessageAttachmentResponse = [MessageAttachment]
```

<a id="t-messagemutationresponse"></a>
### MessageMutationResponse

```swift
typealias MessageMutationResponse = Void // No response-body type declared by ITSDU.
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

<a id="t-linkpreview"></a>
### LinkPreview

```swift
struct LinkPreview: Decodable {
  let meta: LinkPreviewMetadata
  let links: LinkPreviewLinks
  let rel: [Any]
}

struct LinkPreviewMetadata: Decodable {
  let description: String
  let title: String
  let site: String
  let author: String
  let keywords: String
  let canonical: String
}

struct LinkPreviewLinks: Decodable {
  let thumbnail: [LinkPreviewAsset]
  let icon: [LinkPreviewAsset]
}

struct LinkPreviewAsset: Decodable {
  let href: String
  let type: String
  let rel: [String]
  let media: LinkPreviewDimensions
}

struct LinkPreviewDimensions: Decodable {
  let width: Int
  let height: Int
}
```

<a id="t-checkfileresponse"></a>
### CheckFileResponse

```swift
struct CheckFileResponse: Decodable {
  let files: [CheckedFile]
  let pageIndex: Int
  let pageSize: Int
}

struct CheckedFile: Decodable {
  let elementId: Int
  let timestamp: Any
  let filename: String?
}
```

This endpoint is hosted by ITSDU, not itslearning.

<a id="t-previouschatsresponse"></a>
### PreviousChatsResponse

```swift
struct PreviousChatsResponse: Decodable {
  let files: [PreviousChat]
  let pageIndex: Int
  let pageSize: Int
  let totalFiles: Int
}

struct PreviousChat: Decodable {
  let elementId: Int
  let timestamp: Date
  let filename: String?
}
```

<a id="t-previousmessagesresponse"></a>
### PreviousMessagesResponse

```swift
struct PreviousMessagesResponse: Decodable {
  let previousMessages: [PreviousMessage]
  let totalMessages: Int
  let pageSize: Int
  let pageIndex: Int
}

struct PreviousMessage: Decodable {
  let id: Int
  let content: String
  let userId: Int
  let elementId: Int
  let role: MessageRole
  let timestamp: Date
}

enum MessageRole: String, Decodable {
  case user
  case system
}
```

<a id="t-aimessageresponse"></a>
### AIMessageResponse

```swift
typealias AIMessageResponse = Any // The caller declares no response type.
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

`Void` and `Any` are deliberate where the endpoint definition does not declare a
response schema. They should not be read as a claim that the server returns no data.
