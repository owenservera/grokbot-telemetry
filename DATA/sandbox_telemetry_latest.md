# sandbox_telemetry_parse — 2026-11-30 05:15:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1715526 lines=3798
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3790 |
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
| `chromeBrowserPssKb` | {'int': 3790} |
| `chromeGpuPssKb` | {'int': 3790} |
| `chromeOtherPssKb` | {'int': 3790} |
| `chromeProcesses` | {'int': 3790} |
| `chromeProfiles` | {'int': 3790} |
| `chromeRendererMaxPssKb` | {'int': 3790} |
| `chromeRendererPssKb` | {'int': 3790} |
| `chromeRenderers` | {'int': 3790} |
| `chromeTabs` | {'int': 3790} |
| `chromeTabsProbedProfiles` | {'int': 3790} |
| `chromeUtilityPssKb` | {'int': 3790} |
| `desktopPssKb` | {'int': 3790} |
| `hostPssKb` | {'int': 3790} |
| `kind` | {'str': 3790} |
| `memAvailableKb` | {'int': 3790} |
| `memTotalKb` | {'int': 3790} |
| `otherPssKb` | {'int': 3790} |
| `processes` | {'int': 3790} |
| `pssFallbackProcesses` | {'int': 3790} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
