# sandbox_telemetry_parse — 2026-12-05 14:23:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1353630 lines=3003
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2991 |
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
| `chromeBrowserPssKb` | {'int': 2991} |
| `chromeGpuPssKb` | {'int': 2991} |
| `chromeOtherPssKb` | {'int': 2991} |
| `chromeProcesses` | {'int': 2991} |
| `chromeProfiles` | {'int': 2991} |
| `chromeRendererMaxPssKb` | {'int': 2991} |
| `chromeRendererPssKb` | {'int': 2991} |
| `chromeRenderers` | {'int': 2991} |
| `chromeTabs` | {'int': 2991} |
| `chromeTabsProbedProfiles` | {'int': 2991} |
| `chromeUtilityPssKb` | {'int': 2991} |
| `desktopPssKb` | {'int': 2991} |
| `hostPssKb` | {'int': 2991} |
| `kind` | {'str': 2991} |
| `memAvailableKb` | {'int': 2991} |
| `memTotalKb` | {'int': 2991} |
| `otherPssKb` | {'int': 2991} |
| `processes` | {'int': 2991} |
| `pssFallbackProcesses` | {'int': 2991} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
