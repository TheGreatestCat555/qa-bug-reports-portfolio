# INSTAGRAM-IOS-001: Video audio stays silent after declining an incoming Telegram video call

> **Status:** Draft

## Summary

While watching an Instagram video with sound on an iPhone 14 Pro Max, an incoming Telegram video call interrupts the audio. Declining the call without answering does not restore the Instagram video's sound, and pressing either hardware volume button does not help. The reporter restores sound by muting the video in Instagram, pressing a hardware volume button, then unmuting the video.

## Product and platform

- Product: Instagram for iOS
- Interacting application: Telegram Messenger; incoming video call
- Platform: iOS
- Component: Video playback and audio recovery after a call interruption
- Testing approach: Field observation / Exploratory testing / Interruption testing
- Responsible application or system component: Not established

## Environment

| Field | Value |
|---|---|
| Device | iPhone 14 Pro Max, confirmed by the reporter |
| Installed iOS version | Described as latest; exact installed version/build was not captured for this incident |
| Official OS release context | iOS 27.3.1, released December 21, 2026 for iPhone 11 and later; reference only, not proof of installation or occurrence on this release |
| Installed Instagram version/build | Not recorded |
| Latest Instagram US App Store reference | 459.1, displayed when checked December 21, 2026; installed build not established |
| Installed Telegram version/build | Not recorded |
| Latest Telegram US App Store reference | 13.5.1, displayed when checked December 21, 2026; installed build not established |
| Instagram playback surface | Video playback; exact surface, such as Reels or Feed, not established |
| Audio output | Not recorded; speaker, wired audio, Bluetooth, and CarPlay not distinguished |
| Network / account state / interface language | Not recorded |
| Date documented | December 21, 2026 |
| Exact occurrence date / onset | Not recorded; documentation date is not asserted as the first occurrence |

## Preconditions

- Instagram and Telegram are installed on the same iPhone.
- An Instagram video is playing with audible sound before the interruption.
- The device can receive an incoming Telegram video call.

## Steps to reproduce

These steps reconstruct the reporter's observation; they have not been independently executed.

1. Open Instagram on the iPhone 14 Pro Max.
2. Play a video and verify that its audio is audible.
3. Receive an incoming video call through Telegram while watching the video.
4. Decline the call before answering it.
5. Continue or resume watching the Instagram video, as needed, and listen for its audio.
6. Press the hardware volume-up and volume-down buttons and check whether sound returns.

## Actual result

- Instagram video audio stops when the incoming call arrives.
- Sound does not return automatically after the Telegram video call is declined without being answered.
- Changing volume using the physical buttons does not restore sound in the affected state.
- The sequence under **Workaround** restores sound according to the reporter.

The exact visual playback state, mute-icon state immediately after the interruption, and persistence across different videos were not recorded. Audio behavior in other applications was not checked.

## Expected result

After an incoming Telegram video call is declined, Instagram should restore audio for a video that was previously playing with sound, preserving the user's intended playback and mute settings. The user should not need a multi-step mute/volume/unmute sequence to recover sound.

## Reproducibility

Observed by the reporter on this iPhone 14 Pro Max. The number of occurrences, controlled attempts, success rate, and behavior on other devices are unknown. No claim of consistent or universal reproducibility is made.

## Severity

**Medium candidate.** Sound remains unavailable in the affected Instagram playback state after a normal call interruption, and standard volume adjustment does not recover it. A user-discovered recovery sequence exists. No device-wide audio failure or data loss is established.

## Priority

**To be assessed.** Investigation is justified by disrupted video viewing, but affected builds, frequency, and user reach have not been measured.

## Category

Functional / Video Playback / Audio State / Interruption Testing / Cross-Application Compatibility / Recovery

## Workaround

With Instagram video audio still absent:

1. Tap the video's in-app sound control to mute it. The reporter describes this control as a sound icon near the playback/pause area; its exact position may depend on the playback surface.
2. Press either hardware volume button once, increasing or decreasing the volume.
3. Tap the same in-app sound control to unmute the video.

Sound returns according to the reporter. It has not been established whether the intermediate hardware-button press is necessary, whether mute/unmute alone works, or how reliably the full sequence recovers audio.

## Evidence

- Source: Firsthand written description, with Telegram and iPhone 14 Pro Max explicitly clarified by the reporter.
- Screenshot / screen recording / logs / device-version capture: Not supplied.
- No call participant, contact details, account identifiers, private messages, or video content are included.

## Notes and follow-up

- A failure to restore an audio session or player state after an interruption is a hypothesis only. No AVAudioSession trace, output-route log, or implementation evidence is available; responsibility cannot yet be assigned to Instagram, Telegram, or iOS.
- Capture installed OS and both application builds before a controlled retest. Record the video surface, audio route, mute state, and whether frames continue playing after the call is declined.
- Repeat the declined Telegram video-call scenario with a measured attempt count. Separately compare answered/ended and unanswered calls, Telegram voice calls, and calls through other applications.
- Compare mute/unmute alone with mute, hardware-volume adjustment, then unmute. Check moving to another video, reopening Instagram, and other media applications separately; these recovery actions have not been tested in the supplied observation.
- Test the device speaker first, then headphones/Bluetooth if relevant, recording any audio-route changes. These are proposed checks, not completed test results.
- Keep this report distinct from [IOS-SYSTEM-002](../ios-system/IOS-SYSTEM-002-media-volume-drops-and-recovers-without-slider-changes.md), which concerns reduced loudness and later spontaneous recovery in other workflows. A common cause is not established.

## References

- [Apple security releases](https://support.apple.com/en-us/100100): iOS 27.3.1 release date and supported devices, checked December 21, 2026.
- [Instagram, US App Store](https://apps.apple.com/us/app/instagram/id389801252): version 459.1 listed when checked December 21, 2026.
- [Telegram Messenger, US App Store](https://apps.apple.com/us/app/telegram-messenger/id686449807): version 13.5.1 listed when checked December 21, 2026.

These references establish release context only; they do not independently confirm the reported defect or the installed versions.
