# sandbox_telemetry_parse — 2026-12-04 04:12:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=724937 lines=1611
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1601 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1601} |
| `chromeGpuPssKb` | {'int': 1601} |
| `chromeOtherPssKb` | {'int': 1601} |
| `chromeProcesses` | {'int': 1601} |
| `chromeProfiles` | {'int': 1601} |
| `chromeRendererMaxPssKb` | {'int': 1601} |
| `chromeRendererPssKb` | {'int': 1601} |
| `chromeRenderers` | {'int': 1601} |
| `chromeTabs` | {'int': 1601} |
| `chromeTabsProbedProfiles` | {'int': 1601} |
| `chromeUtilityPssKb` | {'int': 1601} |
| `desktopPssKb` | {'int': 1601} |
| `hostPssKb` | {'int': 1601} |
| `kind` | {'str': 1601} |
| `memAvailableKb` | {'int': 1601} |
| `memTotalKb` | {'int': 1601} |
| `otherPssKb` | {'int': 1601} |
| `processes` | {'int': 1601} |
| `pssFallbackProcesses` | {'int': 1601} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
