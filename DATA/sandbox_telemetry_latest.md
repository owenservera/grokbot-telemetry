# sandbox_telemetry_parse — 2026-12-08 23:46:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2969856 lines=6576
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6562 |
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
| `chromeBrowserPssKb` | {'int': 6562} |
| `chromeGpuPssKb` | {'int': 6562} |
| `chromeOtherPssKb` | {'int': 6562} |
| `chromeProcesses` | {'int': 6562} |
| `chromeProfiles` | {'int': 6562} |
| `chromeRendererMaxPssKb` | {'int': 6562} |
| `chromeRendererPssKb` | {'int': 6562} |
| `chromeRenderers` | {'int': 6562} |
| `chromeTabs` | {'int': 6562} |
| `chromeTabsProbedProfiles` | {'int': 6562} |
| `chromeUtilityPssKb` | {'int': 6562} |
| `desktopPssKb` | {'int': 6562} |
| `hostPssKb` | {'int': 6562} |
| `kind` | {'str': 6562} |
| `memAvailableKb` | {'int': 6562} |
| `memTotalKb` | {'int': 6562} |
| `otherPssKb` | {'int': 6562} |
| `processes` | {'int': 6562} |
| `pssFallbackProcesses` | {'int': 6562} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
