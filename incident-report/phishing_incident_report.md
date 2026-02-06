**Incident Summary**



A suspicious email claiming to be from a bank was reported by a user. The email asked the user to verify their account due to unusual sign-in activity. The goal of the email was to trick the user into clicking a malicious link and stealing login credentials.





**Email Analysis**



**Header Analysis**



-The email failed SPF, meaning the sending server is not allowed to send emails for this domain



-DKIM was not present, which reduces trust in the email



-DMARC failed, showing the email does not follow the domain’s security policy



-The email originated from an unknown external IP address



-The message was sent using PHP mailer, which is commonly seen in phishing emails







**Content Analysis**



-Uses urgent language such as “Immediate Action Required”



-Threatens account suspension to create fear



-Includes a verification link asking the user to take immediate action







**Indicators of Compromise (IOCs)**



Sender Email: support@secure-bank-alerts.example



Sending IP Address: 203.0.113.89



Malicious URL: http://secure-bank-alerts\[.]example/verify



Email Subject: Immediate Action Required: Account Verification







**MITRE ATT\&CK Mapping**



T1566 – Phishing



T1566.002 – Spearphishing Link







**Conclusion**



Based on failed email authentication checks, suspicious sender details, and social engineering techniques, the email is confirmed as a phishing attempt intended to steal user credentials.







**Recommendations**



-Block the sender email domain



-Block the malicious URL in web filtering systems



-Educate users on identifying phishing emails

