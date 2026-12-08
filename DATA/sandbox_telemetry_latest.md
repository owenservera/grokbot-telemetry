# sandbox_telemetry_parse — 2026-12-08 20:41:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2909223 lines=6442
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6428 |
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
| `chromeBrowserPssKb` | {'int': 6428} |
| `chromeGpuPssKb` | {'int': 6428} |
| `chromeOtherPssKb` | {'int': 6428} |
| `chromeProcesses` | {'int': 6428} |
| `chromeProfiles` | {'int': 6428} |
| `chromeRendererMaxPssKb` | {'int': 6428} |
| `chromeRendererPssKb` | {'int': 6428} |
| `chromeRenderers` | {'int': 6428} |
| `chromeTabs` | {'int': 6428} |
| `chromeTabsProbedProfiles` | {'int': 6428} |
| `chromeUtilityPssKb` | {'int': 6428} |
| `desktopPssKb` | {'int': 6428} |
| `hostPssKb` | {'int': 6428} |
| `kind` | {'str': 6428} |
| `memAvailableKb` | {'int': 6428} |
| `memTotalKb` | {'int': 6428} |
| `otherPssKb` | {'int': 6428} |
| `processes` | {'int': 6428} |
| `pssFallbackProcesses` | {'int': 6428} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
