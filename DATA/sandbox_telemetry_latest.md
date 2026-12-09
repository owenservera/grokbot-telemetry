# sandbox_telemetry_parse — 2026-12-09 07:09:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3114547 lines=6896
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6882 |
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
| `chromeBrowserPssKb` | {'int': 6882} |
| `chromeGpuPssKb` | {'int': 6882} |
| `chromeOtherPssKb` | {'int': 6882} |
| `chromeProcesses` | {'int': 6882} |
| `chromeProfiles` | {'int': 6882} |
| `chromeRendererMaxPssKb` | {'int': 6882} |
| `chromeRendererPssKb` | {'int': 6882} |
| `chromeRenderers` | {'int': 6882} |
| `chromeTabs` | {'int': 6882} |
| `chromeTabsProbedProfiles` | {'int': 6882} |
| `chromeUtilityPssKb` | {'int': 6882} |
| `desktopPssKb` | {'int': 6882} |
| `hostPssKb` | {'int': 6882} |
| `kind` | {'str': 6882} |
| `memAvailableKb` | {'int': 6882} |
| `memTotalKb` | {'int': 6882} |
| `otherPssKb` | {'int': 6882} |
| `processes` | {'int': 6882} |
| `pssFallbackProcesses` | {'int': 6882} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
