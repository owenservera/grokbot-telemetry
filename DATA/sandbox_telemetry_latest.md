# sandbox_telemetry_parse — 2026-11-29 14:40:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1433127 lines=3174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3166 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3166} |
| `chromeGpuPssKb` | {'int': 3166} |
| `chromeOtherPssKb` | {'int': 3166} |
| `chromeProcesses` | {'int': 3166} |
| `chromeProfiles` | {'int': 3166} |
| `chromeRendererMaxPssKb` | {'int': 3166} |
| `chromeRendererPssKb` | {'int': 3166} |
| `chromeRenderers` | {'int': 3166} |
| `chromeTabs` | {'int': 3166} |
| `chromeTabsProbedProfiles` | {'int': 3166} |
| `chromeUtilityPssKb` | {'int': 3166} |
| `desktopPssKb` | {'int': 3166} |
| `hostPssKb` | {'int': 3166} |
| `kind` | {'str': 3166} |
| `memAvailableKb` | {'int': 3166} |
| `memTotalKb` | {'int': 3166} |
| `otherPssKb` | {'int': 3166} |
| `processes` | {'int': 3166} |
| `pssFallbackProcesses` | {'int': 3166} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
