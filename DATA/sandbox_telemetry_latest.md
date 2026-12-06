# sandbox_telemetry_parse — 2026-12-06 22:40:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1968808 lines=4363
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4351 |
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
| `chromeBrowserPssKb` | {'int': 4351} |
| `chromeGpuPssKb` | {'int': 4351} |
| `chromeOtherPssKb` | {'int': 4351} |
| `chromeProcesses` | {'int': 4351} |
| `chromeProfiles` | {'int': 4351} |
| `chromeRendererMaxPssKb` | {'int': 4351} |
| `chromeRendererPssKb` | {'int': 4351} |
| `chromeRenderers` | {'int': 4351} |
| `chromeTabs` | {'int': 4351} |
| `chromeTabsProbedProfiles` | {'int': 4351} |
| `chromeUtilityPssKb` | {'int': 4351} |
| `desktopPssKb` | {'int': 4351} |
| `hostPssKb` | {'int': 4351} |
| `kind` | {'str': 4351} |
| `memAvailableKb` | {'int': 4351} |
| `memTotalKb` | {'int': 4351} |
| `otherPssKb` | {'int': 4351} |
| `processes` | {'int': 4351} |
| `pssFallbackProcesses` | {'int': 4351} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
