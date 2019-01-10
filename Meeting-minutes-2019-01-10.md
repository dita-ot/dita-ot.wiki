Attendance: Robert Anderson, Bob Johnson, Jarno Elovirta, Roger Sheen, Frank Wegmann, John Pashley, Radu Coravu, Shane Taylor, Bill Gamboa,

**Item 1: Any updates about prior releases?**

3.2.1 is out, 3.2.2 branch opened this week but no project board yet.

**Item 2: DITA-OT 3.3 Development status and updates**

3.3 project board: https://github.com/orgs/dita-ot/projects/9

Plan from December call was to schedule 3.3. release for end of February, and check in today. So:

Robert hopes to get in:
* Hazard statement support for HTML5
* Table entry rotation

Jarno hopes to add some smaller (invisible to end user) items. Hope to make them backwards compatible in the Java sense. Right now, if you want to modify a Java module, you have to get into the Java code; hoping to find a way to make it easier to add in Sax filters to run with a module.

Several things already done, in particular, moving XSL into base plugin. This will be invisible to anyone who uses the `plugin:` syntax for XSL imports, but if you use relative paths that start with `../../../xsl/` to get to the root plugin directory, you will need to update.

**Item 3: Doc & website updates and plans**

Based on discussion of XSL above: we should probably add more coding conventions (like the `plugin:` syntax for imports) for XSLT and for Ant, which would help plugin developers and also help us know what is safe (safer) to change. Cannot really be enforced but would help us all. Already have some coding conventions, including the `plugin:` syntax, listed at: https://www.dita-ot.org/dev/topics/plugin-coding-conventions.html

- GitHub links in `dev` docs
- Bootstrap 4 upgrade
- Google indexing

**Item 4: DITA-OT Day 2018**

or 2019...?

**Item 5: Other topics**

...

**Item 6: Backlog discussion**