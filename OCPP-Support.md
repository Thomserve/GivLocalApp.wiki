# Introduction

Versions of the app from build 42 onwards add support for OCPP via the [GivEVC-OCPP](https://github.com/DJBenson/GivEVC-OCPP/) integration for Home Assistant. Version 0.4.0 of the integration adds API support and mDNS allowing GivLocal to find your Home Assistant instance on the local network, connect to it and retrieve your charger(s).

If your charger isn't already using OCPP - stop! There is no magic wand here - you'll need to head over to the [GivEVC-OCPP](https://github.com/DJBenson/GivEVC-OCPP/) repo and follow the instructions to install it and get your charger connected.

If you're already up and running, assuming you have [GivEVC-OCPP](https://github.com/DJBenson/GivEVC-OCPP/) v0.4.0 and GivLocal build 42 or later, GivLocal should automatically detect your charger(s).

Once configured - the app allows almost all of the features of the OCPP charger from Home Assistant to be controlled in the app, including schedules.

# Setup Instructions

* Make sure you have [GivEVC-OCPP](https://github.com/DJBenson/GivEVC-OCPP/) v0.4.0 and GivLocal build 42 or later
* Get a long-lived access token from Home Assistant
  * Log into your Home Assistant instance
  * Click on your profile picture (bottom left hand corner)
  * Click on the "Security" tab at the top
  * Scroll down to "Long-lived access tokens"
  * Click on "Create token" and give the token a name (i.e. GivLocal)
  * Click on "Create token" and then the "Copy" button to copy the token to the clipboard (it's only shown once so make sure you have it)
* Scan your network for the charger - any discovered over OCPP will have OCPP in the name
* Tap on the charger - you will be prompted for the token - paste the token into the field which you generated above
* The app will connect to your newly-configured charger


## Screenshots

Click on your profile - bottom left hand corner

<img width="235" height="120" alt="image" src="https://github.com/user-attachments/assets/53f24e88-f3a3-4048-a734-89e1feb8dc1b" />

Click on "Security"

<img width="545" height="272" alt="image" src="https://github.com/user-attachments/assets/a35f0ae4-5252-46cc-9ffc-364569a1237d" />

Click to create a new token

<img width="556" height="65" alt="image" src="https://github.com/user-attachments/assets/2d0f592a-9729-4013-a953-3bd58a8ce444" />

The long-lived access tokens section

<img width="548" height="142" alt="image" src="https://github.com/user-attachments/assets/a7271958-abc3-4f5b-b25c-cfcf1bdda312" />

Give the token a name

<img width="525" height="218" alt="image" src="https://github.com/user-attachments/assets/faf78166-a313-4c31-8bb5-9f4e3acca5e2" />

Click on "Copy" to copy the token to the clipboard - don't close this dialog until you are sure the key is accepted

<img width="524" height="276" alt="image" src="https://github.com/user-attachments/assets/e149d3df-1af4-48b3-a0dc-8aed6bd52e5a" />

The devices screen

<img width="330" height="717" alt="image" src="https://github.com/user-attachments/assets/6469fd11-fbb1-4469-bf0e-46fdd3442f21" />

An OCPP charger on your network - not yet configured

<img width="330" height="337" alt="image" src="https://github.com/user-attachments/assets/5c47ee63-8c03-42c2-b1cf-b866fdda6d8a" />

The "Long-lived Access Token" prompt - paste the token from above into this field and tap "Continue"

<img width="390" height="458" alt="image" src="https://github.com/user-attachments/assets/5e5194c2-e0c2-40a6-8237-8739653f8c2e" />

The fully configured/connected charger

<img width="330" height="717" alt="image" src="https://github.com/user-attachments/assets/6bb543c6-2682-40bf-a706-edc19a81dc4e" />
