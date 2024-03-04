## Welcome to iotum's Communication Cloud Partner Handbook

**Menu**
- [Introduction](https://github.com/iotum/community/wiki#iotum-partner-apis---application-programming-interface)
- [White Label Quick Start Guide](https://github.com/iotum/community/wiki/White-Label-Quick-Start-Guide)
- [White Label Mobile and Desktop Application Guide](https://github.com/iotum/community/wiki/Whitelabel-Mobile-and-Desktop-Application-Guide) 
- [Embeddable Widget Guides](https://github.com/iotum/community/wiki/Embeddable-Widget-Guides) 
   - [Video Meeting Widgets](https://github.com/iotum/community/wiki/Embeddable-Widget-Guides#91-integrating-the-meeting-room-widget)
   - [Chat Widgets](https://github.com/iotum/community/wiki/Embeddable-Widget-Guides#921-team-chat-widget)
   - [Streaming Widgets](https://github.com/iotum/community/wiki/Embeddable-Widget-Guides#93-embedding-the-live-streaming-widget)
- [Embeddable Widget SDK](https://github.com/iotum/callbridge-js)
- [Sample Apps](https://github.com/iotum/community#:~:text=https%3A//github.com/iotum/iotum%2Dsamples)
- [REST APIs](https://github.com/iotum/community/wiki/REST-APIs)
- [Webhooks](https://github.com/iotum/community/wiki/Webhooks)
- [Single Sign On](https://github.com/iotum/community/wiki/Single-Sign-On) 
   - [Signing in on behalf of Hosts (SSO)](https://github.com/iotum/community/wiki/Single-Sign-On#100-signing-in-on-behalf-of-hosts-sso)
   - [Open ID Connect](https://github.com/iotum/community/wiki/Single-Sign-On#open-id-connect-protocol)
   - [OAuth](https://github.com/iotum/community/wiki/Single-Sign-On#120-oauth)

# Introduction
**iotum Partner APIs - Application Programming Interface**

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

<img width="704" alt="image" src="https://github.com/iotum/community/assets/84786667/1a85c86a-0e23-4383-9153-8cf5f15f8960">


