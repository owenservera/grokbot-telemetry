# sandbox_telemetry_parse — 2026-12-01 17:28:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2407282 lines=5329
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5319 |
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
| `chromeBrowserPssKb` | {'int': 5319} |
| `chromeGpuPssKb` | {'int': 5319} |
| `chromeOtherPssKb` | {'int': 5319} |
| `chromeProcesses` | {'int': 5319} |
| `chromeProfiles` | {'int': 5319} |
| `chromeRendererMaxPssKb` | {'int': 5319} |
| `chromeRendererPssKb` | {'int': 5319} |
| `chromeRenderers` | {'int': 5319} |
| `chromeTabs` | {'int': 5319} |
| `chromeTabsProbedProfiles` | {'int': 5319} |
| `chromeUtilityPssKb` | {'int': 5319} |
| `desktopPssKb` | {'int': 5319} |
| `hostPssKb` | {'int': 5319} |
| `kind` | {'str': 5319} |
| `memAvailableKb` | {'int': 5319} |
| `memTotalKb` | {'int': 5319} |
| `otherPssKb` | {'int': 5319} |
| `processes` | {'int': 5319} |
| `pssFallbackProcesses` | {'int': 5319} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
