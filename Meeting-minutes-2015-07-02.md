Attendance: George, Radu, Jarno, Robert, Eliot, Guillaume, Eric, Roger, Kris

**Item 1: Any updates about prior releases?**

DITA-OT 2.1 released last week, officially now counts as the "prior release".

Issue already with line ends in "ant" file in the tar.gz package, so have something for a 2.1.1 patch. Probably wait another week to see if anything else comes in. There is a workaround for the line end issue.

2.0: Eliot found bug in chunk processing, was unable to track down the code issue in the time available. Came up in D4P documents with "chapter" topic as root, and subsection as nested topic - want to chunk subsections out. There is a reason everybody is afraid of the chunk module code. Guessing an off-by-one error, but might be easier to rewrite that code than to debug and fix. Jarno cleaned up the code about a year ago, but didn't change approach - nobody likes the code. Agree that probably easier to re-implement than to try and fix, but Jarno would probably use Java, where Eliot would lean to XSLT.

***Item 1.5: startcmd***

It ships with 2.1 after some last minute havoc in the code. Robert to do PR about it this month, ideally with input / additional help from Roger in the docs. Will consider dropping from 2.2 but no official decision yet.

**Item 2: DITA-OT 2.2 plans and status**

Next major release...

**Item 3: Doc updates and plans**

If not covered above...

**Item 4: DITA-OT Day 2015**

Starting to think about session topics.

**Item 5: OASIS DITA 1.3 status**

Voted this week to move to public review; should begin next week.

**Item 6: Other topics**