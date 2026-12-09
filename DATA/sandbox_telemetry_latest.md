# sandbox_telemetry_parse — 2026-12-09 10:22:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3178300 lines=7037
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7023 |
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
| `chromeBrowserPssKb` | {'int': 7023} |
| `chromeGpuPssKb` | {'int': 7023} |
| `chromeOtherPssKb` | {'int': 7023} |
| `chromeProcesses` | {'int': 7023} |
| `chromeProfiles` | {'int': 7023} |
| `chromeRendererMaxPssKb` | {'int': 7023} |
| `chromeRendererPssKb` | {'int': 7023} |
| `chromeRenderers` | {'int': 7023} |
| `chromeTabs` | {'int': 7023} |
| `chromeTabsProbedProfiles` | {'int': 7023} |
| `chromeUtilityPssKb` | {'int': 7023} |
| `desktopPssKb` | {'int': 7023} |
| `hostPssKb` | {'int': 7023} |
| `kind` | {'str': 7023} |
| `memAvailableKb` | {'int': 7023} |
| `memTotalKb` | {'int': 7023} |
| `otherPssKb` | {'int': 7023} |
| `processes` | {'int': 7023} |
| `pssFallbackProcesses` | {'int': 7023} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
