# sandbox_telemetry_parse — 2026-12-07 15:19:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2312075 lines=5121
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5109 |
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
| `chromeBrowserPssKb` | {'int': 5109} |
| `chromeGpuPssKb` | {'int': 5109} |
| `chromeOtherPssKb` | {'int': 5109} |
| `chromeProcesses` | {'int': 5109} |
| `chromeProfiles` | {'int': 5109} |
| `chromeRendererMaxPssKb` | {'int': 5109} |
| `chromeRendererPssKb` | {'int': 5109} |
| `chromeRenderers` | {'int': 5109} |
| `chromeTabs` | {'int': 5109} |
| `chromeTabsProbedProfiles` | {'int': 5109} |
| `chromeUtilityPssKb` | {'int': 5109} |
| `desktopPssKb` | {'int': 5109} |
| `hostPssKb` | {'int': 5109} |
| `kind` | {'str': 5109} |
| `memAvailableKb` | {'int': 5109} |
| `memTotalKb` | {'int': 5109} |
| `otherPssKb` | {'int': 5109} |
| `processes` | {'int': 5109} |
| `pssFallbackProcesses` | {'int': 5109} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
