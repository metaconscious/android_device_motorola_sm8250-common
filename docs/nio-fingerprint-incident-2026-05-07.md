# Nio Fingerprint Incident Note (2026-05-07)

## Scope

- Device: Motorola Edge S (`nio`, `XT2125-4`)
- Build context: custom kernel with KernelSU-Next integration
- Symptom after boot: fingerprint unavailable; framework repeatedly reports missing `IBiometricsFingerprint/default`.

## Evidence Reviewed

- Host-side artifacts:
  - `/tmp/nio-fp-logs/nio-fp-debug-next.txt`
  - `/tmp/nio-fp-logs/nio-fp-log-filtered.txt`
  - `/tmp/nio-fp-logs/nio-fp-dmesg-filtered.txt`
- Observed state from debug artifact:
  - `vendor.hw.fingerprint.status=none`
  - `persist.vendor.hardware.fingerprint=none`
  - `/mnt/vendor/persist/fps/vendor_id` content: `none`
  - `/mnt/vendor/persist/fps/last_vendor_id` content: `egis`
  - manual trigger reached `start ets_hal` then `start fps_hal`, but HAL never reached `ok`.

## Root-Cause Analysis

`init.oem.fingerprint.overlay.sh` contains a device-property variable mismatch:

- declared: `PROP_DEVICE=ro.product.vendor.device`
- used: `getprop $prop_device`

On `nio`, this can push the fallback path into the non-`nio` branch (Goodix path) when FPC identification fails, which is incorrect for this device family. The result is unstable/wrong module selection and persistent `vendor_id` state drift, after which HAL startup repeatedly fails and the framework keeps retrying lazy HAL start.

Additionally, both fingerprint scripts logged with an empty tag because of `scriptname` vs `script_name`. This did not directly break functionality, but it reduced observability during triage.

## Implemented Fix

### Commit

- `1dd6ce9f` (`rootdir: fix nio fingerprint vendor selection script`)

### Changes

1. `rootdir/bin/init.oem.fingerprint.overlay.sh`
   - fixed `log` tag variable: `scriptname` -> `script_name`
   - fixed device property lookup: `getprop $prop_device` -> `getprop $PROP_DEVICE`
   - normalized device comparison to quoted form
   - replaced bare `log` call with existing `notice` helper for Goodix path
2. `rootdir/bin/init.oem.fingerprint2.sh`
   - fixed `log` tag variable: `scriptname` -> `script_name`
   - normalized device comparison to quoted form

## Validation Plan (for device-side testing)

1. Build and flash normally (boot/vendor_boot/dtbo as required by your ROM flow).
2. After boot, capture:
   - `getprop vendor.hw.fingerprint.status`
   - `getprop persist.vendor.hardware.fingerprint`
   - `cat /mnt/vendor/persist/fps/vendor_id`
   - `cat /mnt/vendor/persist/fps/last_vendor_id`
   - `getprop init.svc.fps_hal`
   - `getprop init.svc.ets_hal`
3. If still failing, capture unfiltered `logcat -b all -d` and `dmesg` immediately after:
   - `start vendor.hal-fps-sh`

## Notes

- The shell error you reported (`goodix: inaccessible or not found`, etc.) is consistent with an unquoted `grep -E` pattern containing `|`, not with HAL runtime behavior.
- This fix is isolated to device rootdir scripts and does not alter KernelSU code paths.
