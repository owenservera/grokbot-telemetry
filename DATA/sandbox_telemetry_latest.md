# sandbox_telemetry_parse — 2026-12-10 10:17:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3662238 lines=8108
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8092 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8092} |
| `chromeGpuPssKb` | {'int': 8092} |
| `chromeOtherPssKb` | {'int': 8092} |
| `chromeProcesses` | {'int': 8092} |
| `chromeProfiles` | {'int': 8092} |
| `chromeRendererMaxPssKb` | {'int': 8092} |
| `chromeRendererPssKb` | {'int': 8092} |
| `chromeRenderers` | {'int': 8092} |
| `chromeTabs` | {'int': 8092} |
| `chromeTabsProbedProfiles` | {'int': 8092} |
| `chromeUtilityPssKb` | {'int': 8092} |
| `desktopPssKb` | {'int': 8092} |
| `hostPssKb` | {'int': 8092} |
| `kind` | {'str': 8092} |
| `memAvailableKb` | {'int': 8092} |
| `memTotalKb` | {'int': 8092} |
| `otherPssKb` | {'int': 8092} |
| `processes` | {'int': 8092} |
| `pssFallbackProcesses` | {'int': 8092} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
