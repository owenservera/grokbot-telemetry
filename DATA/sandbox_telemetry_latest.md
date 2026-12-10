# sandbox_telemetry_parse — 2026-12-10 16:32:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3789658 lines=8391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8373 |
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
| `chromeBrowserPssKb` | {'int': 8373} |
| `chromeGpuPssKb` | {'int': 8373} |
| `chromeOtherPssKb` | {'int': 8373} |
| `chromeProcesses` | {'int': 8373} |
| `chromeProfiles` | {'int': 8373} |
| `chromeRendererMaxPssKb` | {'int': 8373} |
| `chromeRendererPssKb` | {'int': 8373} |
| `chromeRenderers` | {'int': 8373} |
| `chromeTabs` | {'int': 8373} |
| `chromeTabsProbedProfiles` | {'int': 8373} |
| `chromeUtilityPssKb` | {'int': 8373} |
| `desktopPssKb` | {'int': 8373} |
| `hostPssKb` | {'int': 8373} |
| `kind` | {'str': 8373} |
| `memAvailableKb` | {'int': 8373} |
| `memTotalKb` | {'int': 8373} |
| `otherPssKb` | {'int': 8373} |
| `processes` | {'int': 8373} |
| `pssFallbackProcesses` | {'int': 8373} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
