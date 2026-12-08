# sandbox_telemetry_parse — 2026-12-08 14:49:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2796831 lines=6192
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6180 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6180} |
| `chromeGpuPssKb` | {'int': 6180} |
| `chromeOtherPssKb` | {'int': 6180} |
| `chromeProcesses` | {'int': 6180} |
| `chromeProfiles` | {'int': 6180} |
| `chromeRendererMaxPssKb` | {'int': 6180} |
| `chromeRendererPssKb` | {'int': 6180} |
| `chromeRenderers` | {'int': 6180} |
| `chromeTabs` | {'int': 6180} |
| `chromeTabsProbedProfiles` | {'int': 6180} |
| `chromeUtilityPssKb` | {'int': 6180} |
| `desktopPssKb` | {'int': 6180} |
| `hostPssKb` | {'int': 6180} |
| `kind` | {'str': 6180} |
| `memAvailableKb` | {'int': 6180} |
| `memTotalKb` | {'int': 6180} |
| `otherPssKb` | {'int': 6180} |
| `processes` | {'int': 6180} |
| `pssFallbackProcesses` | {'int': 6180} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
