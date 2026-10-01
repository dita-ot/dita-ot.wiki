Attendance: Eric Sirois, Justina Hietala, Frank Wegmann, Jarno Elovirta, John Pashley, Radu Coravu, Roger Sheen, Josh Johnson, Jason Coleman, Suchitra S, Brianna Stevens-Russell, John Kirkilis, Mitch Abramson

## Item 1: Any updates about prior releases?

No patches in the works, have one tiny fix that just went into `develop` but nothing yet in a hotfix branch.

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/59

Ops board: https://github.com/orgs/dita-ot/projects/39

Jarno has been playing around with `copy-to` implementation for 2.0. Noticed the old code had minimal test coverage so also working on that. There are some things that need to be clarified in the spec draft, not sure if the rules are quite what was intended. Spec could say that a deliverable anchor may contain a path fragment, a query fragment, fragment part. We don't do anything with queries or fragments. So could the spec say - an implementation may support some parts but not everything? There is a separate section about conformance, but not sure if it should list details like this.

Robert gives update on DITA 2.0 progress and timeline. Latest draft content is here, with an auto-rebuild from the latest source once a day; click on "Specifications" in the header to see other variants like the technical content spec:
https://dita-lang.org/2.0/dita/resources/oasis-cover

## Item 3: Doc updates and plans

Roger is interested in testing the initial MDX output from the LwDITA plug-in that Jarno implemented in [org.lwdita#250](https://github.com/jelovirt/org.lwdita/pull/250). He spoke to the folks at Mintlify about testing the MDX output with their docs platform and got access as part of their open source license program. Using it to play and see how well MDX output from the toolkit can be consumed by Mintlify. Wondering if they would be interested in collaborating on plug-in code to render additional DITA elements as Mintlify MDX components, or write the map hierarchy to their navigation property.

Discussion about plans for LwDITA plugin. Roger's made a couple of requests there but not sure if they are on the agenda for implementation. Jarno mostly is not sure about configuration questions, how should it work? We've got some proof of configuration to work with tools like Docusaurus, should we doc things like that to explain "this is how you would extend for tools like this"?

Related issues:

* Export metadata to YAML frontmatter
  https://github.com/jelovirt/org.lwdita/issues/212
* Export custom ToC formats
  https://github.com/jelovirt/org.lwdita/issues/213

## Item 4: Community activities

Survey has not been launched yet but would like to get that out. There are some toolkit users lined up to discuss how they use toolkit, considering where to post the details / summary of such interviews.

## Item 5: DITA-OT Day 2027 Helsinki

Plans and discussion: https://www.oxygenxml.com/events/2027/dita-ot_day.html

Sixteen registrations so far, 2 proposals. Need a few more submissions before we start putting together a draft agenda.

## Item 6: Other discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
