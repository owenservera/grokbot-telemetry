# sandbox_telemetry_parse — 2026-11-29 15:14:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1444440 lines=3199
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3191 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3191} |
| `chromeGpuPssKb` | {'int': 3191} |
| `chromeOtherPssKb` | {'int': 3191} |
| `chromeProcesses` | {'int': 3191} |
| `chromeProfiles` | {'int': 3191} |
| `chromeRendererMaxPssKb` | {'int': 3191} |
| `chromeRendererPssKb` | {'int': 3191} |
| `chromeRenderers` | {'int': 3191} |
| `chromeTabs` | {'int': 3191} |
| `chromeTabsProbedProfiles` | {'int': 3191} |
| `chromeUtilityPssKb` | {'int': 3191} |
| `desktopPssKb` | {'int': 3191} |
| `hostPssKb` | {'int': 3191} |
| `kind` | {'str': 3191} |
| `memAvailableKb` | {'int': 3191} |
| `memTotalKb` | {'int': 3191} |
| `otherPssKb` | {'int': 3191} |
| `processes` | {'int': 3191} |
| `pssFallbackProcesses` | {'int': 3191} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
