# Azure-Threat-Detection-Monitoring

# <ins>**Overview**</ins>

This project will be about using Microsoft Sentinel as well as Log Analytics Workspace to investigate and respond to alerts/incidents. I will demonstrate how to triage these alerts after simulating suspicious events in the form of a brute force attack to trigger alerts from Sentinel which I previously would have set up. These events will be consecutive failed login attempts before a successful one, replicating a successful brute force. This will cover the domains of Entra ID and Sentinel. Importantly, KQL will also be demonstrated when querying Log Analytics Workspace for events.

# <ins>**Environment Setup**</ins>

To begin, a resource group was created within the subscription to hold the Log Analytics Workspace and the Sentinel Security Insights, which was configured to act upon the Workspace. I then had to give myself an additional permission, the "microsoft sentinel contributor" role in order to be able to create data connectors with Sentinel and connect sentinel to the workspace, which all happened in the Microsoft Defender Portal rather than Azure Portal. 

To do this I went to the log analytics workspace itself, opened the IAM tab and gave myself the correct role at the workspace level to be able to access the Defender Portal, later allowing me to connect sentinel to 'LogWorkspace1' (the log analytics workspace) as the primary workspace, as well as installing the Entra ID data connector so that Sentinel can work with data coming from Entra ID. It is important to note that when configuring what logs to send to sentinel, you must have a P2 or P1 license in order to export sign-in log data.

_Image set 1:_
<img width="1799" height="846" alt="image" src="https://github.com/user-attachments/assets/708ddf89-924b-48ac-9fdb-35e072ff165e" /> 
<img width="1741" height="748" alt="image" src="https://github.com/user-attachments/assets/4168b061-b7c4-48ca-a0f2-0e82391a6dd9" />


**Log Analytics Rules:**

The data connector has been set up and is now defining what needs to be collected (the sign-in logs in this case.) But now I must specify how sentinel will view that collected log data, e.g what it is looking for to generate alerts. To do this I will need an analytics rule. I will choose the "Brute force attack against an Entra-authenticated Azure Portal" (coinciding with MITRE ATT&CK T1110) rule to flag multiple related password authentication failures when they appear in the sign-in logs. For the purpose of this lab, I have modified the rule threshold to 3 so alerts will trigger more generously, and have set it to query every 5 minutes so I can get results quickly.

_Image 2: (I initially selected the wrong rule, more on this later)_
<img width="1756" height="692" alt="Screenshot 2026-07-21 132713" src="https://github.com/user-attachments/assets/41a4208c-fee0-4b2f-b6c1-d40436613bf1" />


# <ins>**Brute Force Attack Simulation**</ins>

To generate entries in the Sign-In logs, and in turn alerts, I needed to simulate an attack. This was quite simple, I switched to my test account registered as a member within the same azure tenant, tried logging on, and instead of entering the correct password, I entered an incorrect attempt 4 times before finally entering the right credentials. As a result log entries appeared with the result type of 50126 and then 0, which matches FAILURE followed by SUCCESS, which would match the criteria to trigger an alert from the Analytics Rule. 

_Image 3:_
<img width="1075" height="180" alt="Screenshot 2026-07-21 153628" src="https://github.com/user-attachments/assets/38570768-c001-43ec-a2d1-d288e9b951d9" />


**Troubleshooting**

The Analytics Rule caused me a lot of trouble to get working. Firstly, I enabled the wrong rule, I had "Brute force attack against an Entra-authenticated Windows Device" which would not track authentication through the azure web portal, so no alerts were generated, I then ran the KQL '<ins>*Sign In Logs | take 10*</ins>' (O sometimes entered 20 in place of 10 to generate more results) to see if they had appeared in the logs, and initially they hadn't, however after some time they started appearing. After realising it was the wrong rule and any configurations I changed on it would not matter, I disabled the rule and switched to the correct "Brute force attack against an Entra-authenticated Azure Portal" rule, which did turn out to be the right one but I later found out after more failures that I had to change the KQL code of the rule. 

I needed to change the "failurecountbeforesuccess" value to ">= 3", so that an alert would trigger if there were 3+ failed attempts, followed by a successful one, which signifies a successful brute force attack. However there was still something amiss, I had set "alert threshold" to 3, thinking that was what determined how many failed attempts were needed before an alert. However having it set to three and not 0 meant I would need three separate occasions which each fill the alert criteria in order to fire one alert. I later tweaked this value to 0 and finally received the alerts/incident I expected. Important to note is that while editing the KQL, I ran the code against the current data I had and saw it generated an alert.

_Image 4:_                                                                                               
<img width="1436" height="458" alt="Screenshot 2026-07-21 154916" src="https://github.com/user-attachments/assets/d5f4e140-3da0-48e1-b330-e872627d9b4e" />

# <ins>**Incident & Alerts**</ins>

