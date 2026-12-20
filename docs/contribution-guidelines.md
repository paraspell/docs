---
overview:
  - icon: bug
    title: Report bugs
    badge: $5–70
    details: Earn rewards based on bug severity.
    link: '#report-a-bug'
  - icon: pull-request
    title: Fix bugs
    badge: $5–250+
    details: Earn additional rewards based on fix complexity.
    link: '#fix-a-bug'

eligible:
  - icon: code
    title: XCM SDK
    details: PAPI version
    link: https://github.com/paraspell/xcm-tools/tree/main/packages/sdk
  - icon: code
    title: XCM SDK
    details: Dedot version
    link: https://github.com/paraspell/xcm-tools/tree/main/packages/sdk-dedot
  - icon: swap
    title: Swap
    link: https://github.com/paraspell/xcm-tools/tree/main/packages/swap
  - icon: zap
    title: XCM API
    link: https://github.com/paraspell/xcm-tools/tree/main/apps/xcm-api
  - icon: search
    title: XCM Analyser
    link: https://github.com/paraspell/xcm-tools/tree/main/packages/xcm-analyser
  - icon: play
    title: XCM Playground
    link: https://github.com/paraspell/xcm-tools/tree/main/apps/playground

# Lowest tier first; tone is gray, green, orange or red
reportRewards:
  - tone: gray
    level: Low
    reward: $5–10
    details: Very minor errors in docs / text / code
  - tone: green
    level: Medium
    reward: $10–15
    details: Minor UI issues, typos, or cosmetic bugs
  - tone: orange
    level: High
    reward: $15–20
    details: Bugs affecting user features or causing functional issues
  - tone: red
    level: Critical
    reward: $20–70
    details: Crashes, data loss, security vulnerabilities, or major broken functionality

fixRewards:
  - tone: gray
    level: Low
    reward: $5–10
    details: Small fix (e.g., 1-2 lines), config changes
  - tone: green
    level: Medium
    reward: $10–50
    details: Contained fix in one module (e.g., edge cases, validation, error handling)
  - tone: orange
    level: High
    reward: $50–250+
    details: Logic changes, multi-file fixes, test additions
  - tone: red
    level: Critical
    reward: No bounty
    details: Fixed by the ParaSpell team, as critical issues need to be assessed immediately
---

# Bug bounty program <MagicEmoji emoji="💸" />

Thank you for your interest in contributing to `xcm-tools`! We reward contributors for reporting and fixing bugs in the project.

<div id="📋-bug-bounty-overview"></div>

<LinkCards :items="$frontmatter.overview" />

## Eligible tools

