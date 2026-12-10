# sandbox_telemetry_parse — 2026-12-10 18:39:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3831320 lines=8483
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8465 |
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
| `chromeBrowserPssKb` | {'int': 8465} |
| `chromeGpuPssKb` | {'int': 8465} |
| `chromeOtherPssKb` | {'int': 8465} |
| `chromeProcesses` | {'int': 8465} |
| `chromeProfiles` | {'int': 8465} |
| `chromeRendererMaxPssKb` | {'int': 8465} |
| `chromeRendererPssKb` | {'int': 8465} |
| `chromeRenderers` | {'int': 8465} |
| `chromeTabs` | {'int': 8465} |
| `chromeTabsProbedProfiles` | {'int': 8465} |
| `chromeUtilityPssKb` | {'int': 8465} |
| `desktopPssKb` | {'int': 8465} |
| `hostPssKb` | {'int': 8465} |
| `kind` | {'str': 8465} |
| `memAvailableKb` | {'int': 8465} |
| `memTotalKb` | {'int': 8465} |
| `otherPssKb` | {'int': 8465} |
| `processes` | {'int': 8465} |
| `pssFallbackProcesses` | {'int': 8465} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
