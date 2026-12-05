# sandbox_telemetry_parse — 2026-12-05 05:32:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1203054 lines=2670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2658 |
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
| `chromeBrowserPssKb` | {'int': 2658} |
| `chromeGpuPssKb` | {'int': 2658} |
| `chromeOtherPssKb` | {'int': 2658} |
| `chromeProcesses` | {'int': 2658} |
| `chromeProfiles` | {'int': 2658} |
| `chromeRendererMaxPssKb` | {'int': 2658} |
| `chromeRendererPssKb` | {'int': 2658} |
| `chromeRenderers` | {'int': 2658} |
| `chromeTabs` | {'int': 2658} |
| `chromeTabsProbedProfiles` | {'int': 2658} |
| `chromeUtilityPssKb` | {'int': 2658} |
| `desktopPssKb` | {'int': 2658} |
| `hostPssKb` | {'int': 2658} |
| `kind` | {'str': 2658} |
| `memAvailableKb` | {'int': 2658} |
| `memTotalKb` | {'int': 2658} |
| `otherPssKb` | {'int': 2658} |
| `processes` | {'int': 2658} |
| `pssFallbackProcesses` | {'int': 2658} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
