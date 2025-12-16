# Phishing Investigation – Advent of Cyber 2025

## Overview
This lab simulates a phishing attack scenario where a suspicious email is analyzed to determine whether it poses a security risk. The goal is to identify indicators of compromise (IOCs) and understand how phishing attacks are investigated in a SOC environment.

## Tools Used
- Email header analysis tools
- Browser / URL inspection
- TryHackMe lab environment

## Investigation Process
1. Reviewed the phishing email for suspicious indicators such as sender address, links, and language.
2. Analyzed email headers to determine the source and legitimacy of the message.
3. Inspected embedded URLs to identify potential credential harvesting or malicious destinations.
4. Determined whether the email was malicious based on gathered evidence.

## Findings
- The sender domain was spoofed and did not match the legitimate organization.
- The embedded URL redirected to a suspicious domain designed to harvest credentials.
- Multiple indicators aligned with common phishing techniques.

## Indicators of Compromise (IOCs)
- Malicious URL: `example.com`
- Suspicious sender domain
- Abnormal email header values

## Conclusion
This activity represents a real-world phishing attempt that would commonly be escalated to a SOC analyst. Based on the evidence collected, the email was confirmed to be malicious and would require user notification and credential reset.

## Skills Demonstrated
- Phishing analysis
- IOC identification
- Security investigation methodology
- Blue-team / SOC thinking
