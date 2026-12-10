# sandbox_telemetry_parse — 2026-12-10 21:51:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3899256 lines=8633
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8615 |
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
| `chromeBrowserPssKb` | {'int': 8615} |
| `chromeGpuPssKb` | {'int': 8615} |
| `chromeOtherPssKb` | {'int': 8615} |
| `chromeProcesses` | {'int': 8615} |
| `chromeProfiles` | {'int': 8615} |
| `chromeRendererMaxPssKb` | {'int': 8615} |
| `chromeRendererPssKb` | {'int': 8615} |
| `chromeRenderers` | {'int': 8615} |
| `chromeTabs` | {'int': 8615} |
| `chromeTabsProbedProfiles` | {'int': 8615} |
| `chromeUtilityPssKb` | {'int': 8615} |
| `desktopPssKb` | {'int': 8615} |
| `hostPssKb` | {'int': 8615} |
| `kind` | {'str': 8615} |
| `memAvailableKb` | {'int': 8615} |
| `memTotalKb` | {'int': 8615} |
| `otherPssKb` | {'int': 8615} |
| `processes` | {'int': 8615} |
| `pssFallbackProcesses` | {'int': 8615} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
