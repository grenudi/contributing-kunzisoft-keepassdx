# KeePassDX: comment drafts, second round (2026-12-11)

These are drafts for the author to read; nothing here has been posted. He decides what is posted, and only he posts. This round has 5 new drafts plus the #2687 options from round 1, which are still open. Each draft was made by the round-2 method below, and each names the points it follows.

Sources checked:
- `develop` at [`eb740e5`](https://github.com/Kunzisoft/KeePassDX/commit/eb740e5df3709934860df7db693c2542bae2fb1d), 2026-12-11.
- Tag 4.5.9 at [`a4b1053`](https://github.com/Kunzisoft/KeePassDX/commit/a4b10536566ed8d75948971073be20e730e25e33).
- Threads as of 2026-12-11 20:04 UTC; the duplicate and changelog checks were done at 20:15 UTC.

## The round-2 method

These points come from what J-Jamet did with round 1. They are recorded as decision 2026-12-11-round-2-method, with what was rejected.

| | Point | From |
|---|---|---|
| M1 | Look first for duplicates and wrong references (a ticket number, an algorithm name), in new threads and in the latest CHANGELOG lines. | He closed #2842, #2222 and #2833 as duplicates within hours, two with a thumbs-up, and he fixed the #2840 reference in `ef2dcbb`. |
| M2 | Bring exact evidence: file:line, commit or tag permalinks. | #2487 was fixed in `464d58e` within 15 hours. |
| M3 | Read the git history and the issues around the code before proposing a fix. Propose one only when it fits what he has already decided; otherwise give only the finding, and ask when his reason is not known. | On #2487 he kept minify off, as he had already decided, and chose his own fix. |
| M4 | Answer the question open in the thread, including one about need or use case. Skip a thread where we would only confirm what he said. | #2687: "It does not answer the question of the functional need…" |
| M5 | Shape: short, the finding in the first sentence, the evidence after, the "How this was found" block at the end. | He acts on the first lines. |

## Pick order

| # | Thread | Method | Why it is worth his time |
|---|---|---|---|
| 1 | #2486, AES-GCM | M1, M2, M5, L7 | The 4.6.1 changelog says it replaces AES-**CCM**, but the code replaces AES-**CBC**. This is a one-word fix in three files. |
| 2 | #2844, Bouncy Castle | M1, M2, M5, L3, L7 | The 4.6.1 changelog cites #2830, a closed passkey PR, where the Bouncy Castle PR is #2845, in all three changelog files. |
| 3 | #2849, biometrics on GrapheneOS | M4, M5, L1, L2 | It brings both sides of the linked GrapheneOS thread: a GrapheneOS developer calls it likely an app bug, and the reporter found that a second app also lost biometrics while a secondary profile still works. It also notes that the message is the one in #2677. It does not restate his cause. |
| 4 | #2839, database does not open | M2, M3, M4, M5, L4 | He said he will make the silent error visible. The finding: it is a crash, so a change inside `catch (e: Exception)` will not see it. The error is most likely an `OutOfMemoryError` from reading the whole key file. |
| 5 | #2847, Magikeyboard app id | M2, M3, M4, M5, L3, L5, L6 | It answers his "cannot retrieve the appId on its own" in the first line: Android gives the id and checks it. KeePassDX read it from 2022 until 9a12589, the same change that added the signature check. Finding only: it asks why it was removed. |
| 6 | #2687, the 800-line reply | M4 | Still open from round 1. The recommendation is (b), a one-line acknowledgement, because he @-mentioned grenudi. |

## Reflection on round 1's replies

Round 1 posted 7 comments at 00:05 UTC. comment-watch's latest run, with states checked by the Top, counts helped 5, neutral 1 and unwelcome 1 (mild), and the direction is to go on.

| Thread | His reply | What it teaches |
|---|---|---|
| #2487 autofill log | At 09:41 he said minify breaks the app on many devices, so it was rolled back, and he would comment out the debug line. At 14:56 he wrote "OK, a BuildConfig.DEBUG condition will be used" and linked #2715 (a real logger). At 15:00 he committed [`464d58e`](https://github.com/Kunzisoft/KeePassDX/commit/464d58e20489fa32b1191a1da676ac9e2b14f11e). | Exact evidence gets acted on. The fix must fit what he already decided (no minify). → M2, M3 |
| #2840 wrong ticket number | He committed [`ef2dcbb`](https://github.com/Kunzisoft/KeePassDX/commit/ef2dcbb94bc5c6f7a2e6a0e8ec266ff587be7f32) "fix: ticket number #2840". | A wrong-reference catch is taken at once. → M1 |
| #2842, #2222, #2833 duplicates | He closed all three as duplicates (#2222 and #2833 with a thumbs-up on our comment). On #2833 he said one open ticket keeps the discussion in one place. | Duplicate pointers are taken at once. → M1 |
| #2687 long notes | "It does not answer the question of the functional need to have more than 800 lines in a note." | Answer the open question; don't restate his cause. → M4 |
| #2565 NAS question | No reply yet. | Not known yet. |

## The sweep

On 2026-12-11 at 20:04 UTC there were 577 open issues and 9 open PRs; round 1 had 578 and 10. Twelve issues and one PR changed after round 1. Seven of those are round 1's own threads; the others were read in full, maintainer comments first. By M1, I then searched all issue titles for duplicates of the new threads and checked every reference in the 4.6.1 CHANGELOG lines.

| Thread | Kept or skipped | Why |
|---|---|---|
| 4.6.1 CHANGELOG, #2486 line | **kept (draft 1)** | It says AES-CCM where the code replaces AES-CBC. |
| 4.6.1 CHANGELOG, Bouncy Castle line | **kept (draft 2)** | It cites #2830 where the merged PR is #2845. |
| #2849 biometrics on GrapheneOS | **kept (draft 3)** | He replied at 18:21Z that 4.6.0 changed nothing in biometrics. The linked GrapheneOS thread has facts he has not seen: a GrapheneOS developer blames the app, and a second app lost biometrics too. The message is the one in #2677 (labeled out of scope), but this is a different OS and device, so the draft points to it without calling it a duplicate. |
| #2839 database does not open | **kept (draft 4)** | His open point is "I don't know which one". |
| #2847 Magikeyboard app id | **kept (draft 5)** | His open question: "If someone has other ideas…". |
| #2848 search by word start | skipped | He answered and called it a feature. #2439 (closed, "contains" search) is the same misunderstanding, but he answered this one himself, so a pointer adds nothing. |
| #2841 simplify entry screens | skipped | A UI feature request with no maintainer reply. A design opinion would be noise (M4). |
| #2765 warning after every save | skipped | He will look for false positives in the code. I read `checkDatabaseInfo` (`DatabaseTaskNotificationService.kt:198–242`) and the snapshot after a save (`:440–452`). The one false positive I could show is the asynchronous upload that rfc2822 already explained there. |
| #2573 losing access (GrapheneOS) | skipped | He chose a direction, and the PR author accepted it. |
| #2001 search by field name | skipped | It changed only because #2842 was closed as its duplicate. |
| PR #2823 Google Drive refresh | skipped | It is between him and the PR author, and he pointed to the wiki. |
| #2492 (round 1's lead) | still skipped | `mainScope` is never cancelled, and every task with a runnable reaches its result callback, so I found no path that leaves `temporarilyDisableLock` stuck. The hypothesis is unproven. |
| #2846 low-memory crash | skipped | No reply and no open question. It may share a root with draft 4 (reading whole files into memory), but I did not check that. |
| Round 1's threads | no new comment | Each was acted on, closed, or is waiting on him. |


## The review, and what changed

r-k-kih (reviewer) read every thread and checked every link at its ref (notes folder, `r-k-kih--round-2-review.md`). Verdicts: drafts 1 and 2 post, drafts 3, 4 and 5 revise, and (b) for #2687. I checked the new claims and accepted every point. `553098f` stores `mFormPackageName = info.packageName`. 4.6.0 was published on 2026-12-06T22:42Z. No thread had a new reply at 20:30 UTC.

Its lessons extend the method (decision 2026-12-11-round-2-review-lessons):

| | Point |
|---|---|
| L1 | Just before handover, re-read every thread for maintainer replies, and answer the latest one. |
| L2 | Quote a linked thread for both sides, the other project's maintainers included. |
| L3 | No relative times ("today", "yesterday", "6 days ago") in comment text; use dates. |
| L4 | When he has announced a fix, the first line says how the finding bears on it. |
| L5 | When the finding contradicts something he said, the first line says so plainly. |
| L6 | Each linked claim says exactly what the link shows. |
| L7 | A changelog fix names every file the line is in (CHANGELOG and both store changelogs). |

---

The same "How this was found" block closes drafts 1 to 5. It is not repeated below:

```
<details><summary>How this was found</summary>

I found this with the help of Claude Code (Claude Opus 5.5), using an agent setup that is public as [ideal-agent](https://github.com/grenudi/ideal-agent). I read and checked everything above myself before posting. I'm doing this only to help where I can: I've used KeePassDX since the first time I tried it, and making a new entry is soothing every time, because it is nice, simple and beautiful.

</details>
```

## Draft 1: #2486 "Device unlock uses AES-CBC instead of AES-GCM" (M1, M2, M5, L7)

Thread: https://github.com/Kunzisoft/KeePassDX/issues/2486

> Small changelog fix: the 4.6.1 line says "AES-GCM to replace AES-**CCM**", but this change replaces AES-**CBC**, as this issue says. [`1fc538d`](https://github.com/Kunzisoft/KeePassDX/commit/1fc538dc991b2e207b53617912c1ffc2d081d83b) keeps `AES_CBC_PKCS7` for old keys and uses `AES_GCM_NO_PADDING` for new ones ([`DeviceUnlockCipherAlgorithm.kt`](https://github.com/Kunzisoft/KeePassDX/blob/eb740e5df3709934860df7db693c2542bae2fb1d/app/src/main/java/com/kunzisoft/keepass/biometric/DeviceUnlockCipherAlgorithm.kt)). "CCM" is in [`CHANGELOG` L4](https://github.com/Kunzisoft/KeePassDX/blob/eb740e5df3709934860df7db693c2542bae2fb1d/CHANGELOG#L4) and in both `changelogs/46100.txt` files (en-US, fr-FR).

Checked: the commit's diff adds `AES_CBC_PKCS7` (`BLOCK_MODE_CBC`, `PKCS7Padding`) and `AES_GCM_NO_PADDING`, and nothing about CCM. The issue's own text names AES-CBC + PKCS7. The reviewer checked all three files.

## Draft 2: #2844 "Update Bouncy Castle to 1.85" (M1, M2, M5, L3, L7)

Thread: https://github.com/Kunzisoft/KeePassDX/issues/2844

> Small changelog fix: the 4.6.1 line "Update Bouncy Castle to 1.87 #2830 #2844" cites #2830, which is the closed passkey PRF PR. The Bouncy Castle PR is #2845. The line is in [`CHANGELOG` L5](https://github.com/Kunzisoft/KeePassDX/blob/eb740e5df3709934860df7db693c2542bae2fb1d/CHANGELOG#L5) and in both `changelogs/46100.txt` files (en-US, fr-FR).

Checked:
- #2830 is "fix: Support prfAlreadyHashed extension for cross-device passkey PRF", closed unmerged on 2026-12-08; its thread never mentions Bouncy Castle (the reviewer read it).
- #2845 is "Update Bouncy Castle to 1.87" by Dio77799, merged on 2026-12-11.
- The same line is in en-US and fr-FR 46100.txt.

Two comments rather than one on #2486, because each belongs in its own thread.

## Draft 3: #2849 "Unable to enable biometrics in Pixel9a Graphene OS" (M4, M5, L1, L2)

Thread: https://github.com/Kunzisoft/KeePassDX/issues/2849

> Two details from the linked GrapheneOS thread ([os-issue-tracker#9371](https://github.com/GrapheneOS/os-issue-tracker/issues/9371)) that are not here. A GrapheneOS developer thinks it is "likely an app bug causing an Android 17 QPR2 compatibility issue". The reporter then found that an authenticator app also lost biometrics after the same update, in the same (owner) profile, while Microsoft Authenticator in a secondary profile still uses biometrics. The message is the same as in #2677.

Checked:
- His 18:21Z reply: 4.6.0 changed nothing in biometrics, and 4.6.1's AES-GCM is unrelated to detection.
- In GrapheneOS #9371, thestinger (GrapheneOS) wrote the quote at 15:42Z. The reporter's 17:39Z comment says the owner profile is locked with a PIN and has no Google services, and that Microsoft Authenticator in a secondary profile works.
- #2677 is open and labeled `out of scope` (HyperOS, Xiaomi Pad 7).

The draft draws no conclusion: both sides are his to weigh. Dropping it is also defensible, since he has answered, but the GrapheneOS developer's claim is aimed at his app.

## Draft 4: #2839 "Database doesn't open, instead KP get's back to start" (M2, M3, M4, M5, L4)

Thread: https://github.com/Kunzisoft/KeePassDX/issues/2839

> This is a crash, not a silent error, so a change inside `catch (e: Exception)` will not make it visible. In the log, the process dies in [`MainCredential.kt:94`](https://github.com/Kunzisoft/KeePassDX/blob/a4b10536566ed8d75948971073be20e730e25e33/app/src/main/java/com/kunzisoft/keepass/database/MainCredential.kt#L94), which reads the whole key file with `readBytes()`, called from [`LoadDatabaseRunnable.kt:56`](https://github.com/Kunzisoft/KeePassDX/blob/a4b10536566ed8d75948971073be20e730e25e33/app/src/main/java/com/kunzisoft/keepass/database/action/LoadDatabaseRunnable.kt#L52-L77) inside a `try` that catches only `Exception`. Android then restarts the crashed `DatabaseTaskNotificationService`. So what was thrown is an `Error`, most likely an `OutOfMemoryError` from a large key file. The paste keeps only lines with the package name, so the line that names the error is missing.
>
> @Semmelrocks, how large is your key file?

Checked:
- In the reporter's log, pid 21039 dies at 20:46:57.871 with MainCredential.kt:94 → :85 → LoadDatabaseRunnable.kt:56, then "Scheduling restart of crashed service … DatabaseTaskNotificationService".
- At 4.5.9, L56 is inside `try` (L52) and `catch (e: Exception)` (L75); develop is the same.
- No issue mentions an OutOfMemoryError with a key file.

M3 and L4: the first line is a finding about the fix he announced, not a fix of ours. How to handle the `Error` is his call. The #2663 line is dropped: #2663 marks caught errors, and the stack already names the key file.

Not checked: the exception type itself; the draft says "most likely".

## Draft 5: #2847 "Magikeyboard incorrectly detects current application ID" (M2, M3, M4, M5, L3, L5, L6)

Thread: https://github.com/Kunzisoft/KeePassDX/issues/2847

> The keyboard can get the app id on its own: Android gives it in [`EditorInfo.packageName`](https://developer.android.com/reference/android/view/inputmethod/EditorInfo#packageName) and checks it against the app's uid. [`InputMethodManagerService`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/inputmethod/InputMethodManagerService.java) rejects a client that reports another package ("Rejecting this client as it reported an invalid package name"). KeePassDX read it in `onStartInputView` from [`553098f`](https://github.com/Kunzisoft/KeePassDX/commit/553098f9bef793684b78a9f535783b02a380af48) (#1010, 2022). [`9a12589`](https://github.com/Kunzisoft/KeePassDX/commit/9a1258961d5078d35ee44ebdbef4b18155d2db12) (2026-12-05) removed that read in the same change that added the signature check, so 4.6.0 is the first release without it. Was it removed for a reason that rules it out?

Checked:
- `553098f` (2022-04-05) stores `mFormPackageName = info.packageName` in `onStartInputView`, later used as the application id.
- `9a12589` ("feat: New allowed app by applicationId and domain, check app signature…") removes `addSearchInfo(… applicationId = info.packageName …, TypeMode.MAGIKEYBOARD)`.
- 4.6.0, published 2026-12-06, is the first tag that contains it.
- AOSP IMMS on main calls `checkIfPackageBelongsToUid(…, editorInfo.packageName)`, or rejects the client with that message.

M3: he removed the read himself, in the change that added the signature check, so the draft asks rather than proposes putting it back. If he says it may come back, `AppUtil.buildSearchInfo` ([L256](https://github.com/Kunzisoft/KeePassDX/blob/eb740e5df3709934860df7db693c2542bae2fb1d/app/src/main/java/com/kunzisoft/keepass/utils/AppUtil.kt#L256-L279)) already fills `appOrigin` from the package's signature. That would be the next comment.

## Draft 6: #2687, the options from round 1 (M4, still open)

Thread: https://github.com/Kunzisoft/KeePassDX/issues/2687

J-Jamet's reply of 2026-12-11 09:46Z has had no answer, and the reporter has not said why they need such a long note.

- **(b), recommended:** "You're right, sorry: that only repeated what you had already explained above. I don't have a long-note use case of my own, so I'll leave the question to the reporter." He @-mentioned grenudi, so one plain line closes it politely. It is a one-line acknowledgement, so it goes without the "How this was found" block.
- **(a)** Leave it. Nothing more goes into the thread.

(b′) is withdrawn: "Fair point" and "noise" are idioms. Pointing to a reporter's use case is not possible: the thread has none.
