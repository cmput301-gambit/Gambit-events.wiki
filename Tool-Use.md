# Tool Use

Owner: Avnil Sharma

## Links

- [Project Board](https://github.com/orgs/cmput301-gambit/projects/3)
- [Issues](https://github.com/cmput301-gambit/Gambit-events/issues)
- [Commit history (Contributors)](https://github.com/cmput301-gambit/Gambit-events/graphs/contributors)
- [Wiki edit history](https://github.com/cmput301-gambit/Gambit-events/wiki/_history)
- [AI use statement (README)](https://github.com/cmput301-gambit/Gambit-events#ai-use-statement)

## Where Things Live

| What | Where |
|---|---|
| Product backlog | One GitHub Issue per user story [Issues](https://github.com/cmput301-gambit/Gambit-events/issues) & [Product Backlog](https://github.com/cmput301-gambit/Gambit-events/wiki/Product-Backlog) |
| Task tracking | [Project Board](https://github.com/orgs/cmput301-gambit/projects/3) |
| Mockups, storyboards, CRC cards | [UI Mockups](https://github.com/cmput301-gambit/Gambit-events/wiki/UI-Mockups), [Storyboards](https://github.com/cmput301-gambit/Gambit-events/wiki/Storyboards) & [CRC Cards](https://github.com/cmput301-gambit/Gambit-events/wiki/CRC-Cards) |
| Team members | [doc/team.txt](https://github.com/cmput301-gambit/Gambit-events/blob/main/doc/teams.txt) & [README](https://github.com/cmput301-gambit/Gambit-events) |
| Licence | [LICENSE](https://github.com/cmput301-gambit/Gambit-events/blob/main/LICENSE.md) (Apache 2.0) |

## Issues

- One issue per user story, titled with its story number from the project description, e.g. `US 01.02.01`.
- Body: original story text, explanation (our interpretation), criteria, story points, risk level.
- Board columns: Todo → In Progress → Done.
- When a member starts an issue, they assign themselves and move it to In Progress; closing the issue moves it to Done.

## Commits and Branches

- Every member commits from their own GitHub account. No committing on behalf of a teammate.
- Small, frequent commits with messages that say what changed (e.g. `Add CRC card for Lottery`, not `update`).
- Work on your own branch and merge to `main` through a pull request reviewed by a teammate.
- No rebasing or force-pushing shared branches. Every member runs once:

      git config --global pull.rebase false

## Files That Never Go in the Repository

Excluded by `.gitignore`:

- `build/`, `.gradle/`, `.idea/`, `local.properties`, `*.iml`
- `google-services.json` and any API keys (Once Firebase is added in Part 3)

## AI Tools

If any deliverable was produced with an AI tool, the README states which tool, what it was used for, and roughly how much of the work it did.