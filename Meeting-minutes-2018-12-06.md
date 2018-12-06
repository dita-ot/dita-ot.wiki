Attendance: Robert Anderson, John Pashley, Jarno Elovirta, Lief Erickson, Roger Sheen, Bill Gamboa, Radu Coravu, George Bina, Frank Wegmann

**Item 1: Any updates about prior releases?**

3.2 project board closed: https://github.com/orgs/dita-ot/projects/5

3.2.1 tag just pushed -- will build and ship today, Roger to create the Homebrew update.

**Item 2: DITA-OT 3.3 Development status and updates**

3.3 project board: https://github.com/orgs/dita-ot/projects/9

Discussion: should we release 3.3 a bit earlier? For the last couple years we've had a early summer release, which gives a short release cycle leading up to DITA-OT Day. Might be good to reverse that - have the short cycle earlier and give time for more significant function in the fall release.

Robert working on a couple small items - PDF table entry rotation, HTML support for hazard domain (just bring to parity with PDF, not planning more at this point).

Jarno working on change to move XSL files from root DITA-OT directory to `plugins/org.dita.base/xsl`. Should have been there long ago for consistency with [everything]. Last time we considered was some years ago and we were nervous about breaking hard-coded relative paths to imported XSL. At this point the `plugin:` syntax has been around for a long time and is the preferred way to reference, and makes these moves invisible. But this does mean it could break really old plugins - will need to change the import/include lines.

Jarno investigating DITA-OT workspace idea: instead of generating files in install directory (with integration / plugin install), those custom files go in the app directory in the workspace. Should be completely invisible change for end users; ultimate goal is to enable DITA-OT to be a bunch of JAR files without needing to rewrite all the dynamic files within DITA-OT itself.

**Item 3: Doc updates and plans, update on documentation call**

If not covered above...

**Item 4: DITA-OT Day 2018**

https://www.oxygenxml.com/events/2018/dita-ot_day.html

**Item 5: Other topics**

...

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
