Provisioning customers and their users is pretty straightforward using the APIs outlined in this document.  As described in the diagram above our platform starts with the Reseller; typically you are the Reseller.  If you have white label sub Resellers they are also Resellers on our platform. Below the Reseller there are Companies, these are your customers, and below companies there are meeting Hosts, they are the end users of the platform.  You can follow the 3 simple steps below to quickly provision users on your new white label and direct them to their meetings dashboard.

## User Account Setup
### Creating a company & subscribing to a plan
_Note: This step is only required when you have your own white labeled domain for your integration.  For developers integrating on callbrige.com you can skip this guide._
1. Somewhere in your admin interface would be a way to enable our video service for that customer/company.  You would call "Create Company" outlined in [4.1 Create a Company](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=the%20billing%20details.-,4.1%20Create%20a%20Company,-/enterprise_api/company/create).
2. Then you would subscribe to the company to a plan.  The plans simply define which features on the video platform are available to the meeting Host.  Plans can be completely customized for each Reseller.  Subscribing to a plan is done using [5.2 Create Subscription](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=add%2Don%20%5Bfalse%5D-,5.2%20Create%20Subscription,-ResellerAdmin/CompanyAdmin).
### Creating a meeting Host
1. Once the company has a subscription to a plan, then you can automatically or manually start creating meeting Hosts on our platform that belong to the company using [6.1 Create Host Account](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=and%20conference%20calls.-,6.1%20Create%20Host%20Account,-ResellerAdmin/CompanyAdmin). Once the Host is created you're ready to direct that user to their white labeled meetings dashboard.

Of course there are many more APIs and capabilities outlined in this document.  The above steps simply serve as a quick and easy way to get started.

## Video Meetings Quick Guide
If you have your own white label domain go to the white label [Quick Start Guide](https://github.com/iotum/community/wiki/White-Label-Quick-Start-Guide) steps for creating a company & subscribing to a plan and creating a meeting Host.  

If you are using the Iotum.com domain and embedding an Embedded Video Meeting into your application, you can skip that step and just follow the steps in this section.

1. Create a conference now or you can use our scheduling API:
   1. [8.2 Create Reservationless Conference](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=of%20these%20responses.-,8.2%20Create%20Reservationless%20Conference,-ResellerAdmin/CompanyAdmin) will create a conference that can be used immediately in your application
   1. [8.1 Schedule Conference](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=in%20the%20series.-,8.1%20Schedule%20Conference,-ResellerAdmin/CompanyAdmin) can be used to schedule the conference in the future.  This API will take care of sending email and calendar invitations and reminders.
   1. Optionally use secure_url or one_time_access_code options for greater security 
1. Use the conference url returned in step 1 to either pop the meeting out into a new browser tab or embed the conference into your application.
   1. [Callbridge.js WidgetOptions](https://github.com/iotum/callbridge-js/blob/main/wiki/README.md#meetingoptions).  The meeting SDK can also be used to pop the meeting out into a new tab from your JavaScript application.
1. Use the SDK events in [9.5 SDK Events and Actions](https://github.com/iotum/callbridge-js/blob/main/wiki/classes/Meeting.md) to dynamically update your UI based on meeting events.
1. Use web hooks described in the [JavaScript SDK wiki](https://github.com/iotum/callbridge-js/tree/main/wiki) to be notified on your server when the meeting:
   1. Starts
   1. Ends
   1. Recording is ready
   1. Transcript is ready
1. When the meeting is over you can retrieve all the meeting data using [8.4 Fetch Conference](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=for%20field%20details.-,8.4%20Fetch%20Conference,-ResellerAdmin/CompanyAdmin) including recordings, transcriptions, files shared and screen shots taken.  You can embed these items directly into your application easily.


## Web2Phone Developer Guide
If you have your own white label domain go to the white label  [Quick Start Guide](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.rbbez3wtq9ue) steps [Creating a company & subscribing to a plan](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.dt8hnys6yn4v) and [Creating a meeting Host](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.4i981iwfcuye).  

If you are using the Iotum.com domain and embedding a web2phone solution into your website, you can skip that step and just follow the steps in this section.

The meeting Host will be your user, i.e. a doctor on your platform being called by a patient for example.  Having your user as a meeting host will make it easier to organize all of your user’s call data.

In this use case of a patient in your web application that will initiate a phone call to a doctor you’ll need to follow the steps below.

Configure the controls you’ll need displayed in the UI and hide everything else.  See [9.8 Hiding and displaying controls](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.ywjffe2fmrxb).  We recommend only displaying the microphone/mute control and the end/hang up control.  Contact us to have your whitelabel and/or company controls configured.

### Create web to phone call
1. Create a conference for the phone call [8.2 Create Reservationless Conference](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.n6yzcuar9uh4)
   1. Optionally use secure_url or one_time_access_code options for greater security 
1. Use the conference id returned in step 1 to embed the conference into your application [9.1 Embedding in a web application](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.4nagvvrzzbg7) using the following options:
   1. skip_join=true
   1. events=true
1. Initiate the phone call using [8.12 Dial Out](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=all%20the%20occurrences.-,8.12%20Dial%20Out,-Dial%20a%20phone) API.
1. Use the SDK events in [9.5 SDK Events and Actions](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=fullscreen%20the%20player.-,9.4%20Embedding%20in%20an%20Android%20Application,-In%20order%20to) to dynamically update your UI if the phone call is ended by either the local or remote party.
1. Use web hooks described in [11.0 Webhooks](https://docs.google.com/document/d/e/2PACX-1vTQLLmvJpuTZqZVxxwvra4UPEjXURsaUyl0gf8ZCTEks0zzxaVYIczrVgIn-6CVF9Pe3Q_e0YX7B_EU/pub#h.4ey3lso90bh3:~:text=wikipedia.org%22%20/%3E-,11.0%20Webhooks,-We%20can%20POST) to be notified on your server when the phone call is answered and when it ends.

