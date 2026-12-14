# CLAUDE.md

Read and follow [CONTRIBUTING.md](CONTRIBUTING.md) before any change: the README rule, the commit conventions, the code review criteria and the pull request checklist.

## Review before a pull request

After the last change, review the whole diff against the code review criteria of CONTRIBUTING.md. Review it again after every change made during the review.

- **Nothing new starts by default and no dependency is added without need: this comes first.** A change does not make a package enable a service, a timer or an autostart entry that was not enabled before. Read the `.install` script, the unit files and the `depends` lines the change touches, and say in the pull request description what the package now starts or pulls in
- Correctness, edge cases and error paths included
- Nothing runs when the feature is off, and defaults are unchanged
- Tests cover the change and pass; README and docs match the code

@CONTRIBUTING.md
