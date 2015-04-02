Attendance: Robert, George, Roger, Kris, Jarno

**Item 1: Any updates about prior releases?**

No known concerns at this time.

**Item 2: DITA-OT 2.1 status and updates**

Jarno has been refactoring table code. Eliot had pull request about changing HTML tables; it improves CALS tables that mix relative and absolute widths, but does this by setting absolute table widths, which doesn't work well for responsive tables. Jarno added preprocess step to massage tables by adding new attributes in ditaot namespace - coordinates of a cell, plus col spanning. Didn't do this for simple table, properties table is a quirky one that lets you skip columns. Also removed legacy support for a couple of CALS items (spanname, tfoot element), which were never part of OASIS DITA, only part of the beta in IBM.

**Item 3: Feedback or updates about markdown plugins?**

Jarno hoping for feedback on plugins, not much so far. 

**Item 4: Doc updates and plans**

Lots of notes flying this week about extension points, Kris found old topics that still need some polishing. Roger merging the updates, while doing an edit for accuracy against current tools.

Moved SourceForge HTML plugin to new github repository this week, for publishing our help. Also removed the "build site" task from the normal build.xml, so it's only in that plugin.

**Item 5: Other topics**
