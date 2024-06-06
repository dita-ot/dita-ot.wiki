Attendance: Kerry Langford, Roger Sheen, Justyna Hietala, Peter Shepton, Julien Lacour, Frank Wegmann, Nick Fernholz, Lief Erickson, Guillaume Delory, Jarno Elovirta, Brianna Stevens-Russell, Chris Papademetrious, John Pashley

## Item 1: Any updates about prior releases?

4.2.3 is out in the world. No project board for 4.2.4 yet.

## Item 2: DITA-OT Next Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/46

Been thinking about LwDITA and undefined keys. Some people assume that if you don't define a key, you just get that value in brackets. Trying to think of how to handle this / what it means.

Thinking more about run-time resolution of integration / extension points. Has always been called "integration", done in advance; thinking about how to do it at runtime. It's a bit slower to parse that - but would allow you to run plugins from JAR files, without writing new files to disk. Won't be finished in near future but Jarno has been playing with it.
* What does it mean for the plugins out there today? A: The way you write plugins would likely change a bit. We assume specific directories in a specific location, but if it's just JAR files, things change. People fluent in Java way of doing things will find this a normal way to work. But you probably would not be able to run the same plugin in the old and new way. But idea has been that you need to pick one way of defining a plugin, and then depends on where you run it. A web server with just JAR files? Or unzipped on a file system like today? So answer not totally clear. Would like to have a graceful way of moving to the new way. Note ... background work has been going on for 10 (??) years that slowly move in a direction to make this possible.

Have some outstanding tasks to update Gradle builds. Would like to get to a newer version, but the last time it was looked at, there was a blocker, and then we waited a long time so some of that is forgotten. Will have to try again and hit the blocker again. Hopefully that discussion was in the pull request rather than slack, as slack messages would have disappeared by now.

Noteworthy - Java 23 was released today. We want to get our stuff working with Java 21, if so great, if 23 even better. Although we will be compiling our code with 17. Frank notes that it would be good for docs to have a paragraph about how DITA-OT handles Java versions. Java 21 is the latest long-term-support version, but not in a hurry to move to that. Java 25 will be the next LTS version. Could have statement like - requires at least 17, and tested with 21 (could set up github action to test with 21...). Compiling with 17 means it will require *at least* 17 but should work with higher versions.

Ops board: https://github.com/orgs/dita-ot/projects/39

## Item 3: Doc updates and plans

Suggestion came up - may want to remove some deprecated stuff from docs, like double-hyphen syntax for subcommands. CLI syntax has evolved for a bit. Double hyphen works for a lot of parameters, for a while also worked for subcommands, then have single hyphen on some items for backwards compatibility. Idea for now is ... document the commands as we want them used like `dita install` rather than `dita --install`. When do we remove the other ones? When it's removed, or deprecated, or already? Per the code - the old way has been deprecated for years now. Consensus ... we can already drop the deprecated items from the docs. Jarno will likely remove support in next major release.

We have a topic about "implementation dependent features" -- where spec says things may differ, we describe how we handle it. May need to revisit that and ensure it's still correct. Colleagues from Nokia went through spec and found all of those "dependent" things, and now ask if we should address each item. Haven't dug into the list fully yet. Would we as a project be able to scan that doc and either respond in comments or in the issue, and say whether we should update? Issue is here: https://github.com/dita-ot/docs/issues/36

## Item 4: DITA-OT Day 2025?

...

## Item 5: Other discussion

Markdown format: what is the best default if the input doc does not have a title? Parser may not have access to the file name, so cannot reliably default to that. Might have underscores in file name also. The lack of title is allowed in order to read in wiki type content. So, if you don't have title, should we generate with an empty title, maybe with a warning? This seems like the most reasonable option. DITA topics can have empty title, and several of the output formats already warn about that. Seems reasonable that if you are sending an MD file into a DITA processor, without a title, it is treated the same as an empty title.

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
