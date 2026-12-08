# sandbox_telemetry_parse — 2026-12-08 17:07:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2843613 lines=6297
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6283 |
| `egress_tunnel` | 9 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 6283} |
| `chromeGpuPssKb` | {'int': 6283} |
| `chromeOtherPssKb` | {'int': 6283} |
| `chromeProcesses` | {'int': 6283} |
| `chromeProfiles` | {'int': 6283} |
| `chromeRendererMaxPssKb` | {'int': 6283} |
| `chromeRendererPssKb` | {'int': 6283} |
| `chromeRenderers` | {'int': 6283} |
| `chromeTabs` | {'int': 6283} |
| `chromeTabsProbedProfiles` | {'int': 6283} |
| `chromeUtilityPssKb` | {'int': 6283} |
| `desktopPssKb` | {'int': 6283} |
| `hostPssKb` | {'int': 6283} |
| `kind` | {'str': 6283} |
| `memAvailableKb` | {'int': 6283} |
| `memTotalKb` | {'int': 6283} |
| `otherPssKb` | {'int': 6283} |
| `processes` | {'int': 6283} |
| `pssFallbackProcesses` | {'int': 6283} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
