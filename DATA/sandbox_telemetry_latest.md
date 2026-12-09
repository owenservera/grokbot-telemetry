# sandbox_telemetry_parse — 2026-12-09 12:04:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3214035 lines=7116
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7102 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7102} |
| `chromeGpuPssKb` | {'int': 7102} |
| `chromeOtherPssKb` | {'int': 7102} |
| `chromeProcesses` | {'int': 7102} |
| `chromeProfiles` | {'int': 7102} |
| `chromeRendererMaxPssKb` | {'int': 7102} |
| `chromeRendererPssKb` | {'int': 7102} |
| `chromeRenderers` | {'int': 7102} |
| `chromeTabs` | {'int': 7102} |
| `chromeTabsProbedProfiles` | {'int': 7102} |
| `chromeUtilityPssKb` | {'int': 7102} |
| `desktopPssKb` | {'int': 7102} |
| `hostPssKb` | {'int': 7102} |
| `kind` | {'str': 7102} |
| `memAvailableKb` | {'int': 7102} |
| `memTotalKb` | {'int': 7102} |
| `otherPssKb` | {'int': 7102} |
| `processes` | {'int': 7102} |
| `pssFallbackProcesses` | {'int': 7102} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
