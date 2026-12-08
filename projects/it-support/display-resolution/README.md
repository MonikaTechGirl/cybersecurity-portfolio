# Ticket 006 — Display Resolution Troubleshooting

Environment: SysDesks simulated help desk
Date: December 6, 2026
Priority: P4 Low | Status: Resolved

## 60-second summary

- **Problem:** A simulated requester reported large, blurry projector text.
- **My work:** Inspected Windows display settings, changed resolution to 1920 × 1080 and requested confirmation.
- **Outcome:** Windows settings and simulated requester feedback confirmed improved readability.
- **Next step:** Verify projector hardware separately if symptoms recur; monitor SLA deadlines.

## Objective
Address large, blurry text reported when using a conference room projector.

## Diagnosis and actions
- Connected to the workstation remotely and opened Settings > System > Display.
- Identified the applied resolution of 1366 × 768 and the recommended scale of 100%.
- Changed resolution to the recommended 1920 × 1080; left scaling at 100% and orientation in landscape.
- Verified the Currently applied value showed 1920 × 1080 (Recommended).
- Documented the change, set the ticket to Pending User and requested confirmation by email.
- Received confirmation that the text was sharp and readable, then resolved the ticket.

## Verification
The new resolution was confirmed in Windows settings and the simulated requester confirmed improved readability. The platform displayed Resolved. SLA was breached. The projector was not independently inspected. A separate Work Notes entry field was not located.

## Skills and lessons
Windows display troubleshooting, resolution versus scaling, remote desktop support, requester communication, verification before closure and documentation. Use the recommended resolution as a starting point and confirm suitability with the requester. Personal identifiers are omitted.
