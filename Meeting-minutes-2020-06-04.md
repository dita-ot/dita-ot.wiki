Attendance: George Bina, Jarno Elovirta, Robert Anderson, Lief Erickson, John Kirklis, Radu Coravu, John Pashley, Roger Sheen, Zoe Lawson, Frank Wegmann

**Item 1: Any updates about prior releases?**

3.5.1 expected out today. Project board for 3.5.1: https://github.com/orgs/dita-ot/projects/22

Another couple tickets in, some look a bit easy but don't want to hold up 3.5.1 so will expect those in 3.5.2.

**Item 2: DITA-OT 3.6 or 4.0 Development status and updates**

Project board for next release: https://github.com/orgs/dita-ot/projects/21

Radu added some issues against markdown to DITA converter. If you have titles in Chinese, the IDs of the generated titles are missing. Another issue: if people do not follow header level conventions, converter breaks. Maybe should tolerate them? Should be strict if input is mdita, maybe could be more tolerant with markdown. Not sure if skipped heading leads to an empty DITA title, or if the heading should be bumped up a level; arguments for both sides... there is not really a Correct Answer for recovery, but should have recovery (not crashing).

Jarno tried to update to use new XML resolver; wasn't able to make work because Eliot has been using URNs in DITA, and the new resolver doesn't support URNs. Until that's supported, stick to old Apache resolver.

Also experimented with Saxon 10; some problems so currently on hold. 

Build scripts throw errors with latest version of Gradle. Decided to leave that way for 3.5 but at some point should look at that. Impacts docs build that rely on Eero's gradle plugin (also throws errors with latest Gradle version). Not urgent but also don't want to wait until last minute, better to handle soon. Issue: new versions of Gradle treat some constructs from our builds as deprecated. If you run it, you get a warning that it will stop working. Not sure if they have yet released the version that turns off support.

Consider deprecating `eclipsehelp` plugin -- just meaning that it does not ship with DITA-OT? It has already been moved to a new repository. It has not been updated in a long while so it's also possible "state of the art Eclipse Help" has moved on? Nobody on call familiar enough right now to know. Frank using Eclipse Help but likewise old bundles and not coming from DITA.

Discussion of plugins: if toolkit is installed on Windows in Program Files, some systems may simply disable the ability to install new plugins or run the integrator. Jarno has played around with plugins that install in an App directory but had issues; may peek at that for fun.

**Item 3: Doc updates and plans, update on documentation call**

3.5.1 will have some updates based on feedback from Lionel about XSL rewrite params. Also contains incremental fixes.

Got inquiry from commercial vendor, asked if we were interested in adding their plugins to the registry. In principle we could but it needs to be publicly available, it's on them to update / maintain, etc. We would also need to make changes to accommodate open source vs commercial plugins (new field in registry UI at <https://www.dita-ot.org/plugins>). They suggested we hold off for now, would participate if they're not the only ones trying to push it.

John K asks about Vale for style guide checking. Hasn't been rolled out but we've done some testing. Do you know if some of the checks could be converted to Schematron? Vale docs are pretty good, rules are in YAML, that's likely what you need to parse.

**Item 4: DITA-OT Day**

On pandemic hold

**Item 5: Other topics**

John K: doing a lot of work to generate JSON rather than HTML or PDF. Content ingested by other tools. Wonder if any others have done this?

**Item 6: Backlog discussion**

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/
