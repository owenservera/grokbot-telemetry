# sandbox_telemetry_parse — 2026-12-08 15:48:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2817196 lines=6237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6225 |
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
| `chromeBrowserPssKb` | {'int': 6225} |
| `chromeGpuPssKb` | {'int': 6225} |
| `chromeOtherPssKb` | {'int': 6225} |
| `chromeProcesses` | {'int': 6225} |
| `chromeProfiles` | {'int': 6225} |
| `chromeRendererMaxPssKb` | {'int': 6225} |
| `chromeRendererPssKb` | {'int': 6225} |
| `chromeRenderers` | {'int': 6225} |
| `chromeTabs` | {'int': 6225} |
| `chromeTabsProbedProfiles` | {'int': 6225} |
| `chromeUtilityPssKb` | {'int': 6225} |
| `desktopPssKb` | {'int': 6225} |
| `hostPssKb` | {'int': 6225} |
| `kind` | {'str': 6225} |
| `memAvailableKb` | {'int': 6225} |
| `memTotalKb` | {'int': 6225} |
| `otherPssKb` | {'int': 6225} |
| `processes` | {'int': 6225} |
| `pssFallbackProcesses` | {'int': 6225} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
