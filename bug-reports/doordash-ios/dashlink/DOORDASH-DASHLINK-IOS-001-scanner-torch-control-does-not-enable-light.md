# DOORDASH-DASHLINK-IOS-001: Package-scanner torch control does not enable the light

> **Status:** Draft

## Summary

In the DashLink delivery workflow, tapping the torch/flashlight control in the upper-right corner of the package scanner does not turn on the light. This makes scanning difficult or impossible at unlit delivery stops. The driver reports that independent camera/lighting access is unavailable while the in-app scanner is open, and that manual entry of the last six package-code digits is not always successful.

## Product and platform

- Product: DoorDash - Dasher, the driver application
- Workflow: DashLink package deliveries
- Platform: iOS
- Component: Package-scanning camera and torch control at delivery stops

## Environment

| Field | Value |
|---|---|
| Device | iPhone 14 Pro Max |
| Last confirmed installed OS | iOS 26.6.1, explicitly reported on November 27, 2026; not reconfirmed for this episode |
| Latest stable OS reference | iOS 27.2.1, listed by Apple for iPhone 11 and later when checked December 11, 2026; not proof of installation |
| Latest Dasher store-version reference | 2.457.1, displayed by the US App Store when checked December 11, 2026 |
| Affected installed Dasher build | Not captured; store availability does not establish which build produced the observation |
| Lighting | Dark delivery stops with no additional light source available |
| Network | Not recorded for the scanner failure |
| Date documented | December 11, 2026 |
| Exact onset | Not recorded |

## Preconditions

- An active DashLink route is in progress.
- The driver is at a delivery stop and must identify a package by scanning its code.
- Ambient light may be insufficient for code recognition.

## Steps to reproduce

The following reconstructs the driver's repeated usage, not an independently executed test.

1. Open the package-code scanner at a DashLink delivery stop.
2. In low light, present the package code to the camera.
3. Tap the torch control in the upper-right corner of the scanner.
4. Observe the phone's light and whether the code becomes readable.
5. If scanning cannot proceed, attempt the offered manual identification using the last six digits and record its result separately.

## Actual result

- Tapping the in-app torch control produces no light; the control appears unresponsive.
- While this scanner is open, the driver reports being unable to use independent camera/lighting access as a substitute.
- At unlit stops, package scanning may be impossible without another light source.
- Using the phone screen to illuminate and read the label provides little light, is awkward, and adds substantial time according to the driver.
- The last-six-digit alternative does not always succeed. The exact failure response for manual entry was not supplied, so it is context rather than a separately established validation defect.

The photo-capture flash at the later proof-of-delivery step does work according to the driver. The observation therefore does not establish that the phone's light is universally unavailable or physically faulty.

## Expected result

The scanner's torch control should enable illumination while scanning, or clearly explain why it is unavailable. The required package-identification flow should remain usable in low light without depending on a second device or improvised screen lighting.

Temporary camera-resource ownership by the scanner is not itself treated as a separate defect. The reported failure is that its own lighting control does not work when needed.

## Reproducibility

Reported as frequent during real delivery work; exact attempts, failure rate, onset, and build range are unknown. Dark conditions are frequent in the driver's workflow but do not establish a measured torch-failure percentage.

## Severity

**High candidate.** The failure can block a required scan at an unlit stop, and the available manual alternative is reported as unreliable. Delays are reported but not timed; no failed delivery, account penalty, or financial loss is established.

## Priority

**To be assessed.** The effect on a core delivery step supports investigation, but affected users and conditions have not been measured.

## Category

Functional / DashLink / Package Scanning / Torch Control / Low-Light Usability / Recovery

## Workaround

Manual identification using the last six digits is available but was not reliable in every reported attempt. Lighting the label with the phone screen is a limited, time-consuming alternative. No consistently successful workaround was verified.

## Evidence and follow-up

- Firsthand description only; no scanner screenshot, video, installed-version screen, or logs were supplied.
- Customer addresses, package identifiers, routes, and account details are excluded.
- Compare the scanner torch with proof-of-delivery flash on the same device and installed build.
- Record the tap, torch state, any disabled/loading indication, camera permissions, and recognition result in a controlled low-light test. Check whether reopening the scanner or application changes the behavior.
- A capture-session conflict, control-state defect, or permission problem is unverified. This report does not assign a root cause or attribute the failure to the installed iOS version.

## References

- [DoorDash - Dasher, US App Store](https://apps.apple.com/us/app/doordash-dasher/id1451754591): 2.457.1 listed when checked December 11, 2026.
- [Apple security releases](https://support.apple.com/en-us/100100): stable iOS reference and device applicability, checked December 11, 2026.
- [DoorDash DashLink Runner FAQs](https://help.doordash.com/en-us/dashers/article/waitlist-faq-for-runners): DashLink workflow context. This does not independently confirm the torch failure.
