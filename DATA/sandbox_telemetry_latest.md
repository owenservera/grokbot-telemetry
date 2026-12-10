# sandbox_telemetry_parse — 2026-12-10 04:01:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3530967 lines=7818
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7802 |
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
| `chromeBrowserPssKb` | {'int': 7802} |
| `chromeGpuPssKb` | {'int': 7802} |
| `chromeOtherPssKb` | {'int': 7802} |
| `chromeProcesses` | {'int': 7802} |
| `chromeProfiles` | {'int': 7802} |
| `chromeRendererMaxPssKb` | {'int': 7802} |
| `chromeRendererPssKb` | {'int': 7802} |
| `chromeRenderers` | {'int': 7802} |
| `chromeTabs` | {'int': 7802} |
| `chromeTabsProbedProfiles` | {'int': 7802} |
| `chromeUtilityPssKb` | {'int': 7802} |
| `desktopPssKb` | {'int': 7802} |
| `hostPssKb` | {'int': 7802} |
| `kind` | {'str': 7802} |
| `memAvailableKb` | {'int': 7802} |
| `memTotalKb` | {'int': 7802} |
| `otherPssKb` | {'int': 7802} |
| `processes` | {'int': 7802} |
| `pssFallbackProcesses` | {'int': 7802} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
