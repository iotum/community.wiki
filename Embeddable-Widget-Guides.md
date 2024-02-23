## 9.0 Web SDK - Embedding  into Your App

You can embed Callbridge services in your own web application or native mobile application.

**See usage information on our Github wiki** - https://github.com/iotum/callbridge-js/tree/main/wiki

Install our NPM package -> https://www.npmjs.com/package/@iotum/callbridge-js 

See manual installation instructions here -> https://github.com/iotum/callbridge-js/blob/main/README.md

You can embed many of the pages visible into your web application using our JavaScript SDK. **Please contact us beforehand so that we can authorize your domains to host our pages.** 

You can embed the following components into your own mobile or web application:
* Meeting Room: Used for video meetings and calling
* Secure Team Messaging: Used for offline chat communications
* Drive: Used for storage of recordings and files
* Contacts: Used to manage your address book, and initiate calling or messaging.


## 9.1 Integrating the Meeting Room Widget

Using a conference room url obtained from [8.1 Schedule Conference](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=in%20the%20series.-,8.1%20Schedule%20Conference,-ResellerAdmin/CompanyAdmin), [8.2 Create Reservationless Conference](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=of%20these%20responses.-,8.2%20Create%20Reservationless%20Conference,-ResellerAdmin/CompanyAdmin) or from the Host Account created using [6.1 Create Host Account](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=and%20conference%20calls.-,6.1%20Create%20Host%20Account,-ResellerAdmin/CompanyAdmin) you can direct your users into a video conference session.

There are two options for integration using our JavaScript SDK:
1. Embed the meeting room directly into a container element in your own web application.
2. Open conference url in a new browser tab or window.

Picking the best option depends on the user experience you are looking to create for your users.

One advantage of using a new browser tab is that it makes it easier to use the white labeled mobile and desktop applications we can provide for you.

See the full description of our [mobile and desktop application experience here](https://docs.google.com/document/d/e/2PACX-1vSz13i8qLxkKNofulMhwCTL_qTzJZmCEEVLNa5045Za0hjmACi7B38T6WJeDj0KsCrYDnYwkU5fO55e/pub)


For all Meeting options and usage of our JavaScript SDK see our Github wiki here - https://github.com/iotum/callbridge-js/blob/main/wiki/classes/Meeting.md
