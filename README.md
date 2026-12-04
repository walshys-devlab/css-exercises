# Harbour Community Hub — Responsive UI Component Practice

> **Simulated client project | Planned training work, not a paid engagement.** No implementation or completion is claimed by this brief.

## Project overview

- **Sector:** Charity and community services
- **Learning stage:** 2 — CSS workshop
- **Client context:** A fictional community organisation needs reusable accessible visual components for its information website.
- **Team:** Content editor supplies text; designer specifies component states; QA checks responsive behaviour; trainee builds components.
- **Budget:** £0 learning tools; no purchase required.
- **Schedule:** Start when the project manager assigns this project. Aim for four weeks or less at five study hours per week, with learning and rework included. Agree actual due dates at kickoff rather than treating every repository as active simultaneously.

## Scope and exclusions

Service card, notice banner, navigation, button states and responsive two-column section. No backend. Complete relevant Odin exercises first; retain upstream instructions and attribution.

## Development tickets

- [ ] UI-01 (45m): select relevant original CSS exercises and record learning goals.
- [ ] UI-02 (90m): practise box model, spacing and Flexbox.
- [ ] UI-03 (90m): build a standalone community component demo.
- [ ] UI-04 (60m): test 320/768/1280px layouts, visible focus and contrast.

## Acceptance criteria

Components work at all three widths; keyboard focus visible; headings readable; demo distinct from original exercise solutions.

## Files and folders

Create a separate `client-demo/` folder, leaving original Odin exercise directories intact.

## How to begin

1. Read this brief, then report any unclear requirement to the simulated project manager.
2. Clone this repository locally (or pull if already cloned). Open it in VS Code.
3. Complete only the first ticket; record your work and questions before moving on.
4. Use Git to commit your own work in small, meaningful changes. When learning branches, request a review before merging.
5. Record test results, known limitations, and setup instructions before demo or handover.

## Evidence and sign-off

- [ ] Working code written and explained by the trainee.
- [ ] Test evidence recorded, including failures and fixes.
- [ ] README updated with actual setup instructions and project status.
- [ ] Simulated stakeholder acceptance reviewed; no actual customer approval claimed.

## Current status

Not assessed. Update this section after each session with actual evidence, blockers and next ticket.

---

## Original README (retained for reference)

# CSS Exercises

These exercises consist of a series of CSS-related tasks intended to complement the HTML and CSS content on The Odin Project (TOP). They should only be completed when instructed during the course of the curriculum.

When doing these exercises, please use all documentation and resources you need to accomplish them. You are _not_ intended to have any of this stuff memorized at this point. Check the docs, use Google, and do what you need to do (besides checking the solutions) to get them done.

> [!IMPORTANT]
> We encourage you to practice your git skills by committing your changes and pushing them to your own fork.  However, please **DO NOT** open a Pull Request to have your solutions merged into this repo or to show your solution.  If we were to merge your changes the exercises would no longer be available as intended for new learners, and opening a PR only causes additional work for us, as we have to close it without merging.

## Contributing

If you have suggestions to improve an exercise, ideas for a new exercise, or notice an issue with an exercise, please feel free to open an issue after thoroughly reading our [contributing guide](https://github.com/TheOdinProject/.github/blob/main/CONTRIBUTING.md).

## How To Use These Exercises

1. Fork this repository.
   - A *fork* is your own copy of a repository stored on your GitHub account. To learn how to fork a repository, see the GitHub documentation on [how to fork a repo](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#forking-a-repository).
1. Clone your *forked* repository.
   - A *clone* is a copy of a repository on your local machine. If you need help cloning to your local environment, you can learn how from the GitHub documentation on [cloning a repository](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository-from-github/cloning-a-repository).
1. Go to an exercise directory and open the HTML file in a web browser. You can open the file directly or use something like VSCode's Live Preview extension.
1. For each exercise, read the README thoroughly before starting any work.
    - Each README has a "Self Check" list. Use it as a list of **requirements** to make sure your solution matches the "Desired Outcome" image.
1. Make your edits in the `index.html` and/or the `style.css` files in order to make the output in your browser look like the Desired Outcome image(s).
    - Depending on the instructions of the exercise, you may only need to make edits in one of these files.
1. Once you successfully finish an exercise, check TOP's example solution.
    - You should not be checking the solution for an exercise until you finish it!
    - If your solution differs from TOP's solution (and still passes the exercise's requirements), that is completely fine. The provided solution is only an example and there are always multiple approaches. Feel free to ask in our Discord if there are parts of the example solution you do not understand.

> [!IMPORTANT]
> Do not submit your solutions to this repo, as any PRs that do so will be closed without merging.

## Some Hints

- The provided example solutions put all changes at the _end_ of the CSS file, which may duplicate some selectors (e.g. there might be a `body {}` in the given CSS and another `body {}` in the solution). When you are working on an exercise, it is best practice to add your CSS to existing selectors instead of duplicating them at the end of the file. We're sacrificing this best practice in our official solutions to make it extra clear to you what things we changed to solve the exercise.
- Unless listed in the self-check section, do not worry about getting the exact pixel value for things like margin, padding and font size. These exercises are intended to test your knowledge of CSS, not your ability to guess that a screenshot is using `font: sans-serif bold 16px` or that the margin is _exactly_ `42px`.
- You may need to add some elements to your HTML to get things into the right spot. (For the first few exercises, we make it explicit when this needs to happen.)
- You may need to add more selectors to your CSS file. The first few exercises have almost everything already done for you, but as you progress, you'll find that you need to add more and more selectors to get the correct result.

