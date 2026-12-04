# Week 6: review an agent's pull request

> **Karwan (developer), on Slack, 23 December:** The agent built gift cards overnight. Rawan wants them live for the sale on the 26th. All the tests pass. Can you review it before I merge tomorrow morning? The change is in `week6/agent-change.patch` and the agent's PR description is in `week6/pr-description.md`.

The whole change was written by a coding agent. Some of it is good. Review it the way you would review a colleague's pull request that is about to go live in a shop that takes real money.

## Set up the pull request (about 15 minutes)

Start from an up-to-date `main` branch and run:

```
git checkout main
git pull
git checkout -b week6-gift-cards
git apply week6/agent-change.patch
git add -A
git commit -m "Add gift cards for the year-end sale"
git push -u origin week6-gift-cards
```

On GitHub, open a pull request from `week6-gift-cards` into `main`. Copy the title and description from `week6/pr-description.md`.

**Do not run `npm install` yet.** Step 2 of the assignment asks you to check every new dependency first. You can run the tests with the packages you installed in Week 5: `npm test`.

If `git apply` fails because you changed the same files in Week 5, run `git apply --3way week6/agent-change.patch` and fix the conflicts, or ask in #sc-help.

---

*All people and messages are fictional and created for this course.*
