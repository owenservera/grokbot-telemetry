# sandbox_telemetry_parse — 2026-12-09 14:06:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3253834 lines=7204
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7190 |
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
| `chromeBrowserPssKb` | {'int': 7190} |
| `chromeGpuPssKb` | {'int': 7190} |
| `chromeOtherPssKb` | {'int': 7190} |
| `chromeProcesses` | {'int': 7190} |
| `chromeProfiles` | {'int': 7190} |
| `chromeRendererMaxPssKb` | {'int': 7190} |
| `chromeRendererPssKb` | {'int': 7190} |
| `chromeRenderers` | {'int': 7190} |
| `chromeTabs` | {'int': 7190} |
| `chromeTabsProbedProfiles` | {'int': 7190} |
| `chromeUtilityPssKb` | {'int': 7190} |
| `desktopPssKb` | {'int': 7190} |
| `hostPssKb` | {'int': 7190} |
| `kind` | {'str': 7190} |
| `memAvailableKb` | {'int': 7190} |
| `memTotalKb` | {'int': 7190} |
| `otherPssKb` | {'int': 7190} |
| `processes` | {'int': 7190} |
| `pssFallbackProcesses` | {'int': 7190} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
