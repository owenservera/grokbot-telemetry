# sandbox_telemetry_parse — 2026-12-07 01:23:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2024490 lines=4486
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4474 |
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
| `chromeBrowserPssKb` | {'int': 4474} |
| `chromeGpuPssKb` | {'int': 4474} |
| `chromeOtherPssKb` | {'int': 4474} |
| `chromeProcesses` | {'int': 4474} |
| `chromeProfiles` | {'int': 4474} |
| `chromeRendererMaxPssKb` | {'int': 4474} |
| `chromeRendererPssKb` | {'int': 4474} |
| `chromeRenderers` | {'int': 4474} |
| `chromeTabs` | {'int': 4474} |
| `chromeTabsProbedProfiles` | {'int': 4474} |
| `chromeUtilityPssKb` | {'int': 4474} |
| `desktopPssKb` | {'int': 4474} |
| `hostPssKb` | {'int': 4474} |
| `kind` | {'str': 4474} |
| `memAvailableKb` | {'int': 4474} |
| `memTotalKb` | {'int': 4474} |
| `otherPssKb` | {'int': 4474} |
| `processes` | {'int': 4474} |
| `pssFallbackProcesses` | {'int': 4474} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
