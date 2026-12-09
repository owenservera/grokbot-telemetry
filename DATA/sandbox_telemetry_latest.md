# sandbox_telemetry_parse — 2026-12-09 18:38:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3345003 lines=7407
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7391 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7391} |
| `chromeGpuPssKb` | {'int': 7391} |
| `chromeOtherPssKb` | {'int': 7391} |
| `chromeProcesses` | {'int': 7391} |
| `chromeProfiles` | {'int': 7391} |
| `chromeRendererMaxPssKb` | {'int': 7391} |
| `chromeRendererPssKb` | {'int': 7391} |
| `chromeRenderers` | {'int': 7391} |
| `chromeTabs` | {'int': 7391} |
| `chromeTabsProbedProfiles` | {'int': 7391} |
| `chromeUtilityPssKb` | {'int': 7391} |
| `desktopPssKb` | {'int': 7391} |
| `hostPssKb` | {'int': 7391} |
| `kind` | {'str': 7391} |
| `memAvailableKb` | {'int': 7391} |
| `memTotalKb` | {'int': 7391} |
| `otherPssKb` | {'int': 7391} |
| `processes` | {'int': 7391} |
| `pssFallbackProcesses` | {'int': 7391} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
