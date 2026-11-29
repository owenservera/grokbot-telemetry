# sandbox_telemetry_parse — 2026-11-29 13:31:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1409593 lines=3122
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3114 |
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
| `chromeBrowserPssKb` | {'int': 3114} |
| `chromeGpuPssKb` | {'int': 3114} |
| `chromeOtherPssKb` | {'int': 3114} |
| `chromeProcesses` | {'int': 3114} |
| `chromeProfiles` | {'int': 3114} |
| `chromeRendererMaxPssKb` | {'int': 3114} |
| `chromeRendererPssKb` | {'int': 3114} |
| `chromeRenderers` | {'int': 3114} |
| `chromeTabs` | {'int': 3114} |
| `chromeTabsProbedProfiles` | {'int': 3114} |
| `chromeUtilityPssKb` | {'int': 3114} |
| `desktopPssKb` | {'int': 3114} |
| `hostPssKb` | {'int': 3114} |
| `kind` | {'str': 3114} |
| `memAvailableKb` | {'int': 3114} |
| `memTotalKb` | {'int': 3114} |
| `otherPssKb` | {'int': 3114} |
| `processes` | {'int': 3114} |
| `pssFallbackProcesses` | {'int': 3114} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
