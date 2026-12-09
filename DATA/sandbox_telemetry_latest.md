# sandbox_telemetry_parse — 2026-12-09 22:03:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3408858 lines=7548
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7532 |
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
| `chromeBrowserPssKb` | {'int': 7532} |
| `chromeGpuPssKb` | {'int': 7532} |
| `chromeOtherPssKb` | {'int': 7532} |
| `chromeProcesses` | {'int': 7532} |
| `chromeProfiles` | {'int': 7532} |
| `chromeRendererMaxPssKb` | {'int': 7532} |
| `chromeRendererPssKb` | {'int': 7532} |
| `chromeRenderers` | {'int': 7532} |
| `chromeTabs` | {'int': 7532} |
| `chromeTabsProbedProfiles` | {'int': 7532} |
| `chromeUtilityPssKb` | {'int': 7532} |
| `desktopPssKb` | {'int': 7532} |
| `hostPssKb` | {'int': 7532} |
| `kind` | {'str': 7532} |
| `memAvailableKb` | {'int': 7532} |
| `memTotalKb` | {'int': 7532} |
| `otherPssKb` | {'int': 7532} |
| `processes` | {'int': 7532} |
| `pssFallbackProcesses` | {'int': 7532} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
