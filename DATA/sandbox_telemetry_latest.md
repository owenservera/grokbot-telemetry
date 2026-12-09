# sandbox_telemetry_parse — 2026-12-09 22:03:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3409310 lines=7549
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7533 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7533} |
| `chromeGpuPssKb` | {'int': 7533} |
| `chromeOtherPssKb` | {'int': 7533} |
| `chromeProcesses` | {'int': 7533} |
| `chromeProfiles` | {'int': 7533} |
| `chromeRendererMaxPssKb` | {'int': 7533} |
| `chromeRendererPssKb` | {'int': 7533} |
| `chromeRenderers` | {'int': 7533} |
| `chromeTabs` | {'int': 7533} |
| `chromeTabsProbedProfiles` | {'int': 7533} |
| `chromeUtilityPssKb` | {'int': 7533} |
| `desktopPssKb` | {'int': 7533} |
| `hostPssKb` | {'int': 7533} |
| `kind` | {'str': 7533} |
| `memAvailableKb` | {'int': 7533} |
| `memTotalKb` | {'int': 7533} |
| `otherPssKb` | {'int': 7533} |
| `processes` | {'int': 7533} |
| `pssFallbackProcesses` | {'int': 7533} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
