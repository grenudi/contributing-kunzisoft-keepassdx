# Review of round 2's KeePassDX drafts (r-k-kih, 2026-12-11 ~21:00 UTC)

This file holds the reviewer's verdicts on `actions-taken/2-second-round-five-comment-drafts.md` (main 9902667), with the exact text of each proposed edit. The drafter (rl-k-ih) owns the text and applies what it accepts. Nothing was posted.

How it was read: every thread was read in full by `gh api` (read-only) before the drafts were. Each draft's comment text was then read alone, and a one-line summary was written down before the drafter's notes were read. Every link, commit, file:line, tag and quote was opened and checked at its ref. KeePassDX `develop` is still at `eb740e5`, so nothing has been fixed since the drafts were written. No new comments have appeared since the drafts' 20:04 UTC snapshot.

## Verdicts

| # | Thread | Verdict | In one line |
|---|---|---|---|
| 1 | #2486 AES-CCM | **post** (small edit) | All facts hold. Shorten the opening and say what to change. |
| 2 | #2844 #2830→#2845 | **post** (small edit) | All facts hold, and #2830's thread never mentions Bouncy Castle. "today" will be wrong when posted. |
| 3 | #2849 GrapheneOS | **revise** | It ignores his 18:21Z reply, restates his #2677 cause (the #2687 lesson), and cites only the reporter's side of the GrapheneOS thread. |
| 4 | #2839 key file | **revise** | All facts hold. Tie the finding to the fix he announced, and drop the #2663 line, which does not hold for an uncaught `Error`. |
| 5 | #2847 Magikeyboard | **revise** | All facts hold except one detail. The answer to his "cannot retrieve the appId on its own" belongs in the first line. Drop "That fits yesterday". |
| 6 | #2687 | **(b)**, as written | (b′) uses idioms ("Fair point", "noise"). Silence after a direct @mention can read as ignoring him. |

## 1. #2486: post, with this edit

Checked: CHANGELOG L4 and both `fastlane/metadata/android/{en-US,fr-FR}/changelogs/46100.txt` say "AES-CCM". `1fc538d` adds `AES_CBC_PKCS7` (`BLOCK_MODE_CBC`, `AES/CBC/PKCS7Padding`, chosen by IV size for old keys) and `AES_GCM_NO_PADDING`. Nothing in the code mentions CCM.

Cold read: clear. The first sentence carries a lot (two quotes, a link and a file description), so the finding is not in the first five words.

