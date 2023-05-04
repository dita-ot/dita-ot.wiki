Attendance: Roger Sheen, Chris Papademetrious, Radu Coravu, Josh Johnson, George Szabo, John Pashley, Robert Anderson, Jarno Elovirta, Frank Wegmann

## Item 1: Any updates about prior releases?

4.0.3 project board: https://github.com/orgs/dita-ot/projects/41

## Item 2: DITA-OT 4.1 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/36

Ops board: https://github.com/orgs/dita-ot/projects/39

## Item 3: Doc updates and plans

If not covered above...

<!-- From Feb: knowledge graph / FAQ -->

## Item 4: Other topics

Discussion items:

* Do errors in XSLT fail the build in strict mode? Robert has seen in the past that they did not -- cannot remember if there was an issue or if this was resolved. John Kirkilis raised this in slack.
* Unresolved keys are treated as info messages. The spec allows a key to be unresolved as an intentional way to use fallback links (or no link). Robert's (somewhat hazy) memory: some people took advantage of that early on, but initial DITA-OT implementation threw a warning or error; this was downgraded to info because the use case was valid. From discussion in various venues, most commenting today would prefer to treat this as warning or error. Not sure if that is because few people use that original use case, or because the ones using it are happy so don't speak up.
* DITA-OT webinar in the fall?

## Item 5: Backlog discussion

Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
