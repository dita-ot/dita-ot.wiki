Attendance: 

## Item 1: Any updates about prior releases?

No more patches expected for 3.5...
## Item 2: DITA-OT 3.6 Development status and updates

Project board for next release: https://github.com/orgs/dita-ot/projects/21

## Item 3: Doc updates and plans

- PRs to preserve metadata
  - Preserve page description metadata
    https://github.com/dita-ot/org.dita-ot.html/pull/10
    _(open issue: preserving short descriptions in abstracts)_
  - Render page description metadata (merged since last month)
    https://github.com/dita-ot/website/pull/423
- Gradle 6.7 upgrade?
  - Errors with docs build due to use of `${basedir}` for `args.hdr`
  - Alternatives?
    - Solve issue with relative references
    - Anchor `args.hdr` path with something other than `${basedir}`
    - Ask Eero about updating his Gradle plug-in
    - Switch from Gradle plug-in to project files
- WIP for 3.6
  - Lint docs with Vale
    https://github.com/dita-ot/docs/pull/284
  - Format docs source files with Prettier
    https://github.com/dita-ot/docs/pull/308
- What would we want to emphasize as 3.6 release highlights?

## Item 4: Travis / GitHub Actions

Travis beginning to throttle open source projects. 

## Item 5: Other topics

...

## Item 6: Backlog discussion

Project boards: Project boards: https://github.com/orgs/dita-ot/projects/

Time to go through pull requests, issues tracker, determine how to handle open issues.
