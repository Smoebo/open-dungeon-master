# OGM open-source resources

These are free programs, credits, and infrastructure OGM (Open Game Master, formerly Open Dungeon Master) can apply for. They make the project cheaper and more trustworthy to run: signed releases, faster CI, crash visibility, and more distribution channels. They don't bring in players by themselves.

Last updated 14 Dec 2026. This file is refreshed after each weekly scan.

**Repo snapshot (14 Dec 2026):** the repos are [`Lebbitheplow/open-game-master`](https://github.com/Lebbitheplow/open-game-master) and [`Lebbitheplow/open-game-master-client`](https://github.com/Lebbitheplow/open-game-master-client) (old `open-dungeon-master` URLs redirect), and the site is [opengamemaster.com](https://opengamemaster.com). The server repo has 111 stars, 54 forks, and 20 contributors (the count includes `claude`, `github-actions[bot]`, `snyk-bot`, and Lebbi, so 16 are outside people). It's MIT-licensed. v0.45.3 (12 Dec) is the latest stable release, with v0.46.1 out as a pre-release on 14 Dec. The client repo has 4 stars, 14 forks, and 9 contributors; its latest stable is 0.36.3 (12 Dec), with 0.37.1 as a pre-release. The app now ships French, Spanish, German, Simplified Chinese (v0.45.0), and Turkish (v0.46.1) UI text. FUNDING.yml lists `Lebbitheplow` and Ko-fi, but there's still no live GitHub Sponsors profile (checked 14 Dec), so the Sponsor button only shows Ko-fi. The Android app is on [Google Play](https://play.google.com/store/apps/details?id=com.opendungeonmaster.app) under the old package id `com.opendungeonmaster.app`. The desktop app is also on the [Microsoft Store](https://apps.microsoft.com/detail/9NCKCPBTDTZR) and the [Snap Store](https://snapcraft.io/open-game-master) (see Already done); all three store listings link opengamemaster.com. The server repo's topics include `virtual-tabletop`, `dnd-5e`, `ttrpg`, `local-llm`, `games`, `server`, and several `tabletop-*` tags; `ollama` and `self-hosted` are still missing, and the client repo still has no topics.

**Naming:** Wizards of the Coast trademarks "Dungeon Master," so the product is now OGM, Open Game Master. The GitHub repos were renamed by 9 Nov. Any program form already filed under the ODM name or old URLs should be updated.

## Fix first: no LICENSE file in the client repo

`open-game-master-client` has no LICENSE file (still missing on 14 Dec). `package.json` says MIT, but GitHub shows no license, and SignPath and the Android repos check for one.

1. Add an MIT LICENSE file to the client repo, matching `package.json`.
2. Stop shipping duplicate release assets under the old `open-dungeon-master-client` name. These still appear on current releases: 6 of the 27 assets on v0.36.3 use the old name (14 Dec).
3. Check whether the `odm://` link scheme should change with the rename. It is still registered in `electron-builder.yml` (checked 14 Dec).
4. Update the download page again. On 14 Dec, [opengamemaster.com/download](https://opengamemaster.com/download/) still points at client v0.33.3 and server v0.42.3, now three stable releases behind (current stable is client 0.36.3 and server 0.45.3). The home page also still shows server v0.42.3. The download page links the Snap Store and Microsoft Store listings.

## New on 14 Dec

**Heads-up first:** on 8 Dec Lebbi closed both listing PRs he had open, [ollama/ollama#19728](https://github.com/ollama/ollama/pull/19728) and [awesome-dnd#121](https://github.com/flamableconcrete/awesome-dnd/pull/121), without merging and without a comment. The reason isn't stated anywhere we can see. Ask Lebbi whether he wants directory and list submissions right now before anyone opens new ones, including the two listings below.

| Program | What we get | What it needs | Who acts |
|---|---|---|---|
| [Open App Scout (tortuvshin/open-apps)](https://github.com/tortuvshin/open-apps) | A record in a 4.5k-star open-source apps catalog that also builds the searchable [openappscout.com](https://openappscout.com). Its Games section already lists self-hostable games such as Patzer. | The [submit form](https://openappscout.com/submit/) reads a public GitHub repo and opens the PR for you (one `content/records/<slug>.md` file). Criteria ([CONTRIBUTING](https://github.com/tortuvshin/open-apps/blob/main/CONTRIBUTING.md)): a usable app with a public repo, a verifiable open-source license, and enough docs to evaluate it. Popularity is context, not a gate. Repos under 100 stars or younger than six months get a "Young project" caveat; the server repo (111 stars, created 17 Jul) gets that caveat until mid-January. Submit the server repo, which has a LICENSE file, not the client. Active: PRs merged 5 and 9 Dec. Already-done check (14 Dec): no OGM record in `content/records`, no PR or issue mentioning it, and `openappscout.com/apps/open-game-master/` returns 404. | Albert or Lebbi, once Lebbi says yes |
| [Awesome Self-Hosted AI (glincker)](https://github.com/glincker/awesome-selfhosted-ai), "Rising" lane | A line in a newer (244-star, created 31 Oct) self-hosted AI list. Its "Home and Personal AI" category holds local apps like AI Novel Writer and OGAM; new projects sit in "Rising" until 500 stars. | Rules ([CONTRIBUTING](https://github.com/glincker/awesome-selfhosted-ai/blob/main/CONTRIBUTING.md)): an open-source license, can run on your own hardware, pushed within 90 days, working install instructions (Docker counts), and for Rising, 100+ stars and under a year old. The server repo meets all of these. Open the "Submit a project" issue form, or send a PR adding `{ "name", "repo", "category", "description", "rising": true }` to `data/projects.json`. Description is one sentence, 120 characters max, with no marketing language, emoji, or dashes. Say it's your own project. Active: PRs merged 11 and 13 Dec. Already-done check (14 Dec): not in `data/projects.json`, no issue or PR mentioning it. | Albert or Lebbi, once Lebbi says yes |
| [OpenHands Cloud OSS Credit Program](https://www.openhands.dev/blog/openhands-cloud-oss-credit-program-supporting-open-source-maintainers) | Typically $100 to $500 in OpenHands Cloud credits (AI coding agent) per maintainer, with refills of $100 to $300 after you show use | You need write access to a repo with 100+ stars, 20+ merged PRs in the last 90 days, and at least 2 outside contributors, and you must have authored 5+ merged PRs yourself in those 90 days. The server repo clears all of these. Apply on the [Google Form](https://forms.gle/zRt9QdguqVu3D5Uj6) (open on 14 Dec); OpenHands reviews weekly. Albert has many merged PRs but no write access, so only Lebbi qualifies unless that changes. It overlaps with Ona, Codex for Open Source, and Kilo, so only apply if Lebbi would use it. Already-done check: no mention of OpenHands in either repo or on the site; there's no public grantee list. | Lebbi |
| [FUTO microgrants](https://futo.org/grants/) | A one-time grant of $1,000 to $5,000 for small or early-stage projects, rolling, with applications open | An email to grantapps@futo.org. FUTO funds open-source projects that "challenge the tech oligopoly", and past microgrants include Oobabooga (local LLM UI), Lichess, Obtainium, and Navidrome. A local-first AI GM that runs on your own hardware fits that pitch. **This is a long shot:** many microgrants are unsolicited picks by FUTO staff. Already-done check: OGM isn't on FUTO's public grantee list and neither repo mentions FUTO; we couldn't confirm Lebbi hasn't already emailed them. | Lebbi, if he wants to try |

## New on 7 Dec

| Program | What we get | What it needs | Who acts |
|---|---|---|---|
| [Awesome-Ollama (EndoTheDev)](https://github.com/EndoTheDev/Awesome-Ollama) | A row in a 505-star list of tools that work with Ollama. Its "Assistants" table already holds desktop apps like digibuddy and PlayPets. This is separate from the still-unreviewed ollama/ollama README PR. | One entry per PR, as a table row: `\| [Name](repo link) \| Description \| Install \| License \|`. Link the GitHub repo, use `Download, Docker` for Install and `MIT` for License, keep the description short and factual without mentioning Ollama, and run `python scripts/lint.py README.md` first ([CONTRIBUTING](https://github.com/EndoTheDev/Awesome-Ollama/blob/main/CONTRIBUTING.md)). It's active: PRs were merged on 20 Nov, with 30 open on 7 Dec. Already-done check: OGM isn't in the README and has no PRs there. | Albert or Lebbi |
| [Spiral grants](https://spiral.xyz/grants/) (formerly the goose grant program) | A grant, typically $100K USD for 12 months, for non-commercial open source AI or bitcoin work. Remote, worldwide, rolling, with no deadline. | A detailed proposal emailed to grants@spiral.xyz. Spiral wants work that makes "open local models... more useful... especially in constrained environments like mobile", and it names apps in the open ecosystem, so a proposal about running a GM well on local models (desktop and Android) is within the stated scope. **This is a long shot:** grantees are almost all bitcoin and AI-infrastructure people, and the grant funds a person working on the project, not the project's bills. | Lebbi, only if he wants to try a full proposal |

## New on 30 Nov

| Program | What we get | What it needs | Who acts |
|---|---|---|---|
| [Free GitHub arm64 runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) | Free, unlimited arm64 Linux (`ubuntu-24.04-arm`) and Windows on Arm (`windows-11-arm`) runners for public repos | The Docker image is built for amd64 only, because building it for arm64 under QEMU "would take most of the hour" (`docker-publish.yml`). A native arm64 job, merged into one multi-arch manifest, would give Raspberry Pi, Apple Silicon, and Ampere hosts a ready-made image. `windows-11-arm` could also build a native Windows-on-Arm client. No application is needed. | Any contributor, by PR. Lebbi decides. |
| [awesome-dnd (flamableconcrete)](https://github.com/flamableconcrete/awesome-dnd) | A spot in the "AI Game Masters" section of a 308-star D&D awesome list | One resource per PR, in the format `- [Name](link) - Short, factual description.` Disclose your connection to the project (self-promotion is allowed if you say so) and describe the AI features ([CONTRIBUTING](https://github.com/flamableconcrete/awesome-dnd/blob/main/CONTRIBUTING.md)). Expect slow review: there's one maintainer, and the last PR merge was on 25 Jul 2026. The maintainer did edit the README directly on 3 Nov. **Update 14 Dec:** Lebbi opened [awesome-dnd#121](https://github.com/flamableconcrete/awesome-dnd/pull/121) on 2 Dec and closed it himself, unmerged, on 8 Dec with no comment. | Withdrawn by Lebbi. Don't reopen without asking him. |
| [opensourcealternative.to](https://www.opensourcealternative.to/submit) | A listing as an open-source, self-hosted alternative to a proprietary tool such as Roll20 | The free route is a form plus a waitlist of 6+ months. Paid 48-hour review ($29) is optional and not recommended. The project has to be open source, actively maintained, and self-hosted, and OGM is all three. | Albert or Lebbi |
| [TestMu AI (formerly LambdaTest) Open Source Program](https://www.testmuai.com/open-source/) | Free licences for testing on 5,000+ real browsers and devices | An OSI licence, a public repo, active development, and a README. It overlaps TestingBot and BrowserStack, so pick one. The page lists projects "created in or receiving significant contributions from India" under "Projects we support". Whether that's a requirement or a focus is unclear (unverified). | Lebbi |

## New on 25 Nov

| Program | What we get | What it needs | Who acts |
|---|---|---|---|
| [Windows Package Manager (winget)](https://learn.microsoft.com/en-us/windows/package-manager/package/repository) | A `winget install` listing, which is how many Windows users find and install desktop apps | A manifest pull request to [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs). The installer is already NSIS, which supports silent `/S` installs, and the package must come from the project's own releases or site. The download page is current as of 30 Nov, so the manifest can point at either the site or GitHub releases. | Albert or Lebbi |
| [AlternativeTo](https://alternativeto.net/faq/) | A page in a software-alternatives directory, including lists of open-source Roll20 alternatives | Albert signs in, uses "Suggest new application," and can also suggest it as an alternative to Roll20 and similar tools. Review is manual. Lebbi can claim developer access later. | Albert submits, Lebbi claims |
| [selfh.st directory](https://selfh.st/submit/) | A listing in a widely read self-hosted apps catalog, alongside the awesome-selfhosted PR | Submit through the site's form. Newly launched projects may be pointed at Self-Host Weekly instead; at four months and v0.39.1, this should be past that. | Albert or Lebbi |
| [Vultr Open Source Credits](https://discover.vultr.com/open-source-credits) | $500 a year in infrastructure credits (Starter) for CI, docs, demos, and object storage. GPU products are not covered. | An OSI license, recent commits, and evidence of adoption. The Starter tier is listed as 100+ stars, and the server repo cleared that on 7 Dec (106 stars); the FAQ says projects under 100 can still apply with downloads, deployments, or dependents. In return, a Vultr logo and link in the README or on the site. Only useful if you want Vultr for the site, CI, or release artifacts. | Lebbi |
| [itch.io](https://itch.io/docs/creators/getting-started) | A free page in a store that tabletop and indie-tool players already browse | Lebbi creates an official tools page and links the GitHub releases. | Lebbi |

## New on 16 Nov

| Program | What we get | What it needs | Who acts |
|---|---|---|---|
| [Ollama Community Integrations](https://github.com/ollama/ollama#community-integrations) | A one-line listing in Ollama's README, a list local-AI users read. OGM already supports Ollama, LM Studio, llama.cpp, and vLLM. | A pull request adding one line, probably under "Productivity & Apps" or "Desktop". Lebbi opened [ollama/ollama#19728](https://github.com/ollama/ollama/pull/19728) on 16 Nov and closed it himself, unmerged and unreviewed, on 8 Dec with no comment. | Withdrawn by Lebbi. Don't reopen without asking him. |
| GitHub topics | Shows up when people browse topics like [virtual-tabletop](https://github.com/topics/virtual-tabletop) | As of 30 Nov the server repo has `virtual-tabletop`, `dnd-5e`, `ttrpg`, and `local-llm`. Still missing: `ollama` and `self-hosted`. The client repo still has no topics; add `android` there too. | Lebbi, as repo admin |
| [Kilo Open Source Sponsorship](https://kilo.ai/oss) | Seed tier for smaller projects: 5 Enterprise seats plus AI code reviews on public pull requests | Apply. Kilo picks the tier. Accepted projects agree that Kilo can feature them in its marketing. It overlaps with Greptile, so pick one. | Lebbi |
| [Ona for Open Source](https://ona.com/open-source) | Up to $200 a month in credits per person for background coding agents | Maintainers or core contributors of an "active, well-established" project apply with their GitHub profile. Credits depend on how much each person contributes. | Lebbi and Albert, each on their own |

## New on 9 Nov

| Program | What we get | What it needs | Who acts |
|---|---|---|---|
| [Neon Open Source Program](https://neon.com/programs/open-source) | A monthly cash sponsorship for a six-month renewable term, paid through GitHub Sponsors, plus optional Neon and AI Gateway credits up to $5k each. The project doesn't need to use Neon. | An OSI license, active development, and a live GitHub Sponsors profile. In return, a labeled Neon logo in one place, such as the README. | Lebbi, after turning on GitHub Sponsors |
| [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted-data/blob/master/CONTRIBUTING.md) listing | A spot in the Games section of the main self-hosted software list, which fits the Docker server | First release must be more than four months old. Ours was 25 Jul, so it qualifies as of 26 Nov. Working install instructions. No PR as of 30 Nov. | Albert or Lebbi opens the PR now |

## Distribution (added 2 Nov)

| Program | What we get | What it needs | When |
|---|---|---|---|
| [SignPath Foundation](https://signpath.org/) | A signed Windows installer, so Windows stops showing the "unknown publisher" warning | The LICENSE file, plus a code signing policy section on the download page. Lebbi applies. | Now, once the LICENSE is in |
| [IzzyOnDroid](https://izzyondroid.org/faq/) | A listing in an F-Droid-compatible repo that serves the APK from GitHub releases | The LICENSE file, then an issue to apply. Lebbi should agree first. | Now, once the LICENSE is in |
| [F-Droid](https://f-droid.org/en/docs/Inclusion_Policy/) | A listing in the main Android open-source app store | A build from source plus Fastlane metadata | Later |
| [Flathub](https://docs.flathub.org/docs/for-app-authors/requirements) | A listing in the Linux app store | An offline build with bundled npm dependencies, a metainfo file, and some release history. Flathub also has strict rules on AI-written code and submissions. Client releases already include a `.flatpak` artifact, which helps later, but this is still not a Flathub listing. | Later. Lebbi should read the AI rules first. |

## Apply now (found 27 Oct)

| Program | What we get | Why it helps | Who acts |
|---|---|---|---|
| [SignPath Foundation](https://signpath.org/apply.html) | Free code signing with a hardware-backed certificate | Signed Windows builds | Lebbi |
| [Docker-Sponsored Open Source](https://www.docker.com/community/open-source/application/) | A Hub badge, no pull rate limits, and free Team seats | Covers the Docker Hub image | Lebbi |
| [1Password for Open Source](https://github.com/1Password/for-open-source) | Free 1Password Teams | A shared place for project secrets and SSH keys | Lebbi sets up Teams, invites Albert, then applies |
| [JetBrains OSS license](https://www.jetbrains.com/community/opensource/) | The All Products Pack free for a year, renewable | IDEs for core contributors | Lebbi and/or Albert |
| [Blacksmith](https://www.blacksmith.sh/pricing) | Faster free GitHub Actions runners, macOS included | Faster CI | Lebbi |
| [Greptile for Open Source](https://www.greptile.com/open-source) | Free AI pull request review | The project is already past the 50-star minimum | Lebbi, as admin, installs it |
| [Sentry for Open Source](https://sentry.io/for/open-source/) | Free error monitoring | Crash visibility on desktop, Android, and server | Lebbi |
| [Fastly Fast Forward](https://www.fastly.com/fast-forward) | A free CDN | Faster site and download delivery | Lebbi |
| Cloudflare Project Alexandria | Credits and plan upgrades | Only worth it if we want Cloudflare in front of the site | Lebbi |

## Still open from the 27 Oct brief

| Program | What we get | Status | Who acts |
|---|---|---|---|
| GitHub Actions macOS runners | Free macOS CI for public repos | Partly in use: the client release builds on `macos-latest` and `macos-15-intel`, and the server's addon audit runs on macOS. There's still no macOS smoke test on PRs. | Any contributor, by PR |
| GitHub Sponsors | Recurring donations, and it unlocks the Neon program above | FUNDING.yml is set up, but there's no live Sponsors profile | Lebbi turns it on |
| [Codex for Open Source](https://developers.openai.com/community/codex-for-oss) | Six months of ChatGPT Pro with Codex, API credits from the Codex Open Source Fund, and conditional Codex Security access | One form now covers everything: [openai.com/form/codex-for-oss](https://openai.com/form/codex-for-oss/), reviewed on a rolling basis. The old announcement link is dead (404 on 30 Nov). The developer page now gives out Codex Open Source Fund credits through this form. The old fund form URL still loads, but this form looks like the main way in now (that last part is our reading, not something OpenAI states). | Lebbi (or Albert can nominate him) |
| TestingBot / BrowserStack OSS | Free testing on real devices and browsers | Usually requires a README mention | Albert drafts, Lebbi submits |

## Already done / already listed

Checked before suggesting anything new. Items here are done and are not repeated as new finds.

| What | Status |
|---|---|
| [Microsoft Store](https://apps.microsoft.com/detail/9NCKCPBTDTZR) | Live as "Open Game Master" (checked 7 Dec). The Store package was added in client PR #150 and has shipped since 0.33.3. Client PR #171, the package the Store accepted after three rejections plus automatic submission to Partner Center, was merged on 8 Dec. |
| [Snap Store](https://snapcraft.io/open-game-master) | Published (client PR #151). 0.34.2 has been on `stable` since 5 Dec, and the beta channel gets 0.35.x. |
| [AppImageHub](https://github.com/AppImage/appimage.github.io/pull/12941) | Lebbi's PR #12941 was merged on 2 Dec. Client PR #153 added AppStream metadata so the catalog uses the chosen screenshot. |
| [Groupfinder library](https://groupfinder.gg/library/about) | OGM has been listed for weeks (Lebbi confirmed, 30 Nov) |

## Hold for later

- **Homebrew Cask:** the star and fork counts would be enough for a third-party submission, but Mac builds are only ad hoc signed (`identity: "-"` in `electron-builder.yml`) with no Apple Developer identity, so they would fail Homebrew's Gatekeeper checks. Revisit after notarization.
- **Anthropic Claude for Open Source:** now six months of Claude Ultra. The route that fits us still needs 20 outside contributors with merged PRs in the last 12 months. On 14 Dec the server repo showed 20 contributors, but that includes `claude`, `github-actions[bot]`, `snyk-bot`, and Lebbi, so 16 are outside people.
- **AMD AI Developer Program:** $100 in GPU credits. Worth it once AMD GPU testing is real work.
- **MacStadium Open Source:** waitlist only.
- **FLOSS/fund (Zerodha):** $10k to $100k a year, applied for with a `funding.json` manifest. Its [FAQ](https://floss.fund/faq/) says "very new projects or projects with minimal usage are not considered for the time being", so it doesn't fit yet.
- **NGI Zero Commons Fund:** its final call closed on 1 Jun 2026. The only NLnet call still open is the 3 Jan 2027 deadline below.
- **GitHub Secure Open Source Fund:** a weak fit for a young end-user app at our size.
- **Hugging Face ZeroGPU:** needs a hosted demo on Spaces first.
- **NLnet Restack (2nd call):** grants of 5k to 50k euro, deadline 3 Jan 2027, 12:00 CET ([call page](https://nlnet.nl/news/2026/20261103-call.html), still open on 14 Dec). It funds open internet infrastructure, so a game app was already a weak fit. **New on 14 Dec, and the deciding factor:** NLnet's [GenAI policy v2.0](https://nlnet.nl/foundation/policies/generativeAI/) (20 Oct 2026) bans using generative AI to write proposals and to produce any code, design, or docs in funded work. Applicants must also disclose a codebase that already has a lot of AI-generated code. OGM is built largely with AI agents, so treat NLnet as not a fit. No action needed before the deadline.
- **Obtainium app config site ([apps.obtainium.imranr.dev](https://github.com/ImranR98/apps.obtainium.imranr.dev/blob/main/APP_CRITERIA.md)):** a crowdsourced config that lets Android users install the APK and get updates from GitHub releases with one tap. Blocked for now: the source repo must have at least 35 stars and be 4+ months old. The APK comes from the client repo, which has 4 stars (created 2 Sep, so the age rule passes in January). A link in our own README is still allowed. Already-done check: OGM isn't on the site.
- **The Compendium ([compendium.tools](https://compendium.tools/)):** a curated D&D and TTRPG tools directory run by Loreify, with VTT and AI-Powered categories. **Update 14 Dec:** the [submit form](https://compendium.tools/submit) now loads (tool name, URL, category, one-line description, pricing model, and optional name and email). Submission is free, and review is manual. The home page, search, and category pages still return a server error, and the sitemap lists no tool pages, so we couldn't confirm OGM isn't already listed. It could be submitted now under Virtual Tabletop or AI-Powered, but only if Lebbi wants listings (see the heads-up under New on 14 Dec).
- **OSSign ([ossign.org](https://ossign.org/)):** free code signing for qualifying open-source projects, an alternative to SignPath. Not now: on 14 Dec the page said new applications are suspended because of a backlog. It also needs at least six months of activity on the account, org, and project, plus a public build pipeline with quality checks. The client repo, which ships the installers, was created on 2 Sep, so it qualifies in early March 2027. Already-done check: no mention of OSSign in either repo.
- **Checked on 14 Dec, not usable now:** [TTRPG Stack](https://www.ttrpgstack.com/) has an "AI Game Masters" category, but its submit link is a placeholder. The Umbrel and Runtipi app stores aren't taking new community apps (Umbrel packages apps itself from requests; Runtipi has stopped adding apps). DigitalOcean's open-source credits page now redirects to its home page. awesome-electron needs 100 stars on the app's own repo, and the client has 4.
- **AWS Cloud Credits for Open Source:** one year of credits, applied for by emailing a form ([AWS blog](https://aws.amazon.com/blogs/opensource/aws-cloud-credits-for-open-source-projects-affirming-our-commitment/)). It's a weak fit: AWS favors projects that are "technical complements to AWS", the site runs on Railway and Cloudflare, and no credits are issued in December.
- **Weblate Libre / Crowdin for Open Source:** free translation hosting. The app now ships French and Spanish (Spanish menus and rulebook in v0.41.0, more French and Spanish in v0.42.x). With two languages already in, this is the closest it has been. [Tolgee](https://tolgee.io/pricing) also offers a free plan for open source by email request. German was added in v0.43.1. Community translators are now showing up on their own: [Nereziel/open-game-master](https://github.com/Nereziel/open-game-master) keeps a Czech translation in a fork and syncs it with upstream, and bkruggel's fork runs a series of French translation-gap PRs. A shared Weblate or Crowdin project would give that work a home upstream. Lebbi decides when.

Creator and streamer outreach is on hold until the app is more polished. Issue [#562](https://github.com/Lebbitheplow/open-game-master/issues/562) on the main repo tracks the star request. The in-app GitHub link fix shipped in client 0.22.0; Lebbi has put the star ask on hold while deciding how to ask.
