# KeePassDX: comment drafts, second round (2026-12-11)

These are drafts for the author to read; nothing here has been posted. He decides what is posted, and only he posts. This round has 2 new drafts plus the #2687 options from round 1, which are still open.

Sources checked:
- `develop` at [`eb740e5`](https://github.com/Kunzisoft/KeePassDX/commit/eb740e5df3709934860df7db693c2542bae2fb1d), 2026-12-11.
- Tag 4.5.9 at [`a4b1053`](https://github.com/Kunzisoft/KeePassDX/commit/a4b10536566ed8d75948971073be20e730e25e33).
- Threads as of 2026-12-11 20:04 UTC.

## Pick order

| # | Thread | Why it is worth his time |
|---|---|---|
| 1 | #2847, Magikeyboard app id | J-Jamet asked for ideas. In 4.6.0 the keyboard stopped reading the app id Android gives it (`9a12589`). That app id can be trusted. We say how to bring it back with its signature. |
| 2 | #2839, database does not open | J-Jamet said the error is silent and he doesn't know which key-file problem it is. The log shows it is a crash, not a caught error. The cause is an `Error` thrown while the whole key file is read into memory, which `catch (e: Exception)` does not catch. |
| 3 | #2687, the 800-line reply | This is still open from round 1. The options are to leave it or to acknowledge briefly. |

## Reflection on round 1's replies

Round 1 posted 7 comments at 00:05 UTC. By 15:08 UTC the maintainer had acted on 5 of them:

| Thread | His reply | What it teaches |
|---|---|---|
| #2487 autofill log | At 09:41 he said minify breaks the app on many devices, so it was rolled back, and he would comment out the debug line. At 14:56 he wrote "OK, a BuildConfig.DEBUG condition will be used", linked #2715 (a real logger), and committed [`464d58e`](https://github.com/Kunzisoft/KeePassDX/commit/464d58e20489fa32b1191a1da676ac9e2b14f11e) "fix: Debug autofill log #2487". | A finding backed by commits and lines gets acted on within hours. A fix that needs no minify is the kind he takes: minify is off for good, so never suggest turning it back on. |
| #2840 wrong ticket number | No reply, but he committed [`ef2dcbb`](https://github.com/Kunzisoft/KeePassDX/commit/ef2dcbb94bc5c6f7a2e6a0e8ec266ff587be7f32) "fix: ticket number #2840". | A small, exact correction is welcome even without words. |
| #2842, #2222, #2833 duplicates | He labeled each as a duplicate and closed it. On #2833 he added that keeping one ticket per topic keeps the discussion in one place. | Pointing to the older duplicate helps him; he does the closing. |
| #2687 long notes | "It does not answer the question of the functional need to have more than 800 lines in a note." | Restating a cause he already gave is noise. The open question in a thread is the one to answer, or the thread is best left alone. |
| #2565 NAS question | No reply yet. | Not known yet. |

What helps him:
- concrete findings he can act on: a commit that undid a fix, a wrong number, a duplicate;
- a fix that fits his constraints: no minify, no new dependency, and a real logger coming with #2715;
- an answer to the question he asked in the thread.

What reads as noise: confirming in code what he already said.

These lessons are kept as decision 2026-12-11-round-1-what-helps, which amends 2026-12-11-answer-the-open-question.

## The sweep

On 2026-12-11 at 20:04 UTC there were 577 open issues and 9 open PRs; round 1 had 578 and 10. Twelve issues and one PR changed after round 1 (updated after 2026-12-10 22:00 UTC). Seven of those are round 1's own threads; the others were read in full, maintainer comments first.

| Thread | Kept or skipped | Why |
|---|---|---|
| #2847 Magikeyboard app id | **kept (draft 1)** | He asked an open question ("If someone has other ideas…"), and the code history answers it. |
| #2839 database does not open | **kept (draft 2)** | He said he doesn't know which key-file problem it is. The log and the code show what kind of failure it is and why it is silent. |
| #2849 biometrics on GrapheneOS | skipped | He already said 4.6.0 did not change biometrics. In the linked GrapheneOS issue, the reporter says an authenticator app lost biometrics the same way, so the cause is on the OS side. That is the reporter's own finding, already public, so there is nothing for us to add. |
| #2848 search by word start | skipped | He answered how search works and called it a feature request. There is no open question. |
| #2841 simplify entry screens | skipped | A UI feature request with no maintainer reply. Opinions on design would be noise. |
| #2765 warning after every save | skipped | He said he will look for false positives in the code. I read `checkDatabaseInfo` (`DatabaseTaskNotificationService.kt:198–242`) and the snapshot taken after a save (`:440–452`). The one false positive I could show is the asynchronous upload that rfc2822 already explained in the thread. Repeating it would be noise. |
| #2573 losing access (GrapheneOS) | skipped | He gave a long analysis and chose a direction, and the PR author accepted it. Nothing is open for us. |
| #2001 search by field name | skipped | It changed only because #2842 was closed as its duplicate. |
| PR #2823 Google Drive refresh | skipped | It is between him and the PR author, and he pointed to the wiki. |
| #2492 (round 1's lead, not a comment) | still skipped | I checked the lead again. `mainScope` is never cancelled, and every task with a runnable reaches its result callback, so I could not find a path that leaves `temporarilyDisableLock` stuck. The hypothesis stays unproven, so there is no draft. |
| #2846 low-memory crash (not changed) | skipped | No reply and no open question. It may share a root with draft 2 (reading whole files into memory), but I did not check that. |
| Round 1's threads #2487, #2840, #2842, #2222, #2833, #2565 | no new comment | Each was acted on, closed, or is waiting on him. Nothing new needs an answer. |

---

## Draft 1: #2847 "Magikeyboard incorrectly detects current application ID"

Thread: https://github.com/Kunzisoft/KeePassDX/issues/2847

His open question: the keyboard gets the last app id from autofill, "The keyboard cannot retrieve the appId on its own … If someone has other ideas to solve the problem, they are welcome."

> One idea: until 4.6.0 the keyboard did take the app id from the input field itself. [`9a12589`](https://github.com/Kunzisoft/KeePassDX/commit/9a1258961d5078d35ee44ebdbef4b18155d2db12) removed this from `onStartInputView`:
>
> ```kotlin
> addSearchInfo(application, SearchInfo().apply {
>     applicationId = info.packageName
> }, TypeMode.MAGIKEYBOARD)
> ```
>
> That fits the reporter's "working as recently as yesterday". [`EditorInfo.packageName`](https://developer.android.com/reference/android/view/inputmethod/EditorInfo#packageName) can be trusted for the signature check: `InputMethodManagerService` checks it against the client's uid and rejects the client otherwise ("Rejecting this client as it reported an invalid package name", in [`InputMethodManagerService.java`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/inputmethod/InputMethodManagerService.java)). It works the same for apps like Termux that have no native text field, because the framework fills it from the view's context.
>
> To keep the new signature check, the keyboard could build it with [`buildSearchInfo`](https://github.com/Kunzisoft/KeePassDX/blob/eb740e5df3709934860df7db693c2542bae2fb1d/app/src/main/java/com/kunzisoft/keepass/utils/AppUtil.kt#L256-L279) in [`onStartInputView`](https://github.com/Kunzisoft/KeePassDX/blob/eb740e5df3709934860df7db693c2542bae2fb1d/app/src/main/java/com/kunzisoft/keepass/credentialprovider/magikeyboard/MagikeyboardService.kt#L401-L405). That function fills `appOrigin` from the package's own signature, as autofill does. Then the shared autofill info would only need to win when its `applicationId` matches `info.packageName`.
>
> <details><summary>How this was found</summary>
>
> I found this with the help of Claude Code (Claude Opus 5.5), using an agent setup that is public as [ideal-agent](https://github.com/grenudi/ideal-agent). I read and checked everything above myself before posting. I'm doing this only to help where I can: I've used KeePassDX since the first time I tried it, and making a new entry is soothing every time, because it is nice, simple and beautiful.
>
> </details>

Checked:
- `9a12589` (2026-12-05) removes the three lines above. `git tag --contains` gives 4.6.0 first.
- On develop, `onStartInputView` (L401–405) no longer reads `info`.
- `buildSearchInfo` → `getAppOrigin` (AppUtil.kt L223–246) reads the package's fingerprint through the PackageManager.
- The IMMS check is in AOSP from android-6.0.1 to main; three AOSP sources were found by search.

Not checked: whether he removed it on purpose because of #2394, where the keyboard's search info replaced autofill's. The last sentence of the draft is meant to cover that case. If the author wants to be careful, he can drop that sentence.

## Draft 2: #2839 "Database doesn't open, instead KP get's back to start"

Thread: https://github.com/Kunzisoft/KeePassDX/issues/2839

His open point: "It seems that the error is silent … there is a problem with the key file that you are trying to use, but I don't know which one."

> The pastebin log shows a crash rather than a caught error. `AndroidRuntime` kills the process at [`MainCredential.kt:94`](https://github.com/Kunzisoft/KeePassDX/blob/a4b10536566ed8d75948971073be20e730e25e33/app/src/main/java/com/kunzisoft/keepass/database/MainCredential.kt#L94) (`keyFileInputStream.readBytes()`), and the service restarts. That is why the app falls back to the start screen without a message.
>
> That call runs inside [`LoadDatabaseRunnable`'s `try`](https://github.com/Kunzisoft/KeePassDX/blob/a4b10536566ed8d75948971073be20e730e25e33/app/src/main/java/com/kunzisoft/keepass/database/action/LoadDatabaseRunnable.kt#L52-L77), which catches only `Exception`. So what escaped is an `Error`. From `readBytes()` that is almost surely an `OutOfMemoryError`: the whole key file is read into memory, so a large key file such as a photo or video crashes the load. The paste is filtered by package name and drops the `FATAL EXCEPTION` line that would name it.
>
> @Semmelrocks, how large is the key file?

Checked:
- In the reporter's log, pid 21039 dies at 20:46:57.871 with the stack MainCredential.kt:94 → :85 → LoadDatabaseRunnable.kt:56. Then comes "Scheduling restart of crashed service … DatabaseTaskNotificationService".
- At 4.5.9 (`a4b1053`), L56 is inside `try` (L52) and `catch (e: Exception)` (L75). Develop `eb740e5` has the same lines.
- No KeePassDX issue mentions an OutOfMemoryError with a key file (searched "OutOfMemoryError key file", "large keyfile", "getKeyFileData").

Not checked:
- The exception type itself. The paste doesn't have it, and the draft says so.
- That `readBytes()` throwing an Error can only be OOM. The draft says "almost surely".

There is no "How this was found" block. The draft is short, and the question to the reporter is the main part. The author may add the block anyway; the decision for round 1 put it on every comment that brings evidence. **Recommendation: add the block**, since the draft makes a technical claim.

## Draft 3: #2687, the options from round 1 (still open)

Thread: https://github.com/Kunzisoft/KeePassDX/issues/2687

J-Jamet's reply has had no answer since 09:46Z, and the reporter has not said why they need such a long note. That leaves:

- **(a) Leave it.** Nothing more goes into the thread.
- **(b)** "You're right, sorry: that only repeated what you had already explained above. I don't have a long-note use case of my own, so I'll leave the question to the reporter."
- **(b′)** "Fair point, that repeated your own explanation. Sorry for the noise."

Pointing to a reporter's use case is not possible: the thread has none.
