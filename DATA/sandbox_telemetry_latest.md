# sandbox_telemetry_parse — 2026-12-10 14:41:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3750559 lines=8303
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8287 |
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
| `chromeBrowserPssKb` | {'int': 8287} |
| `chromeGpuPssKb` | {'int': 8287} |
| `chromeOtherPssKb` | {'int': 8287} |
| `chromeProcesses` | {'int': 8287} |
| `chromeProfiles` | {'int': 8287} |
| `chromeRendererMaxPssKb` | {'int': 8287} |
| `chromeRendererPssKb` | {'int': 8287} |
| `chromeRenderers` | {'int': 8287} |
| `chromeTabs` | {'int': 8287} |
| `chromeTabsProbedProfiles` | {'int': 8287} |
| `chromeUtilityPssKb` | {'int': 8287} |
| `desktopPssKb` | {'int': 8287} |
| `hostPssKb` | {'int': 8287} |
| `kind` | {'str': 8287} |
| `memAvailableKb` | {'int': 8287} |
| `memTotalKb` | {'int': 8287} |
| `otherPssKb` | {'int': 8287} |
| `processes` | {'int': 8287} |
| `pssFallbackProcesses` | {'int': 8287} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
