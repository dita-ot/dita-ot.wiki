Attendance: George, Radu, Jarno, Robert, Eliot, Guillaume, Eric, Roger, Kris

**Item 1: Any updates about prior releases?**

DITA-OT 2.1 released last week, officially now counts as the "prior release".

Issue already with line ends in "ant" file in the tar.gz package, so have something for a 2.1.1 patch. Probably wait another week to see if anything else comes in. There is a workaround for the line end issue.

2.0: Eliot found bug in chunk processing, was unable to track down the code issue in the time available. Came up in D4P documents with "chapter" topic as root, and subsection as nested topic - want to chunk subsections out. There is a reason everybody is afraid of the chunk module code. Guessing an off-by-one error, but might be easier to rewrite that code than to debug and fix. Jarno cleaned up the code about a year ago, but didn't change approach - nobody likes the code. Agree that probably easier to re-implement than to try and fix, but Jarno would probably use Java, where Eliot would lean to XSLT. Regardless of language, Jarno suggests, would be easier to split into two steps - find break / combine points, then handle them all - easier to create tests. Or, one step that does all combining, another that does splitting. Guessing at least 2 weeks to implement; don't have good set of unit tests to validate it. Robert explains some background; adds that chunking problems in IBM tend to resolve around linking (link to a subtopic or element in a topic that gets split/combined).

For older releases 2.0, 1.8, we have some fixes outstanding, just haven't built / released packages. Anybody can build from those, but most dev effort now is going into 2.2 / DITA 1.3. 

***Item 1.5: startcmd***

It ships with 2.1 after some last minute havoc in the code. Robert to do PR about it this month, ideally with input / additional help from Roger in the docs. Will consider dropping from 2.2 but no official decision yet.

**Item 2: DITA-OT 2.2 plans and status**

Well, calling it 2.2 for now, could be 3.0 if it has enough big major new stuff in it. 

Travis testing is currently broken - not sure why. Work on Jarno's mac, on Robert's Windows machine, but Travis runs on Linux. Has never been a problem in past, and difficult to debug; if it works on OS-X, it should work on Linux. When Jarno adds something to develop branch, can take 5 or 15 min to get test results, depending on availability of machines at Travis. Hesitant to add other new function until we debug this, because could break something else without realizing.

* URI based processing - has caused the Travis issue - done by converting file objects to URIs. Lets DITA-OT access HTTP as input argument, which is nice and shiny. Code hasn't been particularly optimized, could have network issues reading from source, so probably don't want to use this all the time, but it's a start.
* DITA 1.3 implementations - moving ahead, probably work on branch filter after figuring out URI issues.

**Item 3: Doc updates and plans**

If not covered above...

**Item 4: DITA-OT Day 2015**

Starting to think about session topics.

**Item 5: OASIS DITA 1.3 status**

Voted this week to move to public review; should begin next week.

**Item 6: Other topics**