<div align="center">

<a href="https://diffuno.com/feedback">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/feedback-hero-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/feedback-hero-light.png" />
    <img alt="Diffuno Feedback — Public Issue Tracker and Product Feedback" src="./assets/feedback-hero-dark.png" width="100%" />
  </picture>
</a>

<br /><br />

<p>
  <a href="https://github.com/diffuno/feedback/issues?q=is%3Aissue+is%3Aopen"><img src="https://img.shields.io/github/issues/diffuno/feedback?style=flat-square&label=Open%20issues&color=2797EE&labelColor=151719" alt="Open issues" /></a>
  <a href="https://github.com/diffuno/feedback/issues?q=is%3Aissue+is%3Aclosed"><img src="https://img.shields.io/github/issues-closed/diffuno/feedback?style=flat-square&label=Resolved&color=1B6B46&labelColor=151719" alt="Resolved issues" /></a>
  <a href="https://diffuno.com/feedback"><img src="https://img.shields.io/badge/Feedback%20Hub-diffuno.com%2Ffeedback-151719?style=flat-square&labelColor=232931" alt="Feedback Hub" /></a>
  <a href="https://diffuno.com/changelog"><img src="https://img.shields.io/badge/Changelog-v0.0.25-151719?style=flat-square&labelColor=232931" alt="Changelog" /></a>
  <a href="https://diffuno.com/docs"><img src="https://img.shields.io/badge/Docs-Product%20Guide-151719?style=flat-square&labelColor=232931" alt="Product Guide" /></a>
</p>

<p>
  <a href="https://github.com/diffuno/feedback/issues/new?template=bug_report.yml"><b>Report a bug</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/diffuno/feedback/issues/new?template=feature_request.yml"><b>Request a feature</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/diffuno/feedback/issues/new?template=feedback.yml"><b>Share feedback</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/diffuno/feedback/issues">Browse issues</a> &nbsp;·&nbsp;
  <a href="https://github.com/diffuno/changelog">Release notes</a>
</p>

</div>

---

**One workspace for every change.** Diffuno brings diffs, Git history, editing, debugging, terminal workflows, collaboration, and repository-aware agents into one desktop workspace.

Diffuno's desktop application source code is closed and maintained privately. This public repository is the single tracker for **bug reports**, **feature requests**, and **product feedback**.

## Choose an Issue Form

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h3>Bug Report</h3>
      <p>Report crashes, broken behavior, Git or editor defects, or UI regressions on macOS, Windows, or Linux.</p>
      <p>
        <a href="https://github.com/diffuno/feedback/issues/new?template=bug_report.yml">
          <img src="https://img.shields.io/badge/Open_Bug_Report_%E2%86%92-C93C44?style=for-the-badge" alt="Open Bug Report" />
        </a>
      </p>
    </td>
    <td width="33.3%" valign="top">
      <h3>Feature Request</h3>
      <p>Propose a new capability or improvement across diffs, Git history, editor, agents, terminals, or task boards.</p>
      <p>
        <a href="https://github.com/diffuno/feedback/issues/new?template=feature_request.yml">
          <img src="https://img.shields.io/badge/Request_a_Feature_%E2%86%92-2797EE?style=for-the-badge" alt="Request a Feature" />
        </a>
      </p>
    </td>
    <td width="33.3%" valign="top">
      <h3>General Feedback</h3>
      <p>Share impressions, usability rough edges, documentation gaps, or real-world repository workflow notes.</p>
      <p>
        <a href="https://github.com/diffuno/feedback/issues/new?template=feedback.yml">
          <img src="https://img.shields.io/badge/Share_Feedback_%E2%86%92-1B6B46?style=for-the-badge" alt="Share Feedback" />
        </a>
      </p>
    </td>
  </tr>
</table>

> [!TIP]
> Before opening a new issue, [search existing issues](https://github.com/diffuno/feedback/issues) to upvote or add context to an open thread, and check [diffuno/changelog](https://github.com/diffuno/changelog) to confirm whether a fix already shipped.

## How Feedback Moves to Release

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/feedback-flow-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/feedback-flow-light.png" />
  <img alt="Workflow from opening a feedback form to triage, build, and release in diffuno/changelog" src="./assets/feedback-flow-dark.png" width="100%" />
</picture>

## Writing an Actionable Bug Report

Including a few concrete details lets maintainers reproduce and fix issues faster:

| Detail | Why it helps | Where to find it |
| --- | --- | --- |
| **Diffuno version** | Confirms whether the behavior is on the current build (for example `0.0.25`) | **About Diffuno** or **Settings → Updates** |
| **OS & architecture** | Isolates platform packaging, GPU, or shell differences | macOS (`arm64` / `x64`), Windows (`x64`), Linux (`AppImage` / `.deb`) |
| **Reproduction steps** | Gives a deterministic path from clean state to failure | Numbered steps + expected vs. actual result |
| **Redacted diagnostics** | Surfaces renderer or main-process errors without exposing secrets | **Settings → Diagnostics → Support Bundle** |

<details>
<summary><b>How to export a redacted Support Bundle in Diffuno</b></summary>

1. Open **Settings → Diagnostics** inside Diffuno.
2. Export a **Support Bundle**—sensitive paths, tokens, and credentials are stripped automatically.
3. Review any log excerpt or screenshot before pasting it into a public issue to make sure no private repository names or secrets remain.

</details>

## Privacy & Security Boundaries

> [!CAUTION]
> **Everything in `diffuno/feedback` is public.**
>
> - **Never** attach API keys, authentication tokens, credentials, personal data, or private source code.
> - **Do not** file security vulnerabilities or sensitive privacy issues as public GitHub issues. Report them privately to **[privacy@diffuno.com](mailto:privacy@diffuno.com)**.

Read **[diffuno.com/your-data](https://diffuno.com/your-data)** for how Diffuno handles local workspace state, operating system credential storage, and configurable AI providers.

## Links

| Resource | URL |
| --- | --- |
| **Diffuno Website** | [diffuno.com](https://diffuno.com) |
| **Download Diffuno** | [diffuno.com/download](https://diffuno.com/download) |
| **Product Guide** | [diffuno.com/docs](https://diffuno.com/docs) |
| **Release Changelog** | [diffuno.com/changelog](https://diffuno.com/changelog) · [diffuno/changelog](https://github.com/diffuno/changelog) |
| **Web Feedback Hub** | [diffuno.com/feedback](https://diffuno.com/feedback) |
| **GitHub Organization** | [@diffuno](https://github.com/diffuno) |

---

<div align="center">
  <a href="https://github.com/diffuno">
    <img src="./assets/diffuno-mark.svg" alt="Diffuno mark" width="26" />
  </a>
  <br />
  <sub><b>Diffuno</b> — One workspace for every change.</sub>
</div>
