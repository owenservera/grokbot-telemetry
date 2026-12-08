# sandbox_telemetry_parse — 2026-12-09 00:51:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2991105 lines=6623
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6609 |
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
| `chromeBrowserPssKb` | {'int': 6609} |
| `chromeGpuPssKb` | {'int': 6609} |
| `chromeOtherPssKb` | {'int': 6609} |
| `chromeProcesses` | {'int': 6609} |
| `chromeProfiles` | {'int': 6609} |
| `chromeRendererMaxPssKb` | {'int': 6609} |
| `chromeRendererPssKb` | {'int': 6609} |
| `chromeRenderers` | {'int': 6609} |
| `chromeTabs` | {'int': 6609} |
| `chromeTabsProbedProfiles` | {'int': 6609} |
| `chromeUtilityPssKb` | {'int': 6609} |
| `desktopPssKb` | {'int': 6609} |
| `hostPssKb` | {'int': 6609} |
| `kind` | {'str': 6609} |
| `memAvailableKb` | {'int': 6609} |
| `memTotalKb` | {'int': 6609} |
| `otherPssKb` | {'int': 6609} |
| `processes` | {'int': 6609} |
| `pssFallbackProcesses` | {'int': 6609} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
