# azure-threat-detection-monitoring

# <ins>**Overview**</ins>

This project will be about using Microsoft Sentinel as well as Log Analytics Workspace to investigate and respond to alerts/incidents. I will demonstrate how to triage these alerts after simulating suspicious events in the form of a brute force attack to trigger alerts from Sentinel which I previosuly would have set up. These events will be consecutive failed login attempts before a successful one, replicating a successful brute force. This will coover the domains of Entra ID and Sentinel. Importantly, KQL will also be demonstrated when querying Log Analytics Workspace for events.

# <ins>**Environment Setup**</ins>

To begin, a resource group was created within the subscription to hold the Log Analytics Workspace and the Sentinel Security Insights, which was configured to act upon the Workspace. I then had to give myself an additional permission, the "microsoft sentinel contributor" role in order to be able to create data connectors with Sentinel and connect sentinel to the workspace, which all happened in the Microsoft Defender Portal rather than Azure Portal. To do this I went to the log analytics workspace itself, opened the IAM tab and gave myself the correct role at the workspace level to be able to access the Defender Portal, later allowing me to connect sentinel to 'LogWorkspace1' (the log analytics workspace) as the primary workspace, as well as installing the Entra ID data connector so that Sentinel can work with data coming from Entra ID. It is important to note that when configuring what logs to send to sentinel, you must have a P2 or P1 license in order to export sign-in log data.

Image set 1
<img width="1799" height="846" alt="image" src="https://github.com/user-attachments/assets/708ddf89-924b-48ac-9fdb-35e072ff165e" /> 
<img width="1741" height="748" alt="image" src="https://github.com/user-attachments/assets/4168b061-b7c4-48ca-a0f2-0e82391a6dd9" />


**Log Analytics Rules:**

The DCR has been set up and is now defining what needs to be collected (the sign-in logs in this case.) But now I must specify how sentinel will view that collected log data, e.g what it is looking for to generate alerts. To do this I will need an analytics rule. I will choose the "Brute force attack against an Entra-authenticated Azure Portal" (coinciding with MITRE ATT&CK T1110) rule to flag multiple related password authentication failures when they appear in the sign-in logs. For the purpose of this lab, i have modified the rule threshold to 3 so alerts will trigger more generously, and have set it to query every 5 minutes so i can get results quickly.

# <ins>**Brute Force Attack Simulation**</ins>

To generate entries in the Sign-In logs, and in turn alerts, I needed to simulate an attack. This was quite simple, I switched to my test account registered as a member within the same azure tenant, tried logging on, and instead of entering the correct password, I entered an incorrect attempt 4 times before finally entering the right credentials. As a result log entries appeared with the result type of 50126 and then 0, which matches FAILURE followed by SUCCESS, which would match the criteria to trigger an alert from the Analytics Rule. 

<img width="1075" height="180" alt="Screenshot 2026-07-21 153628" src="https://github.com/user-attachments/assets/38570768-c001-43ec-a2d1-d288e9b951d9" />


**Troubleshooting**

The Analytics Rule caused me a lot of trouble to get working. Firstly, I enabled the wrong rule, I had "Brute force attack against an Entra-authenticated Windows Device" which would not track authentication through the azure web portal, so no alerts were generated, I then ran the KQL '<ins>*Sign In Logs | take 10*</ins>' (O sometimes entered 20 in place of 10 to generate more results) to see if they had appeared in the logs, and initially they hadn't, however after some time they started appearing. After realising it was the wrong rule and any configurations I changed on it would not matter, I disabled the rule and switched to the correct "Brute force attack against an Entra-authenticated Azure Portal" rule, which did turn out to be the right one but I later found out after more failures that I had to change the KQL code of the rule. 

I needed to change the "failurecountbeforesuccess" value to 3, so that an alert would trigger if there were 3+ failed attempts, followed by a successful one, which signifies a successful brute force attack. However there was still something amiss, i had set "alert threshold" to 3, thinking that was what determined how many failed attempts were needed before an alert. However having it set to three and not 0 meant i would need three seperate occasions which each fill the alert criteria in order to fire one alert. I later tweaked this value to 0 and finally recieved the alerts/incident I expected. Important to note is that while editing the KQL, I ran the code against the current data i had and saw it generated an alert.

Image 2                                                                                                
<img width="1436" height="458" alt="Screenshot 2026-07-21 154916" src="https://github.com/user-attachments/assets/d5f4e140-3da0-48e1-b330-e872627d9b4e" />

**Incident & Alerts**

I ended up with one medium severity incident which was a true positive, made up of quite a few alerts all steming from the same user (my test user.) The high number of alerts is due to the fact i repeated the purposeful incorrect logins during troubleshooting when trying to determine what was wrong.

<img width="1076" height="673" alt="image" src="https://github.com/user-attachments/assets/971c3105-2ccd-4bce-988a-900d819d01a2" />

**Remediation:**

The clearest security control to prevent this attack is MFA, using something like the Microsoft Authenticator App, which I did have enabled at the time but bypassed for the purpose of the Lab.

                                         





