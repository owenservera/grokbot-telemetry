# sandbox_telemetry_parse — 2026-12-10 22:26:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3911485 lines=8660
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8642 |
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
| `chromeBrowserPssKb` | {'int': 8642} |
| `chromeGpuPssKb` | {'int': 8642} |
| `chromeOtherPssKb` | {'int': 8642} |
| `chromeProcesses` | {'int': 8642} |
| `chromeProfiles` | {'int': 8642} |
| `chromeRendererMaxPssKb` | {'int': 8642} |
| `chromeRendererPssKb` | {'int': 8642} |
| `chromeRenderers` | {'int': 8642} |
| `chromeTabs` | {'int': 8642} |
| `chromeTabsProbedProfiles` | {'int': 8642} |
| `chromeUtilityPssKb` | {'int': 8642} |
| `desktopPssKb` | {'int': 8642} |
| `hostPssKb` | {'int': 8642} |
| `kind` | {'str': 8642} |
| `memAvailableKb` | {'int': 8642} |
| `memTotalKb` | {'int': 8642} |
| `otherPssKb` | {'int': 8642} |
| `processes` | {'int': 8642} |
| `pssFallbackProcesses` | {'int': 8642} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
