# 10.0 Signing in on behalf of Hosts (SSO)

Using the host_id and login_token_public_key available from the hosts endpoints (section 6.0) you can log hosts into our application seamlessly, without presenting them with a login screen. Certain UI elements will be hidden from these users, such as the change password and change email address features. Please note that these endpoints should be visited directly by the host/user, not by your server. Therefore you don't have to provide the API authorization token obtained from 3.0.


## 10.1 SSO via POST or GET (current tab or new tab)

To SSO a host in the current browser tab or a new tab, have your page (in the client's browser) submit a POST request. Hyperlinks submit as GET so to make it a POST you will have to insert the link in a &lt;form> or as a javascript function on your page. 

Required parameters:



* **host_id**: The account number of the user, retrieved from host endpoints (section 6.0)
* **login_token_public_key: **A host-specific authorization token, retrieved from host endpoints (section 6.0)
* **redirect_url: **What page the user should land on after logging in. This could be the dashboard or a specific meeting room. Can be a relative URL.

Optional parameters:



* **after_call_url: **If provided, the user will redirect to the provided URL after exiting a call. If it's not within our domain, you must provide a full URL with scheme (http:// or https://)

**Post Example:**


```
POST "/auth"

Request body (application/json):
{
              "host_id": 8,
              "login_token_public_key": "a1b2c3d4e5f6",
              "redirect_url": "/conf/meetings/upcoming",
              "after_call_url": "https://en.wikipedia.org"
}
```


**GET Example:**


```
<a href="[your-domain].com/auth?host_id=8&login_token_public_key=a1b2c3d4e5f6&redirect_url=/conf/create" />
```



## 10.2 SSO via SDK

See SSO usage with the JS SDK on our Github wiki for Meeting Widgets, Dashboard Widgets like TeamChat, Contacts, Drive or our LIveStreaming widget:


    [https://github.com/iotum/callbridge-js/blob/main/wiki/README.md#widgetoptions](https://github.com/iotum/callbridge-js/blob/main/wiki/README.md#widgetoptions)

Please contact us before using this feature so that we can set up our response headers to properly authorize your host domains. To SSO through an iframe, use the /auth endpoint as the src attribute of the iframe.

Required parameters:



* **host_id**: The account number of the user, retrieved from host endpoints (section 6.0)
* **login_token_public_key: **A host-specific authorization token, retrieved from host endpoints (section 6.0)
* **redirect_url: **What page the user should land on after logging in. This could be the dashboard or a specific meeting room. Can be a relative URL.

Optional parameters:



* **after_call_url: **If provided, the user will redirect to the provided URL after exiting a call. If it's not within our domain, you must provide a full URL with scheme (http:// or https://)

**[Direct iframe insertion is now deprecated]**

**~~Example:~~**


```
<iframe allow="camera;microphone;fullscreen;display-capture" src="[your-domain].com/auth?host_id=8&login_token_public_key=a1b2c3d4e5f6&redirect_url=/conf/meetings/upcoming&after_call_url=https://en.wikipedia.org" />
```

# Signing Into Iotum using Partner Authority
**With the OpenID Connect protocol**

<img width="862" alt="image" src="https://github.com/iotum/community/assets/84786667/bc7fdca4-4e13-49e4-bb51-64fe397b3aa4">


### Important Goals

1. Gsuite like authentication experience for partners when Iotum Meetings is running on their own domain
2. Seamless authentication into Iotum Meetings for partners on a different domain
3. Standards based secure cross server authentication

### The OpenID Connect Protocol

- OpenID Connect is a combination of the Oauth2 communication protocol and the OpenID identity protocol.

[https://openid.net/connect/](https://openid.net/connect/)

- Oauth2 defines the expected request and response pattern, while OpenID defines the shape of the data that identifies the user.

[https://oauth.net/2/](https://oauth.net/2/)

- Using this standard gives both Iotum and our partners access to well-used and well-tested libraries, allowing us to implement cross-server authentication without reinventing the wheel.

### Generalized Flow

1. The partner provides Iotum an Oauth private key for backend communication
2. The partner will supply an authentication token for the user
3. Using that authentication token and the private key, our backend makes a signed request to obtain an Oauth access token
4. Using the access token, our backend retrieves the user's email address (a "grant") from the partner
5. Using that email address, we sign the user in

We intend to support several different scenarios that implement this flow, these are explained in detail below.

### Scenario A: User has no session active in the partner app, and visits Iotum Meetings

<img width="943" alt="image" src="https://github.com/iotum/community/assets/84786667/a97bfaca-7fce-4c74-8a58-28aa6ce75bb2">
<img width="442" alt="image" src="https://github.com/iotum/community/assets/84786667/85b0abec-2ce8-41ed-95fb-1832346781d5">

### Scenario B: User has a session active in the partner app, and visits Iotum Meetings

<img width="450" alt="image" src="https://github.com/iotum/community/assets/84786667/e590aed4-b6db-44bc-aaa4-029f1bf77eb8">

### Scenario C: User logs into the partner app and then clicks a link out to Iotum Meetings

<img width="732" alt="image" src="https://github.com/iotum/community/assets/84786667/40a95914-eb2c-4ad1-b3fa-85ed3a78195d">

### Scenario D: User visits Iotum Meetings with an active session

<img width="619" alt="image" src="https://github.com/iotum/community/assets/84786667/dc735822-4b3a-4af1-b8aa-b690d1c054e8">

### Scenario E: User with an active Iotum Meetings session linked from partner

<img width="644" alt="image" src="https://github.com/iotum/community/assets/84786667/7d8c7fbe-f249-41c9-a129-a66eb4012061">

### Scenario F: Embedding the Authentication Token in a Cookie

_Inspired by Google's implementation, this optional version is an adaptation from the OpenID Connect protocol. It can be used if the partner site and the Iotum Meetings app are on different subdomains of the same domain. This diagram is a variant of Scenario C but the domain level cookie could also be used for scenarios A and B._

**_Important: cookies should be flagged as secure and http only_**

<img width="692" alt="image" src="https://github.com/iotum/community/assets/84786667/d7887db4-2091-49eb-aba6-b3d3c7516b9e">

### User already signed into the partner application seamless navigation to Iotum Meetings


### Difference versus OpenID Connect

- User would not necessarily authorize UserInfo grants via a prompt. (“Allow Iotum Meetings to see your: Email”) It’s up to the partner to decide whether to present a prompt of this kind.

- When we call the partner's authentication endpoint, Iotum Meetings will not know anything about the user’s identity, since they have no session with us yet. If the user has a valid session in the partner app, the partner will determine their identity by examining the session. In the typical OpenID-connect flow, the authentication request includes a client_id to help the provider make this determination.



