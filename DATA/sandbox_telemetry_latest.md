# sandbox_telemetry_parse — 2026-12-01 12:10:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2306258 lines=5104
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5096 |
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
| `chromeBrowserPssKb` | {'int': 5096} |
| `chromeGpuPssKb` | {'int': 5096} |
| `chromeOtherPssKb` | {'int': 5096} |
| `chromeProcesses` | {'int': 5096} |
| `chromeProfiles` | {'int': 5096} |
| `chromeRendererMaxPssKb` | {'int': 5096} |
| `chromeRendererPssKb` | {'int': 5096} |
| `chromeRenderers` | {'int': 5096} |
| `chromeTabs` | {'int': 5096} |
| `chromeTabsProbedProfiles` | {'int': 5096} |
| `chromeUtilityPssKb` | {'int': 5096} |
| `desktopPssKb` | {'int': 5096} |
| `hostPssKb` | {'int': 5096} |
| `kind` | {'str': 5096} |
| `memAvailableKb` | {'int': 5096} |
| `memTotalKb` | {'int': 5096} |
| `otherPssKb` | {'int': 5096} |
| `processes` | {'int': 5096} |
| `pssFallbackProcesses` | {'int': 5096} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
