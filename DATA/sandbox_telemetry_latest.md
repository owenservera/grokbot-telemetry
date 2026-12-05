# sandbox_telemetry_parse — 2026-12-05 19:58:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1456290 lines=3230
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3218 |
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
| `chromeBrowserPssKb` | {'int': 3218} |
| `chromeGpuPssKb` | {'int': 3218} |
| `chromeOtherPssKb` | {'int': 3218} |
| `chromeProcesses` | {'int': 3218} |
| `chromeProfiles` | {'int': 3218} |
| `chromeRendererMaxPssKb` | {'int': 3218} |
| `chromeRendererPssKb` | {'int': 3218} |
| `chromeRenderers` | {'int': 3218} |
| `chromeTabs` | {'int': 3218} |
| `chromeTabsProbedProfiles` | {'int': 3218} |
| `chromeUtilityPssKb` | {'int': 3218} |
| `desktopPssKb` | {'int': 3218} |
| `hostPssKb` | {'int': 3218} |
| `kind` | {'str': 3218} |
| `memAvailableKb` | {'int': 3218} |
| `memTotalKb` | {'int': 3218} |
| `otherPssKb` | {'int': 3218} |
| `processes` | {'int': 3218} |
| `pssFallbackProcesses` | {'int': 3218} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
