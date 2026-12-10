# sandbox_telemetry_parse — 2026-12-10 21:20:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3890652 lines=8614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8596 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8596} |
| `chromeGpuPssKb` | {'int': 8596} |
| `chromeOtherPssKb` | {'int': 8596} |
| `chromeProcesses` | {'int': 8596} |
| `chromeProfiles` | {'int': 8596} |
| `chromeRendererMaxPssKb` | {'int': 8596} |
| `chromeRendererPssKb` | {'int': 8596} |
| `chromeRenderers` | {'int': 8596} |
| `chromeTabs` | {'int': 8596} |
| `chromeTabsProbedProfiles` | {'int': 8596} |
| `chromeUtilityPssKb` | {'int': 8596} |
| `desktopPssKb` | {'int': 8596} |
| `hostPssKb` | {'int': 8596} |
| `kind` | {'str': 8596} |
| `memAvailableKb` | {'int': 8596} |
| `memTotalKb` | {'int': 8596} |
| `otherPssKb` | {'int': 8596} |
| `processes` | {'int': 8596} |
| `pssFallbackProcesses` | {'int': 8596} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
