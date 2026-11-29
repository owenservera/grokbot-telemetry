# sandbox_telemetry_parse — 2026-11-29 03:30:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1194263 lines=2646
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2638 |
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
| `chromeBrowserPssKb` | {'int': 2638} |
| `chromeGpuPssKb` | {'int': 2638} |
| `chromeOtherPssKb` | {'int': 2638} |
| `chromeProcesses` | {'int': 2638} |
| `chromeProfiles` | {'int': 2638} |
| `chromeRendererMaxPssKb` | {'int': 2638} |
| `chromeRendererPssKb` | {'int': 2638} |
| `chromeRenderers` | {'int': 2638} |
| `chromeTabs` | {'int': 2638} |
| `chromeTabsProbedProfiles` | {'int': 2638} |
| `chromeUtilityPssKb` | {'int': 2638} |
| `desktopPssKb` | {'int': 2638} |
| `hostPssKb` | {'int': 2638} |
| `kind` | {'str': 2638} |
| `memAvailableKb` | {'int': 2638} |
| `memTotalKb` | {'int': 2638} |
| `otherPssKb` | {'int': 2638} |
| `processes` | {'int': 2638} |
| `pssFallbackProcesses` | {'int': 2638} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
