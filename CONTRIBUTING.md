# Contributing to `mgifford/html2sign-language`

Welcome! Thank you for your interest in contributing to **`mgifford/html2sign-language`**. We are glad you are here and appreciate every contribution—whether you are writing code, refining HTML-to-sign-language mapping logic, improving accessibility, adding test fixtures, reporting bugs, suggesting features, or polishing documentation.

Inspired by [The Good Docs Project](https://gitlab.com/tgdp/templates/-/blob/main/CONTRIBUTING.md), this guide explains how to get started and collaborate effectively in this repository.

## Welcoming Contributors with Disabilities

Contributors with disabilities—including Deaf, hard-of-hearing, blind, low-vision, neurodivergent, speech-disabled, and mobility- or dexterity-disabled contributors—are essential and deeply valued members of this community. Building tools that bridge HTML and sign language requires genuine inclusion, respect for signing communities, and real-world accessibility expertise.

* **Work in the Way That Fits You Best:** Use whatever editor, terminal, browser, GitHub workflow, and assistive technology works best for you, including screen readers (such as NVDA, JAWS, VoiceOver, Orca, or TalkBack), browser zoom or magnification, high-contrast or custom color themes, captioning/interpretation setups, voice input, switch controls, or keyboard-only navigation. You never have to disclose a disability to participate or ask for support.
* **Honor Linguistic and Community Context:** Sign languages are full, natural languages with their own grammar, spatial syntax, and cultural traditions—not direct word-for-word encodings of spoken or written languages. Contributions should treat sign language concepts and visual representations thoughtfully, accurately, and respectfully, while clearly noting experimental scope or limitations.
* **Tell Us About Any Barriers:** If any instructions, commands, interfaces, or workflows in this repository create a barrier for you, please open an issue or reach out so we can fix it.

## Table of Contents

1. [How to Set Up the Development Environment](#how-to-set-up-the-development-environment)
2. [Coding Standards and Style Guidelines](#coding-standards-and-style-guidelines)
3. [How to Report Bugs and Request Features](#how-to-report-bugs-and-request-features)
4. [How to Submit Changes (Pull Request Process)](#how-to-submit-changes-pull-request-process)
5. [Testing Requirements](#testing-requirements)
6. [Code Review Process](#code-review-process)
7. [Community Guidelines and Communication Channels](#community-guidelines-and-communication-channels)

## How to Set Up the Development Environment

### Prerequisites

* A [GitHub](https://github.com/) account.
* [Git](https://git-scm.com/) installed locally.
* One or more modern web browsers (such as Firefox, Chrome, Edge, or Safari) for testing markup rendering, layout, and browser behavior.
* Any runtime or build tools used by the repository (such as **Node.js** / **npm** or **Python 3** if scripts, tests, or local servers are present in the project).
* Any assistive technologies, display settings, or input tools you use in your daily workflow.

### Setup Steps

1. **Fork the repository** on GitHub from `https://github.com/mgifford/html2sign-language`.

2. **Clone your fork** and add `upstream` so you can stay in sync with the main repository:

   ```bash
   git clone https://github.com/<your-username>/html2sign-language.git
   cd html2sign-language
   git remote add upstream https://github.com/mgifford/html2sign-language.git
   git fetch upstream
   ```

3. **Create a branch** for your change from `main` (or the repository's default branch):

   ```bash
   git checkout -b feature/your-change-name
   ```

4. **Inspect the repository and install dependencies:** Check `README.md` along with any `package.json`, `requirements.txt`, scripts, or configuration files in the repository to see what dependencies or local server/build steps apply to the files you are working on.

## Coding Standards and Style Guidelines

### Accessibility, Semantics, and Inclusive Design

* **Use Semantic HTML First:** Prefer native semantic HTML elements (`<main>`, `<nav>`, `<section>`, `<article>`, `<button>`, `<a>`, headings, lists, and properly associated labels) over generic containers or custom scripted widgets when standard HTML fits.
* **Support Visual Comfort and Motion Preferences:** Never rely on color alone to communicate meaning or status; maintain clear contrast; support browser zoom and responsive reflow; and honor `prefers-reduced-motion` for animations, transitions, or motion cues.
* **Keep Labels and Instructions Modality-Independent:** Avoid directions or descriptions that depend solely on visual placement or color (such as "on the left" or "the red button").

### Code Clarity, Sign Language Framing, and Documentation

* **Be Transparent About Scope and Approximations:** Clearly document what your code or mapping does—whether parsing HTML structure, generating glosses or visual cues, or integrating sign language media—and state clearly where automated or rule-based logic is experimental or approximate rather than a replacement for fluent signers or qualified interpreters.
* **Write Clean, Maintainable Code:** Match existing project conventions in HTML, CSS, JavaScript, and any supporting scripts. Break complex logic into small, readable functions and add comments where structural or linguistic choices need explanation.
* **Keep Markdown Clear and Accessible:** Use logical heading hierarchy, concise wording, descriptive link text (avoiding vague phrases like "click here"), and fenced code blocks with language tags. Double-check any AI-assisted contributions for accuracy, accessibility, and respectful language.

## How to Report Bugs and Request Features

### Before You Open an Issue

* **Search existing issues** and check `README.md` and repository docs to see if the topic already exists.
* **Use an issue template** if one is available in `.github/ISSUE_TEMPLATE/`.

### Reporting a Bug

Include:

* **Clear, specific title:** Briefly state the problem (for example, broken HTML parsing on nested elements, incorrect mapping output, keyboard focus trap, screen-reader announcement issue, or layout overlap).
* **Reproduction steps:** Provide a minimal HTML sample or input, exact steps or commands to reproduce the issue, and what you expected versus what happened.
* **Environment details:** Mention your OS, browser or runtime versions, display/zoom settings, and any assistive technologies used. Do not include private or sensitive information in public issues.

### Requesting a Feature or Enhancement

Include:

* **Who benefits and why:** Explain the user need—such as Deaf or hard-of-hearing users, sign language learners/researchers, web authors, or developers—and the problem it solves.
* **Expected behavior:** Describe how the feature, mapping behavior, configuration option, or documentation update should work, including edge cases.
* **Accessibility and inclusion considerations:** Share how the proposed change affects readability, motion/visual comfort, keyboard/screen-reader support, and sign language accuracy or respect.

## How to Submit Changes (Pull Request Process)

1. **Keep changes focused:** Scope each pull request to a single feature, fix, test addition, or documentation update.
2. **Write clear commit messages:** Use concise, descriptive commit messages that explain the purpose of each change.
3. **Sync with `upstream/main`:** Rebase or merge recent upstream changes before opening or finalizing your PR:

   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

4. **Open a Pull Request** against `mgifford/html2sign-language`:
   * Describe **what** changed, **why** the change is needed, and any limitations, edge cases, or assumptions.
   * Reference related issues (for example, `Closes #15` or `Related to #8`).
   * Summarize the tests, browser checks, and accessibility checks you performed.
   * Engage constructively with review feedback and push follow-up commits to your branch.

## Testing Requirements

Before marking a pull request ready for review, please verify your changes:

* **Run project tests and checks:** Execute any unit tests, linters, markup/schema validators, or CI workflows defined in the repository.
* **Add tests for new or modified behavior:** Add test cases or sample fixtures covering new features, bug fixes, and relevant edge cases.
* **Verify rendering and accessibility:** Test changes in a browser across standard and zoomed viewports (such as 100% and 200%), check keyboard-only navigation and focus indicators, test `prefers-reduced-motion` and high-contrast modes where applicable, and test with a screen reader (such as NVDA, JAWS, VoiceOver, or Orca) for UI or HTML changes.

## Code Review Process

Code reviews in `mgifford/html2sign-language` aim to be collaborative, clear, and supportive.

* **What reviewers check:** Functional accuracy, edge-case handling, HTML/accessibility standards, clarity and respectfulness of sign language framing and documentation, test coverage, and maintainability.
* **Timelines:** Because reviews are handled alongside other commitments, turnaround times can vary. Feel free to add a polite comment if your PR has been waiting for a review.
* **Merging:** Once review feedback is resolved, required checks pass, and reviewers approve, a maintainer will merge the pull request.

## Community Guidelines and Communication Channels

* **Code of Conduct:** All participants must help keep `mgifford/html2sign-language` welcoming, inclusive, and free from harassment, discrimination, or ableism. Please follow the repository's Code of Conduct (based on the [Contributor Covenant](https://www.contributor-covenant.org/)) in all project spaces and when representing the project.
* **Where to Connect:**
  * **GitHub Issues:** Best for reporting bugs, requesting features, flagging accessibility barriers, and discussing ideas or roadmap items.
  * **GitHub Pull Requests:** Best for submitting code, test, and documentation changes and discussing specific implementation details.
  * **Repository Docs:** Review `README.md` and other files in `mgifford/html2sign-language` for project overview, examples, and current notes.

Thank you again for contributing to `mgifford/html2sign-language`!