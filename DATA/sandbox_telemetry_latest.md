# sandbox_telemetry_parse — 2026-12-08 23:59:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2974833 lines=6587
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6573 |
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
| `chromeBrowserPssKb` | {'int': 6573} |
| `chromeGpuPssKb` | {'int': 6573} |
| `chromeOtherPssKb` | {'int': 6573} |
| `chromeProcesses` | {'int': 6573} |
| `chromeProfiles` | {'int': 6573} |
| `chromeRendererMaxPssKb` | {'int': 6573} |
| `chromeRendererPssKb` | {'int': 6573} |
| `chromeRenderers` | {'int': 6573} |
| `chromeTabs` | {'int': 6573} |
| `chromeTabsProbedProfiles` | {'int': 6573} |
| `chromeUtilityPssKb` | {'int': 6573} |
| `desktopPssKb` | {'int': 6573} |
| `hostPssKb` | {'int': 6573} |
| `kind` | {'str': 6573} |
| `memAvailableKb` | {'int': 6573} |
| `memTotalKb` | {'int': 6573} |
| `otherPssKb` | {'int': 6573} |
| `processes` | {'int': 6573} |
| `pssFallbackProcesses` | {'int': 6573} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
