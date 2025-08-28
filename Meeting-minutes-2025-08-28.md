Attendance: John Pashley, Roger Sheen, Radu Coravu, Josh Johnson, Frank Wegmann, Jason Coleman, Julien Lacour, John Kirkilis, Amit, Kris Eberlein, Jarno Elovirta, Brianna Stevens-Russell

## Item 1: Any updates about prior releases?

Patch 4.3.4 is out, and is the latest

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/51

* Discussion around moving DITA 1.3 chunk processing for simple cases in to the DITA 2.0 chunking module. The module for 2.0 is entirely new and much simpler; the old code is difficult to maintain, very complex, and tries to handle a lot of edge cases all at once. The new system splits up steps into easily understood processes. If a DITA 1.3 map uses only the simple tokens (`to-content` or `by-topic`) then they could be handled with the DITA 2.0 code. 
* Would like to put that into the release. It will get more use of the 2.0 code which should work better and be easier to fix (the old code has a lot of issues that will likely never be fixed). There is also a fallback configuration option that lets you return to the 1.3 processor if you prefer. The only known difference is that when using `by-topic` (equivalent to DITA 2.0 `split`) there may be some differences in generated file names.
* Robert planning to try out some migrations of DITA 2.0 spec to actually use DITA 2.0 markup; will be coming back with results

Ops board: https://github.com/orgs/dita-ot/projects/39

## Item 3: Doc updates and plans

A nice fix coming in from Stefan Jung - Roger happy to get that submission: https://github.com/dita-ot/docs/pull/630

## Item 4: DITA-OT Day 2026

Coming to Brussels in February: https://www.oxygenxml.com/events/2026/dita-ot_day.html

The tenth iteration of every DITA Developer's favorite event. That can probably give an angle for some presentations, such as retrospectives, what has changed over the 10 years in our tools, our docs, etc

A couple of interesting ideas already - MathML related update from Jason, "DITA as guardrails for AI" idea from Amit, John K mentions an idea about gating GenAI content in docs until it is reviewed by humans.

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Update on DITA specification...?

Time to go through pull requests, issues tracker, determine how to handle open issues.