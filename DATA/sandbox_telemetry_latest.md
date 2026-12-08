# sandbox_telemetry_parse — 2026-12-09 00:18:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2980257 lines=6599
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6585 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6585} |
| `chromeGpuPssKb` | {'int': 6585} |
| `chromeOtherPssKb` | {'int': 6585} |
| `chromeProcesses` | {'int': 6585} |
| `chromeProfiles` | {'int': 6585} |
| `chromeRendererMaxPssKb` | {'int': 6585} |
| `chromeRendererPssKb` | {'int': 6585} |
| `chromeRenderers` | {'int': 6585} |
| `chromeTabs` | {'int': 6585} |
| `chromeTabsProbedProfiles` | {'int': 6585} |
| `chromeUtilityPssKb` | {'int': 6585} |
| `desktopPssKb` | {'int': 6585} |
| `hostPssKb` | {'int': 6585} |
| `kind` | {'str': 6585} |
| `memAvailableKb` | {'int': 6585} |
| `memTotalKb` | {'int': 6585} |
| `otherPssKb` | {'int': 6585} |
| `processes` | {'int': 6585} |
| `pssFallbackProcesses` | {'int': 6585} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
