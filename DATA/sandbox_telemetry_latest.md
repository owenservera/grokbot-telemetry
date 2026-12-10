# sandbox_telemetry_parse — 2026-12-10 23:48:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3939114 lines=8721
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8703 |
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
| `chromeBrowserPssKb` | {'int': 8703} |
| `chromeGpuPssKb` | {'int': 8703} |
| `chromeOtherPssKb` | {'int': 8703} |
| `chromeProcesses` | {'int': 8703} |
| `chromeProfiles` | {'int': 8703} |
| `chromeRendererMaxPssKb` | {'int': 8703} |
| `chromeRendererPssKb` | {'int': 8703} |
| `chromeRenderers` | {'int': 8703} |
| `chromeTabs` | {'int': 8703} |
| `chromeTabsProbedProfiles` | {'int': 8703} |
| `chromeUtilityPssKb` | {'int': 8703} |
| `desktopPssKb` | {'int': 8703} |
| `hostPssKb` | {'int': 8703} |
| `kind` | {'str': 8703} |
| `memAvailableKb` | {'int': 8703} |
| `memTotalKb` | {'int': 8703} |
| `otherPssKb` | {'int': 8703} |
| `processes` | {'int': 8703} |
| `pssFallbackProcesses` | {'int': 8703} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
