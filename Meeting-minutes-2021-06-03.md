Attendance: Robert Anderson, Roger Sheen, Jarno Elovirta, Radu Coravu, John Pashley, Zoe Lawson, Lief Erickson

## Item 1: Any updates about prior releases?

Any patches planned or other concerns about 3.6? None in progress; Roger's issue from last month was merged to develop, could go in a patch but does not justify a patch on its own.


## Item 2: DITA-OT 3.Next Development status and updates

Don't really have enough in the queue to justify a mid-summer release this year. 

Project board for next release: https://github.com/orgs/dita-ot/projects/27

Jason Fox submitted pull request for github action to support project files. Approved and merged. We're curious how many people might be using the github action, but regardless, makes sense for that action to track what DITA-OT supports.

## Item 3: Doc updates and plans

Jason has also proposed a bunch of changes to the bootstrap plugin, Roger working with him on that.

When the github action was updated to support project files, Jason also submitted a doc update to provide a sample action.

Jarno noting that some developer oriented material is missing from docs, like how to use custom Ant elements like `<ditafileset>`. Need to find a good way to manage documenting these, Jarno may need to make a list of these features, then can figure out where to doc / what to doc / what is needed to make the doc.

Discussion of internal properties, not-to-be-documented properties? We have talked many times in the past about "internal focused" parameters, but they are not consistently named, so no way to declare them private or off limits. Makes it harder to document or for plugin developers to know what they should use. Comes up in context of "skip" properties that have been around for nearly the entire life of dita-ot; have never really been documented. It probably makes sense to doc these - people regularly ask about them and maybe other internal properties - but to say "these are subject to change" so they are not officially viewed as stable ant properties.

<!-- From Feb: knowledge graph / FAQ -->

## Item 4: DITA-OT Day

Maybe in 2022...?

## Item 5: Other topics

* DITA 2.0 grammar files might be complete, apart from cleanup (did some cleanup this week that removed an element and added keyref to several specialized phrases)
* Discussion of AXF and XEP plugins in the toolkit - seems like it would be a good idea to move that to a separate repository, which would mean devs from those tools could be granted access to modify code directly.

## Item 6: Backlog discussion

Project boards: https://github.com/orgs/dita-ot/projects/

Going through a couple of PRs to find ones that have been overlooked

Time to go through pull requests, issues tracker, determine how to handle open issues.
