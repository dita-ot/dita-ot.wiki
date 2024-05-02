Attendance: Robert Anderson, Radu Coravu, Jarno Elovirta, Roger Sheen, Will MacLean, Alex, Lief Erickson, Kerry Langford, John Pashley, Josh Johnson, Amit Siddhartha, Frank Wegmann, Jason Coleman

## Item 1: Any updates about prior releases?

4.2.3 project board: https://github.com/orgs/dita-ot/projects/49

Could be released, no other pending issues right at the moment. Very little content but good to not hold it back. 

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/46

Recent discussion around error logging; changing severity of a Java message doesn't change result: https://github.com/dita-ot/dita-ot/issues/4468 Summary -- as always, error messages / logging decisions are annoying. Our simple logging framework for Java is quite simple. But it has an alternative pattern you can use. By using builder pattern, we might be able to do this. Only problem, when you move a message from Error to Fatal, logging frameworks don't have something called fatal; they expect you to throw an Exception at that point. We throw that today in strict mode, for errors. So when we make this change, we need to also consider strict mode.

Also discovered while doing this, we have some warnings that are thrown as errors, message levels not consistent (like missing image one). Overall - something we'd like to have in next minor or major release, but requires a lot of small changes everywhere.

Continue discussion from last month: putting DITA XML into Markdown. Came up last week, and can really be a way to shoot yourself in the foot, but Jarno implemented in plugin. There are lots of limitations -- if element exists in both HTML and DITA, it generally treats as HTML (so cannot use CALS DITA table). Also limitation that you must have well-formed / closed tags. Sort of work in progress, but released and available. Determining whether to use HTML or DITA for elements with like names - really a guessing game now. Fortunately in most cases (p, ol, ul, lq, pre...) the elements are treated the same. 

Ops board: https://github.com/orgs/dita-ot/projects/39

## Item 3: Doc updates and plans

If not covered above...

<!-- From Feb: knowledge graph / FAQ -->

## Item 4: DITA-OT Day 2025

...

## Item 5: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
