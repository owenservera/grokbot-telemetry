# sandbox_telemetry_parse — 2026-12-08 22:28:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2944068 lines=6519
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6505 |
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
| `chromeBrowserPssKb` | {'int': 6505} |
| `chromeGpuPssKb` | {'int': 6505} |
| `chromeOtherPssKb` | {'int': 6505} |
| `chromeProcesses` | {'int': 6505} |
| `chromeProfiles` | {'int': 6505} |
| `chromeRendererMaxPssKb` | {'int': 6505} |
| `chromeRendererPssKb` | {'int': 6505} |
| `chromeRenderers` | {'int': 6505} |
| `chromeTabs` | {'int': 6505} |
| `chromeTabsProbedProfiles` | {'int': 6505} |
| `chromeUtilityPssKb` | {'int': 6505} |
| `desktopPssKb` | {'int': 6505} |
| `hostPssKb` | {'int': 6505} |
| `kind` | {'str': 6505} |
| `memAvailableKb` | {'int': 6505} |
| `memTotalKb` | {'int': 6505} |
| `otherPssKb` | {'int': 6505} |
| `processes` | {'int': 6505} |
| `pssFallbackProcesses` | {'int': 6505} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
