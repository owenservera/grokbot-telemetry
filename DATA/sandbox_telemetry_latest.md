# sandbox_telemetry_parse — 2026-12-06 15:40:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1827171 lines=4050
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4038 |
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
| `chromeBrowserPssKb` | {'int': 4038} |
| `chromeGpuPssKb` | {'int': 4038} |
| `chromeOtherPssKb` | {'int': 4038} |
| `chromeProcesses` | {'int': 4038} |
| `chromeProfiles` | {'int': 4038} |
| `chromeRendererMaxPssKb` | {'int': 4038} |
| `chromeRendererPssKb` | {'int': 4038} |
| `chromeRenderers` | {'int': 4038} |
| `chromeTabs` | {'int': 4038} |
| `chromeTabsProbedProfiles` | {'int': 4038} |
| `chromeUtilityPssKb` | {'int': 4038} |
| `desktopPssKb` | {'int': 4038} |
| `hostPssKb` | {'int': 4038} |
| `kind` | {'str': 4038} |
| `memAvailableKb` | {'int': 4038} |
| `memTotalKb` | {'int': 4038} |
| `otherPssKb` | {'int': 4038} |
| `processes` | {'int': 4038} |
| `pssFallbackProcesses` | {'int': 4038} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
