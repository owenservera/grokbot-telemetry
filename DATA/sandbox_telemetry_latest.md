# sandbox_telemetry_parse — 2026-12-09 04:55:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3071129 lines=6800
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6786 |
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
| `chromeBrowserPssKb` | {'int': 6786} |
| `chromeGpuPssKb` | {'int': 6786} |
| `chromeOtherPssKb` | {'int': 6786} |
| `chromeProcesses` | {'int': 6786} |
| `chromeProfiles` | {'int': 6786} |
| `chromeRendererMaxPssKb` | {'int': 6786} |
| `chromeRendererPssKb` | {'int': 6786} |
| `chromeRenderers` | {'int': 6786} |
| `chromeTabs` | {'int': 6786} |
| `chromeTabsProbedProfiles` | {'int': 6786} |
| `chromeUtilityPssKb` | {'int': 6786} |
| `desktopPssKb` | {'int': 6786} |
| `hostPssKb` | {'int': 6786} |
| `kind` | {'str': 6786} |
| `memAvailableKb` | {'int': 6786} |
| `memTotalKb` | {'int': 6786} |
| `otherPssKb` | {'int': 6786} |
| `processes` | {'int': 6786} |
| `pssFallbackProcesses` | {'int': 6786} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
