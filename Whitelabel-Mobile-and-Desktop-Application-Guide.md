
Iotum provides full white labeled capabilities for its partners.  This includes running on your domain, with your branding and distributing your own native applications for iOS, Android, Mac OS and Windows.


## Whitelabel Domain & Branding

<img width="552" alt="image" src="https://github.com/iotum/community/assets/84786667/e4c90c30-dd3c-4341-9298-0809dcba72ce">

The iotum platform will run on your domain and showcase your branding consistently across all platforms.


Choose from a selection of five UI themes to tailor the look and feel to align with your brand identity.

<img width="550" alt="image" src="https://github.com/iotum/community/assets/84786667/dea86f19-1c51-4aa7-8036-7e14e0534a40">

## Whitelabel Native Apps
Iotum provides partners with native apps for iOS, Android, Mac OS and Windows.  We build and maintain white labeled native applications and you distribute them through the app stores and your iotum web application.


Native Mobile and Desktop applications offer functionalities unavailable in the browser.  They also provide a stable and robust experience for all users.  


<img width="1032" alt="device logos" src="https://github.com/iotum/community/assets/84786667/19c77af3-b890-444c-9911-6743f379c77f">

### Why Native Apps?
While there are some features in our native applications that aren’t available in the browser the biggest reason is it ensures a robust and reliable experience across all platforms.  Chromium (the open source browser built by Google) based browsers like Chrome and Edge have a very robust implementation of webRTC (the audio and video standard in the browser).  Unfortunately, both Safari and Firefox have not kept up with webRTC and do not provide as robust an experience as Chromium based browsers.


Most importantly Firefox and Safari have not fully implemented the VP9 video codec.  VP9 uses 25% less bandwidth than VP8 and performs much better over weak and unstable internet connections.  Overall we find fewer support requests from meetings using VP9 vs VP8.


Does this mean the Iotum platform doesn’t work well in Safari and Firefox? Absolutely not! The majority of meetings in Safari and Firefox will have a very good experience.  We always leave the option for meeting participants to join via their browser.  


***


### Mobile Apps Deep Linking
Iotum has built an easy to use experience for users to install and join meetings using your branded mobile app.

<img width="643" alt="image" src="https://github.com/iotum/community/assets/84786667/8a23565f-49d6-45ab-b769-b66763220bbc">

<img width="606" alt="image" src="https://github.com/iotum/community/assets/84786667/b0d4e634-be95-424c-969c-18138aa19586">

If your use case doesn’t work well with native mobile apps, do not worry. Iotum has a very good experience joining meetings in the mobile browser.

<img width="594" alt="image" src="https://github.com/iotum/community/assets/84786667/ae9fd924-9991-45d1-b295-e2dcd017e114">


Download the full sized diagram here: [Full Diagram](https://www.google.com/url?q=https://docs.google.com/drawings/d/e/2PACX-1vSEkpwQXNT9fIB4BgLuQACfpArBgsyQ5iAE-zqG81Xd7jXckGomp34os1A2I2lQfGDXaZ3-PPU2pQRC/pub?w%3D544%26h%3D573&sa=D&source=editors&ust=1708702935138186&usg=AOvVaw2DFPDPlNHAVd5SeYZrUcdQ)


***


### Desktop App Deep Linking
Iotum has built an easy to use experience for users to install and join meetings using your branded desktop application.  There are three options you can choose when mapping out your user experience.

**1. Chromium web and Safari/Firefox Desktop App (Recommended)**
<img width="830" alt="image" src="https://github.com/iotum/community/assets/84786667/91be9530-d499-432d-a859-a77476522d19">
<img width="852" alt="image" src="https://github.com/iotum/community/assets/84786667/f9310e58-6d7a-4150-92ff-f569b1ff89be">

**2. Always encourage the desktop application**
<img width="856" alt="image" src="https://github.com/iotum/community/assets/84786667/a776ef60-4d30-4fe8-857a-e3dc4167c95a">

**3. Always join in the browser**
<img width="844" alt="image" src="https://github.com/iotum/community/assets/84786667/86635e14-366b-4520-8d92-53d3dd2d53b6">


## How to Sign A Windows Desktop App

1.  Install the necessary software from your Certificate Authority (CA), for digicert this is:
- Safenet Authentication Client, by Thales
- Digicert's Certificate Installer

Digicert usually gives you links to download and install these, as part of their instructions to setup / install the cert.

2. Install Visual Studio (any version, community edition is free). Download link: https://visualstudio.microsoft.com/downloads/

3. Using Visual Studio, open any project or a new blank project, and from there install the latest windows sdk (this will give you access to signtool.exe used next). Tools -> Get tools & features -> Search for "windows sdk"

4. Open Visual Studio, go to Tools -> Command Line -> Command Prompt to open a visual studio command prompt:

![image](https://github.com/iotum/community/assets/84786667/b348c0da-90b9-4582-8398-9d2ca5e8170e)

5. Plugin the USB hardware token into your computer.

6. Download a copy of the un-signed windows app, leave it in your downloads folder.

7. Run the following command in the visual studio command prompt:

```bash
 signtool sign /fd sha256 /t http://timestamp.digicert.com /a "%userprofile%\Downloads\Callbridge-7.0.1+Setup.exe"
```
NOTES:
  - if your cert supports the SHA-1 file digest algorithm you may want to use that instead of sha256. (change to: /fd sha1).
  - replace the filename above with actual file name of the file in your downloads folder

This will bring up Safenet Authentication Client and ask for the token's password (if needed), enter this then click ok.

![image](https://github.com/iotum/community/assets/84786667/16e390e5-fdb7-4bd3-a920-104fd5fb8d5b)

![image](https://github.com/iotum/community/assets/84786667/154fb80e-7557-459c-af7a-93c35e90fdb4)


The file has now been signed. The partner should return the signed setup .exe file to iotum.
A developer from iotum will the complete the publishing process, uploading the file to AWS S3, replacing the unsigned file of the same name.
