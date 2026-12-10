# sandbox_telemetry_parse — 2026-12-10 21:06:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3885670 lines=8603
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8585 |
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
| `chromeBrowserPssKb` | {'int': 8585} |
| `chromeGpuPssKb` | {'int': 8585} |
| `chromeOtherPssKb` | {'int': 8585} |
| `chromeProcesses` | {'int': 8585} |
| `chromeProfiles` | {'int': 8585} |
| `chromeRendererMaxPssKb` | {'int': 8585} |
| `chromeRendererPssKb` | {'int': 8585} |
| `chromeRenderers` | {'int': 8585} |
| `chromeTabs` | {'int': 8585} |
| `chromeTabsProbedProfiles` | {'int': 8585} |
| `chromeUtilityPssKb` | {'int': 8585} |
| `desktopPssKb` | {'int': 8585} |
| `hostPssKb` | {'int': 8585} |
| `kind` | {'str': 8585} |
| `memAvailableKb` | {'int': 8585} |
| `memTotalKb` | {'int': 8585} |
| `otherPssKb` | {'int': 8585} |
| `processes` | {'int': 8585} |
| `pssFallbackProcesses` | {'int': 8585} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
