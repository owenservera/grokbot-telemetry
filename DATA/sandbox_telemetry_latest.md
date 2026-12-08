# sandbox_telemetry_parse — 2026-12-08 18:39:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2866689 lines=6348
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6334 |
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
| `chromeBrowserPssKb` | {'int': 6334} |
| `chromeGpuPssKb` | {'int': 6334} |
| `chromeOtherPssKb` | {'int': 6334} |
| `chromeProcesses` | {'int': 6334} |
| `chromeProfiles` | {'int': 6334} |
| `chromeRendererMaxPssKb` | {'int': 6334} |
| `chromeRendererPssKb` | {'int': 6334} |
| `chromeRenderers` | {'int': 6334} |
| `chromeTabs` | {'int': 6334} |
| `chromeTabsProbedProfiles` | {'int': 6334} |
| `chromeUtilityPssKb` | {'int': 6334} |
| `desktopPssKb` | {'int': 6334} |
| `hostPssKb` | {'int': 6334} |
| `kind` | {'str': 6334} |
| `memAvailableKb` | {'int': 6334} |
| `memTotalKb` | {'int': 6334} |
| `otherPssKb` | {'int': 6334} |
| `processes` | {'int': 6334} |
| `pssFallbackProcesses` | {'int': 6334} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
