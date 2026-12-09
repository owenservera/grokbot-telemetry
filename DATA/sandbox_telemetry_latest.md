# sandbox_telemetry_parse — 2026-12-09 01:34:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3006925 lines=6658
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6644 |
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
| `chromeBrowserPssKb` | {'int': 6644} |
| `chromeGpuPssKb` | {'int': 6644} |
| `chromeOtherPssKb` | {'int': 6644} |
| `chromeProcesses` | {'int': 6644} |
| `chromeProfiles` | {'int': 6644} |
| `chromeRendererMaxPssKb` | {'int': 6644} |
| `chromeRendererPssKb` | {'int': 6644} |
| `chromeRenderers` | {'int': 6644} |
| `chromeTabs` | {'int': 6644} |
| `chromeTabsProbedProfiles` | {'int': 6644} |
| `chromeUtilityPssKb` | {'int': 6644} |
| `desktopPssKb` | {'int': 6644} |
| `hostPssKb` | {'int': 6644} |
| `kind` | {'str': 6644} |
| `memAvailableKb` | {'int': 6644} |
| `memTotalKb` | {'int': 6644} |
| `otherPssKb` | {'int': 6644} |
| `processes` | {'int': 6644} |
| `pssFallbackProcesses` | {'int': 6644} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
