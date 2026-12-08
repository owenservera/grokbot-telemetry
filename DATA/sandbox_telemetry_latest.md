# sandbox_telemetry_parse — 2026-12-08 19:28:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2883891 lines=6386
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6372 |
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
| `chromeBrowserPssKb` | {'int': 6372} |
| `chromeGpuPssKb` | {'int': 6372} |
| `chromeOtherPssKb` | {'int': 6372} |
| `chromeProcesses` | {'int': 6372} |
| `chromeProfiles` | {'int': 6372} |
| `chromeRendererMaxPssKb` | {'int': 6372} |
| `chromeRendererPssKb` | {'int': 6372} |
| `chromeRenderers` | {'int': 6372} |
| `chromeTabs` | {'int': 6372} |
| `chromeTabsProbedProfiles` | {'int': 6372} |
| `chromeUtilityPssKb` | {'int': 6372} |
| `desktopPssKb` | {'int': 6372} |
| `hostPssKb` | {'int': 6372} |
| `kind` | {'str': 6372} |
| `memAvailableKb` | {'int': 6372} |
| `memTotalKb` | {'int': 6372} |
| `otherPssKb` | {'int': 6372} |
| `processes` | {'int': 6372} |
| `pssFallbackProcesses` | {'int': 6372} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
