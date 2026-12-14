---
{"dg-publish":true,"permalink":"/01-resources/dashboards/project-and-tasks-management-dashboard/","title":"🎛️ Project & Task Management","tags":["dashboard"],"ctime":"1970-01-01T01:00:00.000+01:00","mtime":"2026-12-14T17:34:20.000+01:00","dg-note-properties":{"aliases":["project and tasks dashboard"],"dateRecieved":"2026-10-31","tags":["dashboard"],"banner":"[[01-Resources/Images/Banners/Project board.png]]","cssclasses":["full-view"],"banner-x":49,"banner-y":36,"emblem":"🎛️","title":"🎛️ Project & Task Management"}}
---

## 🎯 All Active Projects
| Project                                                                                                                | Time active |
| ---------------------------------------------------------------------------------------------------------------------- | ----------- |
| [[00-About-Nascomsoft/Projects/electronic room security alarm system\|electronic room security alarm system]]       | 1.4 months  |
| [[00-About-Nascomsoft/Projects/car theft alarm system with GPS tracking\|car theft alarm system with GPS tracking]] | 1.4 months  |
| [[00-About-Nascomsoft/Projects/automated street light system\|automated street light system]]                       | 1.4 months  |

{ .block-language-dataview}

---

```base
filters:
  and:
    - file.tags.contains("project")
    - '!file.name.contains("template")'
views:
  - type: table
    name: Prospect
    filters:
      and:
        - state == ["prospect"]
    order:
      - file.name
      - client
      - Location
      - Phone-number(s)
      - form-entry
      - processing-fee
      - cataloged
      - preliminary-requirement
      - dateCreated
      - last-outreach
    sort:
      - property: state
        direction: ASC
    columnSize:
      note.client: 173
      note.Phone-number(s): 215
      note.preliminary-requirement: 104
  - type: table
    name: In-progress
    filters:
      and:
        - status.containsAll("in-progress")
    order:
      - file.name
      - client
      - project-timeline
      - progress
      - execution-team
    columnSize:
      file.name: 445
      note.progress: 470
    cardSize: 350
  - type: cards
    name: Todo
    filters:
      and:
        - status.containsAll("todo")
    order:
      - aliases
      - client
      - project-timeline
      - execution-team
      - progress
    columnSize:
      file.name: 451
    cardSize: 300
  - type: cards
    name: Paused
    filters:
      and:
        - file.ctime.date() == today()
        - status.containsAll("in-progress")
    order:
      - aliases
      - client
      - Phone-number
      - project-timeline
      - execution-team
      - progress
    columnSize:
      file.name: 451
    cardSize: 300
  - type: cards
    name: Abandoned
    filters:
      and:
        - file.ctime.date() == today()
        - status.containsAll("in-progress")
    order:
      - aliases
      - client
      - Phone-number
      - project-timeline
      - execution-team
      - progress
    columnSize:
      file.name: 451
    cardSize: 300
  - type: cards
    name: Completed
    filters:
      and:
        - file.ctime.date() == today()
        - status.containsAll("in-progress")
    order:
      - aliases
      - client
      - Phone-number
      - project-timeline
      - execution-team
      - progress
    columnSize:
      file.name: 451
    cardSize: 300
  - type: cards
    name: Closed
    filters:
      and:
        - file.ctime.date() == today()
        - status.containsAll("in-progress")
    order:
      - aliases
      - client
      - Phone-number
      - project-timeline
      - execution-team
      - progress
    columnSize:
      file.name: 451
    cardSize: 300
  - type: cards
    name: Yet-to-close
    filters:
      and:
        - file.ctime.date() == today()
        - status.containsAll("in-progress")
    order:
      - aliases
      - client
      - Phone-number
      - project-timeline
      - execution-team
      - progress
    columnSize:
      file.name: 451
    cardSize: 300
```
