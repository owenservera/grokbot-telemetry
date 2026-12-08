# sandbox_telemetry_parse — 2026-12-08 01:14:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2510860 lines=5560
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5548 |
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
| `chromeBrowserPssKb` | {'int': 5548} |
| `chromeGpuPssKb` | {'int': 5548} |
| `chromeOtherPssKb` | {'int': 5548} |
| `chromeProcesses` | {'int': 5548} |
| `chromeProfiles` | {'int': 5548} |
| `chromeRendererMaxPssKb` | {'int': 5548} |
| `chromeRendererPssKb` | {'int': 5548} |
| `chromeRenderers` | {'int': 5548} |
| `chromeTabs` | {'int': 5548} |
| `chromeTabsProbedProfiles` | {'int': 5548} |
| `chromeUtilityPssKb` | {'int': 5548} |
| `desktopPssKb` | {'int': 5548} |
| `hostPssKb` | {'int': 5548} |
| `kind` | {'str': 5548} |
| `memAvailableKb` | {'int': 5548} |
| `memTotalKb` | {'int': 5548} |
| `otherPssKb` | {'int': 5548} |
| `processes` | {'int': 5548} |
| `pssFallbackProcesses` | {'int': 5548} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
