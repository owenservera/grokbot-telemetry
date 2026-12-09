# sandbox_telemetry_parse — 2026-12-09 09:19:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3157497 lines=6991
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6977 |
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
| `chromeBrowserPssKb` | {'int': 6977} |
| `chromeGpuPssKb` | {'int': 6977} |
| `chromeOtherPssKb` | {'int': 6977} |
| `chromeProcesses` | {'int': 6977} |
| `chromeProfiles` | {'int': 6977} |
| `chromeRendererMaxPssKb` | {'int': 6977} |
| `chromeRendererPssKb` | {'int': 6977} |
| `chromeRenderers` | {'int': 6977} |
| `chromeTabs` | {'int': 6977} |
| `chromeTabsProbedProfiles` | {'int': 6977} |
| `chromeUtilityPssKb` | {'int': 6977} |
| `desktopPssKb` | {'int': 6977} |
| `hostPssKb` | {'int': 6977} |
| `kind` | {'str': 6977} |
| `memAvailableKb` | {'int': 6977} |
| `memTotalKb` | {'int': 6977} |
| `otherPssKb` | {'int': 6977} |
| `processes` | {'int': 6977} |
| `pssFallbackProcesses` | {'int': 6977} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
