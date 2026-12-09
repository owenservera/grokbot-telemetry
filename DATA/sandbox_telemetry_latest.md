# sandbox_telemetry_parse — 2026-12-09 15:44:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3286420 lines=7276
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7262 |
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
| `chromeBrowserPssKb` | {'int': 7262} |
| `chromeGpuPssKb` | {'int': 7262} |
| `chromeOtherPssKb` | {'int': 7262} |
| `chromeProcesses` | {'int': 7262} |
| `chromeProfiles` | {'int': 7262} |
| `chromeRendererMaxPssKb` | {'int': 7262} |
| `chromeRendererPssKb` | {'int': 7262} |
| `chromeRenderers` | {'int': 7262} |
| `chromeTabs` | {'int': 7262} |
| `chromeTabsProbedProfiles` | {'int': 7262} |
| `chromeUtilityPssKb` | {'int': 7262} |
| `desktopPssKb` | {'int': 7262} |
| `hostPssKb` | {'int': 7262} |
| `kind` | {'str': 7262} |
| `memAvailableKb` | {'int': 7262} |
| `memTotalKb` | {'int': 7262} |
| `otherPssKb` | {'int': 7262} |
| `processes` | {'int': 7262} |
| `pssFallbackProcesses` | {'int': 7262} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
