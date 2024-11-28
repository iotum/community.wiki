# 10.0 Signing in on behalf of Hosts (SSO)

Using the host_id and login_token_public_key available from the hosts endpoints (section 6.0) you can log hosts into our application seamlessly, without presenting them with a login screen. Certain UI elements will be hidden from these users, such as the change password and change email address features. Please note that these endpoints should be visited directly by the host/user, not by your server. Therefore you don't have to provide the API authorization token obtained from 3.0.


## 10.1 SSO via POST or GET (current tab or new tab)

To SSO a host in the current browser tab or a new tab, have your page (in the client's browser) submit a POST request. Hyperlinks submit as GET so to make it a POST you will have to insert the link in a &lt;form> or as a javascript function on your page. 

Required parameters:



* **host_id**: The account number of the user, retrieved from host endpoints (section 6.0)
* **login_token_public_key:** A host-specific authorization token, retrieved from host endpoints (section 6.0)
* **redirect_url:** What page the user should land on after logging in. This could be the dashboard or a specific meeting room. MUST be a relative URL and should be URL encoded.
  * **return_url:** If provided as an encoded URL parameter in **redirect_url**, a 'back' button will be rendered on their meeting dashboard that will redirect the browser to the url provided (http:// or https://)

Optional parameters:



* **after_call_url:** If provided, the user will redirect to the provided URL after exiting a call. If it's not within our domain, you must provide a full URL with scheme (http:// or https://)


**Post Example:**


```
POST "/auth"

Request body (application/json):
{
              "host_id": 8,
              "login_token_public_key": "a1b2c3d4e5f6",
              "redirect_url": "/conf/meetings/upcoming?return_url=https%3A%2F%2Fwww.iotum.com%3Furl%3Dparam",
              "after_call_url": "https://en.wikipedia.org",
}
```


**GET Example:**


```
<a href="[your-domain].com/auth?host_id=8&login_token_public_key=a1b2c3d4e5f6&redirect_url=%2Fconf%2Fmeetings%2Fupcoming%3Furl%3Dparam" />
<a href="[your-domain].com/auth?host_id=8&login_token_public_key=a1b2c3d4e5f6&redirect_url=%2Fconf%2Fmeetings%2Fupcoming%3Freturn_url%3Dhttps%253A%252F%252Fwww.iotum.com%253Furl%253Dparam" />
```



## 10.2 SSO via SDK

See SSO usage with the JS SDK on our Github wiki for Meeting Widgets, Dashboard Widgets like TeamChat, Contacts, Drive or our LiveStreaming widget:

[https://github.com/iotum/callbridge-js/blob/main/wiki/README.md#widgetoptions](https://github.com/iotum/callbridge-js/blob/main/wiki/README.md#widgetoptions)

Please contact us before using this feature so that we can set up our response headers to properly authorize your host domains. To SSO through an iframe, use the /auth endpoint as the src attribute of the iframe.

Required parameters:



* **host_id**: The account number of the user, retrieved from host endpoints (section 6.0)
* **login_token_public_key:** A host-specific authorization token, retrieved from host endpoints (section 6.0)
* **redirect_url:** What page the user should land on after logging in. This could be the dashboard or a specific meeting room. Can be a relative URL.

Optional parameters:



* **after_call_url:** If provided, the user will redirect to the provided URL after exiting a call. If it's not within our domain, you must provide a full URL with scheme (http:// or https://)

**[Direct iframe insertion is now deprecated]**

**~~Example:~~**


```
<iframe allow="camera;microphone;fullscreen;display-capture" src="[your-domain].com/auth?host_id=8&login_token_public_key=a1b2c3d4e5f6&redirect_url=/conf/meetings/upcoming&after_call_url=https://en.wikipedia.org" />
```

## 10.3 SSO into Mobile App via Deeplink
To SSO and login to our mobile app via a deeplink, render a link to `/mobile_auth` with valid SSO parameters for the user to tap and initiate a deeplink. In the case of the mobile app not already installed, the page will fallback to SSO via GET in section 10.1 and login the user in the mobile webview. Deeplink must be on the same subdomain and site domain for the login to be successful.

Required parameters:


* **host_id**: The account number of the user, retrieved from host endpoints (section 6.0)
* **login_token_public_key:** A host-specific authorization token, retrieved from host endpoints (section 6.0)
* **redirect_url:** What page the user should land on after logging in. This could be the dashboard or a specific meeting room. **Must be a relative URL**.

Optional parameters:


* **remember_me:** If optional provided value is `1`, the login credentials will be stored in a secure cookie instead of in the session

Link Example:
```
<a href="[your-subdomain].[your-domain].com/mobile_auth?host_id=8&login_token_public_key=a1b2c3d4e5f6&redirect_url=/conf/conferencescreate" />
```

# Open ID Connect Protocol
**Signing Into Iotum using Partner Authority**

<img width="862" alt="image" src="https://github.com/iotum/community/assets/84786667/bc7fdca4-4e13-49e4-bb51-64fe397b3aa4">


**Important Goals**

1. Gsuite like authentication experience for partners when Iotum Meetings is running on their own domain
2. Seamless authentication into Iotum Meetings for partners on a different domain
3. Standards based secure cross server authentication

**The OpenID Connect Protocol**

- OpenID Connect is a combination of the Oauth2 communication protocol and the OpenID identity protocol.

[https://openid.net/connect/](https://openid.net/connect/)

- Oauth2 defines the expected request and response pattern, while OpenID defines the shape of the data that identifies the user.

[https://oauth.net/2/](https://oauth.net/2/)

- Using this standard gives both Iotum and our partners access to well-used and well-tested libraries, allowing us to implement cross-server authentication without reinventing the wheel.

**Generalized Flow**

1. The partner provides Iotum an Oauth private key for backend communication
2. The partner will supply an authentication token for the user
3. Using that authentication token and the private key, our backend makes a signed request to obtain an Oauth access token
4. Using the access token, our backend retrieves the user's email address (a "grant") from the partner
5. Using that email address, we sign the user in

We intend to support several different scenarios that implement this flow, these are explained in detail below.

***

**Scenario A: User has no session active in the partner app, and visits Iotum Meetings**

<img width="943" alt="image" src="https://github.com/iotum/community/assets/84786667/a97bfaca-7fce-4c74-8a58-28aa6ce75bb2">
<img width="442" alt="image" src="https://github.com/iotum/community/assets/84786667/85b0abec-2ce8-41ed-95fb-1832346781d5">

**Scenario B: User has a session active in the partner app, and visits Iotum Meetings**

<img width="450" alt="image" src="https://github.com/iotum/community/assets/84786667/e590aed4-b6db-44bc-aaa4-029f1bf77eb8">

**Scenario C: User logs into the partner app and then clicks a link out to Iotum Meetings**

<img width="732" alt="image" src="https://github.com/iotum/community/assets/84786667/40a95914-eb2c-4ad1-b3fa-85ed3a78195d">

**Scenario D: User visits Iotum Meetings with an active session**

<img width="619" alt="image" src="https://github.com/iotum/community/assets/84786667/dc735822-4b3a-4af1-b8aa-b690d1c054e8">

**Scenario E: User with an active Iotum Meetings session linked from partner**

<img width="644" alt="image" src="https://github.com/iotum/community/assets/84786667/7d8c7fbe-f249-41c9-a129-a66eb4012061">

**Scenario F: Embedding the Authentication Token in a Cookie**

_Inspired by Google's implementation, this optional version is an adaptation from the OpenID Connect protocol. It can be used if the partner site and the Iotum Meetings app are on different subdomains of the same domain. This diagram is a variant of Scenario C but the domain level cookie could also be used for scenarios A and B._

**_Important: cookies should be flagged as secure and http only_**

<img width="692" alt="image" src="https://github.com/iotum/community/assets/84786667/d7887db4-2091-49eb-aba6-b3d3c7516b9e">

**User already signed into the partner application seamless navigation to Iotum Meetings**


**Difference versus OpenID Connect**

- User would not necessarily authorize UserInfo grants via a prompt. (“Allow Iotum Meetings to see your: Email”) It’s up to the partner to decide whether to present a prompt of this kind.

- When we call the partner's authentication endpoint, Iotum Meetings will not know anything about the user’s identity, since they have no session with us yet. If the user has a valid session in the partner app, the partner will determine their identity by examining the session. In the typical OpenID-connect flow, the authentication request includes a client_id to help the provider make this determination.


# 12.0 OAuth

OAuth can be used with the Enterprise API so that an end user can authorize the application and a supplied token can be stored on the server for future use.

Typically a library is used to handle the OAuth process which involves:



1. Redirecting the user to the OAuth page
2. Receiving the confirmation that the user has authorized the application with an authorization code
3. Requesting the access token and refresh token from the service using the authorization code
4. Requesting new access tokens from the service using the refresh token


## 12.1 Data Required

To configure the application within the  system there are 2 pieces of information needed:


### 12.1.1 Service Name

This is the name displayed on the authorization page and should relate to your service, for example the Google Calendar service is configured for  and shown as:

<img width="599" alt="image" src="https://github.com/iotum/community/assets/84786667/22c58279-43ea-4e17-96b5-207851d36c9a">


In the above example the logo is set based on the domain being used and this will already be configured, the text is constructed based on:


<table>
  <tr>
   <td>Allow Google Calendar access to your account?
   </td>
   <td>The 'Google Calendar' is the service name and this should be set to the relevant name for your service.
   </td>
  </tr>
  <tr>
   <td>Google Calendar will be able to read your  meeting details.
   </td>
   <td>The Google Calendar service name is as above and the  will be replaced with the name configured in the database for your service.
   </td>
  </tr>
</table>



### 12.1.2 Callback URL

One or more callback URL must be supplied so that once the user has authorized the application they can be sent back to your application.

The callback URL is sent along with the authorization request and must match the one stored exactly otherwise the authorization will be rejected.


## 12.2 Supplied Data

Iotum will configure the application with the details above and supply the UID / client_id and secret to be used with the service.


## 12.3 Service URLs

The OAuth service uses these URLs:

(Note that the server name in each case is app. followed by the main domain of your partner conferencing application, and so may include an extra subdomain thus: app.meet.domain.com or app.portal.domain.com)


<table>
  <tr>
   <td>Authorize
   </td>
   <td>https://app.domain.com/oauth/authorize
   </td>
  </tr>
  <tr>
   <td>Token
   </td>
   <td>https://app.domain.com/oauth/token
   </td>
  </tr>
  <tr>
   <td>Revoke
   </td>
   <td>https://app.domain.com/oauth/revoke
   </td>
  </tr>
</table>



## 12.4 Authorization Parameters

Depending on the library being used different configuration may be required to set up the required parameters. The underlying request should contain the parameters:


<table>
  <tr>
   <td>client_id
   </td>
   <td>UID supplied by Iotum to identify your configuration
   </td>
  </tr>
  <tr>
   <td>redirect_uri
   </td>
   <td>The callback URL that was supplied to Iotum and configured within the application
   </td>
  </tr>
  <tr>
   <td>response_type
   </td>
   <td>code
   </td>
  </tr>
  <tr>
   <td>scope
   </td>
   <td>read write (<strong><em>space</em></strong>-delimited list)
   </td>
  </tr>
  <tr>
   <td>state
   </td>
   <td>Optional parameter which will be returned if you need to maintain some state data.
   </td>
  </tr>
</table>



## 12.5 Logging In and Authorizing

Once the library is configured calling the authorize method will direct the user to the oauth/authorize URL.

The first step is to log the user into the conference service through the usual login method, this example is from Iotum:

<img width="665" alt="image" src="https://github.com/iotum/community/assets/84786667/f651ff44-dffe-4e9f-a094-ac60eda187f8">

<img width="657" alt="image" src="https://github.com/iotum/community/assets/84786667/29cf4fb6-0487-42c4-9631-921e80a36b1f">

Once logged in the authorization screen will be displayed asking the user to Authorize access for the application.

<img width="640" alt="image" src="https://github.com/iotum/community/assets/84786667/f19abe37-713a-4ebc-a327-e06b4f96a8f5">

Clicking Authorize then redirects back to your application with the authorization code.

The library can then request the access and refresh tokens and store locally for use with the Enterprise API.


## 12.6 Supported Grant Types

The OAuth service supports:


### 12.6.1 Authorization Code Grant

Used when a client can securely store the client secret for example when the client runs on a server.


### 12.6.2 Implicit Grant

Used when a client cannot securely store the client secret for example when the client runs in a browser.

This flow returns the access token directly in the authorization response without the need to use the returned authorization code to request an access token.

For this mechanism the secret is not used and should not be stored in the application.


## 12.7 Using with the Enterprise API


### 12.7.1 Bearer Header

The Enterprise API accepts an auth_token parameter in the body of the request for normal authentication using user credentials to generate a short lived auth_token via an authenticate API request.

To use the OAuth credentials the authenticate request is not needed and the application can make calls by including a Bearer Authorization header instead:


```
    Authorization: Bearer 09ba487fc3df...
```


The API detects the Bearer hearer parameter and retrieves the authorization associated with the token from the database and provides access to the resources for the specific user and level.


### 12.7.2 Refresh Token

The OAuth access tokens are short lived and the refresh token may be needed to generate a new access token, the library should handle this automatically.

To get a new access token the library should make a call to the oauth/token URL with the same parameters as the original request to get an access token with the changes:

**grant_type**: refresh_token

**refresh_token**: The refresh token value received from the original authorization

This will return a new access token.


### 12.7.3 Invalid Token

The application will need to allow for authorizations being revoked which make the stored token details invalid, this will result in a 401 Unauthorized response from the API. In this situation the end user will need to re-authorize the application.


### 12.7.4 Example

As a somewhat more specific example of using OAuth with the Partner APIs:



1. The redirect_uri used in an initial OAuth with response_type=code gets redirected to with a code= querystring, the value of which can be used as follows:
2. POST to https://app.domain.tld/oauth/token with the following parameters:
* **code**: the code sent as a querystring to the redirect_uri in step 1
* **redirect_uri**: the same redirect_uri as configured for the application
* **client_id**: for your app, as previously shared with you, a string of digits and letters (and the same one used in your original OAuth request)
* **client_secret**: for your app, as previously shared with you
* **grant_type**: **authorization_code** (the string literal **authorization_code**)

    You'll get back a hash in JSON. The value you want is **access_token**. Save this value and then:

3. POST to https://app.domain.tld/enterprise_api/host/fetch, with no params or request body, but with the additional header: \
**Authorization: Bearer _access token_**, i.e. if the access_token you get from step 2 is **abcde12345**, add the HTTP header **Authorization: Bearer abcde12345**.

You'll get back a large JSON with many details of the host, as described above in **Section 6.2 Get Host Account Details**.


### 12.7.5 Using OpenID Connect

[Sign In Using OpenID Connect and Partner Authority](https://github.com/iotum/community/wiki/Single-Sign-On#open-id-connect-protocol)

**_Please contact us before using this feature to set up the integration and get details of additional request parameters._**