These tools and apps from the [xcm-tools](https://github.com/paraspell/xcm-tools) monorepo are part of the Bug Bounty Program:

- [XCM SDK (PAPI Version)](https://github.com/paraspell/xcm-tools/tree/main/packages/sdk)
- [XCM SDK (Dedot Version)](https://github.com/paraspell/xcm-tools/tree/main/packages/sdk-dedot)
- [SWAP Extension](https://github.com/paraspell/xcm-tools/tree/main/packages/swap)
- [XCM API](https://github.com/paraspell/xcm-tools/tree/main/apps/xcm-api)
- [XCM Analyser](https://github.com/paraspell/xcm-tools/tree/main/packages/xcm-analyser)
- [XCM Playground](https://github.com/paraspell/xcm-tools/tree/main/apps/playground)

<div id="✅-contributor-eligibility"></div>

## Requirements 

To keep the program focused on genuine human contributors and reproducible bugs, every bug report and fix must meet **all** of these requirements. Submissions that don't are closed without review.

::: details Minimal Contributor Requirements

- **Established account:** your GitHub commit history is at least **6 months** old.
- **Proof of personhood:** set an on-chain identity on the Polkadot People Chain for your AssetHub address and request a registrar judgement ([official guide](https://support.polkadot.network/support/solutions/articles/65000181990-how-to-request-and-cancel-identity-judgement)). [dotID](https://dotid.app/) does this for free, with social/email verification and optional KYC for a stronger judgement. Maintainers check on [Subscan](https://people-polkadot.subscan.io/) that the judgement is at least `Reasonable`. Use the **same address** for payment. Nothing outside the Polkadot ecosystem is needed.
- **[Signed commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits):** sign every commit in your PR with the `-S` flag and include this trailer:
  ```
  AI-Assisted-By: <tool name(s), e.g. "GitHub Copilot", "ChatGPT"> (or "None" if you didn't use one)
  ```
- **AI tools are welcome, autonomous agents are not:** using AI tools (Copilot, ChatGPT, Claude, etc.) is fine if you disclose it, understand the resulting code, and can explain and defend it yourself. Autonomous agents that open PRs without a human reviewing and understanding the change are **not eligible**, regardless of disclosure.
- **Be ready to explain your work:** answer maintainers' review questions specifically and on topic within **5 days**. Without an answer, the PR is closed and the issue is reserved for maintainers to fix. Generic, evasive, or off-topic answers get the PR closed and the reservation forfeited.
- **Extra verification for high-severity fixes:** for 🟠 High fixes, maintainers may ask for a brief live chat or call walkthrough before payout, to confirm that a human authored the change and understands it.

::: danger
Repeated low-effort, undisclosed-AI, or automated submissions will result in a permanent ban from the Bug Bounty Program.
:::

<div id="minimal-reproduction"></div>

:::: details Minimal Reproduction for Bug Reports

Every bug report must include a minimal reproduction. This is the smallest code snippet or API request that triggers the bug through ParaSpell's public interfaces. A reproduction lets us confirm the bug quickly and shows that real users can run into it. Reports without a minimal reproduction will be closed.

Here are examples for the most common public interfaces:

::: code-group

```ts [XCM SDK Builder]
import { Builder } from '@paraspell/sdk'

const tx = await Builder()
  .from('Acala')
  .to('Astar')
  .currency({ location: LOCATION, amount: AMOUNT })
  .sender(SENDER_ADDRESS)
  .recipient(RECIPIENT_ADDRESS)
  .build()

// Expected: a valid transaction is returned
// Actual: throws UnhandledError: <full error message>
```

```bash [XCM API]
curl http://localhost:3001/v2/chains/Hydration/para-id

# Expected: 2034
# Actual: 500 Internal Server Error
```

```ts [Public Function]
import { getAssetsObject } from '@paraspell/sdk'

const assets = getAssetsObject('Acala')

// Expected: <the result described in the docs>
// Actual: throws <full error message> / returns <the incorrect value>
```

:::

A good reproduction:

- **Is complete.** Please replace placeholders such as `LOCATION` and `AMOUNT` with the exact values you used, so that we can run it ourselves. For XCM API calls, include the full URL and any request body. Your own addresses can stay as placeholders unless the bug depends on them.
- **Uses only public interfaces.** These are the Builder, the XCM API endpoints and the functions described in this documentation.
- **Runs against a local XCM API instance.** Please test XCM API bugs on your own local instance instead of the public `api.paraspell.xyz`. The public API serves real apps and users, so test traffic there slows it down for everyone. A local instance also shows you the full error in its console, which makes your report more useful. You can set one up by following [Deploy API on your server](/xcm-api/deploy-api-yourself). It listens on port `3001` by default.
- **Names the version.** For npm packages, include the package name and the exact version you installed, as shown in your lockfile.
- **Shows the expected and actual result.** Include the full error message or the incorrect value, and describe what you expected instead.
- **Is minimal.** Leave out anything that isn't needed to trigger the bug.

The following are not accepted as a minimal reproduction:

- A description of the bug in words only, without code or a request that triggers it.
- Code that calls internal functions directly, for example from the generated JS bundle or from files that the package doesn't export.
- A new unit test (for example in Vitest) that triggers an error that can't occur through the public interfaces.

If you found the bug by reading internal code, please still reproduce it through a public interface. You're welcome to mention the internal function you think causes it.

Bugs in the XCM Playground and errors in the docs can't always be shown in code.

For the Playground, please list the exact steps and inputs that trigger the bug, and add a screenshot or a short screen recording. The Playground saves your inputs in the page URL, so you can also share the URL of the failed transfer or query. For example:

```text
https://playground.paraspell.xyz/xcm-sdk/xcm-transfer?currencies={%22currencyOptionId%22:%22ASTR-NO_ID%22,%22customCurrency%22:%22%22,%22isCustomCurrency%22:false,%22customCurrencyType%22:%22id%22,%22customCurrencySymbolSpecifier%22:%22auto%22,%22amount%22:%22100%22,%22isMax%22:false}
```

For the docs, a link to the page and a quote of the incorrect text are enough.

::::


## Report a bug

::: warning Critical issues
Please don't open a public issue for 🔴 Critical bugs such as security vulnerabilities. If you think that the issue is critical, report it privately by email to [info.paraspell@gmail.com](mailto:info.paraspell@gmail.com) or through the contact form on [paraspell.xyz](https://paraspell.xyz/#contact-us), so that we can assess it immediately.
:::

1. Open an [issue in the repository](https://github.com/paraspell/xcm-tools/issues) and select `Bug bounty report`.
2. Please fill in every section of the issue template and keep the sections as they are. Issues that don't follow the template will be closed. Reports that don't meet every point of the Contributor Eligibility checklist won't receive a reward.
3. Include a [minimal reproduction](#minimal-reproduction). Issues without one will be closed.
4. Submit the issue. Maintainers review it and assign a severity level. Once they confirm the bug, they add the "Confirmed bug 🪲" label, which opens the issue for reservation.

### Rewards for reports

Maintainers determine severity based on impact and may contact you for clarification.

<RewardTiers :tiers="$frontmatter.reportRewards" />

Reporting or fixing grammar errors in the documentation that don't affect functionality or clarity isn't rewarded, but you're very welcome to open a PR fixing them.

## Fix a bug

::: details Reserving the Issue

- Only issues that maintainers have confirmed with the "Confirmed bug 🪲" label can be reserved.
- <span id="👥-collaborating-on-existing-issues"></span>Only the original reporter of an issue can reserve it. Due to time constraints, we're unable to accept reservation requests from contributors who didn't report the issue themselves.
- Comment `I would like to reserve this issue.` on the issue. It is then assigned to you.
- You may reserve **one issue at a time**. Submit or drop your current reservation before reserving another. Issues reserved in violation of this are unassigned.
- Maintainers reserve the right to add the "Will be fixed by maintainers" label to issues that the original reporter doesn't pick up or that need maintainers' attention. Issues with this label can't be reserved.
- Please stay responsive to maintainers and take care with the quality of your PR. If the PR isn't of good enough quality or you don't respond, maintainers will unreserve the issue and add the "Will be fixed by maintainers" label. PRs without a response are also closed.

:::

::: details Submitting the Fix 

**Make sure your PR follows these rules and has high-quality code. We will not review PRs that don't meet our quality standards.**

**Please open PRs only for issues reserved for you.** This way, no two contributors end up working on the same fix.


1. Fork the repository and create a new branch.
2. Commit using a [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) message with a type and scope (see below), including the `Signed-off-by` and `AI-Assisted-By` trailers.
3. Open a [pull request](https://github.com/paraspell/xcm-tools/pulls) and fill in every section of the PR template, keeping the sections as they are. PRs that don't follow the template will be closed. Fixes that don't meet every point of the Contributor Eligibility checklist won't receive a reward.
   - Under **Related Issue**, link your reserved issue with `Closes #<issue number>`.
   - Under **Description of the Fix**, explain **in your own words** what caused the bug and why your change fixes it, rather than only summarizing the diff.
   - Complete the **Contributor Eligibility** and **Checklist** sections and add your Polkadot Asset Hub address.
4. Tag `@michaeldev5` to request a review.

### Commit messages

Write commit messages as `type(scope): description`. This helps automate changelog generation and keeps the project consistent.

- **type** is one of `feat`, `fix`, `perf`, `revert`, `docs`, `style`, `chore`, `refactor`, `test`, `build` or `ci`.
- **scope** is the package or app you changed, named after its folder in `packages/` or `apps/`, for example `sdk-core`, `sdk`, `assets`, `swap`, `xcm-api`, `xcm-analyser` or `playground`.
- **description** says briefly what the commit does.

<div id="example"></div>

For example, a signed fix in the SDK core package, with the `Signed-off-by` (`-s`) and `AI-Assisted-By` trailers:

```bash
git commit -S -s -m "fix(sdk-core): Handle null case in token parser" \
  --trailer "AI-Assisted-By: None"
```

::: details What each commit type means
- `feat`: new features (Features)
- `fix`: bug fixes (Bug Fixes)
- `perf`: code changes that improve performance (Performance Improvements)
- `revert`: revert a previous commit (Reverts)
- `docs`: changes to documentation only (Documentation)
- `style`: code style changes such as formatting or whitespace (Styles)
- `chore`: routine tasks, hidden in changelogs (Miscellaneous Chores)
- `refactor`: code changes that neither fix bugs nor add features (Code Refactoring)
- `test`: adding or updating tests (Tests)
- `build`: changes that affect the build system or external dependencies (Build System)
- `ci`: CI configuration and scripts (Continuous Integration)

:::

### Rewards for fixes

Rewards depend on code complexity and quality, as determined by maintainers. The $250 for High is not a hard cap: the final amount depends on the task and can be higher. Critical issues are fixed by the ParaSpell team, so they carry no fix bounty.

<RewardTiers :tiers="$frontmatter.fixRewards" />

## Tips 

- Follow the existing code style and structure.
- Write meaningful commit messages.
- Include unit tests if applicable.
- Keep PRs focused: one issue per pull request.
- Add inline comments on important changes and new functions.
- Be respectful and collaborative in discussions.

## FAQ 

<div id="💡-can-i-report-and-fix-the-same-bug"></div>
<div id="🔁-contributing-to-your-own-report"></div>

::: details Can I report and fix the same bug?
Yes! You can both **report and fix** the bug. In fact, only the original reporter can reserve an issue to fix it. Once maintainers confirm it with the "Confirmed bug 🪲" label, please reserve it as outlined above before working on the fix.
:::

<div id="🤖-can-i-use-ai-tools-to-help-with-my-fix"></div>

::: details Can I use AI tools to help with my fix?
Yes, using tools like GitHub Copilot, ChatGPT, or Claude to help you write a fix is fine, as long as you disclose it via the `AI-Assisted-By` commit trailer, understand the code you're submitting, and can explain and defend it during review. Submissions from autonomous agents that open PRs without a human reviewing and understanding the change first are not eligible, and repeated attempts will result in a permanent ban.
:::

<div id="🧾-how-do-you-determine-reward-amounts"></div>

::: details How do you determine reward amounts?
- **Bug reports** are evaluated based on user impact and severity.
- **Fixes** are evaluated based on code complexity, design quality, and completeness (tests, documentation).
:::

<div id="🏦-how-do-i-receive-payment"></div>

::: details How do I receive payment?
Your payment will be sent to the `AssetHub Polkadot address` you provided in the issue or PR, and the amount will be paid in `USDC`. Please ensure you only provide non-cex addresses in the PR, because the payment may not arrive correctly. The payment should be processed within 2 business days after the issue is resolved or the PR is merged.
:::

## Need help?

If you're unsure how to start or have questions about an issue or PR, reach out through the contact form on our [landing page](https://paraspell.xyz/#contact-us), on our [X](https://x.com/paraspell), or in our [Telegram](https://t.me/paraspell) support channel.

We appreciate your support and contributions!

The `ParaSpell✨` Team
