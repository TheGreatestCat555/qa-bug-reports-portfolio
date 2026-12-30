# GOOGLE-TRANSLATE-IOS-001: Selecting confidence from suggestions produces an overlapping translation-result layout

> **Status:** Draft

## Summary

Selecting `confidence` from the suggestions shown for a partially entered word repeatedly produces a misaligned English-to-Russian result screen. Text and controls overlap each other, and some content appears in the status-bar area. Selecting a different word through the same suggestion flow works normally according to the reporter; returning to `confidence` triggers the problem again.

## Product and platform

- Product: Google Translate, iOS application
- Component: Text-entry suggestions and translation/dictionary result layout
- Platform: iOS

## Environment

| Field | Value |
|---|---|
| Device | iPhone 14 Pro Max, based on the reporter's existing device context; not independently identifiable from these screenshots |
| Installed iOS version/build | Not recorded for this incident |
| Installed Google Translate version | 10.50.421, confirmed by the follow-up iPhone Storage screenshot supplied for this report on December 30, 2026; separate build identifier not shown |
| Latest US App Store reference | 10.50.421, dated December 7 and listed when checked December 30, 2026; matches the version shown in the follow-up device screenshot |
| Language pair | English to Russian, shown in the screenshots |
| Appearance / orientation | Dark appearance / portrait, shown in the screenshots |
| Input and accessibility settings | Text input; keyboard language, text size, Display Zoom, and accessibility settings not recorded |
| Connection | Wi-Fi indicator visible; connection quality and offline-language state not recorded |
| Date documented | December 30, 2026 |
| Exact occurrence time / first occurrence | Not recorded; a 12:41 status-bar time is visible in screenshots 2 and 3 without a capture date |

## Preconditions

- Open the Google Translate iOS application with English as the source language and Russian as the target language.
- Use text entry with word suggestions available.

## Steps to reproduce

1. Begin typing `confidence`, stopping before the full word has been entered. The exact prefix was not recorded.
2. Wait for `confidence` to appear in the application's suggestions.
3. Tap that suggestion to open its translation result.
4. Observe the source word, translated word, language labels, toolbar controls, and the top of the result screen.
5. Repeat the same lookup through a partial-word suggestion.

Comparison reported during the same investigation:

6. Enter part of a different word and select its suggestion. The comparison word was not recorded.
7. Repeat steps 1–4 for `confidence`.

## Actual result

- The result layout becomes misaligned after selecting `confidence`.
- In screenshot 2, `confidence` and its Russian translation `уверенность` overlap. Language labels and upper controls also collide, with controls intruding into the status-bar area.
- Screenshot 1 shows translated text at the top of the screen colliding with the status area. The keyboard, a text-selection menu, and playback options are also visible; their relationship to the initial trigger is not established.
- Screenshot 3 shows more separation between the source and translation, but pronunciation text remains in the status-bar area and upper controls remain displaced. It is not evidence of complete recovery.
- The reporter encountered the problem on every reported attempt with this word, including after a different word worked normally.

The translation itself is present. No application crash, freeze, or incorrect translation is established by the supplied evidence.

## Expected result

Selecting a suggested word should produce a readable result with source text, translation, language labels, and controls in their intended positions. Content should respect the status-bar safe area and remain correctly arranged with the keyboard shown or hidden.

## Reproducibility

The reporter estimates three to four attempts, all showing the problem for `confidence`. This is a reported approximate count, not an independently measured failure rate. Another word reportedly worked through the same flow, followed by another failure for `confidence`. Behavior on other devices, builds, language pairs, and words is unknown.

## Severity

**Medium candidate.** Repeated overlap impairs reading and using the translation result. The defect affects a core lookup flow, although the translation remains visible and another word reportedly works. A complete loss of translation functionality has not been demonstrated.

## Priority

**To be assessed.** The repeated word-specific result warrants investigation; the range of affected builds, user reach, and behavior after an update are unknown.

## Category

UI / Layout / Text Suggestions / Result Rendering / Localization / Safe Area

## Workaround

No workaround for the affected word has been verified. Looking up another word is a comparison, not a solution for `confidence`. Directly entering the complete word, dismissing the keyboard, restarting, and updating have not been tested in the supplied account.

## Evidence

Three result screenshots and a follow-up installed-version screenshot are attached without editing. The result images follow the supplied attachment order, not an established interaction timeline.

| Screenshot | Visible evidence |
|---|---|
| [1](evidence/GOOGLE-TRANSLATE-IOS-001/01-keyboard-and-displaced-content.jpg) | Displaced translation at the top; keyboard, text-selection menu, and playback controls visible |
| [2](evidence/GOOGLE-TRANSLATE-IOS-001/02-overlapping-source-and-translation.jpg) | Source/translation overlap and displaced labels and controls |
| [3](evidence/GOOGLE-TRANSLATE-IOS-001/03-displaced-pronunciation-and-controls.jpg) | Changed layout with remaining status-area intrusion and displaced controls |
| [4](evidence/GOOGLE-TRANSLATE-IOS-001/04-installed-version-10-50-421.jpg) | iPhone Storage identifies Google Translate version 10.50.421; supplied as follow-up environment evidence |

- [Evidence provenance and SHA-256 hashes](evidence/GOOGLE-TRANSLATE-IOS-001/README.md).
- No recording of the initial prefix, suggestion tap, or successful comparison word was supplied.
- Screenshot content was reviewed for public sharing: no account details, contacts, messages, addresses, or credentials are visible.

## Notes and follow-up

- The follow-up device screenshot confirms installed Google Translate 10.50.421. The initial account mentioned an Update button, but no update action or intervening version change was documented. The screenshot establishes the version at follow-up, not a controlled retest on that version. The installed iOS version remains to be recorded.
- Capture the exact prefix and the successful comparison word, then repeat the affected and comparison paths with a counted number of attempts.
- Compare suggestion selection with full-word submission, and keyboard-visible with keyboard-hidden states. Check whether text selection or playback controls were opened before or after the overlap; the screenshots alone do not establish that sequence.
- Retest on the confirmed installed version; if an update is available, record its version and compare after installation. No claim is made that an update fixes this defect.
- Record text size, Display Zoom, orientation, and whether reopening the result restores its layout. A rendering or layout-state issue is plausible, but its cause is not established.

## Reference

[Google Translate, US App Store](https://apps.apple.com/us/app/google-translate/id414706506), checked December 30, 2026: official product name and available version context only.
