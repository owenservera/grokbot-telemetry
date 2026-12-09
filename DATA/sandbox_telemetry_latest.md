# sandbox_telemetry_parse — 2026-12-09 13:32:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3243429 lines=7181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7167 |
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
| `chromeBrowserPssKb` | {'int': 7167} |
| `chromeGpuPssKb` | {'int': 7167} |
| `chromeOtherPssKb` | {'int': 7167} |
| `chromeProcesses` | {'int': 7167} |
| `chromeProfiles` | {'int': 7167} |
| `chromeRendererMaxPssKb` | {'int': 7167} |
| `chromeRendererPssKb` | {'int': 7167} |
| `chromeRenderers` | {'int': 7167} |
| `chromeTabs` | {'int': 7167} |
| `chromeTabsProbedProfiles` | {'int': 7167} |
| `chromeUtilityPssKb` | {'int': 7167} |
| `desktopPssKb` | {'int': 7167} |
| `hostPssKb` | {'int': 7167} |
| `kind` | {'str': 7167} |
| `memAvailableKb` | {'int': 7167} |
| `memTotalKb` | {'int': 7167} |
| `otherPssKb` | {'int': 7167} |
| `processes` | {'int': 7167} |
| `pssFallbackProcesses` | {'int': 7167} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
