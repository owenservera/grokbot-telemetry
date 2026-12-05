# sandbox_telemetry_parse — 2026-12-05 14:40:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1359514 lines=3016
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3004 |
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
| `chromeBrowserPssKb` | {'int': 3004} |
| `chromeGpuPssKb` | {'int': 3004} |
| `chromeOtherPssKb` | {'int': 3004} |
| `chromeProcesses` | {'int': 3004} |
| `chromeProfiles` | {'int': 3004} |
| `chromeRendererMaxPssKb` | {'int': 3004} |
| `chromeRendererPssKb` | {'int': 3004} |
| `chromeRenderers` | {'int': 3004} |
| `chromeTabs` | {'int': 3004} |
| `chromeTabsProbedProfiles` | {'int': 3004} |
| `chromeUtilityPssKb` | {'int': 3004} |
| `desktopPssKb` | {'int': 3004} |
| `hostPssKb` | {'int': 3004} |
| `kind` | {'str': 3004} |
| `memAvailableKb` | {'int': 3004} |
| `memTotalKb` | {'int': 3004} |
| `otherPssKb` | {'int': 3004} |
| `processes` | {'int': 3004} |
| `pssFallbackProcesses` | {'int': 3004} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
