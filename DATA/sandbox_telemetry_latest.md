# sandbox_telemetry_parse — 2026-12-08 21:32:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2922785 lines=6472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6458 |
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
| `chromeBrowserPssKb` | {'int': 6458} |
| `chromeGpuPssKb` | {'int': 6458} |
| `chromeOtherPssKb` | {'int': 6458} |
| `chromeProcesses` | {'int': 6458} |
| `chromeProfiles` | {'int': 6458} |
| `chromeRendererMaxPssKb` | {'int': 6458} |
| `chromeRendererPssKb` | {'int': 6458} |
| `chromeRenderers` | {'int': 6458} |
| `chromeTabs` | {'int': 6458} |
| `chromeTabsProbedProfiles` | {'int': 6458} |
| `chromeUtilityPssKb` | {'int': 6458} |
| `desktopPssKb` | {'int': 6458} |
| `hostPssKb` | {'int': 6458} |
| `kind` | {'str': 6458} |
| `memAvailableKb` | {'int': 6458} |
| `memTotalKb` | {'int': 6458} |
| `otherPssKb` | {'int': 6458} |
| `processes` | {'int': 6458} |
| `pssFallbackProcesses` | {'int': 6458} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
