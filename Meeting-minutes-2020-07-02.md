Attendance: Roger Sheen, Jarno Elovirta, John Pashley, Frank Wegmann, Radu Coravu, John Kirkilis, Kris Eberlein, Zoe Lawson, Robert Anderson

**Item 1: Any updates about prior releases?**

3.5.1 is out; 3.5.2 plans: 

Project board for 3.5.2: https://github.com/orgs/dita-ot/projects/24

Probably ready to release 3.5.2 but will take a look at Radu's issue first to be sure: https://github.com/dita-ot/dita-ot/issues/3524

**Item 2: DITA-OT 3.6 or 4.0 Development status and updates**

Project board for next release: https://github.com/orgs/dita-ot/projects/21

Some work on chunking, making more use of in-memory byte arrays rather than storing a lot of DOM objects.

Some improvements to processing of maps -- discard extra maps after merging. Potentially with a toggle in case people are using it somehow today.

Discussion of DITA 2.0 features; some progress at OASIS though lots of slowdown due to covid. New media elements, new key text element, replacement for copy-to, row/col spanning for simple table. Discussion of normalizing to a single table model in preprocess to simplify publishing.

**Item 3: Doc updates and plans, update on documentation call**

Questions recently about someone who thought they could copy Eliot's plugin into a configuration directory. Raises questions about ... what we should be saying here to clarify that. Our docs no longer talk about copying a plugin and then running the installer, we talk about running "dita install". But ... Eliot's plugin is not in the registry so you can't do that. Probably should at least note that you can still copy a directory over and install.

Jarno doing some clever stuff with Github actions. Automatically convert a pull request into a deployed sample / preview at netlify. Some limitations that mean this can't work on a fork - only works if the pull request is in the core docs repo. Not getting too many pull requests from other forks so not a big deal right now; if a problem, workaround is to pull that branch to main docs repo and redo the pull request. Also only works if the pull request is against `develop` branch.

New pull request from Jarno about generating ditaval files based on installed plugins. Most cases don't need it, but: if you build your own copy of the docs, you can strip out some of our plugins, AND this will properly remove keys / references for all of those plugins. You can rebuild the docs properly, without broken links to missing plugins. Lots of discussion about the utility of this feature / good or bad idea? Probably best to merge so people can use it but maybe don't use the filter conditions in our own docs?

**Item 4: DITA-OT Day**

Covid!!!! [shakes fist]

**Item 5: Other topics**

Next meeting August 6.

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
