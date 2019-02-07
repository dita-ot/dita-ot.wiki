Attendance: Robert, Kerry, Kris, Lief, Shane, Roger, Radu, Bob, Kerry, Eric, Frank, Jarno, John, 

**Item 1: Any updates about prior releases?**

Never created a project board for 3.2 but have at least 2 items. What to do with those?

Will roll them into 3.3 -- both items pretty trivial. Will focus on release late this month.

**Item 2: DITA-OT 3.3 Development status and updates**

3.3 project board: https://github.com/orgs/dita-ot/projects/9

Robert would like thoughts on table entry rotation https://github.com/dita-ot/dita-ot/pull/3161 
* Rotation attributes work in AH, already in PR
* For FOP / XEP, you need to set a width and/or height for the cell. Without that value, rotated text writes over cells (FOP) or the cell goes from the current point to the end of the page (XEP)
* I do not intend to try and calculate / estimate content size and set the width/height, that is what the formatter is for
* I don't think we should set a default, with no way to change; it becomes hard to adjust without digging into XSL, and will often be wrong / lead to broken output
* Options seem to be: just support this for AH (the initial pull request), or allow custom tokens to pass height/width in with `@outputclass`

Theoretical question: how / when to detect "This extra file is needed"? Specifically, images for hazard domain in HTML output. After discussion ... the image use for PDF is a small SVG, and if we inline the SVG in HTML, it bypasses any issues with alternate ways to reference / copy the image.

Roger / Jarno discussion about Java JVM defaults and RenderX (referencing old issue)

Stan Doherty raised an issue a few days ago -- lack of OOB support for change bars in PDF. Eliot has submitted a patch to FOP but support is not in FOP yet.

**Item 3: Doc updates and plans, update on documentation call**

From past meetings - have not lost track of a dedicated "Events" page.

Also: banner for docs currently says "This is dev stuff, here is latest stable release", tried to add one that says "These docs are old, here is latest stable release" -- works on staging site but not on live site so have not added that yet.

ProBot: enabled for docs and site repo as well.

**Item 4: DITA-OT Day 2019**

Probably not ready for this yet...

**Item 5: Other topics**

...

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/