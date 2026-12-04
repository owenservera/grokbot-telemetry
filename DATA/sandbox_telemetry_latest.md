# sandbox_telemetry_parse — 2026-12-05 00:27:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1112624 lines=2470
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2458 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2458} |
| `chromeGpuPssKb` | {'int': 2458} |
| `chromeOtherPssKb` | {'int': 2458} |
| `chromeProcesses` | {'int': 2458} |
| `chromeProfiles` | {'int': 2458} |
| `chromeRendererMaxPssKb` | {'int': 2458} |
| `chromeRendererPssKb` | {'int': 2458} |
| `chromeRenderers` | {'int': 2458} |
| `chromeTabs` | {'int': 2458} |
| `chromeTabsProbedProfiles` | {'int': 2458} |
| `chromeUtilityPssKb` | {'int': 2458} |
| `desktopPssKb` | {'int': 2458} |
| `hostPssKb` | {'int': 2458} |
| `kind` | {'str': 2458} |
| `memAvailableKb` | {'int': 2458} |
| `memTotalKb` | {'int': 2458} |
| `otherPssKb` | {'int': 2458} |
| `processes` | {'int': 2458} |
| `pssFallbackProcesses` | {'int': 2458} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
