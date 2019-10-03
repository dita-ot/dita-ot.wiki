Attendance: Robert Anderson, Roger Sheen, Radu Coravu, John Pashley, John Kirkilis, Lief Erickson, Bill Gamboa

**Item 1: Any updates about prior releases?**

3.3.4 is out; expected to be last 3.3.x hotfix.

**Item 2: DITA-OT 3.4 Development status and updates**

3.4 project board: https://github.com/orgs/dita-ot/projects/12

Several smaller items ready for review; several in-progress items that are largely doc related, for tracking purposes.

Radu built 3.4 and integrated with his automated tests; found and opened a couple items that Jarno has already addressed. 

Questions about Java 11: there is an open issue to update it, but not expecting that to happen in 3.4. Oxygen would be impacted; Robert comments that it would keep him from updating several internal systems for now.

Radu found an old issue in Saxon that causes exceptions for folders with accented characters; submitted to Saxon and working with Michael Kay to diagnose.

**Item 3: Doc updates and plans**

Follow-up on previously discussed issues:

- Glossary PR merged, feedback welcome  
  https://github.com/dita-ot/docs/pull/261 &   
  https://www.dita-ot.org/dev/reference/glossary.html#glossary  
- Index PR open, pending resolution of № 3042, cross-topic index ranges  
  https://github.com/dita-ot/docs/pull/264
- Index issue discussed in July call _(space after titles)_  
  https://github.com/dita-ot/dita-ot/issues/3042 
- Contacted Algolia on open issues, no response yet
  - No-period issue unrelated to periods: only P & LI indexed, not DT & DD
  - Index other versions & group by version
- Pinged Eero on project file support for Gradle plug-in

- New issue on current directory `.` shorthand  
  https://github.com/dita-ot/docs/issues/265

- New content on project files & Docker setup coming soon, review requested

***Open questions on project file implementation***

- Radu asked for additional annotations in the `project.rnc` file, planned?
  https://github.com/dita-ot/dita-ot/pull/3243#pullrequestreview-213894305
  > I would also enjoy having annotations for each attribute definition, 
  > for example what is the deliverable @name used for? If the @href value
  > on the "input" is relative, what is it relative to? Ideally the schema
  > would contain all the information about how the XML file should be built.

- Do project files support list of multiple ditaval files like args.filter?  
  https://github.com/dita-ot/docs/pull/252#issuecomment-493241397    
  Radu tested and verified that it works.

- Support for multiple deliverables was planned, but not yet implemented?  
  Comments make it look like it was not completed
  Radu notes that it works - colleague of his tried it and seems that it works.  
  Radu double checking, got all deliverables specified in the project.
 
- Which format to treat as default for docs examples? XML?

**Item 4: DITA-OT Day 2019**

Right now, 51 people registered, which looks on track.

Agenda is set up and everyone seems OK with it now.

**Item 5: Other topics**

Question from John K - have plugins for PDF / HTML, relying on other libraries like JQuery. But - if there's info you want to pass into the library, pass in params to the XSL - correct to pass in a global value and pass in via script? Will try to write up and send in email to dita-users or oxy support.

Running doc builds in jenkins - asked to look for opportunities to do parallel builds. We do 50 dos in a serial fashion now; if they are cross-linked, kind of have to be. Is there a way to parallel-ize processing pipeline? Will write this up as well.

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/