# sandbox_telemetry_parse — 2026-12-10 20:49:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3877969 lines=8586
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8568 |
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
| `chromeBrowserPssKb` | {'int': 8568} |
| `chromeGpuPssKb` | {'int': 8568} |
| `chromeOtherPssKb` | {'int': 8568} |
| `chromeProcesses` | {'int': 8568} |
| `chromeProfiles` | {'int': 8568} |
| `chromeRendererMaxPssKb` | {'int': 8568} |
| `chromeRendererPssKb` | {'int': 8568} |
| `chromeRenderers` | {'int': 8568} |
| `chromeTabs` | {'int': 8568} |
| `chromeTabsProbedProfiles` | {'int': 8568} |
| `chromeUtilityPssKb` | {'int': 8568} |
| `desktopPssKb` | {'int': 8568} |
| `hostPssKb` | {'int': 8568} |
| `kind` | {'str': 8568} |
| `memAvailableKb` | {'int': 8568} |
| `memTotalKb` | {'int': 8568} |
| `otherPssKb` | {'int': 8568} |
| `processes` | {'int': 8568} |
| `pssFallbackProcesses` | {'int': 8568} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
