# sandbox_telemetry_parse — 2026-12-08 03:08:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2555689 lines=5659
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5647 |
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
| `chromeBrowserPssKb` | {'int': 5647} |
| `chromeGpuPssKb` | {'int': 5647} |
| `chromeOtherPssKb` | {'int': 5647} |
| `chromeProcesses` | {'int': 5647} |
| `chromeProfiles` | {'int': 5647} |
| `chromeRendererMaxPssKb` | {'int': 5647} |
| `chromeRendererPssKb` | {'int': 5647} |
| `chromeRenderers` | {'int': 5647} |
| `chromeTabs` | {'int': 5647} |
| `chromeTabsProbedProfiles` | {'int': 5647} |
| `chromeUtilityPssKb` | {'int': 5647} |
| `desktopPssKb` | {'int': 5647} |
| `hostPssKb` | {'int': 5647} |
| `kind` | {'str': 5647} |
| `memAvailableKb` | {'int': 5647} |
| `memTotalKb` | {'int': 5647} |
| `otherPssKb` | {'int': 5647} |
| `processes` | {'int': 5647} |
| `pssFallbackProcesses` | {'int': 5647} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