I ended up with one medium severity incident which was a true positive (security testing positive), made up of quite a few alerts all stemming from the same user (my test user.) The high number of alerts is due to the fact i repeated the purposeful incorrect logins during troubleshooting when trying to determine what was wrong.

_Image 5:_
<img width="1076" height="673" alt="image" src="https://github.com/user-attachments/assets/971c3105-2ccd-4bce-988a-900d819d01a2" />

**Prevention & Remediation:**

The clearest security control to prevent this attack is MFA, using something like the Microsoft Authenticator App, which I did have enabled at the time but bypassed for the purpose of the Lab. Along with this Conditional Access should be implemented, which would have detected the multiple sign in attempts and increased security accordingly, or outright blocked them if the source IP among other factors were also suspicious. Other policies like passwordless authentication enforcement would negate this attack vector entirely, you can not brute force biometrics for example. Having a policy enforcing all users to have complex passwords as well as proper training for employees about data privacy/cybersecurity will also help.

In terms of remediation, automation rules as well as playbooks could be utilised to automatically disable the user account. Otherwise a cybersecurity professional with adequate permissions should disable the user account to prevent possible damage, and allow time to communicate with the employee who had their account compromised.

# <ins>**KQL Queries**</ins>

I found KQL to be very similar in structure to SQL, which I am already familiar with, so these queries weren't hard to understand or utilise:

_Image 6:_
<img width="1477" height="811" alt="Screenshot 2026-07-21 143400" src="https://github.com/user-attachments/assets/89b5890b-07f3-4ea5-ab55-690d4693868c" />
As mentioned before, this query (Image 6) calls the last 10 events from "SignInLogs", I used it to check if data was flowing through to the workspace, and also to check for the FAILURE/SUCCESS events. "take" is what selects the events and the pipe operator (|) means to select those events from "SignInLogs" specifically.

_Image 7:_
<img width="1114" height="438" alt="Screenshot 2026-07-21 192605" src="https://github.com/user-attachments/assets/7c6f93c4-de5e-42a7-9d36-13ad18fb6ddf" />
This query (Image 7) displays only the events (or accounts for this purpose) with the result type of 50126. This allowed me to see specifically the FAILURE result which were failed credentials. This was important as I had a few events with a code of 50140 which also came up as a FAILURE result, however were not due to credentials but instead because I clicked "no" on "keep me signed in" once I logged in on either my main account or the test account. The "project" line determined what fields I wanted displayed. 'order by' simply dictates that the events should appear descending from the time they were generated.

_Image 8:_
<img width="1130" height="696" alt="Screenshot 2026-07-21 192746" src="https://github.com/user-attachments/assets/52f61c69-4deb-4c8f-9fc1-10edbc0dbae6" />
This last KQL query (Image 8) is similar to the prior one, however it instead returns alerts instead of general log data. It all works more or less the same however the fields in the KQL code have changed since alerts use different fields to standard log data. Filtering by "Brute Force" on the "where" line ensured the alerts I hoped were generated were displayed.

# <ins>**Conclusion**</ins>

This ends the threat detection project. I have successfully enabled a connector for Sentinel, one specifically tied to entra ID. I did this after Installing the Entra ID connector and enabling it to track the SignInLogs data type. This required me to purchase a P2 license as the SignInLogs findings could not be exported to log analytics workspace otherwise. I then created an Analytics Rule designed to track multiple incorrect sign in attempts, followed by a correct one in the azure portal authentication process. I purposely tuned this rule away from the defaults and towards lower thresholds for the purpose of this lab because I did not want to have to create large amount of incorrect log-in attempts in order to get the rule to fire (although I did end up doing that during a long troubleshooting.) 

I learnt massively from the troubleshooting process. I had to use KQL to see if data was even flowing to log analytics workspace, and when it was, i used it to distinguish between the failures I wanted to see (50126) and the failures of no importance (50140). It also helped me view alerts which were being generated. The infrastructure of a Log Analytics Rule was by far the area where I learnt the most, the two query thresholds, meaning the inner threshold in the KQL of the rule, and the outer threshold in the wizard, caused me trouble and major delays. However I eventually learnt the difference between the two, being the inner is how many fails before a success attempt need to appear for an alert to fire (this was set to 10 by default, I changed it to 3,) and the outer threshold details how many times that condition must be met before an alert is finally sent (e.g the inner condition must be met 3 times before an alert is sent,) so I set this to 0. This is not to mention that the initial rule was incorrect and was monitoring events with an entirely different AppDisplayName.

In a real production environment, the thresholds would be wrong to what I have done in this Lab environment. And the cost of the P2 plan as well as data ingestion/query costs will eventually have to be noted in a large organisation since they are dealing with massive amounts of data. Overall however, this lab has really helped me understand practically the concepts taught in the SC-500/AZ-500 syllabus, for example I knew what analytics rules were, but I had no clue they were so in depth about all the possible configurations for them. Not only that but I got to practice first hand setting up a data connector and dealing with a SIEM.
                                         





