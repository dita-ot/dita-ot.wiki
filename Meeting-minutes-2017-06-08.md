Attendance: George Bina, Robert Anderson, Bill Gamboa, Keith Shengili-Roberts, Eric Sirois, Lief Erickson, Roger Sheen, Leigh White, Shane Taylor, 

**Item 1: Any updates about prior releases?**

Official 2.5 release out last week. Patch already in progress with minor items. Plan to keep to "3 weeks after first fix" schedule, which means 2.5.1 is currently scheduled for June 21.

Robert currently working on keyref resolution - specifically, 2.5 and earlier releases are broken according to the spec in a couple of ways. Most significant, `<linktext>` contents are not used as the fallback for general text resolution (only used for linktext elements).

**Item 2: DITA-OT 3.0 Development status and updates**

preprocess2 is coming...

**Item 3: Doc updates and plans, update on documentation call**

Not too much to say - not a lot of updates for 2.5 (not a lot of new user-facing content, large portion of the 2.5 release was composed of bug fixes + under the covers work). New Java API does have a new set of placeholder content - starter kit for people trying to experiment with it - but we expect that API to be extended over time, and can add docs as that happens. 

**Item 4: [DITA-OT Day 2017](https://www.oxygenxml.com/events/2017/dita-ot_day.html)**

Berlin!

**Item 5: Other issues**

...?

**Item 6: Backlog discussion**

Time to go through pull requests, issues tracker, determine how to handle open issues.