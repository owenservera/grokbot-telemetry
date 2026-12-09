# sandbox_telemetry_parse — 2026-12-09 03:49:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3047623 lines=6748
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6734 |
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
| `chromeBrowserPssKb` | {'int': 6734} |
| `chromeGpuPssKb` | {'int': 6734} |
| `chromeOtherPssKb` | {'int': 6734} |
| `chromeProcesses` | {'int': 6734} |
| `chromeProfiles` | {'int': 6734} |
| `chromeRendererMaxPssKb` | {'int': 6734} |
| `chromeRendererPssKb` | {'int': 6734} |
| `chromeRenderers` | {'int': 6734} |
| `chromeTabs` | {'int': 6734} |
| `chromeTabsProbedProfiles` | {'int': 6734} |
| `chromeUtilityPssKb` | {'int': 6734} |
| `desktopPssKb` | {'int': 6734} |
| `hostPssKb` | {'int': 6734} |
| `kind` | {'str': 6734} |
| `memAvailableKb` | {'int': 6734} |
| `memTotalKb` | {'int': 6734} |
| `otherPssKb` | {'int': 6734} |
| `processes` | {'int': 6734} |
| `pssFallbackProcesses` | {'int': 6734} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
