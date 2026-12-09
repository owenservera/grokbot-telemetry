# sandbox_telemetry_parse — 2026-12-09 13:19:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3237543 lines=7168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7154 |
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
| `chromeBrowserPssKb` | {'int': 7154} |
| `chromeGpuPssKb` | {'int': 7154} |
| `chromeOtherPssKb` | {'int': 7154} |
| `chromeProcesses` | {'int': 7154} |
| `chromeProfiles` | {'int': 7154} |
| `chromeRendererMaxPssKb` | {'int': 7154} |
| `chromeRendererPssKb` | {'int': 7154} |
| `chromeRenderers` | {'int': 7154} |
| `chromeTabs` | {'int': 7154} |
| `chromeTabsProbedProfiles` | {'int': 7154} |
| `chromeUtilityPssKb` | {'int': 7154} |
| `desktopPssKb` | {'int': 7154} |
| `hostPssKb` | {'int': 7154} |
| `kind` | {'str': 7154} |
| `memAvailableKb` | {'int': 7154} |
| `memTotalKb` | {'int': 7154} |
| `otherPssKb` | {'int': 7154} |
| `processes` | {'int': 7154} |
| `pssFallbackProcesses` | {'int': 7154} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
