# sandbox_telemetry_parse — 2026-12-01 07:44:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2223506 lines=4921
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4913 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4913} |
| `chromeGpuPssKb` | {'int': 4913} |
| `chromeOtherPssKb` | {'int': 4913} |
| `chromeProcesses` | {'int': 4913} |
| `chromeProfiles` | {'int': 4913} |
| `chromeRendererMaxPssKb` | {'int': 4913} |
| `chromeRendererPssKb` | {'int': 4913} |
| `chromeRenderers` | {'int': 4913} |
| `chromeTabs` | {'int': 4913} |
| `chromeTabsProbedProfiles` | {'int': 4913} |
| `chromeUtilityPssKb` | {'int': 4913} |
| `desktopPssKb` | {'int': 4913} |
| `hostPssKb` | {'int': 4913} |
| `kind` | {'str': 4913} |
| `memAvailableKb` | {'int': 4913} |
| `memTotalKb` | {'int': 4913} |
| `otherPssKb` | {'int': 4913} |
| `processes` | {'int': 4913} |
| `pssFallbackProcesses` | {'int': 4913} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
