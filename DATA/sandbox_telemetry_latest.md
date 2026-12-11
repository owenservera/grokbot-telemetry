# sandbox_telemetry_parse — 2026-12-11 01:15:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3966290 lines=8781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8763 |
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
| `chromeBrowserPssKb` | {'int': 8763} |
| `chromeGpuPssKb` | {'int': 8763} |
| `chromeOtherPssKb` | {'int': 8763} |
| `chromeProcesses` | {'int': 8763} |
| `chromeProfiles` | {'int': 8763} |
| `chromeRendererMaxPssKb` | {'int': 8763} |
| `chromeRendererPssKb` | {'int': 8763} |
| `chromeRenderers` | {'int': 8763} |
| `chromeTabs` | {'int': 8763} |
| `chromeTabsProbedProfiles` | {'int': 8763} |
| `chromeUtilityPssKb` | {'int': 8763} |
| `desktopPssKb` | {'int': 8763} |
| `hostPssKb` | {'int': 8763} |
| `kind` | {'str': 8763} |
| `memAvailableKb` | {'int': 8763} |
| `memTotalKb` | {'int': 8763} |
| `otherPssKb` | {'int': 8763} |
| `processes` | {'int': 8763} |
| `pssFallbackProcesses` | {'int': 8763} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
