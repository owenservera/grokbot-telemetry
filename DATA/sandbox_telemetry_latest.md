# sandbox_telemetry_parse — 2026-12-10 22:54:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3918278 lines=8675
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8657 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8657} |
| `chromeGpuPssKb` | {'int': 8657} |
| `chromeOtherPssKb` | {'int': 8657} |
| `chromeProcesses` | {'int': 8657} |
| `chromeProfiles` | {'int': 8657} |
| `chromeRendererMaxPssKb` | {'int': 8657} |
| `chromeRendererPssKb` | {'int': 8657} |
| `chromeRenderers` | {'int': 8657} |
| `chromeTabs` | {'int': 8657} |
| `chromeTabsProbedProfiles` | {'int': 8657} |
| `chromeUtilityPssKb` | {'int': 8657} |
| `desktopPssKb` | {'int': 8657} |
| `hostPssKb` | {'int': 8657} |
| `kind` | {'str': 8657} |
| `memAvailableKb` | {'int': 8657} |
| `memTotalKb` | {'int': 8657} |
| `otherPssKb` | {'int': 8657} |
| `processes` | {'int': 8657} |
| `pssFallbackProcesses` | {'int': 8657} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
