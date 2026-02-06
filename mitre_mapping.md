**Purpose**



This file maps the observed phishing activity to relevant MITRE ATT\&CK techniques.







**Threat Scenario**



A phishing email impersonating a financial institution was sent to a user, attempting to trick the user into clicking a malicious link and providing sensitive information.









**MITRE ATT\&CK Technique Mapping**



**T1566 – Phishing**



-Tactic: Initial Access



-Description: Adversaries send phishing messages to trick users into clicking malicious links or providing credentials.



**Evidence from Analysis:**



-Spoofed sender domain (secure-bank-alerts.example)



-Urgent language encouraging immediate action



-Embedded verification link









**T1566.002 – Phishing: Link**



-Tactic: Initial Access



-Description: Phishing emails containing malicious links designed to lure users to fake websites.



**Evidence from Analysis:**



-Embedded URL: http://secure-bank-alerts\[.]example/verify



-Link claims to verify bank account details









**Why MITRE Mapping is Important**



-Helps standardize threat reporting



-Allows SOC teams to classify attacks consistently



-Improves communication between analysts







**Summary**



The analyzed email aligns with MITRE ATT\&CK phishing techniques under the Initial Access tactic. This confirms the email is part of a common social engineering attack pattern.

