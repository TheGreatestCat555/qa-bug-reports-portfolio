# DOORDASH-DASHLINK-IOS-002: Photo checks dispute flash-lit images and prevent acceptance for Other drop-off locations

> **Status:** Draft — suspected photo-validation false positives and recovery-flow issue

## Summary

The driver reports two problematic outcomes in the DashLink proof-of-delivery photo flow: a low-light warning after a flash-lit photo that appears clear to the driver, and photo nonacceptance when `Other` is selected for a non-door drop-off location. Temporarily changing network connectivity during capture reportedly allows the workflow to complete, but the cause and final server-side photo-validation outcome are unknown.

These are recorded as two scenarios within one photo-validation report, separate from the package-scanner torch defect.

## Product and platform

- Product: DoorDash - Dasher, the driver application
- Workflow: DashLink proof-of-delivery photography
- Platform: iOS
- Component: Photo quality/content feedback and handling of the selected drop-off location

## Environment

| Field | Value |
|---|---|
| Device | iPhone 14 Pro Max |
| Last confirmed installed OS | iOS 26.6.1, reported November 27, 2026; current installation not reconfirmed |
| Latest stable OS reference | iOS 27.2.1, listed by Apple for iPhone 11 and later when checked December 11, 2026; not asserted as the tested OS |
| Latest Dasher store-version reference | 2.457.1, displayed by the US App Store when checked December 11, 2026 |
| Affected installed Dasher build | Not recorded |
| Flash | Works in the proof-of-delivery photo step, according to the driver |
| Network | Connected during the failing workflow; the driver also reports a disconnected-capture / reconnected-submission comparison |
| Date documented | December 11, 2026 |
| Exact onset | Not recorded |

## Preconditions

- A DashLink delivery requires a drop-off photo.
- The package has been placed at the delivery location.
- Photo quality/content feedback is presented in the application.
- For scenario B, the UI offers `Other` as the drop-off location choice.

## Steps to reproduce

These scenarios reconstruct field observations. No controlled run or photo review has been performed.

### Scenario A: Low-light warning despite flash

1. Open proof-of-delivery photo capture at an unlit stop.
2. Enable the photo flash.
3. Hold the phone steady and photograph the package and relevant surroundings.
4. Review the resulting image and the application's quality feedback.

### Scenario B: Photo acceptance for Other

1. In a delivery where the actual drop-off location is not one of the listed standard choices, select `Other`.
2. Enter a note describing the location.
3. Photograph the package and surrounding context at that location.
4. Attempt to confirm the photo and observe the feedback and available recovery controls.

The reported example involves a gate/fence and an inaccessible entrance. This is observation context, not confirmation that a particular placement satisfied customer instructions or DoorDash delivery requirements.

## Actual result

**Scenario A:** The app reports insufficient lighting after a flash-lit capture. The driver describes the photo as clear, stable, and readable. The warning may be encountered after the driver has already moved away from the drop-off point, adding rework. Whether the warning is always blocking or can sometimes be acknowledged was not established.

**Scenario B:** The driver reports that photos taken with `Other` selected are consistently not accepted in the non-door situations encountered. The driver also reports door/package-recognition feedback that does not match the scene as they perceive it. Exact message text, required visual features, and all attempted location types were not supplied.

The driver reports that capturing while temporarily disconnected, then restoring connectivity before confirming, permits completion. This is retained as a diagnostic comparison, not a verified or officially supported workaround. It does not establish that the same image passed the same checks, that upload completed, or that server-side validation accepted it.

## Expected result

Quality feedback should assess the captured image, including flash illumination, and clearly explain any remaining visibility issue. When `Other` is offered, photo requirements and recovery should account for that selection or explain why the described location cannot be used.

This does not require accepting every flash-lit image or every non-door placement. A photo can legitimately fail quality or delivery requirements. If rejection is valid, the user should receive actionable feedback and a supported recovery path appropriate to the actual scene.

## Reproducibility

Scenario A is intermittent and reported as less frequent than the separate scanner-light problem. For scenario B, the driver reports no successful ordinary acceptance in the `Other` cases they encountered; attempt count and controlled success rate are unknown. This is not a measured claim about every possible Other location or account.

## Severity

**Medium candidate.** Disputed feedback creates repeated photo work and can prevent normal confirmation in the reported Other cases. Photo adequacy and the precise blocking behavior have not been independently verified. No lost payment, account action, or failed final delivery is established.

## Priority

**To be assessed.** Confirm photo validity, the selected delivery option, and the permitted recovery flow before assigning remediation priority.

## Category

Functional Candidate / DashLink / Proof of Delivery / Photo Validation / Low Light / Location Context / Error Recovery

## Evidence and limitations

- Firsthand account only; no affected photos, screenshots of warnings, recording, or logs were supplied.
- Image sharpness and adequate lighting are the driver's assessment, not measured or independently reviewed findings.
- The driver attributes checks to AI; the processing technology and whether checks run locally or remotely are not established.
- Customer addresses, access instructions, identifying photos, route and package data are excluded.
- The functioning photo flash is distinct from the broken scanner torch in [DOORDASH-DASHLINK-IOS-001](DOORDASH-DASHLINK-IOS-001-scanner-torch-control-does-not-enable-light.md).

## Follow-up verification

Capture exact feedback and whether each warning blocks submission or permits confirmation. On a privacy-safe test delivery, preserve the original image and record flash firing, the selected location, and network state. Compare the validation result for the same image and location where supported, including reconnect/upload behavior. Verify that `Other` requirements match the actual delivery policy and that completion includes successful photo upload.

Do not infer a specific model failure, offline-validation bypass, or server defect from the connectivity comparison alone.

## References

- [DoorDash - Dasher, US App Store](https://apps.apple.com/us/app/doordash-dasher/id1451754591): current store-version reference, checked December 11, 2026.
- [Apple security releases](https://support.apple.com/en-us/100100): stable iOS reference, checked December 11, 2026.
- [DoorDash — Confirming Delivery Drop-off Photos](https://help.doordash.com/en-us/dashers/article/confirming-delivery-drop-off-photos): general guidance calls for clear, well-lit photos, including use of flash where needed. It does not establish that these particular images met the requirements or define a DashLink-specific Other exemption.
