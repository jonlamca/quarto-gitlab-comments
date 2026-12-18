# gitlab-adr

A small website where a committee proposes, discusses, votes on and records Architecture Decision Records (ADRs). Everything is stored in one GitLab repository:

- A **meeting** is a merge request named after it, such as `2026-11-20 - Meeting`. Each ADR it adds or changes is a separate **proposal**, in English and French.
- Committee members **vote** 👍 For or 👎 Against on each proposal. Anyone with access **comments** in the margin beside a paragraph, on a proposal as a whole, or on the meeting.
- The **chair** accepts or rejects each proposal, then **closes the meeting**: proposals that weren't accepted are taken out of the merge request, and the rest is merged.
- The **main branch**, named in `config.json`, holds the **accepted** decisions and the committee's member list. Who's on the committee is a list the chair keeps on the site, separate from who can open the repository.

The site is a few static files: `index.html`, `adr.js`, its styles in `adr.css`, and the deploy-time settings in `config.json`. They read GitLab in the browser, so there's no backend or build step, and new proposals show up without redeploying. It uses [GC Design System](https://design-system.alpha.canada.ca/) 1.0 components and is fully bilingual on one page: the header's English/Français link switches every label and the ADR text in place.

## Set up

1. **Create a GitLab project for the ADRs**, ideally private. Copy `template/adr/` into it to start with terms of reference (see [Terms of reference](#terms-of-reference)). GitLab's roles are the access control:

   | Role | Can |
   |---|---|
   | Reporter | read and comment; vote if a voting member on the [member list](#committee-members) |
   | Developer | also push meeting branches (authors) |
   | Maintainer | also record decisions, close meetings and edit the member list (the chair) |

2. **Register an OAuth application** under **User or Group settings → Applications**:
   - Turn **Confidential** off.
   - Choose the scope `api`.
   - Set the redirect URI to the exact URL people will open the site at, for example `https://adr.example.ca/`. For local testing, also add `http://localhost:8000/`.

3. **Fill in `config.json`** at deploy time. Nothing else needs editing:

   ```json
   {
     "gitlab": "https://gitlab.com",
     "project": "your-group/adr",
     "clientId": "YOUR_APPLICATION_ID",
     "branch": "main",
     "folder": "adr",
     "titlePattern": "^\\d{4}-\\d{2}-\\d{2} - Meeting",
     "fileComments": true,
     "marginComments": true,
     "slides": true,
     "title": { "en": "StatCan Developer Program", "fr": "Programme des développeurs de StatCan" },
     "subtitle": { "en": "TIGER (technology, integration, governance, engineering review)", "fr": "TIGER (technologie, intégration, gouvernance, examen de l’ingénierie)" },
     "signature": {
       "en": { "src": "statcan-signature-en.svg", "alt": "Statistics Canada", "href": "https://www.statcan.gc.ca/en/start" },
       "fr": { "src": "statcan-signature-fr.svg", "alt": "Statistique Canada", "href": "https://www.statcan.gc.ca/fr/debut" }
     }
   }
   ```

   | Setting | What it is |
   |---|---|
   | `gitlab` | Your GitLab instance. |
   | `project` | The ADR project's full path. Required. |
   | `clientId` | The application ID from step 2. Required. |
   | `branch` | The main branch: it holds the accepted decisions and the member list, and meetings are merge requests into it. Merge requests into other branches are ignored. Default: the project's default branch. |
   | `folder` | The folder on the main branch that holds accepted ADRs and `members.json`, subfolders included, for example `adr` or `tiger`. Committees can share a project, each with its own folder: a meeting shows for the committee whose folder it changes, and only its files in that folder are proposals. Default: `adr`. |
   | `titlePattern` | A regular expression for meeting merge request titles. The example matches `2026-11-20 - Meeting`; in JSON each backslash is doubled. Empty: every open merge request is a meeting. |
   | `fileComments` | `false` removes the box for commenting on a proposal as a whole, leaving margin comments and meeting discussion. File comments made in GitLab, and margin comments whose line has changed, still show. Default: `true`. |
   | `marginComments` | `false` removes the margins beside paragraphs and their **Comment** buttons. Margin comments that already exist (for example, made in GitLab) show under "Comments on this file" with their line number. Default: `true`. With both set to `false`, members comment only in the meeting discussion. |
   | `slides` | `false` removes the **Present as slides** button from proposal pages. Default: `true`. |
   | `redirectUri` | Where GitLab sends people back after sign-in, when pages on a site share one sign-in page, for example `/signin/`. That page sends GitLab's answer (`code` or `error`, and `state`) on to the path the app saves in `sessionStorage` under `edp:return`. Register it on the GitLab application instead of each page. Default: the page itself. |
   | `title`, `subtitle` | The home page heading and the line under it. Each is one string, or an `en` and `fr` pair. |
   | `signature` | The department signature in the header, per language: image file, alt text and link. Leave it out to show the Government of Canada signature. |

   **Signature files:** this repository doesn't include Statistics Canada's signature. Get the official Federal Identity Program signature files (English and French, SVG) from your communications team, and put them next to `index.html` with the names in `config.json`.

4. **Deploy** `index.html`, `adr.js`, `adr.css`, `config.json` and the signature files to any static host over HTTPS, such as GitLab Pages or object storage.

## Writing an ADR

Each decision is a pair of files in the ADR folder, with the same number and slug and a language suffix:

```
adr/0007-adopt-postgres-en.md
adr/0007-adopt-postgres-fr.md
```

A file can start with YAML front matter, as in the [MADR](https://adr.github.io/madr/) template. The site shows its fields under the title, with English and French labels for the usual ones, and on the cover slide:

```yaml
---
status: proposed          # the author's own status; the site's status line comes from GitLab
date: 2026-11-20
decision-makers: [Alex Tremblay, Priya Shah]
consulted:
  - Marco Rossi
informed: Platform teams
---
```

The decision's title is the front matter's `title` if there is one, otherwise the first `# ` heading, otherwise the file name. A suggested outline:

```markdown
# Adopt PostgreSQL

## Context
What prompts this decision.

## Decision
What we will do.

## Consequences
What becomes easier or harder.
```

```markdown
# Adopter PostgreSQL

## Contexte
Ce qui motive cette décision.

## Décision
Ce que nous ferons.

## Conséquences
Ce qui devient plus facile ou plus difficile.
```

To put a proposal on a meeting's agenda, select **New proposal** on the home page. It takes the title and text in either language or both, gives the proposal the next number, and adds its files to an open meeting's branch, or starts a new meeting on the date you choose. People who can push see the button.

You can also add the files to the meeting's branch in GitLab. Each meeting is one merge request into the main branch, named to match `titlePattern`, for example `2026-11-20 - Meeting`; GitLab's Web IDE can create the branch, files and merge request. Each ADR in it is a separate proposal with its own vote, comments and decision. Other files in the merge request, such as images, aren't listed on the site and are merged with the meeting. To change an accepted decision, add an edit of its files to a meeting. Markdown files without a language suffix are shown as they are, in both languages.

## Committee members

Committee membership isn't the same as access to the GitLab project: authors, observers and administrators can open it too. The member list is `members.json` in the ADR folder. It says whether each member is voting or non-voting and which group they represent, and only voting members' votes count.

The site's **Members** page shows the list to everyone: each person's name, whether they vote, and the group they represent. People who can push to the main branch, usually the chair, also get **Edit member list**, which opens a separate screen. There, type part of a name or username to find people, tick the members, set each one as **voting** or **non-voting**, type the **group** they represent (groups already on the list are suggested, to keep names consistent), and save. The filter also finds people by group. Groups are shown next to names on the Members page and in the chair view. The page lists everyone with Reporter access or higher to the project, so nobody types usernames. That includes people who inherit access from the project's parent groups and members of groups the project is shared with; for them, the page shows which group their access comes through. Someone listed more than once counts once, with their highest access. Saving commits the file to the main branch, so GitLab keeps the history. Saving re-reads the list from the main branch and applies only your changes to it, so anything someone else saved in the meantime is kept; the commit message names who was added, changed or removed. The site always reads the list from the main branch, never from a meeting's branch. To add someone without access, give them Reporter access in GitLab first. Until a list is saved, everyone with Reporter access or higher counts as a member.

**When the list changes:** open proposals count the current list. Once the chair decides a proposal, the tally recorded with the decision is what the site shows from then on, so adding or removing members later never changes a past decision. GitLab's history of `members.json` shows who was a member when.

## Terms of reference

The committee's terms of reference are ADR 0000, `0000-terms-of-reference-en.md` and `-fr.md` in the ADR folder. They cover purpose, membership, how to propose, voting period, quorum and the decision rule, how the chair decides, and when the terms are reviewed. Because they're an ADR, changing them goes through the same proposal and vote as any decision, and the home page links to them.

`template/adr/` has a starter version in both languages. Copy it into the ADR repository and replace everything in [brackets]. Have a fluent reader check the French.

## Using the site

- **Home (`#/`):** the title and subtitle from `config.json`; links to the terms of reference, the member list and the chair view; each open meeting with its proposals, their votes, your vote and any decision; then accepted decisions (the `-en.md` and `-fr.md` files in the ADR folder) with the date they were accepted.
- **A proposal (its file's path, for example `#/adr/0007-adopt-postgres-en.md`):**
  - The file, rendered by GitLab. The address names the language: switching language moves to the `-fr.md` file without reloading, and a link to a `-fr.md` file opens in French. If one language's file is missing, a notice says so and the other language is shown.
  - The other proposals at the same meeting.
  - **Margin comments:** on wide screens each paragraph has a margin beside it, as in a word processor, with its comment threads as cards and a **Comment** button that appears on hover or keyboard focus. Commented paragraphs are highlighted. On narrow screens the margin sits below the paragraph. `marginComments` in `config.json` turns this off.
  - **Vote:** 👍 For and 👎 Against. Each member gets one vote per proposal, so voting For removes an Against and the other way round. Hovering over a vote shows who voted. Reactions from anyone who isn't a voting member, including non-voting members, are shown as not counted. Voting stops once the chair records a decision.
  - **When a proposal changes:** votes belong to the version they were cast on. If either language file is edited after voting starts, votes on the earlier version stop counting and the next vote starts a new ballot. Anyone whose vote no longer counts sees a notice with a link to the changes and a **Vote again** button with their previous choice. A decision also belongs to its version, so the chair decides again if a decided proposal changes.
  - **Comments on this file:** threads about the proposal as a whole, plus margin comments that can't be placed beside a paragraph, such as those on a line that has since changed. With `fileComments` set to `false` there's no box to start one, and the section only appears when it has threads to show.
  - **Meeting discussion:** the merge request's general discussion.
  - **Present as slides:** opens the file full screen as slides: a cover slide with the title, status and front matter, then a slide for each `#` or `##` heading, with `###` and below staying on their slide. Use the buttons or ← → (also Page Up/Down, Space, Home, End); Esc leaves. Margin comments aren't shown on slides. `slides` in `config.json` turns this off.
  - For an accepted decision: the votes and comments from the meeting that accepted it, read-only.
- **New proposal (`#/new`):** the form described in [Writing an ADR](#writing-an-adr). What you type is kept in the browser tab until the proposal is created. Starting a new meeting needs a `titlePattern` that matches `2026-11-20 - Meeting`. To change a proposal afterwards, or add its other language, select **Edit in GitLab** on its page.
- **Members (`#/members`):** the committee as a table. **Edit member list** opens the edit screen (`#/members/edit`) described in [Committee members](#committee-members); **Save** and **Cancel** both return to the list.
- **Chair view (`#/chair`):** for each open meeting, every proposal with For and Against (names and groups), which voting members haven't voted on the current version yet (and who voted on an earlier one), missing translations and the decision so far, plus GitLab's merge status. People with Maintainer access get:
  - **Accept** and **Reject** on each proposal. Each posts the tally as a reply on the proposal's ballot comment, so GitLab keeps the record; the latest decision counts, so a mistake can be corrected. Accept needs both language files.
  - **Close meeting.** Proposals that weren't accepted are taken out of the merge request in one commit: new files are deleted and changed ones are put back as they are on the main branch. Then the merge request is merged, with a summary comment. If nothing was accepted, the merge request is closed instead. The site refuses to close a meeting if new commits arrived after the page loaded, so nothing unreviewed is merged.
- **Comments made at a meeting:** when the chair comments anywhere, an **On behalf of** list lets them record what a member said. The comment is posted under the chair's account and starts with *On behalf of / Au nom de* and the member's name, written as plain text so no notification is sent.

Votes are GitLab reactions on a **ballot comment** that the site adds to each proposal's file the first time someone votes on its current version. A new version gets a new ballot, and the old one gets a reply pointing to it. Members can also vote by reacting 👍 or 👎 to that comment in GitLab. Comments are GitLab comments: margin comments are line comments on the merge request's changes, and file comments are GitLab file comments. So everything also shows in GitLab, and none of it is anonymous.

## Embed it in another page

The app can also sit inside another site's page, for example a section of a documentation site, below that page's own title. Give the page an element with the settings, and load the app and its styles:

```html
<link rel="stylesheet" href="adr.css">
<div id="adr" data-config='{"gitlab": "https://gitlab.com", "project": "your-group/adr", "clientId": "YOUR_APPLICATION_ID"}'></div>
<script type="module" src="adr.js"></script>
```

`data-config` takes the same settings as `config.json`, except `title`, `subtitle` and `signature`, which the page provides. The page also loads the GC Design System 1.0 styles and the components the app uses (button, date input, heading, link, notice, text, input, select and textarea), for example from the CDN as `index.html` does. When it's embedded:

- The page provides the header, footer and browser title. The app adds none, and the home view has no title of its own.
- The app's headings start at h2, below the page's h1.
- The page's `lang` sets the language, and there's no language switch in the app. A link to the other language's file opens this language's file, so the page's language link can go to the same page in the other language.
- Register each page's exact URL, in each language, as a redirect URI, or set `redirectUri` to a sign-in page the pages share and register that. Sign-in is shared by every page and tab on the same site.

## Limits

- **Sign-in:** the site asks for sign-in before showing anything, because gitlab.com only renders Markdown for signed-in users. The token uses the broad `api` scope, GitLab's only scope that allows writing. It's kept in `localStorage`, so one sign-in covers every page and tab of the site (and other apps on the same site that use the `adr:token` key), until it expires after 2 hours.
- **Sizes:** the site reads the first 100 open and 100 merged merge requests, ADR files, file changes in a merge request, threads and votes, and the first 1,000 people with access to the project.
- **Competing proposals:** if two open meetings change the same file, the site shows the first one.
- **Numbers:** if two people create proposals at the same moment, both can get the same number; rename one's files in GitLab.
- **Ballots:** if two people cast the very first vote on a proposal at the same moment, GitLab can end up with two ballot comments; the site counts the first one. Decisions count only from people with Maintainer access.
- **Closing a meeting:** files that aren't Markdown, such as images, are merged with the meeting, whichever proposal they belong to. Closing waits up to 20 seconds for GitLab to process the commit that takes proposals out; if GitLab is slower, the merge fails and the chair clicks **Close meeting** again. Meetings from forks aren't supported, since the site commits to the meeting's branch.
- **Comments belong to one file:** comments on the English version of a decision don't show on the French page, and the other way round. Meeting discussion shows on every page.
- **Front matter:** only simple YAML is read: `key: value`, quoted values, comments, and lists. Nested fields and multi-line text aren't.
- **Slides:** a slide with more than fits on the screen scrolls; text isn't shrunk to fit.
- **Margin comments:** a comment is attached to the paragraph's first line. A long thread pushes the next paragraph down rather than overlapping it. Comments on an accepted decision are placed by line as of the merge, so they can land on the wrong paragraph if the file was changed later without a proposal. Margin comments rely on GitLab marking source lines in its rendered Markdown; without that, file comments still work. Comments on renamed files haven't been tested.
- **Images:** the site reads a file's images from GitLab through the API, signed in as you, so they work in private projects. For a proposal they come from the meeting's branch, so they show before the meeting is merged; otherwise from the main branch. Paths are relative to the Markdown file, and a leading `/` means the repository's root, as on GitLab. Reference-style images (`![alt][id]`) aren't handled, and images in comments load straight from GitLab.
- **Translation review:** the French interface text, the French title and subtitle in `config.json`, and the French terms of reference template use Canadian typography. Have a fluent speaker review them.
- **Footer:** the footer shows only the Canada wordmark, which the Federal Identity Program requires on Government of Canada sites. It has no links or text.
- **Tested against:** the current gitlab.com API. The minimum self-managed GitLab version hasn't been checked.

## Try it without GitLab

`demo/` runs the site against a fake GitLab in the browser, with sample meetings, proposals, votes, comments and a member list. You're signed in as the chair, and everything resets when you reload. From this folder (`gitlab-adr/`):

```bash
sh demo/run.sh
```

Then open http://localhost:8000/. Give a port to use another, for example `sh demo/run.sh 8080`. It needs Python 3.

The script copies the site into a temporary folder, adds `demo/mock.js` (the fake GitLab) and `demo/config.json` (the sample settings), and serves that; the site you deploy is never changed. Rerun it after editing the site. Places to look:

- `#/adr/0005-pg-backups-en.md`: front matter and **Present as slides**.
- `#/adr/0003-adopt-postgres-en.md`: margin comments and voting.
- `#/chair`: recording decisions and closing a meeting.
- `#/members`: the member list.

Don't deploy anything from `demo/`.

## Try it locally

Set `clientId` and `project` in `config.json`, register `http://localhost:8000/` as a redirect URI, then run this from this folder (`gitlab-adr/`):

```bash
python3 -m http.server 8000
```

Open http://localhost:8000/.

## License

MIT. See [LICENSE](../LICENSE). Third-party components are listed in [THIRD_PARTY.md](THIRD_PARTY.md).
