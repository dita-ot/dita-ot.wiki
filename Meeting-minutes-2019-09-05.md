Attendance: Jarno Elovirta, Radu Coravu, Robert Anderson, Roger Sheen, John Pashley, Frank Wegmann, Lief Erickson, Shane Taylor, 

**Item 1: Any updates about prior releases?**

Status of patch 3.3.4: https://github.com/orgs/dita-ot/projects/17

Several fixes in there, probably ready to go once last pull request is merged and release notes are done.

Roger will draft release notes and Robert can help fill them out; hotfix will be ready once that's done.

**Item 2: DITA-OT 3.4 Development status and updates**

3.4 project board: https://github.com/orgs/dita-ot/projects/12

Not a lot of activity on `develop` branch over last couple weeks. Updated versions of Saxon and Ant (Saxon update required some code refactoring due to internal changes). 

Not planning to upgrade all of our XSLT to 3.0 with this release; likely target DITA-OT 4.0 for that change.

Jarno also added a variety of small fixes.

The overall EPIC for project files is still open; would like to close that but still do not have all that much experience with them to confirm it is "complete". Hoping that it is complete enough that it won't require quick major changes after release, but not sure how to get better feedback from real authors. Has also now been implemented in kuhnuri; Roger suggests we could ask Eero if he has any thought of adding project files to his gradle plugin. (We use that plugin to build our docs, so could build our own docs as project if support existed.)

Main discussion of project files is in https://github.com/dita-ot/dita-ot/pull/3243

Sample files for projects in docs PR: https://github.com/dita-ot/docs/pull/252

Robert has been stuck for a long time on DITAVAL image processing, when the DITAVAL is not in the map directory. Frustrating disconnect in our processing, feels like it should be simple (treat relative flag image references in DITAVAL as if they are relative to the map), but have not been able to get it to work without breaking other conditions. Regression that goes back several releases to when we began merging ditaval files + adding flag info at the start of processing. This is really a defect, but one that hits a lot of pieces and so far has not been easily fixable for a hotfix.

**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: DITA-OT Day 2019**

https://www.oxygenxml.com/events/2019/dita-ot_day.html

**Item 5: Other topics**

...

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.