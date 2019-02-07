Attendance: a, b, c

**Item 1: Any updates about prior releases?**

Never created a project board for 3.2 but have at least 2 items. What to do with those?

**Item 2: DITA-OT 3.3 Development status and updates**

3.3 project board: https://github.com/orgs/dita-ot/projects/9

Robert would like thoughts on table entry rotation https://github.com/dita-ot/dita-ot/pull/3161 
* Rotation attributes work in AH, already in PR
* For FOP / XEP, you need to set a width and/or height for the cell. Without that value, rotated text writes over cells (FOP) or the cell goes from the current point to the end of the page (XEP)
* I do not intend to try and calculate / estimate content size and set the width/height, that is what the formatter is for
* I don't think we should set a default, with no way to change; it becomes hard to adjust without digging into XSL, and will often be wrong / lead to broken output
* Options seem to be: just support this for AH (the initial pull request), or allow custom tokens to pass height/width in with `@outputclass`

**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: DITA-OT Day 2019**

Probably not ready for this yet...

**Item 5: Other topics**

...

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/