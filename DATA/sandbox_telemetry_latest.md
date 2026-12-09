# sandbox_telemetry_parse — 2026-12-09 05:05:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3075657 lines=6810
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6796 |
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
| `chromeBrowserPssKb` | {'int': 6796} |
| `chromeGpuPssKb` | {'int': 6796} |
| `chromeOtherPssKb` | {'int': 6796} |
| `chromeProcesses` | {'int': 6796} |
| `chromeProfiles` | {'int': 6796} |
| `chromeRendererMaxPssKb` | {'int': 6796} |
| `chromeRendererPssKb` | {'int': 6796} |
| `chromeRenderers` | {'int': 6796} |
| `chromeTabs` | {'int': 6796} |
| `chromeTabsProbedProfiles` | {'int': 6796} |
| `chromeUtilityPssKb` | {'int': 6796} |
| `desktopPssKb` | {'int': 6796} |
| `hostPssKb` | {'int': 6796} |
| `kind` | {'str': 6796} |
| `memAvailableKb` | {'int': 6796} |
| `memTotalKb` | {'int': 6796} |
| `otherPssKb` | {'int': 6796} |
| `processes` | {'int': 6796} |
| `pssFallbackProcesses` | {'int': 6796} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
