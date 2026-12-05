# sandbox_telemetry_parse — 2026-12-05 18:35:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1431413 lines=3175
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3163 |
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
| `chromeBrowserPssKb` | {'int': 3163} |
| `chromeGpuPssKb` | {'int': 3163} |
| `chromeOtherPssKb` | {'int': 3163} |
| `chromeProcesses` | {'int': 3163} |
| `chromeProfiles` | {'int': 3163} |
| `chromeRendererMaxPssKb` | {'int': 3163} |
| `chromeRendererPssKb` | {'int': 3163} |
| `chromeRenderers` | {'int': 3163} |
| `chromeTabs` | {'int': 3163} |
| `chromeTabsProbedProfiles` | {'int': 3163} |
| `chromeUtilityPssKb` | {'int': 3163} |
| `desktopPssKb` | {'int': 3163} |
| `hostPssKb` | {'int': 3163} |
| `kind` | {'str': 3163} |
| `memAvailableKb` | {'int': 3163} |
| `memTotalKb` | {'int': 3163} |
| `otherPssKb` | {'int': 3163} |
| `processes` | {'int': 3163} |
| `pssFallbackProcesses` | {'int': 3163} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
