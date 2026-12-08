# sandbox_telemetry_parse — 2026-12-08 06:34:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2631282 lines=5826
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5814 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5814} |
| `chromeGpuPssKb` | {'int': 5814} |
| `chromeOtherPssKb` | {'int': 5814} |
| `chromeProcesses` | {'int': 5814} |
| `chromeProfiles` | {'int': 5814} |
| `chromeRendererMaxPssKb` | {'int': 5814} |
| `chromeRendererPssKb` | {'int': 5814} |
| `chromeRenderers` | {'int': 5814} |
| `chromeTabs` | {'int': 5814} |
| `chromeTabsProbedProfiles` | {'int': 5814} |
| `chromeUtilityPssKb` | {'int': 5814} |
| `desktopPssKb` | {'int': 5814} |
| `hostPssKb` | {'int': 5814} |
| `kind` | {'str': 5814} |
| `memAvailableKb` | {'int': 5814} |
| `memTotalKb` | {'int': 5814} |
| `otherPssKb` | {'int': 5814} |
| `processes` | {'int': 5814} |
| `pssFallbackProcesses` | {'int': 5814} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
