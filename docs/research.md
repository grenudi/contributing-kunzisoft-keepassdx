<!-- Generated from data/ by tad. Do not edit by hand. -->

# Research

<a id="keepassdx-issue-help"></a>
### keepassdx-issue-help

Date
: 2026-12-10

Brief
: KeePassDX skim: 578 issues, 10 PRs; 7 evidence-backed comment drafts, top one a security fix (#2487) undone since 4.4.0; nothing posted

Question
: Where can one useful comment help Kunzisoft/KeePassDX right away, read in full and checked against its source?

Found
: Skim of Kunzisoft/KeePassDX on 2026-12-11: 578 open issues, 10 open PRs, one paginated gh list. Groups by label: feature-only 427 (need the maintainer), bug 80, ergonomics 36, question 32, out of scope 29, FileSync 12, security 7, wiki 7, help wanted 4, wontfix 2, translation 1, unlabeled 4. Every issue number cited in CHANGELOG or the git log was checked against the open list (26 hits): mostly partial fixes the maintainer tracks on purpose; one is a regression. Old answered-but-open questions were left alone (a third-party "please close" is noise); PRs got no drafts (#2573's two PRs already cross-link).

Shortlist verdicts, each read in full and checked against develop 3456cae9a and the tags:
1. #2487 (security, maintainer's own): its fix 6cfa64aaf (R8 strips Log.d/v) was undone by 2e3ab607b in 4.4.0_beta02; every release 4.4.0-4.6.0 has isMinifyEnabled=false (4.5.7 aside, reverted in 4.5.8), so AutofillHelper.kt:177 and 34 Log.d in StructureParser.kt ship. Draft.
2. #2687: display view still caps at 800 lines (ViewUtil.kt:91 via TextFieldView.kt:265); edit view uses Integer.MAX_VALUE (TextEditFieldView.kt:221). Draft.
3. #2842 duplicates #2001; SearchHelper.kt:262-271 matches custom-field values, never names. Draft.
4. #2565: wiki File-Manager-and-Sync answers it (Samsung My Files breaks links; RSAF or a sync app). Draft.
5. #2222 duplicates #1852; TextFieldView.kt:298 linkifies only web URLs and e-mails. Draft.
6. #2833 duplicates #1186 and #1026. Draft.
7. #2840: done in 3456cae9a but commit and 4.6.1 CHANGELOG cite #2659. Draft, lowest.
Not drafted: #1148, #617 (not checkable without running), #2786, #2492 (hypothesis only: global TimeoutHelper.temporarilyDisableLock shared by concurrent tasks, cleared only in the result callback - a lead, not a claim).
Later, needing a PR: #2687 one line; #2487 BuildConfig.DEBUG guards; #2842 field-name search; #2222 tel: linking.

Sources
: keepassdx-repo,keepassdx-contributing,keepassdx-wiki-filemanager

About
: keepassdx-issue-help

Material
: research/keepassdx-issue-help/2026-12-11/
