# sandbox_telemetry_parse — 2026-12-09 10:18:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3176492 lines=7033
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7019 |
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
| `chromeBrowserPssKb` | {'int': 7019} |
| `chromeGpuPssKb` | {'int': 7019} |
| `chromeOtherPssKb` | {'int': 7019} |
| `chromeProcesses` | {'int': 7019} |
| `chromeProfiles` | {'int': 7019} |
| `chromeRendererMaxPssKb` | {'int': 7019} |
| `chromeRendererPssKb` | {'int': 7019} |
| `chromeRenderers` | {'int': 7019} |
| `chromeTabs` | {'int': 7019} |
| `chromeTabsProbedProfiles` | {'int': 7019} |
| `chromeUtilityPssKb` | {'int': 7019} |
| `desktopPssKb` | {'int': 7019} |
| `hostPssKb` | {'int': 7019} |
| `kind` | {'str': 7019} |
| `memAvailableKb` | {'int': 7019} |
| `memTotalKb` | {'int': 7019} |
| `otherPssKb` | {'int': 7019} |
| `processes` | {'int': 7019} |
| `pssFallbackProcesses` | {'int': 7019} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
