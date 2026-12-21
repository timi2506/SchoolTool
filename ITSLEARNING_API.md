# itslearning API usage in SchoolTool

This page documents the itslearning endpoints that SchoolTool currently calls. It is an
inventory of what is implemented in this repository, not a complete list of the itslearning
API. Endpoint paths and response fields below are based on the app's current code and may
change.

## Overview

SchoolTool uses itslearning's REST API to:

1. List sites so a user can choose their school.
2. Sign in with OAuth 2.0 and exchange or refresh tokens.
3. Read the signed-in user's name.
4. Request a single-sign-on (SSO) URL to open an itslearning page in the app's web view.

For site-specific endpoints, `{baseURL}` is the `BaseUrl` returned by site discovery and
stored for the selected account. Requests use HTTPS as supplied by that site.

## Endpoints

### Discover sites

`GET https://itslearning.itslearning.com/restapi/sites/all/v1/`

- Authentication: none is attached by SchoolTool.
- Accept header: `application/json`.
- Response: an object with `EntityArray`, an array of sites. SchoolTool reads each site's
  `CustomerId`, `Title`, `ShortName`, and `BaseUrl`.
- Used when: presenting the site picker during account setup.

### Start OAuth sign-in

`GET {baseURL}/oauth2/authorize.aspx`

SchoolTool opens this URL in an `ASWebAuthenticationSession`. Its query parameters are:

| Parameter | Value |
| --- | --- |
| `client_id` | `10ae9d30-1853-48ff-81cb-47b58a325685` |
| `state` | A randomly generated value |
| `response_type` | `code` |
| `scope` | The literal value `SCOPE` in the current implementation |
| `redirect_uri` | `itsl-itslearning://login` |

The app expects the authentication callback to use the `itsl-itslearning` scheme and
contain `code` and `state` query parameters. The callback scheme is also registered in
`SchoolTool/Info.plist`.

### Exchange or refresh an access token

`POST {baseURL}/restapi/oauth2/token`

Both operations use `Content-Type: application/x-www-form-urlencoded` and the same endpoint.
SchoolTool currently sends these form fields:

| Operation | Form fields |
| --- | --- |
| Authorization-code exchange | `grant_type=authorization_code`, `client_id`, `code` |
| Refresh | `grant_type=refresh_token`, `client_id`, `refresh_token` |

The expected response fields are `access_token`, `token_type`, `expires_in`, and
`refresh_token`. The app calculates the token's expiry from the time it receives the
response plus `expires_in`.

Access tokens are kept in the platform Keychain. When a stored token has expired, SchoolTool
attempts a refresh before making an authenticated API request.

### Get the current person

`GET {baseURL}/restapi/personal/person/v1`

- Authentication: `Authorization: {token_type} {access_token}`.
- Accept header: `application/json`.
- Response fields used: `PersonId`, `FullName`, `FirstName`, and `LastName`.
- Used when: setting the display name for a newly added account. If this request fails,
  account setup currently falls back to the site's title as the display name.

### Get an SSO URL

`GET {baseURL}/restapi/personal/sso/url/v1?url={encoded itslearning URL}`

- Authentication: `Authorization: {token_type} {access_token}`.
- Accept header: `application/json`.
- Query parameter: `url` contains the fully encoded destination URL.
- Response field used: `Url`, the SSO URL returned by itslearning.
- Used when: opening the itslearning home page or an itslearning link in SchoolTool's web
  view.

## Request and error handling

All these requests go through the same network helper. A `401` response is treated as an
authentication-required error; other non-2xx responses are treated as bad server responses.
Successful responses are decoded using the response shapes described above.

## Source of truth

The implementation is in `Shared/ItslearningManager.swift`. The sign-in and account setup
flow is in `Shared/ItslearningViews.swift`. Check those files before relying on this page as
an up-to-date API contract.
