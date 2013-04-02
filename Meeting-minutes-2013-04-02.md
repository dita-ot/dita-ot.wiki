# Subject Scheme Discussion

Attendees: Robert, Eliot, George, Radu, Kris

* Fixing up our code (cleanup of inefficient / poorly written sections)
    1. Jarno splitting off gen-list and debug-filter from scheme code. Should make things easier to test because the code is separated; also makes the build more efficient for teams that do not use scheme.

* Specification-defined items that are missing in our implementation, and/or bugs
    1. Kris opened bug: we currently require type="subjectScheme" to process schemes
    1. Kris opened bug: not processing schemeref element

* Need clarification from specification (OASIS input before we implement)

* New features unrelated to specification 
    1. Add support for schemes that can be specified with a plug-in, and possibly with a command line option