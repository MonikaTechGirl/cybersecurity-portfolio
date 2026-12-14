# Cold Boot — Hardware Assembly and Simulated Evidence Recovery

> **Status:** Completed (platform verified) | **Type:** Guided TryHackMe simulation | **Date:** 2026-12-14 | **Case:** CB-0047

## 60-second summary
- **Problem:** Reassemble a virtual desktop from a mixed set of hardware components and recover the simulated evidence.
- **My work:** Inspected component descriptions, selected and installed parts, corrected an overfilled assembly, booted the virtual computer and completed four hardware questions. I used ChatGPT for guidance and answer verification.
- **Outcome:** The simulated Windows desktop loaded, the evidence file became available, and the platform confirmed room completion.
- **Next step:** Continue computer fundamentals and defensive security training.

## Objective and scope
Practice identifying desktop hardware, understanding its functions, verifying a successful boot and following a guided forensic reporting workflow. All work occurred inside an authorized TryHackMe virtual lab.

## Tools and environment
TryHackMe browser-based interactive lab; simulated desktop, evidence viewer and internal reporting interface. No external forensic tools were used.

## Methodology
1. Read the case brief and inspected component descriptions and mounting locations.
2. Attempted assembly; the counter showed 9 of 7 parts installed.
3. Revisited the component labels, removed unsuitable parts and corrected the graphics-card selection with guidance.
4. Started the virtual machine and verified the Windows desktop appeared.
5. Answered four hardware questions covering graphics processing, power supply, processor and motherboard functions.
6. Opened the simulated evidence report and submitted the result through the lab's internal reporting interface.

## Technical findings
- Hardware compatibility and correct component identification mattered more than simply filling available slots.
- CPU executes instructions; RAM provides volatile working memory; storage retains data without power; PSU supplies appropriate DC voltages; motherboard connects components; GPU renders visual output.
- The lab's scripted report attributed the fictional incident to remote access via a compromised VPN. This was reported by the simulation, not independently established by me.

## Evidence and verification
- Initial assembly counter: 9/7.
- Successful Windows desktop boot and accessible evidence folder.
- Evidence report displayed; result submitted through the simulated interface.
- TryHackMe room completion screen confirmed one completed task and 16 points earned.

Original screenshots are retained privately. Challenge flags, quiz answers and account identifiers are not published.

## Lessons learned
Check component labels before installation, distinguish desktop from laptop hardware, and verify an outcome rather than assuming assembly succeeded. This exercise reinforced concepts relevant to first-line IT support and introduced a guided evidence-reporting workflow.

## Limitations
This was a virtual training exercise, not physical hardware repair or a real incident investigation. I did not independently acquire or analyze a memory image, validate a VPN compromise, or perform a real cold-boot attack. The simulated report is not independent forensic evidence.

## References
- TryHackMe — Cold Boot interactive lab (CB-0047).
- Personal learning journal (private).
