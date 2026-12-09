# sandbox_telemetry_parse — 2026-12-09 09:32:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3162020 lines=7001
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6987 |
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
| `chromeBrowserPssKb` | {'int': 6987} |
| `chromeGpuPssKb` | {'int': 6987} |
| `chromeOtherPssKb` | {'int': 6987} |
| `chromeProcesses` | {'int': 6987} |
| `chromeProfiles` | {'int': 6987} |
| `chromeRendererMaxPssKb` | {'int': 6987} |
| `chromeRendererPssKb` | {'int': 6987} |
| `chromeRenderers` | {'int': 6987} |
| `chromeTabs` | {'int': 6987} |
| `chromeTabsProbedProfiles` | {'int': 6987} |
| `chromeUtilityPssKb` | {'int': 6987} |
| `desktopPssKb` | {'int': 6987} |
| `hostPssKb` | {'int': 6987} |
| `kind` | {'str': 6987} |
| `memAvailableKb` | {'int': 6987} |
| `memTotalKb` | {'int': 6987} |
| `otherPssKb` | {'int': 6987} |
| `processes` | {'int': 6987} |
| `pssFallbackProcesses` | {'int': 6987} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
