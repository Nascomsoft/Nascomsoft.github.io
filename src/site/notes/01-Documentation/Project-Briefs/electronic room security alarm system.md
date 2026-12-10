---
{"dg-publish":true,"permalink":"/01-documentation/project-briefs/electronic-room-security-alarm-system/","title":"🎯 Electronic Room Security Alarm System","tags":["project","in-progress"],"created":"1970-01-01T01:00:00.000+01:00","updated":"2026-11-03T18:02:11.000+01:00","dg-note-properties":{"aliases":null,"keywords":null,"tags":["project","in-progress"],"dataCreated":"Tuesday, 03-11-2026, 5:00 PM","emblem":"🎯","title":"🎯 Electronic Room Security Alarm System","start-date":"2026-11-02"}}
---

<< [Task Assignment Dashboard](https://nascomsoft.github.io/00-dashboards/tasks-assignment-dashboard/) | [[Documentation Index\|Documentation Index]] >>

---
> [!info] Project Information  
> **Priority:** Urgent  
> **Client:** Polytechnic students  
> **Delivery Date:** To be confirmed  
> **Last Updated:** 2026-11-03
> ---
>**Project Resources**
>- **pCloud Project Folder:** [To be added]  
>- **pCloud Submissions Folder:** [To be added]  
>- **Project Code Repository:** [To be added]

---
## Project Overview

This project involves the design and construction of an electronic room security alarm system using an ATmega328P microcontroller, PIR motion sensor, magnetic door sensor, keypad, and OLED display. The user can arm or disarm the system using a four-digit PIN. When armed, the system monitors the room for unauthorized movement or door opening and activates a buzzer and visual warning when an intrusion is detected. The alarm remains active until the correct PIN is entered.

**Project Objectives**:
1. Detect movement inside a room using a PIR motion sensor.
2. Detect door opening using a magnetic reed switch.
3. Allow the user to arm and disarm the security system using a four-digit PIN entered through a keypad.
4. Display the current security status and relevant messages on an OLED display.
5. Activate a buzzer and red LED when an intrusion is detected while the system is armed.
6. Maintain the alarm until the correct PIN is entered, even after the triggering condition has stopped.
7. Indicate armed and disarmed states using green and yellow LEDs respectively.
8. Reject incorrect PIN entries and allow the user to clear an incomplete entry using the * key.

---
## Project Deliverables

- [ ] Functional electronic room security alarm prototype
- [ ] Final circuit diagram, block diagram, and flowchart
- [ ] Working firmware (keypad, OLED, PIR, reed switch, and alarm control)
- [ ] Functional PIN-based arming, disarming, and alarm reset
- [ ] Fully assembled hardware and demonstration model
- [ ] Functional test results and recorded observations
- [ ] Prototype photographs and demonstration video
- [ ] Source code uploaded to company GitHub repository
- [ ] Completed technical documentation
- [ ] Quality assurance check and approval

---
## Work Packages and Contributors

> [!info] PLEASE NOTE
> 
> - The Project Manager uses the **PM Feedback / Review** column to communicate observations, corrections, and outstanding requirements.
> - Employees are expected to review feedback and make the necessary changes.
> - Work may move between implementation, review, and correction as necessary.
> - A work package is only considered officially completed after the Project Manager verifies the deliverable.
> - Employees should notify the Project Manager when their work is ready for review.

| Work Package                                | Expected Deliverable                                                                          | Contributor | Status     | PM Feedback / Review                                |
| ------------------------------------------- | --------------------------------------------------------------------------------------------- | ----------- | ---------- | --------------------------------------------------- |
| Pre-research / Requirements Gathering       | Confirm system states, PIN operation, sensor behaviour, and required components                | Unassigned  | To Do      | Follow the supplied project summary                 |
| Circuit Diagram / Block Diagram / Flowchart | Complete system diagrams showing ATmega328P, PIR, reed switch, keypad, OLED, buzzer, and LEDs  | Unassigned  | To Do      |                                                     |
| Breadboarding                               | Working demonstration of PIN control, intrusion detection, and alarm activation                | Unassigned  | To Do      |                                                     |
| Soldering / Hardware Coupling               | Assemble and connect the microcontroller, sensors, keypad, display, indicators, and buzzer     | Unassigned  | To Do      |                                                     |
| Coding / Firmware                           | Implement PIN verification, system states, sensor monitoring, alarm latching, and OLED messages | Unassigned  | To Do      | Wrong PIN must not silence an active alarm          |
| Casing / Final Coupling                     | Construct a suitable room and door demonstration model with neatly arranged components         | Unassigned  | To Do      |                                                     |
| Testing                                     | Test PIN entry, armed/disarmed states, door and motion detection, and alarm reset               | Unassigned  | To Do      |                                                     |
| Documentation                               | Final diagrams, design calculations, firmware instructions, test results, and prototype photos | Unassigned  | To Do      |                                                     |
| Quality Assurance Check                     | Inspect and verify the complete system against project requirements                           | Unassigned  | To Do      |                                                     |

---
