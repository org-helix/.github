# Contributing to Helix

Thank you for helping. Helix builds free, open source software for every use, native and respectful, and every report, idea and change makes it better for the people who use it.

This guide applies to every Helix repository. A repository may add its own instructions in its README (how to build, test and release it); read them before you start.

## Ways to help

- **Report a bug**: open an issue in the repository of the project, with the **Bug report** form. Say what you did, what you expected and what happened, and which version and system you use.
- **Suggest an idea**: open an issue with the **Idea** form. Start from the problem you want to solve, and who has it.
- **Improve a translation**: every Helix app is in French and English. A wrong or awkward phrase is a bug worth reporting, or fixing directly.
- **Send a change**: see below.

Issues and pull requests are welcome in English or French.

To report a security problem, do **not** open an issue: follow the [security policy](SECURITY.md).

## Sending a change

1. For anything larger than a small fix, open an issue first so we can agree on the approach before you spend time on it.
2. Fork the repository and create a branch from `main`.
3. Make the change, following the conventions below and the repository's README.
4. Run the repository's checks locally (each README has a **Development** section with the commands). CI runs the same checks on every pull request.
5. Open a pull request against `main` and fill in the template. Keep it to one topic; several small pull requests are easier to review than one large one.

### Conventions shared by every project

- **Privacy is not negotiable.** No analytics, no ads, no trackers, no third-party requests, no Helix account (the one exception is almaex’s shared server, joined by choice; hosting your own stays possible). Apps work offline whenever the use allows, and one that works offline today must keep doing so.
- **French and English, always.** Every user-facing text is written in both languages, in the same change.
- **Accessible by default.** Text and background colours meet WCAG AA; tests check it. Interactive elements are reachable by keyboard and labelled for screen readers.
- **Helix design.** Colours come only from the Helix palette, defined in one place per project (`HelixPalette.kt`, `theme.rs`, `theme.css`). Type is Bricolage Grotesque for titles and Geist for text. No drop shadows.
- **Commit messages** start with a verb in the imperative and say what the change does for the user, for example `Escape the byte-order mark stripped from imported files`.
- **Tests** come with the change: new behaviour has a test, and a fixed bug has a test that would have caught it.

## Licence

Helix software is released under the [GNU General Public License, version 3](https://www.gnu.org/licenses/gpl-3.0.html). By contributing, you agree that your contribution is released under the same licence as the repository you contribute to.

## Code of conduct

Everyone taking part in Helix follows the [code of conduct](CODE_OF_CONDUCT.md).