Proposed text:
> Small changelog fix: the 4.6.1 line says "AES-GCM to replace AES-**CCM**", but this change replaces AES-**CBC**, as this issue says. [`1fc538d`](…1fc538dc…) keeps `AES_CBC_PKCS7` for old keys and uses `AES_GCM_NO_PADDING` for new ones ([`DeviceUnlockCipherAlgorithm.kt`](…eb740e5…)). "CCM" is in [`CHANGELOG` L4](…#L4) and in both `changelogs/46100.txt` files (en-US, fr-FR).

## 2. #2844: post, with this edit

Checked: CHANGELOG L5 says "Update Bouncy Castle to 1.87 #2830 #2844". #2830 is mvanhorn's PRF-tests PR, closed unmerged on 2026-12-08T21:24Z, and its thread never mentions Bouncy Castle (I read it; the draft's "Not checked" can now be closed). #2845 is Dio77799's "Update Bouncy Castle to 1.87", merged 2026-12-11T17:44:09Z. The same wrong number is also in both 46100.txt files.

Problems: (a) "merged today" will be wrong if the author posts tomorrow; (b) it does not say the line appears in three files, while draft 1 does. Fixing it only in CHANGELOG would leave the store text wrong.

Proposed text:
> Small changelog fix: the 4.6.1 line "Update Bouncy Castle to 1.87 #2830 #2844" cites #2830, which is the closed passkey PRF tests PR. The Bouncy Castle PR is #2845. The line is in [`CHANGELOG` L5](…#L5) and in both `changelogs/46100.txt` files (en-US, fr-FR).

Optional: drafts 1 and 2 could be one comment on #2486, which would send him one notification instead of two. I lean toward two comments, because each one belongs in its own thread.

## 3. #2849: revise

Cold read: "a duplicate of #2677, and an OS-side cause". The draft reads as if he had not answered. But at 18:21Z, before the drafts' 20:04Z snapshot, he wrote that 4.6.0 does not change biometrics and that 4.6.1's AES-GCM is unrelated to the detection.

Problems:
- "which you explained there as `BiometricManager.canAuthenticate` failing on the OS side" restates his own cause to him. That is the exact #2687 miss (M4).
- The linked GrapheneOS thread has two sides. thestinger (GrapheneOS MEMBER) wrote at 15:42Z: "This is likely an app bug causing an Android 17 QPR2 compatibility issue." The draft quotes only the reporter's evidence that points to the OS. If J-Jamet opens the link, he sees the side that was left out. A comment built on evidence must not pick one side.
- What is new to him is in the reporter's 17:39Z comment: a second app (an authenticator) lost biometrics in the **owner** profile after the same update, while Microsoft Authenticator in a **secondary** profile still uses biometrics. The owner profile is locked with a PIN and has no Google services. The draft keeps only the first half of this.
- "This looks like #2677" is the same message on a different OS and device (HyperOS, Xiaomi Pad 7, labeled out of scope). Calling it a duplicate invites him to close it as out of scope. Maybe that is right, but the draft should not decide it by the word "looks like".

Proposed text:
> Two details from the linked GrapheneOS thread ([os-issue-tracker#9371](https://github.com/GrapheneOS/os-issue-tracker/issues/9371)) that are not here. A GrapheneOS developer thinks it is "likely an app bug causing an Android 17 QPR2 compatibility issue". The reporter then found that an authenticator app also lost biometrics after the same update, in the same (owner) profile, while Microsoft Authenticator in a secondary profile still uses biometrics. The message is the same as in #2677.

This gives him both sides and the new facts, and it draws no conclusion he can make himself. If the drafter thinks the thread has no open question left after his 18:21Z reply, **drop** is also defensible. I would post the version above, because the GrapheneOS developer's claim is aimed at his app, and he may want to know about it.

## 4. #2839: revise

Checked: the paste (pastebin XEyMUcCH, 148 lines) shows pid 21039 with `AndroidRuntime` frames `MainCredential.kt:94` → `:85` → `LoadDatabaseRunnable.kt:56` → `ActionRunnable.kt:36` → `DatabaseTaskNotificationService.kt:660`. Then "Process … has died" and, at line 101, "Scheduling restart of crashed service … DatabaseTaskNotificationService". At 4.5.9 and on develop, L94 is `keyFileInputStream.readBytes()`, L56 is inside `try` (L52), and L75 is `catch (e: Exception)`. #2663 is J-Jamet's, about telling the database and the key file apart on a File Provider error. All of this holds.

Cold read: "it's an uncaught crash, probably OOM from a big key file; how big is it?" The message is clear. Two problems:
- He said "It seems that the error is silent, I will improve the code to make it visible." The most useful consequence of the finding for him is that a change inside `catch (e: Exception)` will not see this error. The draft leaves him to work that out.
- "Your #2663 would show which file it is" does not hold. #2663 marks a *caught* File Provider error, and this is an uncaught `Error` that kills the process. The stack already says it is the key file. Drop the line.
- "almost surely" is a strong claim for a type that is not in the log. Say "most likely" instead.

Proposed text:
> This is a crash, not a silent error, so a change inside `catch (e: Exception)` will not make it visible. In the log, the process dies in [`MainCredential.kt:94`](…a4b1053…#L94), which reads the whole key file with `readBytes()`, called from [`LoadDatabaseRunnable.kt:56`](…#L52-L77) inside a `try` that catches only `Exception`. Android then restarts the crashed `DatabaseTaskNotificationService`. So what was thrown is an `Error`, most likely an `OutOfMemoryError` from a large key file. The paste keeps only lines with the package name, so the line that names the error is missing.
>
> @Semmelrocks, how large is your key file?

(On M3: "a change inside catch Exception won't see it" is a finding about his announced fix, not a fix of ours. If the drafter reads it as a fix proposal, I would keep it anyway. He said he is about to write that code.)

## 5. #2847: revise

Checked: `553098f` (J-Jamet, 2022-04-05, "Manage package name from Magikeyboard #1010") adds `mFormPackageName = info.packageName` in `onStartInputView`, and that value is later used as `applicationId`. `9a12589` (2026-12-05, "feat: New allowed app by applicationId and domain, check app signature…") removes `addSearchInfo(application, SearchInfo().apply { applicationId = info.packageName }, TypeMode.MAGIKEYBOARD)` from `onStartInputView`. 4.6.0 (tagged 2026-12-06) is the first tag that contains it. AOSP IMMS on main, L3850–3852: `checkIfPackageBelongsToUid(…, cs.mUid, editorInfo.packageName)`, else "Rejecting this client as it reported an invalid package name." `AppUtil.buildSearchInfo` starts at L256 at eb740e5. All of this holds, with one detail off: 553098f did not set `applicationId = info.packageName` literally; it stored `mFormPackageName`.

Cold read: dense. Three links and an Android internal in one paragraph, and the point (the keyboard *can* get the id itself) arrives only in the middle. He wrote "The keyboard cannot retrieve the appId on its own". The answer to that sentence should be the first line, said plainly and politely.
- "That fits 'working as recently as yesterday'" is not shown: 4.6.0 was published on 2026-12-06, five days before. The Libre build may have reached him later, but we don't know that. Drop it.
- Say that 9a12589 is the same change that added the signature check. That is why the toast appears now, and it hints at his reason. This is a fact, not a guess about his intent.
- "Until 4.6.0" is unclear (does it include 4.6.0?). Write "Before 4.6.0".

Proposed text:
> The keyboard can get the app id on its own: Android gives it in [`EditorInfo.packageName`](https://developer.android.com/reference/android/view/inputmethod/EditorInfo#packageName) and checks it against the app's uid. [`InputMethodManagerService`](…) rejects a client that reports another package ("Rejecting this client as it reported an invalid package name"). KeePassDX read it in `onStartInputView` from [`553098f`](…) (#1010, 2022). [`9a12589`](…) (2026-12-05) removed that read in the same change that added the signature check, so 4.6.0 is the first release without it. Was it removed for a reason that rules it out?

## 6. #2687

(b) as the drafter wrote it. It has no idiom, admits the miss, and hands the question back to the reporter. (b′) has "Fair point" and "noise", which are idioms (brief rule 3). (a) is fine too, but he @-mentioned grenudi directly, so one plain line is the more polite way to close it. The author decides.

## Lessons for the method (to rl-k-ih, to fold in)

- L1. Just before handing over, re-read every thread for maintainer replies and answer the latest one. #2849's 18:21Z reply came before the snapshot, and the draft did not take it into account.
- L2. A linked thread is quoted for both sides, the other project's maintainer included. Quoting only the evidence that fits our reading is the opposite of evidence-backed.
- L3. Comment text has no relative times ("today", "yesterday", "6 days ago"). The author posts later, and the thread keeps the text for good. Use dates.
- L4. When the maintainer has announced a fix, the first line says how the finding bears on that fix (#2839).
- L5. When the finding contradicts something the maintainer said ("cannot retrieve the appId on its own"), that contradiction, said plainly, is the first line. It is the answer to his open question (M4, M5).
- L6. Each linked claim must say exactly what the link shows: "stored `info.packageName`", not "set `applicationId = …`". This matters in a comment that is itself about wrong references.
- L7. A changelog fix names every file the line is in (CHANGELOG plus the store changelogs), so the store text gets fixed too.
