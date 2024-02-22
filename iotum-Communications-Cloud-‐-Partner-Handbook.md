# iotum Partner APIs - Application Programming Interface

## Introduction

iotum Communications Cloud (ICC) is a real time communications tool commercialised as a white-label product for partners to deploy their own branded version. iotum retails parts of the solution under the brands Iotum, FreeConference.com and Talkshoe. Most often, white-label solutions follow the Iotum model of service, which is similar to other enterprise offerings for scheduling, video meetings, webinars, transcriptions, recordings and physical meeting room support.

Numerous channel partners have deployed versions of ICC under their own brand, and sometimes with their own integrations and additional services.  

This document outlines the interface characteristics of iotum’s platform for real time communication. The Application Programming Interface described within will provide methods by which developers may request and send instructions to and from the platform with the objective to integrate 3rd party applications, and extend ICC’s functionality.   


## High Level Architecture 
ICC is a cloud-based, multi-tenant solution that provides scale and security. 
Below is a diagram outlining a high-level view of system architecture.


<img width="767" alt="image" src="https://github.com/iotum/community/assets/84786667/e7b54755-9d05-4f08-86e9-e9fe08e2a478">

## Global Network
The Iotum Communication Cloud has a global network of media Points of Presence (POPs).  These POPs connect to each other using Amazon’s high quality and low latency private network forming a network mesh architecture.  The result is high quality voice and video for participants all across the globe.

Iotum currently has POPs in the following countries:
* United States
* Canada
* Germany
* Mumbai
* Hong Kong
* Tokyo
* Sydney

Iotum can add a media POP to any AWS region.

<img width="776" alt="image" src="https://github.com/iotum/community/assets/84786667/e79508c0-d207-425c-886e-6ff1388bbbb3">

## Application Architecture

Inside our AWS implementation are services to cover:
* Account management and authentication
* Scheduling 
* Text Chat
* Search
* Recording and File Storage
* Transcription

<img width="822" alt="image" src="https://github.com/iotum/community/assets/84786667/44e4038b-b616-4c89-b7b9-aab743079f2b">

## Key Entities and Data Structure

<img width="793" alt="image" src="https://github.com/iotum/community/assets/84786667/aee6ce6b-374f-424d-a276-95dc0974160b">

## White Label Quick Start Guide

Provisioning customers and their users is pretty straightforward using the APIs outlined in this document.  As described in the diagram above our platform starts with the Reseller; typically you are the Reseller.  If you have white label sub Resellers they are also Resellers on our platform. Below the Reseller there are Companies, these are your customers, and below companies there are meeting Hosts, they are the end users of the platform.  You can follow the 3 simple steps below to quickly provision users on your new white label and direct them to their meetings dashboard.

## User Account Setup
### Creating a company & subscribing to a plan
_Note: This step is only required when you have your own white labeled domain for your integration.  For developers integrating on callbrige.com you can skip this guide._
1. Somewhere in your admin interface would be a way to enable our video service for that customer/company.  You would call "Create Company" outlined in [4.1 Create a Company](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.4ey3lso90bh3).
2. Then you would subscribe to the company to a plan.  The plans simply define which features on the video platform are available to the meeting Host.  Plans can be completely customized for each Reseller.  Subscribing to a plan is done using [5.2 Create Subscription](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.9293leylv3ov).
### Creating a meeting Host
1. Once the company has a subscription to a plan, then you can automatically or manually start creating meeting Hosts on our platform that belong to the company using [6.1 Create Host Account](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.20eecg3k8u7s). Once the Host is created you're ready to direct that user to their white labeled meetings dashboard.

Of course there are many more APIs and capabilities outlined in this document.  The above steps simply serve as a quick and easy way to get started.

## Video Meetings Quick Guide
If you have your own white label domain go to the white label  [Quick Start Guide](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.rbbez3wtq9ue) steps [Creating a company & subscribing to a plan](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.dt8hnys6yn4v) and [Creating a meeting Host](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.4i981iwfcuye).  

If you are using the Iotum.com domain and embedding a Embedded Video Meeting  into your application, you can skip that step and just follow the steps in this section.

1. Create a conference now or you can use our scheduling API:
 [8.2 Create Reservationless Conference](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.n6yzcuar9uh4) will create a conference that can be used immediately in your application
[8.1 Schedule Conference](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.tul2amd3shx2) can be used to schedule the conference in the future.  This API will take care of sending email and calendar invitations and reminders.
Optionally use secure_url or one_time_access_code options for greater security 
Use the conference url returned in step 1 to either pop the meeting out into a new browser tab or embed the conference into your application.
[9.1 Integrating the Meeting Room](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.4nagvvrzzbg7).  The meeting SDK can also be used to pop the meeting out into a new tab from your JavaScript application.
Use the SDK events in [9.5 SDK Events and Actions](https://github.com/iotum/callbridge-js/blob/main/wiki/classes/Meeting.md) to dynamically update your UI based on meeting events.
Use web hooks described in [11.0 Webhooks](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.kr4cmeo1g839) to be notified on your server when the meeting:
Starts
Ends
Recording is ready
Transcript is ready
When the meeting is over you can retrieve all the meeting data using [8.4 Fetch Conference](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.6vp4kau3awqt) including recordings, transcriptions, files shared and screen shots taken.  You can embed these items directly into your application easily.


Web2Phone Developer Guide
If you have your own white label domain go to the white label  [Quick Start Guide](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.rbbez3wtq9ue) steps [Creating a company & subscribing to a plan](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.dt8hnys6yn4v) and [Creating a meeting Host](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.4i981iwfcuye).  

If you are using the Iotum.com domain and embedding a web2phone solution into your website, you can skip that step and just follow the steps in this section.

The meeting Host will be your user, i.e. a doctor on your platform being called by a patient for example.  Having your user as a meeting host will make it easier to organize all of your user’s call data.

In this use case of a patient in your web application that will initiate a phone call to a doctor you’ll need to follow the steps below.

Configure the controls you’ll need displayed in the UI and hide everything else.  See [9.8 Hiding and displaying controls](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.ywjffe2fmrxb).  We recommend only displaying the microphone/mute control and the end/hang up control.  Contact us to have your whitelabel and/or company controls configured.

Create web to phone call
Create a conference for the phone call [8.2 Create Reservationless Conference](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.n6yzcuar9uh4)
Optionally use secure_url or one_time_access_code options for greater security 
Use the conference id returned in step 1 to embed the conference into your application [9.1 Embedding in a web application](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.4nagvvrzzbg7) using the following options:
skip_join=true
events=true
Initiate the phone call using [8.12 Dial Out](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.p6t5co7hcsfr) API.
Use the SDK events in [9.5 SDK Events and Actions](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.zfkrcu97lqk1) to dynamically update your UI if the phone call is ended by either the local or remote party.
Use web hooks described in [11.0 Webhooks](https://docs.google.com/document/d/1E_GX6D0omSlU4dIiuvhiKHzPF19hnDCmAwpJwf_AfYI/edit#heading=h.kr4cmeo1g839) to be notified on your server when the phone call is answered and when it ends.

