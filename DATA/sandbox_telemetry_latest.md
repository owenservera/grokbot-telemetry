# sandbox_telemetry_parse — 2026-12-10 12:28:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3707079 lines=8207
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8191 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8191} |
| `chromeGpuPssKb` | {'int': 8191} |
| `chromeOtherPssKb` | {'int': 8191} |
| `chromeProcesses` | {'int': 8191} |
| `chromeProfiles` | {'int': 8191} |
| `chromeRendererMaxPssKb` | {'int': 8191} |
| `chromeRendererPssKb` | {'int': 8191} |
| `chromeRenderers` | {'int': 8191} |
| `chromeTabs` | {'int': 8191} |
| `chromeTabsProbedProfiles` | {'int': 8191} |
| `chromeUtilityPssKb` | {'int': 8191} |
| `desktopPssKb` | {'int': 8191} |
| `hostPssKb` | {'int': 8191} |
| `kind` | {'str': 8191} |
| `memAvailableKb` | {'int': 8191} |
| `memTotalKb` | {'int': 8191} |
| `otherPssKb` | {'int': 8191} |
| `processes` | {'int': 8191} |
| `pssFallbackProcesses` | {'int': 8191} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
