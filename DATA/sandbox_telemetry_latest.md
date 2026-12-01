# sandbox_telemetry_parse — 2026-12-01 11:25:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2294506 lines=5078
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5070 |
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
| `chromeBrowserPssKb` | {'int': 5070} |
| `chromeGpuPssKb` | {'int': 5070} |
| `chromeOtherPssKb` | {'int': 5070} |
| `chromeProcesses` | {'int': 5070} |
| `chromeProfiles` | {'int': 5070} |
| `chromeRendererMaxPssKb` | {'int': 5070} |
| `chromeRendererPssKb` | {'int': 5070} |
| `chromeRenderers` | {'int': 5070} |
| `chromeTabs` | {'int': 5070} |
| `chromeTabsProbedProfiles` | {'int': 5070} |
| `chromeUtilityPssKb` | {'int': 5070} |
| `desktopPssKb` | {'int': 5070} |
| `hostPssKb` | {'int': 5070} |
| `kind` | {'str': 5070} |
| `memAvailableKb` | {'int': 5070} |
| `memTotalKb` | {'int': 5070} |
| `otherPssKb` | {'int': 5070} |
| `processes` | {'int': 5070} |
| `pssFallbackProcesses` | {'int': 5070} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
