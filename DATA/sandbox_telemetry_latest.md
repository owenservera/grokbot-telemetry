# sandbox_telemetry_parse — 2026-12-09 03:50:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3048075 lines=6749
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6735 |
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
| `chromeBrowserPssKb` | {'int': 6735} |
| `chromeGpuPssKb` | {'int': 6735} |
| `chromeOtherPssKb` | {'int': 6735} |
| `chromeProcesses` | {'int': 6735} |
| `chromeProfiles` | {'int': 6735} |
| `chromeRendererMaxPssKb` | {'int': 6735} |
| `chromeRendererPssKb` | {'int': 6735} |
| `chromeRenderers` | {'int': 6735} |
| `chromeTabs` | {'int': 6735} |
| `chromeTabsProbedProfiles` | {'int': 6735} |
| `chromeUtilityPssKb` | {'int': 6735} |
| `desktopPssKb` | {'int': 6735} |
| `hostPssKb` | {'int': 6735} |
| `kind` | {'str': 6735} |
| `memAvailableKb` | {'int': 6735} |
| `memTotalKb` | {'int': 6735} |
| `otherPssKb` | {'int': 6735} |
| `processes` | {'int': 6735} |
| `pssFallbackProcesses` | {'int': 6735} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
