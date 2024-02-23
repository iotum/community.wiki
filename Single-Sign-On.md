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
