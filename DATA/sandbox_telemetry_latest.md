# sandbox_telemetry_parse — 2026-12-07 12:42:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2258621 lines=5003
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4991 |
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
| `chromeBrowserPssKb` | {'int': 4991} |
| `chromeGpuPssKb` | {'int': 4991} |
| `chromeOtherPssKb` | {'int': 4991} |
| `chromeProcesses` | {'int': 4991} |
| `chromeProfiles` | {'int': 4991} |
| `chromeRendererMaxPssKb` | {'int': 4991} |
| `chromeRendererPssKb` | {'int': 4991} |
| `chromeRenderers` | {'int': 4991} |
| `chromeTabs` | {'int': 4991} |
| `chromeTabsProbedProfiles` | {'int': 4991} |
| `chromeUtilityPssKb` | {'int': 4991} |
| `desktopPssKb` | {'int': 4991} |
| `hostPssKb` | {'int': 4991} |
| `kind` | {'str': 4991} |
| `memAvailableKb` | {'int': 4991} |
| `memTotalKb` | {'int': 4991} |
| `otherPssKb` | {'int': 4991} |
| `processes` | {'int': 4991} |
| `pssFallbackProcesses` | {'int': 4991} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
